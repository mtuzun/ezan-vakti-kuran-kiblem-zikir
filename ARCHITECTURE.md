# Nasıl yapıldı?

[← Ana sayfa](README.md) · [English](ARCHITECTURE.en.md)

Bu belge uygulamanın nasıl kurulduğunu, hangi kararların alındığını ve yolda neler öğrenildiğini anlatır. Kod içermez.

## 1. Genel resim

```mermaid
flowchart TD
    subgraph Telefon["Telefon (her şey burada çalışır)"]
        UI["Flutter arayüzü<br/>(Android + iOS tek kod tabanı)"]
        Core["Saf Dart mantığı<br/>vakit hesabı · kıble · hicri/rumi · Kıble saati"]
        Store[("Paylaşılan depo<br/>SharedPreferences / App Group")]
        AND["Android yerel katman (Kotlin)<br/>alarm · ön plan servisi · widget'lar"]
        IOS["iOS yerel katman (Swift)<br/>WidgetKit widget'ları"]
        UI --> Core
        UI --> Store
        Store --> AND
        Store --> IOS
    end
    Net["İnternet (isteğe bağlı)<br/>hava durumu · Kur'an metni ve sesi · harita karoları"]
    UI -.-> Net
```

Üç katman vardır:

1. **Flutter (Dart):** tüm ekranlar ve iş mantığı. İki platform aynı kodu çalıştırır.
2. **Yerel Android (Kotlin):** Flutter'ın tek başına güvenilir yapamadığı işler: tam zamanlı alarm, ezanı çalan ön plan servisi, kilit ekranında açılan alarm ve zikir etkinlikleri, ana ekran widget'ları.
3. **Yerel iOS (Swift):** WidgetKit ile SwiftUI widget'ları. iOS'ta bildirimler Flutter üzerinden zamanlanır.

## 2. Çevrimdışı öncelikli tasarım

Bir ibadet uygulaması, internet yokken de çalışmalı. Bu yüzden çekirdek hesaplar cihazdadır:

| Hesap | Nasıl |
|---|---|
| Namaz vakitleri | Güneşin konumuna dayalı astronomik hesap (`adhan` kütüphanesi). Varsayılan Türkiye'de **Diyanet İşleri Başkanlığı** açıları ve standart ikindi; ayarlardan Muslim World League, Umm al-Qura, Mısır, Karaçi ve diğer yöntemler seçilebilir. |
| Kıble yönü | Bulunduğunuz yerden Kâbe'ye büyük daire (en kısa yol) yönü; sensör pusulasıyla ve haritayla gösterilir. |
| Hicri ve rumi tarih | Cihazda hesaplanır. |
| Kıble saati | Güneşin azimutunun (NOAA güneş konumu formülleri) o gün kıble yönüne denk geldiği an. Kutba yakın yerlerde bu an oluşmayabilir; bu durum ayrıca ele alınır. |
| Şehir ve konum | Gömülü şehir ve koordinat verisi, istenirse cihaz konumu. Yakın iller, koordinatlar arası uzaklıkla bulunur. |

Uygulamanın kendi sunucusu yok. İnternetten yalnızca şunlar gelir:

- **Hava durumu:** MET Norway (Norveç Meteoroloji Enstitüsü) açık tahmin servisi. Son veri saklanır, internet yoksa o gösterilir.
- **Kur'an metni, mealler ve ses:** açık Kur'an servisleri. Metin isteğe bağlı olarak bir kez indirilip çevrimdışı okunabilir.
- **Harita karoları:** OpenStreetMap (kıble harita görünümü için).

## 3. Alarmlar: en zor kısım

"Vakit girince gerçekten çalmak" mobilde göründüğünden zordur, çünkü her üretici ve her işletim sistemi sürümü pil tasarrufu için arka plan işini kısıtlar.

**Android:**
- Her vakit için tam zamanlı alarm (`setExactAndAllowWhileIdle`), tam zaman izni verilmemişse daha gevşek alternatife düşme.
- Alarm tetiklenince bir yayın alıcısı, sesi çalan bir **ön plan servisini** başlatır; ses, telefon zil sesleri ya da kullanıcının kendi mp3 dosyası olabilir.
- İstenirse kilit ekranında tam ekran açılan bir alarm etkinliği.

**iOS:**
- iOS, uygulama kapalıyken telefon gibi çalan alarm kurmaya izin vermez. Bunun yerine her vakit için sesli yerel bildirim zamanlanır; uygulama açılmasa da sürsün diye 7 gün önceden kurulur ve uygulama açıldıkça yenilenir.

Her vakit için ayrı ayar vardır: vaktinde mi, 1–60 dakika önce mi sonra mı, hangi ses. Örneğin güneşten 45 dakika sonra kurulan uyarı, kerahet vaktinin bittiğini haber verir.

## 4. Widget'lar

Aynı veriyi iki farklı widget sistemi gösterir:

```mermaid
flowchart LR
    A["Uygulama<br/>(bugünün ve sonraki günlerin verisi)"] -->|JSON olarak yazar| B[("Paylaşılan depo")]
    B --> C["Android widget'ları<br/>RemoteViews"]
    B --> D["iOS widget'ları<br/>WidgetKit zaman çizelgesi"]
    C -->|gece yarısı alarmı| C
    D -->|"timeline: gece yarısından sonra"| D
```

- Uygulama, önümüzdeki 30 günün verisini (vakitler, tarihler, yaprak) bir kez paylaşılan depoya yazar. Widget o günün kaydını **kendisi seçer**; bu sayede uygulama açılmasa da gece yarısı yaprak ve vakitler doğru güne geçer. Widget vakit hesaplayamadığı için bu pencere dolunca geri sayım boşalır; ilk sürümde 7 gün yazıyorduk, bir haftadan uzun açılmayan uygulamada widget "--:--:--" gösterince pencereyi 30 güne çıkardık.
- Widget türleri: namaz vakitleri, zikirmatik ve Günün Yaprağı. Android'de vakit widget'ı iki boydadır (kompakt ve tam), iOS'ta vakit, zikir ve yaprak widget'ları ayrıdır.
- Android'de her widget'ın bir **ayar düğmesi** vardır: renk, yazı rengi, şeffaflık gibi görünüm ayarları widget kimliğine göre ayrı saklanır.
- iOS widget'ları sistem tarafından yeniden çizilir; uygulama, veri değişince zaman çizelgesinin yenilenmesini ister.

## 5. Arayüz ve erişilebilirlik

- 8 tema; Gökyüzü temasında kayan bulutlar, Kolay Okuma temasında yüksek kontrast ve çok büyük geri sayım.
- Yazı boyutu ayarı; dar ekranlarda sığmayan metinler küçülerek sığar, taşma yerine okunabilirlik korunur.
- Ayet ve hadis paylaşımı: Arapça metnin satır kaydırması ve boyutu hesaplanarak görsel bir kart üretilir.
- Türkçe ve İngilizce arayüz; tarihler ve sayılar dile göre biçimlenir.

## 6. Gizlilik ve gelir modeli

- Hesap açma yok; konum bilgisi cihazdan çıkmaz (vakit ve kıble cihazda hesaplanır).
- Uygulamanın kendi sunucusu yok.
- Hangi özelliklerin kullanıldığını anlamak için **kimliksiz** kullanım ölçümü (Firebase Analytics) var; kişisel veri toplanmaz.
- Ücretsizdir; küçük bir reklam bandı (AdMob) ile desteklenir.
- Gizlilik politikası: <https://mtuzun.github.io/kiblem/>

## 7. Kalite, derleme ve yayın

- Hesap mantığı (vakit seçimi, kıble geometrisi, yaprak verisi, widget ayarları gibi) birim testleriyle korunur; statik analiz her derlemede çalışır.
- **iOS:** Mac gerektirdiği için derleme bulutta (Codemagic) yapılır; imzalama ve App Store Connect'e yükleme otomatiktir.
- **Android:** Gradle ile imzalı AAB üretilir, Play Console'a yüklenir.
- Mağaza görselleri, tanıtım videoları ve metinler de depoda sürüm kontrolüyle tutulur.

## 8. Yolda öğrenilenler

Gerçek hayattan birkaç not:

- **Widget'a dokununca çift ana ekran:** Flutter'ın Android'deki derin bağlantı özelliği, widget'ın gönderdiği adresi ayrı bir sayfa olarak açıyordu; geri tuşuna basınca çökme ekranı geliyordu. Çözüm, bu özelliği kapatıp widget dokunuşunu kendi mantığımla ele almaktı.
- **iOS'ta şeffaf widget yok:** iOS, widget arka planını kendisi çizer; "şeffaf" seçeneği olması gerektiği gibi görünmedi. Bu yüzden iOS'ta bu seçenek bilinçli olarak yok, Android'de var.
- **Hanefi ve diğer ikindi:** Diyanet takvimiyle aynı vakitleri vermek için varsayılan ikindi standarttır; Hanefi ikindi yaklaşık 45 dakika daha geç çıkar ve ayrı seçenektir.
- **Bağımlılıklar da kırılır:** Bir Firebase paketinin istediği alt sürüm, paket dizininde hiç yayımlanmamıştı ve iOS derlemesi çözümlenemedi. Çözüm, ilgili paketleri bir önceki çalışan sürüme sabitlemekti. Sürüm sabitlemek ve derleme günlüklerini okumak, mobil geliştirmenin sessiz ama gerekli işidir.
- **Mağaza kuralları da tasarımın parçası:** Konum, bildirim, tam ekran alarm ve reklam izinleri; gizlilik etiketleri ve veri güvenliği formları ürünle birlikte güncel tutulmak zorunda.

## 9. Kaynaklar ve teşekkür

- Namaz vakti hesabı: `adhan` açık kaynak kütüphanesi.
- Hava durumu: MET Norway.
- Kur'an metni ve sesi: açık Kur'an servisleri (Mişari Raşid el-Afasi okuyuşu).
- Meal: Diyanet İşleri Başkanlığı, Elmalılı Hamdi Yazır; İngilizce: Sahih International.
- Harita: © OpenStreetMap katkıda bulunanlar.
- Hadisler: Buhârî, Müslim, Tirmizî, Ebû Dâvûd, İbn Mâce gibi kaynaklardan derlenmiştir; her hadisin altında kaynağı belirtilir. Türkçe ve İngilizce metinler bu uygulama için hazırlanmış serbest çevirilerdir.
