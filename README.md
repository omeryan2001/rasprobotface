Bu kod; USB kameralı, yüz tanımalı ve internet üzerinden kontrol edilebilen bir Raspberry Pi robot araba oluşturuyor.

Telefon ile Tailscale üzerinden bağlanıldığında:

- Kamera görüntüsü canlı izlenir.
- İleri, geri, sağ, sol ve dur komutları gönderilir.
- Referans fotoğraftaki kişi kamerada aranır.
- Aranan kişi görüldüğünde LED ve buzzer çalışır.
- İnternet bağlantısı veya komutlar kesilirse motorlar otomatik durur.

## 1. Genel çalışma akışı

```text
Program başlar
│
├─ Motorlar, LED ve buzzer kapatılır
├─ Tailscale IP adresi bulunur
├─ Motor güvenlik görevi başlatılır
├─ Kamera ve yüz tanıma görevi başlatılır
└─ Flask web sunucusu başlatılır
    │
    ├─ /              Web kontrol paneli
    ├─ /video         Canlı kamera
    └─ /move/komut    Motor komutları
```

## 2. Kullanılan kütüphaneler

```python
import cv2
import time
import threading
import subprocess
```

- `cv2`: USB kamerayı açar, görüntüyü işler ve JPEG’e çevirir.
- `time`: Süre ölçümü ve bekleme işlemleri yapar.
- `threading`: Kamera, motor güvenliği ve web sunucusunu aynı anda çalıştırır.
- `subprocess`: Tailscale komutunu terminalde çalıştırır.

```python
import face_recognition
```

Bu kütüphane yüzleri bulur, sayısal yüz özelliklerini çıkarır ve referans yüzle karşılaştırır.

```python
from flask import Flask, Response, jsonify, render_template_string
```

- `Flask`: Web sunucusunu oluşturur.
- `Response`: Canlı kamera görüntüsünü gönderir.
- `jsonify`: Motor komutlarına JSON yanıtı verir.
- `render_template_string`: HTML web panelini gösterir.

```python
from gpiozero import (
    OutputDevice,
    PWMOutputDevice,
    LED,
    Buzzer
)
```

- `OutputDevice`: Motor yön pinlerini yönetir.
- `PWMOutputDevice`: Motor hızını PWM ile ayarlar.
- `LED`: LED’i yönetir.
- `Buzzer`: Aktif buzzer’ı yönetir.

## 3. Referans fotoğraf

```python
REFERANS_FOTO = "/home/omer/Desktop/sahip.jpg"
```

Program kameradaki yüzleri bu fotoğraftaki yüzle karşılaştırır.

Dosyanın belirtilen konumda bulunması gerekir:

```text
/home/omer/Desktop/sahip.jpg
```

Fotoğrafta:

- Tek kişi bulunması,
- Yüzün kameraya dönük olması,
- Ortamın aydınlık olması,
- Yüzün net görünmesi

daha iyi sonuç verir.

## 4. Motor GPIO pinleri

```python
RIGHT_M1 = 20
RIGHT_M2 = 21
RIGHT_PWM = 26

LEFT_M3 = 6
LEFT_M4 = 13
LEFT_PWM = 12
```

Kod `gpiozero` kullandığı için pinler BCM numarasıdır.

| Görev | BCM GPIO |
|---|---:|
| Sağ motor yön 1 | GPIO20 |
| Sağ motor yön 2 | GPIO21 |
| Sağ motor hız | GPIO26 |
| Sol motor yön 1 | GPIO6 |
| Sol motor yön 2 | GPIO13 |
| Sol motor hız | GPIO12 |

Her motor için iki yön pini ve bir hız pini kullanılır.

## 5. LED ve buzzer

```python
LED_PIN = 17
BUZZER_PIN = 23
```

- LED: GPIO17
- Aktif buzzer: GPIO23

Nesneler oluşturulur:

```python
led = LED(LED_PIN)
buzzer = Buzzer(BUZZER_PIN)
```

Daha sonra:

```python
led.on()
buzzer.on()
```

ile açılır;

```python
led.off()
buzzer.off()
```

ile kapatılır.

## 6. Temel ayarlar

```python
MOTOR_SPEED = 0.70
```

Motor hızı `%70` olarak ayarlanmıştır. PWM değeri `0.0–1.0` arasındadır:

```text
0.0 = dur
0.5 = %50
1.0 = %100
```

```python
MOTOR_STOP_TIMEOUT = 0.7
```

Son motor komutundan sonra 0,7 saniye boyunca yeni komut gelmezse motorlar otomatik durur.

```python
OWNER_HOLD_SECONDS = 1.0
```

Referans yüz kısa süreli kaybolsa bile bir saniye boyunca görülüyor kabul edilir. Böylece buzzer ve LED sürekli titreşerek açılıp kapanmaz.

```python
FACE_SCAN_EVERY = 3
```

Her kamera karesinde değil, üç karede bir yüz tanıma yapılır. Bu, Raspberry Pi’nin işlem yükünü azaltır.

```python
WEB_PORT = 5000
```

Web sunucusu 5000 numaralı portu kullanır.

## 7. Flask uygulamasının oluşturulması

```python
app = Flask(__name__)
```

Bu satır Flask web uygulamasını oluşturur. Daha sonra tanımlanan `/`, `/video` ve `/move/...` adresleri bu uygulamaya eklenir.

## 8. Motor sürücüsü nesneleri

Motor yön pinleri:

```python
right_m1 = OutputDevice(
    RIGHT_M1,
    initial_value=False
)
```

`initial_value=False`, program açılırken pinin kapalı başlamasını sağlar.

Motor hız pinleri:

```python
right_pwm = PWMOutputDevice(
    RIGHT_PWM,
    frequency=1000,
    initial_value=0
)
```

- `frequency=1000`: PWM frekansı 1000 Hz.
- `initial_value=0`: Motor başlangıçta durur.

Aynı işlemler sol motor için de uygulanır.

## 9. Ortak değişkenler ve kilitler

```python
motor_lock = threading.Lock()
```

Flask ve motor güvenlik görevi aynı anda motorlara erişebilir. Bu kilit, iki görevin aynı anda çelişkili motor komutları vermesini önler.

```python
last_motor_command = time.monotonic()
```

Son motor komutunun zamanı saklanır.

`time.monotonic()` sistem saati değiştirilse bile geriye gitmeyen güvenilir bir süre ölçümüdür.

Kamera için:

```python
frame_condition = threading.Condition()
latest_jpeg = None
frame_number = 0
```

- `latest_jpeg`: Son kamera görüntüsünü tutar.
- `frame_number`: Her yeni görüntüde artırılır.
- `frame_condition`: Yeni görüntü geldiğinde web yayınını haberdar eder.

## 10. Tailscale IP adresini bulma

```python
def tailscale_ip_bul():
```

Fonksiyon şu terminal komutunu çalıştırır:

```bash
tailscale ip -4
```

Python bölümü:

```python
sonuc = subprocess.run(
    ["tailscale", "ip", "-4"],
    capture_output=True,
    text=True,
    timeout=5
)
```

Başarılı olursa örneğin şu adres döner:

```text
100.87.45.12
```

Tailscale bulunamazsa fonksiyon `None` döndürür ve güvenlik amacıyla web sunucusu başlatılmaz.

## 11. USB kameranın açılması

```python
camera = cv2.VideoCapture(
    0,
    cv2.CAP_V4L2
)
```

- `0`: İlk USB kamera, genellikle `/dev/video0`.
- `cv2.CAP_V4L2`: Linux Video4Linux2 kamera altyapısı.

Kamera çözünürlüğü:

```python
640 × 480
```

Kare hızı:

```python
20 FPS
```

Kamera açılamazsa:

```python
raise SystemExit(1)
```

ile program durdurulur.

Birden fazla kamera varsa `0` yerine `1` kullanılması gerekebilir.

## 12. Tek motorun kontrolü

```python
def set_motor(
    forward_pin,
    backward_pin,
    pwm_pin,
    speed
):
```

Bu fonksiyon bir motoru kontrol eder.

Önce motor durdurulur:

```python
pwm_pin.value = 0
forward_pin.off()
backward_pin.off()
```

Bu işlem yön değiştirirken motor sürücüsünün iki yön girişinin aynı anda aktif olmasını önler.

Hız sınırlandırılır:

```python
speed = max(
    -1.0,
    min(1.0, speed)
)
```

Böylece hız mutlaka `-1.0` ile `1.0` arasında kalır.

Pozitif hız:

```python
if speed > 0:
    forward_pin.on()
    pwm_pin.value = speed
```

Motor ileri gider.

Negatif hız:

```python
elif speed < 0:
    backward_pin.on()
    pwm_pin.value = abs(speed)
```

Motor geri gider.

Sıfır hızda iki yön pini kapalı kaldığı için motor durur.

## 13. İki motorun birlikte kontrolü

```python
def move(left_speed, right_speed):
```

Bu fonksiyon hem sol hem sağ motoru ayarlar.

```python
with motor_lock:
```

motor kilidi alınır. Ardından iki motora hız değerleri gönderilir.

Son komut zamanı güncellenir:

```python
last_motor_command = time.monotonic()
```

## 14. Motorları durdurma

```python
def stop_motors():
```

Her iki motora `0` hız gönderir:

```python
set_motor(..., 0)
```

Ayrıca son komut zamanını günceller.

## 15. Hareket komutları

```python
def apply_motor_command(command):
```

### İleri

```python
move(MOTOR_SPEED, MOTOR_SPEED)
```

İki motor da ileri gider.

### Geri

```python
move(-MOTOR_SPEED, -MOTOR_SPEED)
```

İki motor da geri gider.

### Sol

```python
move(0, MOTOR_SPEED)
```

Sol motor durur, sağ motor ileri gider. Araç sola döner.

### Sağ

```python
move(MOTOR_SPEED, 0)
```

Sağ motor durur, sol motor ileri gider. Araç sağa döner.

### Diğer komutlar

```python
stop_motors()
```

Motorlar durur.

Bu dönüş biçimi yerinde dönüş değil, tek motoru durdurarak dönüş yapar.

## 16. Motor güvenlik sistemi

```python
def motor_safety_stop():
```

Bu fonksiyon arka planda sürekli çalışır.

Son komuttan beri geçen süre hesaplanır:

```python
gecen_sure = (
    time.monotonic() -
    last_motor_command
)
```

Süre 0,7 saniyeyi geçerse:

```python
stop_motors()
```

çağrılır.

Web bağlantısı koparsa veya telefon komut göndermeyi bırakırsa robot en geç yaklaşık 0,7 saniye sonra durur.

Kontrol her 0,05 saniyede yapılır:

```python
time.sleep(0.05)
```

## 17. Referans yüzün hazırlanması

Fotoğraf yüklenir:

```python
reference_image = (
    face_recognition.load_image_file(
        REFERANS_FOTO
    )
)
```

Fotoğraf bulunamazsa kamera serbest bırakılır ve program kapanır.

Fotoğraftaki yüzün sayısal özellikleri çıkarılır:

```python
reference_encodings = (
    face_recognition.face_encodings(
        reference_image
    )
)
```

Fotoğrafta yüz bulunamazsa program devam etmez.

İlk yüzün kodlaması saklanır:

```python
owner_encoding = reference_encodings[0]
```

Fotoğrafta birden fazla kişi varsa yalnızca ilk bulunan yüz kullanılır.

## 18. Kamera ve yüz tanıma görevi

```python
def camera_worker():
```

Bu görev USB kameradan sürekli görüntü alır:

```python
ret, frame = camera.read()
```

Başarısız olursa kısa süre bekleyip tekrar dener.

### Görüntünün küçültülmesi

```python
small_frame = cv2.resize(
    frame,
    (0, 0),
    fx=0.25,
    fy=0.25
)
```

Görüntü genişlik ve yükseklik olarak dörtte bire düşürülür. Toplam piksel sayısı yaklaşık 16 kat azalır ve yüz tanıma hızlanır.

### Renk dönüşümü

OpenCV görüntüyü BGR biçiminde verir. `face_recognition` RGB bekler:

```python
rgb_small_frame = cv2.cvtColor(
    small_frame,
    cv2.COLOR_BGR2RGB
)
```

### Yüzlerin bulunması

```python
face_locations = (
    face_recognition.face_locations(
        rgb_small_frame,
        model="hog"
    )
)
```

`hog`, CPU üzerinde çalışan yüz bulma yöntemidir. Raspberry Pi için CNN yönteminden daha hafiftir.

### Yüz özelliklerinin çıkarılması

```python
face_encodings = (
    face_recognition.face_encodings(
        rgb_small_frame,
        face_locations
    )
)
```

Her yüz sayısal bir vektöre dönüştürülür.

### Referans yüzle karşılaştırma

```python
match = (
    face_recognition.compare_faces(
        [owner_encoding],
        face_encoding,
        tolerance=0.48
    )
)
```

`tolerance` küçüldükçe eşleşme daha katı olur.

- Daha düşük değer: Yanlış kişiyi kabul etme ihtimali azalır.
- Fazla düşük değer: Gerçek kişiyi de reddedebilir.
- Daha yüksek değer: Eşleşme kolaylaşır ama yanlış kabul riski artar.

Eşleşirse:

```python
face_names.append("Sahip")
owner_found = True
```

Eşleşmezse:

```python
face_names.append("Bilinmiyor")
```

## 19. Alarm davranışı

Referans kişi bulunduğunda:

```python
owner_last_seen = time.monotonic()
```

Son görülme zamanı kaydedilir.

Bir saniyeden az süre geçmişse:

```python
owner_visible = True
```

kabul edilir.

Aranan kişi görünürse:

```python
led.on()
buzzer.on()
```

Aranan kişi görünmüyorsa:

```python
led.off()
buzzer.off()
```

Buradaki mantık özellikle “aranan kişi görüldüğünde alarm” şeklindedir. Bilinmeyen bir kişi görüldüğünde alarm çalışmaz.

## 20. Yüz kutularının çizilmesi

Yüzler küçük görüntüde bulunduğu için koordinatlar dört ile çarpılır:

```python
top *= 4
right *= 4
bottom *= 4
left *= 4
```

Yüzün çevresine dikdörtgen çizilir:

```python
cv2.rectangle(...)
```

Yüzün üzerine isim yazılır:

```python
cv2.putText(...)
```

- `Sahip`: Yeşil kutu
- `Bilinmiyor`: Kırmızı kutu

## 21. Görüntünün JPEG’e çevrilmesi

```python
ok, jpg = cv2.imencode(
    ".jpg",
    frame,
    [cv2.IMWRITE_JPEG_QUALITY, 70]
)
```

Kamera karesi yüzde 70 JPEG kalitesiyle sıkıştırılır.

Yeni kare kaydedilir:

```python
latest_jpeg = jpg.tobytes()
frame_number += 1
```

Ardından web yayınına yeni kare geldiği bildirilir:

```python
frame_condition.notify_all()
```

## 22. Canlı video akışı

```python
def video_stream():
```

Bu fonksiyon yeni kare gelmesini bekler:

```python
frame_condition.wait_for(...)
```

Yeni JPEG karesi tarayıcıya şu biçimde gönderilir:

```python
b"--frame\r\n"
b"Content-Type: image/jpeg\r\n\r\n"
```

Bu yöntem MJPEG yayını oluşturur. Tarayıcı bunu sürekli güncellenen görüntü olarak gösterir.

## 23. Web paneli

HTML sayfasında:

```html
<img id="kamera" src="/video">
```

canlı görüntüyü gösterir.

Kontrol düğmeleri:

```text
       İleri
Sol     DUR     Sağ
       Geri
```

Her düğmenin bir komutu vardır:

```html
<button data-command="forward">
```

## 24. Telefonda tuşa basma mantığı

Kullanıcı bir düğmeye bastığında:

```javascript
startMove(command);
```

çalışır.

İlk komut hemen gönderilir:

```javascript
sendCommand(command);
```

Ardından komut her 200 milisaniyede tekrar gönderilir:

```javascript
setInterval(..., 200);
```

Bu tekrarlar motor güvenlik sistemine “kullanıcı hâlâ tuşa basıyor” bilgisini verir.

Tuş bırakıldığında:

```javascript
sendCommand("stop");
```

gönderilir.

## 25. Ek web güvenlikleri

Aşağıdaki durumlarda robot durdurulur:

- Parmağın düğmeden kaldırılması
- Parmağın düğme dışına çıkması
- Dokunma işleminin iptal edilmesi
- Tarayıcı odağının kaybolması
- Sekmenin arka plana alınması
- Sayfanın kapatılması

Örneğin:

```javascript
window.addEventListener(
    "blur",
    stopMove
);
```

Tarayıcı odağını kaybettiğinde dur komutu gönderir.

Sayfa kapanırken:

```javascript
navigator.sendBeacon(
    "/move/stop"
);
```

kullanılır.

## 26. Flask adresleri

### Ana sayfa

```python
@app.route("/")
```

Kontrol panelini gösterir.

### Kamera

```python
@app.route("/video")
```

Canlı MJPEG görüntüsünü gönderir.

### Motor komutu

```python
@app.route(
    "/move/<command>",
    methods=["POST"]
)
```

Örnek istekler:

```text
POST /move/forward
POST /move/backward
POST /move/left
POST /move/right
POST /move/stop
```

Yalnızca izin verilen komutlar kabul edilir:

```python
allowed_commands = {
    "forward",
    "backward",
    "left",
    "right",
    "stop"
}
```

Geçersiz komutta HTTP `400` döndürülür.

Geçerli komutta:

```json
{
  "ok": true,
  "command": "forward"
}
```

yanıtı verilir.

## 27. Kaynakların kapatılması

```python
def temizle():
```

Program kapanırken:

1. `program_running = False` yapılır.
2. Motorlar durdurulur.
3. LED ve buzzer kapatılır.
4. USB kamera serbest bırakılır.
5. Tüm GPIO nesneleri kapatılır.

Bu işlem GPIO pinlerinin başka programlar tarafından tekrar kullanılabilmesini sağlar.

## 28. Ana program

```python
if __name__ == "__main__":
```

Program doğrudan çalıştırıldığında bu bölüm yürütülür.

Başlangıçta:

```python
stop_motors()
led.off()
buzzer.off()
```

çalıştırılır.

Tailscale IP adresi bulunamazsa web sunucusu başlatılmaz. Böylece robot kontrol paneli yanlışlıkla başka ağ arayüzlerinde açılmaz.

Ardından iki arka plan görevi başlatılır:

```python
motor_safety_stop
camera_worker
```

Flask yalnızca Tailscale IP adresinde dinler:

```python
app.run(
    host=tailscale_ip,
    port=WEB_PORT,
    ...
)
```

Örneğin:

```text
http://100.87.45.12:5000
```

## Kodla ilgili önemli gözlemler

1. Alarm yalnızca referans fotoğraftaki kişi görüldüğünde çalışır. Bilinmeyen kişi alarm üretmez.

2. Normal durumun yazı rengi de kırmızı ayarlanmış:

```python
status_color = (0, 0, 255)
```

OpenCV’de bu renk kırmızıdır. Normal durum için yeşil isteniyorsa:

```python
status_color = (0, 255, 0)
```

kullanılmalıdır.

3. `Sahip` eşleştiğinde yeşil yüz kutusu çiziliyor fakat genel alarm metni kırmızı gösteriliyor. Bu kasıtlı olabilir.

4. Yüz tanıma yalnızca iki boyutlu görüntüye dayanır. Basılı fotoğraf veya telefon ekranındaki görüntüyle kandırılma riski vardır; güvenli kimlik doğrulama sistemi olarak kullanılmamalıdır.

5. Motor güvenliği yazılıma bağlıdır. Gerçek araçta ayrıca fiziksel acil durdurma düğmesi kullanılması daha güvenlidir.

6. Program yalnızca tek referans yüz kullanır:

```python
owner_encoding = reference_encodings[0]
```

Birden fazla kişiyi tanımak için birden fazla referans kodlaması ve isim listesi gerekir.
