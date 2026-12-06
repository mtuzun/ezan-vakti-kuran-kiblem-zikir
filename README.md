<p align="center">
  <img src="images/icon.png" width="120" alt="Ezan Vakti, Kuran Kıblem Zikir simgesi">
</p>

<h1 align="center">Ezan Vakti, Kuran Kıblem Zikir</h1>

<p align="center">
  Namaz vakitleri, ezan hatırlatıcı, kıble, Kur'an, hadis ve zikirmatik: günlük ibadet için hepsi bir arada, ücretsiz mobil uygulama.<br>
  <a href="README.en.md">English</a> · <a href="ARCHITECTURE.md">Nasıl yapıldı?</a>
</p>

<p align="center">
  <a href="https://play.google.com/store/apps/details?id=com.metint.kiblem">Google Play</a> ·
  <a href="https://apps.apple.com/app/id6828909864">App Store</a> ·
  <a href="https://mtuzun.github.io/kiblem/">Gizlilik politikası</a>
</p>

> Bu depo uygulamanın **tanıtımıdır**: ne yaptığını ve nasıl yapıldığını anlatır. Uygulamanın kaynak kodu burada yoktur.

## İndir

Telefonunuzun kamerasıyla okutun ya da bağlantıya dokunun.

<table align="center">
  <tr>
    <td align="center"><a href="https://play.google.com/store/apps/details?id=com.metint.kiblem"><img src="images/qr-google-play.png" width="170" alt="Google Play QR kodu"></a><br><b>Android</b><br><a href="https://play.google.com/store/apps/details?id=com.metint.kiblem">Google Play</a></td>
    <td align="center"><a href="https://apps.apple.com/app/id6828909864"><img src="images/qr-app-store.png" width="170" alt="App Store QR kodu"></a><br><b>iPhone</b><br><a href="https://apps.apple.com/app/id6828909864">App Store</a></td>
  </tr>
</table>

---

## Uygulama ne yapar?

| | |
|---|---|
| **Namaz vakitleri** | İmsak, güneş, öğle, ikindi, akşam ve yatsı; sıradaki vakte canlı geri sayım, miladi ve hicri tarih. Vakitler cihazın üzerinde hesaplanır, internet gerekmez. |
| **Her vakit için ayrı uyarı** | Vaktinde ya da 1–60 dakika önce/sonra; kendi zil sesiniz ya da mp3 dosyanız; normal bildirim ya da Android'de kilit ekranında tam ekran alarm. |
| **Kıble** | Sensörle pusula, ayrıca harita görünümü. Doğru yöne dönünce anında görsel onay. |
| **Kur'an ve sesli dinleme** | Arapça metin, okunuş, Diyanet ve Elmalılı mealleri, İngilizce çeviri; 114 sure; sadece okunuş, sadece meal ya da art arda dinleme. İsteğe bağlı çevrimdışı indirme. |
| **Vaktin hadisi, Esmaül Hüsna** | Her vakitte ve her gün değişen kısa hadis (kaynağı altında yazılı); günün esması ve tam liste. |
| **Zikirmatik** | Ses tuşlarıyla sayma, ana ekran widget'ı ve Android'de kilit ekranında sayma. |
| **Günün Yaprağı** | Kopartmalı takvim yaprağı: hicri/rumi tarih, günün hadisi, bulunduğunuz yere göre vakitler ve Kıble saati. Ana ekran widget'ı olarak da var. |
| **Hava durumu** | Bulunduğunuz şehir için 3 günlük tahmin, internetsiz de son veriyle görünür. |
| **Temalar ve erişilebilirlik** | 8 tema, ayarlanabilir yazı boyutu, yaşlılar için yüksek kontrastlı "Kolay Okuma" teması. Türkçe ve İngilizce arayüz. |
| **Paylaşım** | Ayet ve hadisleri şık bir görsel kart olarak paylaşma. |

## Ekran görüntüleri

<p align="center">
  <img src="images/01-ana-ekran.png" width="190" alt="Ana ekran">
  <img src="images/02-vakitler-hava-hadis.png" width="190" alt="Vakitler, hava durumu ve hadis">
  <img src="images/03-kolay-okuma.png" width="190" alt="Kolay Okuma teması">
  <img src="images/04-kible.png" width="190" alt="Kıble pusulası">
  <img src="images/05-kuran.png" width="190" alt="Kur'an">
</p>
<p align="center">
  <img src="images/06-zikirmatik.png" width="190" alt="Zikirmatik">
  <img src="images/07-widget.png" width="190" alt="Ana ekran widget'ı">
  <img src="images/08-vakit-uyarilari.png" width="190" alt="Vakit uyarıları">
  <img src="images/09-sure-secimi.png" width="190" alt="Sure seçimi">
  <img src="images/10-temalar.png" width="190" alt="Temalar">
</p>

## Kısaca nasıl yapıldı?

- **Tek kod tabanı, iki platform:** arayüz ve iş mantığı Flutter (Dart) ile; Android ve iOS'a özgü işler (alarmlar, widget'lar) yerel Kotlin ve SwiftUI ile.
- **Çevrimdışı öncelikli:** vakitler, kıble yönü, hicri/rumi takvim ve Kıble saati cihazda hesaplanır. Sunucu yoktur; yalnızca hava durumu, Kur'an metni/sesi ve harita karoları internetten gelir.
- **Güvenilir alarmlar:** Android'de tam zamanlı alarm, ön plan servisi ve kilit ekranı etkinliği; iOS'ta zamanlanmış yerel bildirimler.
- **Widget'lar:** uygulama günlük verileri paylaşılan depoya yazar, Android (RemoteViews) ve iOS (WidgetKit) widget'ları oradan okur; gece yarısı kendi kendine yenilenir.
- **Gizlilik:** hesap yok, konum cihazda kalır, yalnızca kimliksiz kullanım ölçümü var.

Ayrıntılar, kararlar ve yolda öğrenilenler için: **[Nasıl yapıldı? (ARCHITECTURE.md)](ARCHITECTURE.md)**

## Teknik özet

| | |
|---|---|
| Platformlar | Android, iOS |
| Dil / çatı | Dart (Flutter), Kotlin, Swift (SwiftUI, WidgetKit) |
| Yaklaşık boyut | ~13.600 satır Dart, 14 test dosyası |
| Derleme ve dağıtım | Codemagic (iOS imzalı derleme), Gradle (Android AAB), Play Console, App Store Connect |
| Diller | Türkçe, İngilizce |

## İletişim

Geri bildirim ve öneriler için mağaza sayfalarındaki iletişim bağlantılarını kullanabilirsiniz.

*Hadis metinlerinin Türkçe ve İngilizce hâlleri bu uygulama için hazırlanmış serbest çevirilerdir; ayrıntı için kaynak eserlere başvurmanızı öneririz.*
