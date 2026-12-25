# Secure LAN Messenger

**Yerel Ağda Playfair Şifrelemeli Mesajlaşma Uygulaması**

Aynı yerel ağdaki (LAN) cihazların internete, bulut servisine ya da kullanıcı hesabına ihtiyaç duymadan şifreli mesajlaşmasını sağlayan bir Flutter uygulaması. Trakya Üniversitesi Bilgisayar Mühendisliği Bölümü, BLM411 Proje I dersi kapsamında geliştirildi.

Ağdaki bir bilgisayar sunucu olur, diğer cihazlar masaüstü uygulamasından, Android'den ya da tarayıcıdan ona bağlanır. Kullanıcılar ortak odada grup sohbeti yapabilir veya birbirine özel mesaj gönderebilir. Gelen mesajlar önce şifreli görünür, "Çöz" düğmesiyle düz metne çevrilir.

> Playfair klasik bir şifredir ve günümüz saldırılarına karşı güvenli değildir. Bu proje eğitim amaçlıdır; gizli bilgi paylaşmak için kullanmayın.

## Özellikler

- **Türkçeye uyarlanmış Playfair:** 29 Türkçe harf ve 7 noktalama karakteriyle dolu 6x6 anahtar karesi. Hiçbir harf başka bir harfle birleştirilmez.
- **Grup sohbeti ve özel mesaj:** Oda mesajı gönderen hariç herkese, özel mesaj yalnızca alıcısına iletilir.
- **Çok kullanıcılı sunucu:** Kullanıcı sayısına yazılımsal bir sınır konmaz; her kullanıcı adının benzersiz olması gerekir.
- **Görünür şifreleme:** Her mesaj balonunda "Çöz" / "Şifreli göster" düğmesi vardır.
- **Lobi ekranı:** Çevrimiçi kullanıcılar ve okunmamış mesaj sayıları burada görünür.
- **Kurulumsuz katılım:** Sunucu, web arayüzünü de sunar; tarayıcıdan bağlanmak yeterlidir.
- **IP adresinin gösterilmesi:** "Sunucu ol" açılınca cihazın yerel IPv4 adresleri giriş ekranında listelenir.
- **Kimlik koruması:** Sunucu, mesajdaki gönderen adını bağlantıya kayıtlı adla değiştirir; başkası adına mesaj gönderilemez.

## Platformlar

| Platform       | İstemci      | Sunucu | Not                                            |
| -------------- | ------------ | ------ | ---------------------------------------------- |
| Windows        | Evet         | Evet   | Geliştirme ve test ortamı                      |
| macOS, Linux   | Evet         | Evet   | Aynı koddan derlenebilir                       |
| Android        | Evet         | –      | Bu projede yalnızca istemci olarak kullanıldı  |
| Web tarayıcısı | Evet         | Hayır  | Tarayıcı port dinleyemez, "Sunucu ol" görünmez |
| iOS            | Derlenebilir | –      | Denenmedi                                      |

## Kurulum

**Gereksinim:** Flutter SDK 3.47.6 veya üzeri (Dart `^3.13.5`).

```bash
git clone https://github.com/secure-lan-messenger-ekibi/secure-lan-messenger.git
cd secure-lan-messenger
flutter pub get
flutter build web          # tarayıcıdan katılım için gerekli
flutter run -d windows     # masaüstü uygulaması
```

- Sunucu, web arayüzünü `build/web` göreli yolundan okur. Uygulamayı proje klasöründen çalıştırın.
- Kod her değiştiğinde `flutter build web` komutunu yeniden çalıştırın; yoksa tarayıcıdan katılanlar eski sürümü görür. `flutter clean` web derlemesini de siler.
- Android için `flutter build apk --release` komutuyla APK üretin ve `app-release.apk` dosyasını telefona kurun.

## Kullanım

**1. Sunucuyu başlatın (masaüstü)**

1. Kullanıcı adınızı yazın ve "Sunucu ol" anahtarını açın.
2. Ekranda görünen IP adresini diğer kullanıcılara iletin.
3. "Sohbete Katıl"a basın. Windows güvenlik duvarı sorarsa izin verin.

**2. Diğer cihazlardan bağlanın**

- **Uygulamadan:** "Sunucu ol" kapalı kalsın. Kullanıcı adını ve sunucunun IP adresini yazıp "Sohbete Katıl"a basın.
- **Tarayıcıdan:** `http://<sunucu-IP>:5050` adresini açın. "Sunucu IP Adresi" alanına da aynı IP'yi yazın.

**3. Mesajlaşın**

- Lobiden "Oda"yı seçerek grup sohbetine girin ya da bir kişiye dokunup özel mesaj gönderin.
- Mesajlarda yalnızca Türkçe harfler, boşluk ve `. , ! ? : ;` kullanılabilir. Rakam, Q, W ve X desteklenmez; bu durumda uyarı çıkar ve yazdığınız metin silinmez.

Kullanıcı adı en fazla 20 karakter olabilir ve `#` ile başlayamaz.

### Sık karşılaşılan sorunlar

| Belirti                            | Çözüm                                                                                                                               |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| "Sunucuya ulaşılamadı"             | Sunucunun açık, IP adresinin doğru ve cihazların aynı ağda olduğunu kontrol edin.                                                   |
| Aynı ağda olduğu hâlde bağlanmıyor | Güvenlik duvarında 5050 portuna izin verin. Kampüs ağı cihazları birbirinden yalıtıyorsa sunucunun mobil erişim noktasına bağlanın. |
| "Port 5050 zaten kullanılıyor"     | Uygulamanın açık olan diğer kopyasını kapatın.                                                                                      |
| Tarayıcıda 404                     | `flutter build web` komutunu çalıştırın ve uygulamayı proje klasöründen başlatın.                                                   |
| "Desteklenmeyen karakter"          | Mesajdaki rakamı ya da alfabe dışı karakteri çıkarın.                                                                               |

## Mimari

```
 Masaüstü istemcisi ──┐
 Android istemcisi  ──┼── WebSocket ──► Sunucu (masaüstü uygulaması, port 5050)
 Tarayıcı istemcisi ──┘                   ├─ /ws        → mesaj yönlendirme
                                          └─ diğer yollar → web arayüzü (build/web)
```

- Şifreleme ve çözme istemcide yapılır. Sunucu mesaj gövdesini çözmeden, yalnızca türüne ve alıcısına bakarak iletir.
- Sunucuyu açan cihaz da sohbete `127.0.0.1` üzerinden normal bir istemci olarak katılır.
- Ekranlar yalnızca `ChatController` ile konuşur; ağ ve şifreleme ayrıntılarını bilmez. `ChatController` da sunucuya `ChatConnection` arayüzü üzerinden erişir.

### Proje yapısı

```
lib/
├── main.dart                         # Uygulama girişi; bağlantı ve sunucu nesnelerini üretir
├── crypto/
│   ├── playfair_key_generator.dart   # Alfabe, normalleştirme, anahtar üretimi
│   └── playfair_cipher.dart          # Şifreleme, çözme, kaçış dizileri
├── protocol/
│   ├── message.dart                  # Mesaj biçimi, hata kodları, kullanıcı adı kuralları
│   └── chat_connection.dart          # Ekranların kullandığı bağlantı arayüzü
├── network/
│   ├── chat_host.dart                # Platforma göre gerçek ya da yer tutucu sunucuyu seçer
│   ├── ws_server.dart                # Çok kullanıcılı WebSocket ve HTTP sunucusu
│   ├── ws_server_stub.dart           # Web derlemesi için yer tutucu
│   ├── ws_client.dart                # WebSocket istemcisi (tüm platformlar)
│   └── fake_connection.dart          # Sunucusuz geliştirme ve testler için sahte bağlantı
└── screens/
    ├── login_screen.dart             # Kullanıcı adı, IP ve "Sunucu ol"
    ├── lobby_screen.dart             # Oda ve kişi seçimi, okunmamış rozetleri
    ├── room_screen.dart              # Grup sohbeti
    ├── dm_screen.dart                # Özel sohbet
    ├── chat_controller.dart          # Sohbet durumu, şifreleme çağrıları
    └── chat_widgets.dart             # Mesaj balonu, yazma kutusu, hata metinleri
test/                                 # Birim, entegrasyon ve arayüz testleri
```

## Mesaj protokolü

Her WebSocket metin çerçevesi tek bir JSON nesnesidir:

```json
{ "type": "room", "from": "ipek", "body": "ÖCÇNKTTI", "ts": 1766246400000 }
```

| Tür     | Yön                          | Görevi                                |
| ------- | ---------------------------- | ------------------------------------- |
| `join`  | İstemci → sunucu             | İlk mesaj; kullanıcı adını bildirir   |
| `users` | Sunucu → herkes              | Güncel çevrimiçi listesi              |
| `leave` | Sunucu → herkes              | Bir kullanıcının ayrıldığını bildirir |
| `room`  | İstemci → sunucu → diğerleri | Şifreli grup mesajı                   |
| `dm`    | İstemci → sunucu → alıcı     | Şifreli özel mesaj                    |
| `error` | Sunucu → tek istemci         | Hata kodu                             |

| Hata kodu           | Anlamı                              | Bağlantı                        |
| ------------------- | ----------------------------------- | ------------------------------- |
| `name_taken`        | Ad kullanımda                       | Kapanır                         |
| `invalid_name`      | Ad geçersiz                         | Kapanır                         |
| `not_joined`        | `join` göndermeden mesaj gönderildi | Kapanır                         |
| `unknown_recipient` | Alıcı çevrimiçi değil               | Açık kalır                      |
| `bad_message`       | Mesaj okunamadı ya da türü geçersiz | Katılmış kullanıcıda açık kalır |

## Playfair uygulaması

Alfabe 36 karakterdir:

```
A B C Ç D E F G Ğ H I İ J K L M N O Ö P R S Ş T U Ü V Y Z   ␣ . , ! ? : ;
```

**Anahtar üretimi:** Parolanın harfleri tekrarsız olarak karenin başına yazılır, kalan hücreler alfabe sırasıyla doldurulur. Aynı parola her cihazda aynı kareyi verir. `TRAKYA` parolasının karesi:

```
T R A K Y B
C Ç D E F G
Ğ H I İ J L
M N O Ö P S
Ş U Ü V Z ␣
. , ! ? : ;
```

**Şifreleme adımları**

1. Metin büyük harfe çevrilir (`i → İ`, `ı → I`) ve alfabe dışı karakter olup olmadığı denetlenir.
2. Metindeki gerçek `Ğ` harfi `;,`, gerçek `;` karakteri `;.` olarak kodlanır.
3. Metin ikişerli gruplara ayrılır. Grupta aynı karakter iki kez geçerse ya da sonda tek karakter kalırsa dolgu olarak `Ğ` eklenir.
4. Her grup, karedeki konumuna göre dönüştürülür. Çözmede yön tersine döner.

| Durum      | Kural                                | Örnek       |
| ---------- | ------------------------------------ | ----------- |
| Aynı satır | Sağdaki harf                         | `TR` → `RA` |
| Aynı sütun | Alttaki harf                         | `TC` → `CĞ` |
| Dikdörtgen | Kendi satırında, diğer harfin sütunu | `ME` → `ÖC` |

Kaçış dizileri sayesinde çözmede dolgu olan `Ğ` atılır, gerçek `Ğ` korunur. Çözülen metin, büyük harfe çevrilmiş özgün metinle birebir aynıdır.

```dart
import 'package:flutter_application_1/crypto/playfair_cipher.dart';
import 'package:flutter_application_1/crypto/playfair_key_generator.dart';

final cipher = PlayfairCipher(playfairKeyFromPassphrase('TRAKYA'));

final encrypted = cipher.encrypt('Merhaba'); // ÖCÇNKTTI
final decrypted = cipher.decrypt(encrypted); // MERHABA
```

## Testler

```bash
flutter test
flutter analyze lib test
```

10 dosyadaki 72 testin tamamı geçiyor; statik çözümlemede hata yok, yazım biçimiyle ilgili 3 bilgi uyarısı var.

| Test dosyası                       | Test | Kapsam                                                          |
| ---------------------------------- | ---- | --------------------------------------------------------------- |
| `playfair_key_generator_test.dart` | 18   | Alfabe, anahtar üretimi ve doğrulama                            |
| `playfair_cipher_test.dart`        | 12   | Şifreleyip çözünce metnin korunması, kaçış dizileri             |
| `playfair_rules_test.dart`         | 5    | Sabit karede üç Playfair kuralı                                 |
| `message_test.dart`                | 15   | JSON dönüşümü, bozuk girdiler, ad kuralları                     |
| `network/ws_server_test.dart`      | 8    | Gerçek sunucu ve istemcilerle katılma, oda, özel mesaj, hatalar |
| `network/web_root_test.dart`       | 1    | Web derlemesi yokken açıklayıcı 404                             |
| `chat_controller_test.dart`        | 6    | Sohbet durumu, şifreleme ve çözme                               |
| `lobby_screen_test.dart`           | 4    | Lobi akışı, okunmamış rozeti, ad hatası                         |
| `room_screen_test.dart`            | 1    | Oda akışı                                                       |
| `widget_test.dart`                 | 2    | Giriş ekranı                                                    |

## Bilinen sınırlar

- **Parola kaynak kodda sabit:** Herkes `TRAKYA` parolasından üretilen anahtarı kullanır (`kSharedPassphrase`). Koda erişen biri mesajları çözebilir.
- **Uçtan uca şifreleme değil:** Anahtar ortak olduğu için sunucu cihazı ve ağı dinleyen diğer kullanıcılar özel mesajları da çözebilir.
- **Yalnızca mesaj gövdesi şifreli:** Gönderen, alıcı ve zaman bilgisi ağda açık gider; TLS (`wss://`) yoktur.
- **Kimlik doğrulama yok:** Kullanıcı adının yalnızca kurallara uygunluğu ve benzersizliği denetlenir.
- **Mesajlar kalıcı değil:** Geçmiş bellekte tutulur, uygulama kapanınca silinir.
- **Tek sunucuya bağımlılık:** Sunucu cihazı kapanırsa sohbet kesilir. Çok kullanıcılı yük testi yapılmadı.

## Gelecek çalışmalar

- [ ] Giriş ekranına parola alanı eklemek
- [ ] Oturuma özel anahtar değişimi (Diffie–Hellman ya da RSA)
- [ ] AES-GCM gibi modern bir şifreleme seçeneği ve mesaj bütünlüğü doğrulaması
- [ ] Bağlantıları TLS ile korumak ve üst veriyi gizlemek
- [ ] Ağdaki sunucuyu otomatik bulmak (UDP yayını ya da mDNS)
- [ ] Rakamları da kapsayan 7x7 anahtar karesi
- [ ] Şifreli mesaj geçmişi, dosya ve görsel paylaşımı
- [ ] Mobil arayüz düzenlemeleri ve gerçek cihaz testleri

## Ekip

- İpek İbrahimoğlu
- Emirhan Aydoğdu
- Rugeyye Çifci

**Danışman:** Prof. Dr. Muharrem Tolga Sakallı
