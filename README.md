# rasprobotface
import cv2
import time
import threading
import subprocess

import face_recognition

from flask import (
    Flask,
    Response,
    jsonify,
    render_template_string
)

from gpiozero import (
    OutputDevice,
    PWMOutputDevice,
    LED,
    Buzzer
)


# ==========================================================
# AYARLAR
# ==========================================================

REFERANS_FOTO = "/home/omer/Desktop/sahip.jpg"

# Waveshare RPi Motor Driver Board - BCM GPIO numaralari
RIGHT_M1 = 20
RIGHT_M2 = 21
RIGHT_PWM = 26

LEFT_M3 = 6
LEFT_M4 = 13
LEFT_PWM = 12

# LED ve aktif buzzer - BCM GPIO numaralari
LED_PIN = 17
BUZZER_PIN = 23

MOTOR_SPEED = 0.70

# Komut kesilirse en fazla 0.7 saniye sonra motorlar durur.
MOTOR_STOP_TIMEOUT = 0.7

# Yuz kisa sure kaybolsa bile sahip goruldu sayilacak sure
OWNER_HOLD_SECONDS = 1.0

# Her 3 kamera karesinde bir yuz taramasi
FACE_SCAN_EVERY = 3

# Web sunucusu portu
WEB_PORT = 5000


# ==========================================================
# FLASK
# ==========================================================

app = Flask(__name__)


# ==========================================================
# MOTOR SURUCU
# ==========================================================

right_m1 = OutputDevice(
    RIGHT_M1,
    initial_value=False
)

right_m2 = OutputDevice(
    RIGHT_M2,
    initial_value=False
)

left_m3 = OutputDevice(
    LEFT_M3,
    initial_value=False
)

left_m4 = OutputDevice(
    LEFT_M4,
    initial_value=False
)

right_pwm = PWMOutputDevice(
    RIGHT_PWM,
    frequency=1000,
    initial_value=0
)

left_pwm = PWMOutputDevice(
    LEFT_PWM,
    frequency=1000,
    initial_value=0
)


# ==========================================================
# LED VE BUZZER
# ==========================================================

led = LED(LED_PIN)
buzzer = Buzzer(BUZZER_PIN)


# ==========================================================
# ORTAK DEGISKENLER
# ==========================================================

motor_lock = threading.Lock()
last_motor_command = time.monotonic()

frame_condition = threading.Condition()
latest_jpeg = None
frame_number = 0

program_running = True


# ==========================================================
# TAILSCALE IP ADRESINI BUL
# ==========================================================

def tailscale_ip_bul():
    try:
        sonuc = subprocess.run(
            ["tailscale", "ip", "-4"],
            capture_output=True,
            text=True,
            timeout=5
        )

        if sonuc.returncode != 0:
            print(
                "Tailscale IP sorgusu basarisiz:",
                sonuc.stderr.strip()
            )
            return None

        adresler = sonuc.stdout.strip().splitlines()

        if adresler:
            return adresler[0]

    except FileNotFoundError:
        print("Tailscale kurulu degil.")

    except subprocess.TimeoutExpired:
        print("Tailscale IP sorgusu zaman asimina ugradi.")

    except Exception as hata:
        print("Tailscale hatasi:", hata)

    return None


# ==========================================================
# USB KAMERA
# ==========================================================

camera = cv2.VideoCapture(
    0,
    cv2.CAP_V4L2
)

camera.set(
    cv2.CAP_PROP_FRAME_WIDTH,
    640
)

camera.set(
    cv2.CAP_PROP_FRAME_HEIGHT,
    480
)

camera.set(
    cv2.CAP_PROP_FPS,
    20
)

if not camera.isOpened():
    print("USB kamera acilamadi.")
    raise SystemExit(1)


# ==========================================================
# MOTOR FONKSIYONLARI
# ==========================================================

def set_motor(
    forward_pin,
    backward_pin,
    pwm_pin,
    speed
):
    # Yon degistirmeden once motor durdurulur.
    pwm_pin.value = 0
    forward_pin.off()
    backward_pin.off()

    speed = max(
        -1.0,
        min(1.0, speed)
    )

    if speed > 0:
        forward_pin.on()
        pwm_pin.value = speed

    elif speed < 0:
        backward_pin.on()
        pwm_pin.value = abs(speed)


def move(left_speed, right_speed):
    global last_motor_command

    with motor_lock:
        set_motor(
            left_m3,
            left_m4,
            left_pwm,
            left_speed
        )

        set_motor(
            right_m1,
            right_m2,
            right_pwm,
            right_speed
        )

        last_motor_command = time.monotonic()


def stop_motors():
    global last_motor_command

    with motor_lock:
        set_motor(
            left_m3,
            left_m4,
            left_pwm,
            0
        )

        set_motor(
            right_m1,
            right_m2,
            right_pwm,
            0
        )

        last_motor_command = time.monotonic()


def apply_motor_command(command):
    if command == "forward":
        move(
            MOTOR_SPEED,
            MOTOR_SPEED
        )

    elif command == "backward":
        move(
            -MOTOR_SPEED,
            -MOTOR_SPEED
        )

    elif command == "left":
        move(
            0,
            MOTOR_SPEED
        )

    elif command == "right":
        move(
            MOTOR_SPEED,
            0
        )

    else:
        stop_motors()


def motor_safety_stop():
    global last_motor_command

    motor_durmus = True

    while program_running:
        with motor_lock:
            gecen_sure = (
                time.monotonic() -
                last_motor_command
            )

        if gecen_sure > MOTOR_STOP_TIMEOUT:
            if not motor_durmus:
                stop_motors()
                motor_durmus = True
        else:
            motor_durmus = False

        time.sleep(0.05)


# ==========================================================
# REFERANS YUZU YUKLE
# ==========================================================

print("Referans fotograf yukleniyor...")

try:
    reference_image = (
        face_recognition.load_image_file(
            REFERANS_FOTO
        )
    )

except FileNotFoundError:
    print("Referans fotograf bulunamadi:")
    print(REFERANS_FOTO)

    camera.release()
    raise SystemExit(1)


reference_encodings = (
    face_recognition.face_encodings(
        reference_image
    )
)

if len(reference_encodings) == 0:
    print("Referans fotografinda yuz bulunamadi.")

    camera.release()
    raise SystemExit(1)

owner_encoding = reference_encodings[0]

print("Referans yuz basariyla yuklendi.")


# ==========================================================
# KAMERA VE YUZ TANIMA
# ==========================================================

def camera_worker():
    global latest_jpeg
    global frame_number

    face_locations = []
    face_names = []

    owner_last_seen = 0
    local_frame_count = 0

    while program_running:
        ret, frame = camera.read()

        if not ret:
            time.sleep(0.1)
            continue

        local_frame_count += 1

        if local_frame_count % FACE_SCAN_EVERY == 0:
            small_frame = cv2.resize(
                frame,
                (0, 0),
                fx=0.25,
                fy=0.25
            )

            rgb_small_frame = cv2.cvtColor(
                small_frame,
                cv2.COLOR_BGR2RGB
            )

            face_locations = (
                face_recognition.face_locations(
                    rgb_small_frame,
                    model="hog"
                )
            )

            face_encodings = (
                face_recognition.face_encodings(
                    rgb_small_frame,
                    face_locations
                )
            )

            face_names = []
            owner_found = False

            for face_encoding in face_encodings:
                match = (
                    face_recognition.compare_faces(
                        [owner_encoding],
                        face_encoding,
                        tolerance=0.48
                    )
                )

                if match[0]:
                    face_names.append("Sahip")
                    owner_found = True
                else:
                    face_names.append("Bilinmiyor")

            if owner_found:
                owner_last_seen = time.monotonic()

        owner_visible = (
            time.monotonic() - owner_last_seen
            < OWNER_HOLD_SECONDS
        )

        if owner_visible:
            led.on()
            buzzer.on()

            status = (
                "ARANAN KISI GORUNDU - ALARM ACIK"
            )

            status_color = (0, 0, 255)

        else:
            led.off()
            buzzer.off()

            status = (
                "ARANAN KISI GORUNMUYOR - ALARM KAPALI"
            )

            status_color = (0, 0, 255)

        # Algilanan yuzleri goruntu uzerine ciz.
        for (
            top,
            right,
            bottom,
            left
        ), name in zip(
            face_locations,
            face_names
        ):
            top *= 4
            right *= 4
            bottom *= 4
            left *= 4

            if name == "Sahip":
                color = (0, 255, 0)
            else:
                color = (0, 0, 255)

            cv2.rectangle(
                frame,
                (left, top),
                (right, bottom),
                color,
                2
            )

            cv2.putText(
                frame,
                name,
                (left, max(25, top - 10)),
                cv2.FONT_HERSHEY_SIMPLEX,
                0.7,
                color,
                2
            )

        cv2.putText(
            frame,
            status,
            (15, 30),
            cv2.FONT_HERSHEY_SIMPLEX,
            0.6,
            status_color,
            2
        )

        ok, jpg = cv2.imencode(
            ".jpg",
            frame,
            [cv2.IMWRITE_JPEG_QUALITY, 70]
        )

        if ok:
            with frame_condition:
                latest_jpeg = jpg.tobytes()
                frame_number += 1
                frame_condition.notify_all()


# ==========================================================
# VIDEO AKISI
# ==========================================================

def video_stream():
    last_seen_number = -1

    while program_running:
        with frame_condition:
            frame_condition.wait_for(
                lambda: (
                    frame_number != last_seen_number
                    or not program_running
                ),
                timeout=2
            )

            data = latest_jpeg
            last_seen_number = frame_number

        if data is not None:
            yield (
                b"--frame\r\n"
                b"Content-Type: image/jpeg\r\n\r\n"
                + data
                + b"\r\n"
            )


# ==========================================================
# WEB SAYFASI
# ==========================================================

HTML = """
<!doctype html>
<html lang="tr">
<head>
    <meta charset="utf-8">

    <meta
        name="viewport"
        content="width=device-width, initial-scale=1"
    >

    <title>Robot Araba</title>

    <style>
        body {
            margin: 0;
            padding: 16px;
            background: #111827;
            color: white;
            font-family: Arial, sans-serif;
            text-align: center;
            user-select: none;
        }

        #baglanti {
            max-width: 640px;
            margin: 10px auto;
            padding: 10px;
            border-radius: 8px;
            background: #166534;
        }

        #kamera {
            width: 100%;
            max-width: 640px;
            border: 3px solid #22c55e;
            border-radius: 12px;
            background: black;
        }

        .kontrol {
            margin: 20px auto;
            display: grid;
            grid-template-columns: repeat(3, 90px);
            gap: 12px;
            justify-content: center;
        }

        button {
            width: 90px;
            height: 70px;
            border: 0;
            border-radius: 12px;
            background: #2563eb;
            color: white;
            font-size: 20px;
            font-weight: bold;
            touch-action: none;
        }

        button:active {
            background: #1d4ed8;
            transform: scale(0.96);
        }

        #dur {
            background: #dc2626;
        }

        .bos {
            visibility: hidden;
        }
    </style>
</head>

<body>
    <h2>BURSA KIZ LISESI</h2>
    <h3>Guvenlik Robot Araba Kontrol</h3>

    <div id="baglanti">
        Tailscale baglantisi aktif
    </div>

    <img
        id="kamera"
        src="/video"
        alt="Robot kamera goruntusu"
    >

    <div class="kontrol">
        <div class="bos"></div>

        <button data-command="forward">
            Ileri
        </button>

        <div class="bos"></div>

        <button data-command="left">
            Sol
        </button>

        <button
            id="dur"
            data-command="stop"
        >
            DUR
        </button>

        <button data-command="right">
            Sag
        </button>

        <div class="bos"></div>

        <button data-command="backward">
            Geri
        </button>

        <div class="bos"></div>
    </div>

    <p>
        Tusa basili tut: hareket et.
        Birak: dur.
    </p>

    <script>
        let activeCommand = null;
        let commandTimer = null;

        function sendCommand(command) {
            fetch("/move/" + command, {
                method: "POST",
                cache: "no-store"
            }).catch(function() {
                activeCommand = null;
            });
        }

        function startMove(command) {
            activeCommand = command;
            sendCommand(command);

            if (commandTimer !== null) {
                clearInterval(commandTimer);
            }

            commandTimer = setInterval(function() {
                if (activeCommand !== null) {
                    sendCommand(activeCommand);
                }
            }, 200);
        }

        function stopMove() {
            activeCommand = null;

            if (commandTimer !== null) {
                clearInterval(commandTimer);
                commandTimer = null;
            }

            sendCommand("stop");
        }

        document
            .querySelectorAll("button")
            .forEach(function(button) {
                const command =
                    button.dataset.command;

                if (command === "stop") {
                    button.addEventListener(
                        "click",
                        stopMove
                    );

                    return;
                }

                button.addEventListener(
                    "pointerdown",
                    function(event) {
                        event.preventDefault();
                        startMove(command);
                    }
                );

                button.addEventListener(
                    "pointerup",
                    stopMove
                );

                button.addEventListener(
                    "pointerleave",
                    stopMove
                );

                button.addEventListener(
                    "pointercancel",
                    stopMove
                );
            });

        window.addEventListener(
            "pointerup",
            stopMove
        );

        window.addEventListener(
            "blur",
            stopMove
        );

        document.addEventListener(
            "visibilitychange",
            function() {
                if (document.hidden) {
                    stopMove();
                }
            }
        );

        window.addEventListener(
            "beforeunload",
            function() {
                navigator.sendBeacon(
                    "/move/stop"
                );
            }
        );
    </script>
</body>
</html>
"""


# ==========================================================
# FLASK ADRESLERI
# ==========================================================

@app.route("/")
def home():
    return render_template_string(HTML)


@app.route("/video")
def video():
    return Response(
        video_stream(),
        mimetype=(
            "multipart/x-mixed-replace; "
            "boundary=frame"
        )
    )


@app.route(
    "/move/<command>",
    methods=["POST"]
)
def command(command):
    allowed_commands = {
        "forward",
        "backward",
        "left",
        "right",
        "stop"
    }

    if command not in allowed_commands:
        return jsonify({
            "ok": False,
            "error": "Gecersiz komut"
        }), 400

    apply_motor_command(command)

    return jsonify({
        "ok": True,
        "command": command
    })


# ==========================================================
# KAYNAKLARI KAPAT
# ==========================================================

def temizle():
    global program_running

    program_running = False

    try:
        stop_motors()
    except Exception:
        pass

    try:
        led.off()
        buzzer.off()
    except Exception:
        pass

    try:
        camera.release()
    except Exception:
        pass

    cihazlar = [
        right_m1,
        right_m2,
        right_pwm,
        left_m3,
        left_m4,
        left_pwm,
        led,
        buzzer
    ]

    for cihaz in cihazlar:
        try:
            cihaz.close()
        except Exception:
            pass


# ==========================================================
# PROGRAMI BASLAT
# ==========================================================

if __name__ == "__main__":
    # Program ilk acildiginda motorlari durdur.
    stop_motors()
    led.off()
    buzzer.off()

    tailscale_ip = tailscale_ip_bul()

    if tailscale_ip is None:
        print("")
        print("========================================")
        print("TAILSCALE BAGLANTISI BULUNAMADI")
        print("========================================")
        print("Su komutlari calistirin:")
        print("")
        print("sudo systemctl restart tailscaled")
        print("sudo tailscale up")
        print("tailscale status")
        print("tailscale ip -4")
        print("")
        print("Guvenlik icin web sunucusu baslatilmadi.")
        print("========================================")

        temizle()
        raise SystemExit(1)

    threading.Thread(
        target=motor_safety_stop,
        daemon=True
    ).start()

    threading.Thread(
        target=camera_worker,
        daemon=True
    ).start()

    print("")
    print("========================================")
    print("ROBOT ARABA KONTROL SISTEMI")
    print("========================================")
    print("Tailscale IP:", tailscale_ip)
    print("")
    print("Telefondan su adresi acin:")
    print(
        "http://" +
        tailscale_ip +
        ":" +
        str(WEB_PORT)
    )
    print("")
    print("Motor guvenlik durdurma suresi:")
    print(str(MOTOR_STOP_TIMEOUT) + " saniye")
    print("========================================")
    print("")

    try:
        # Yalnizca Tailscale IP adresinde dinler.
        app.run(
            host=tailscale_ip,
            port=WEB_PORT,
            debug=False,
            threaded=True,
            use_reloader=False
        )

    except KeyboardInterrupt:
        print("Program kapatiliyor...")

    finally:
        temizle()
