<p align="center">
  <img src="images/icon.png" width="120" alt="Ezan Vakti, Kuran Kıblem Zikir icon">
</p>

<h1 align="center">Ezan Vakti, Kuran Kıblem Zikir</h1>

<p align="center">
  Prayer times, adhan reminders, Qibla, Quran, hadith and a dhikr counter: a free, all-in-one mobile app for daily worship.<br>
  <a href="README.md">Türkçe</a> · <a href="ARCHITECTURE.en.md">How it is built</a>
</p>

<p align="center">
  <a href="https://play.google.com/store/apps/details?id=com.metint.kiblem">Google Play</a> ·
  <a href="https://apps.apple.com/app/id6828909864">App Store</a> ·
  <a href="https://mtuzun.github.io/kiblem/">Privacy policy</a>
</p>

> This repository is a **showcase** of the app: what it does and how it is built. The app's source code is not published here.

## Download

Scan with your phone's camera or tap the link.

<p align="center">
  <img src="images/qr-kodlar.png" width="420" alt="QR codes for Google Play (Android) and the App Store (iPhone)">
</p>
<p align="center">
  <b>Android:</b> <a href="https://play.google.com/store/apps/details?id=com.metint.kiblem">Google Play</a> ·
  <b>iPhone:</b> <a href="https://apps.apple.com/app/id6828909864">App Store</a>
</p>

---

## What does the app do?

| | |
|---|---|
| **Prayer times** | Fajr, sunrise, dhuhr, asr, maghrib and isha; live countdown to the next prayer, Gregorian and Hijri dates. Times are calculated on the device, no internet needed. |
| **Per-prayer alerts** | On time or 1–60 minutes before/after; your own ringtone or mp3 file; a normal notification or, on Android, a full-screen alarm on the lock screen. |
| **Qibla** | Sensor-based compass plus a map view, with instant visual confirmation when you face the right way. |
| **Quran and audio** | Arabic text, transliteration, Diyanet and Elmalılı Turkish meanings, English translation; 114 surahs; listen to recitation only, meaning only or both in turn. Optional offline download. |
| **Hadith of the moment, Asma ul-Husna** | A short hadith that changes with every prayer and every day (source shown below it); the name of the day and the full list. |
| **Dhikr counter** | Count with the volume keys, a home-screen widget, and on Android counting from the lock screen. |
| **Daily Leaf** | A tear-off calendar page: Hijri/Rumi date, hadith of the day, prayer times for where you are, the "Qibla hour", the moon phase and moonrise/moonset times. Also available as a home-screen widget. |
| **Weather** | A 3-day forecast for your city, still visible offline from the last data. |
| **Themes and accessibility** | 8 themes, adjustable text size, a high-contrast "Easy Reading" theme for older users. Turkish and English interface. |
| **Sharing** | Share verses and hadith as a nicely designed image card. |

*Screenshots are in Turkish.*

## Screenshots

<p align="center">
  <img src="images/01-ana-ekran.png" width="190" alt="Home screen">
  <img src="images/02-vakitler-hava-hadis.png" width="190" alt="Times, weather and hadith">
  <img src="images/03-kolay-okuma.png" width="190" alt="Easy Reading theme">
  <img src="images/04-kible.png" width="190" alt="Qibla compass">
  <img src="images/05-kuran.png" width="190" alt="Quran">
</p>
<p align="center">
  <img src="images/06-zikirmatik.png" width="190" alt="Dhikr counter">
  <img src="images/07-widget.png" width="190" alt="Home-screen widget">
  <img src="images/08-vakit-uyarilari.png" width="190" alt="Prayer alerts">
  <img src="images/09-sure-secimi.png" width="190" alt="Surah picker">
  <img src="images/10-temalar.png" width="190" alt="Themes">
</p>

## How it is built, in short

- **One codebase, two platforms:** UI and logic in Flutter (Dart); platform-specific work (alarms, widgets) in native Kotlin and SwiftUI.
- **Offline first:** prayer times, Qibla direction, Hijri/Rumi calendars, the Qibla hour and the moon phase with moonrise/moonset are computed on the device. There is no server; only weather, Quran text/audio and map tiles come from the internet.
- **Dependable alarms:** exact alarms, a foreground service and a lock-screen activity on Android; scheduled local notifications on iOS.
- **Widgets:** the app writes daily data to shared storage and the Android (RemoteViews) and iOS (WidgetKit) widgets read it, rolling over to the next day at midnight on their own.
- **Privacy:** no account, location stays on the device, only anonymous usage measurement.

For details, decisions and lessons learned: **[How it is built (ARCHITECTURE.en.md)](ARCHITECTURE.en.md)**

## Technical summary

| | |
|---|---|
| Platforms | Android, iOS |
| Languages / frameworks | Dart (Flutter), Kotlin, Swift (SwiftUI, WidgetKit) |
| Size | ~13,600 lines of Dart, 14 test files |
| Build and delivery | Codemagic (signed iOS builds), Gradle (Android AAB), Play Console, App Store Connect |
| Languages | Turkish, English |

## Contact

For feedback and suggestions, use the contact links on the store pages.

*The Turkish and English hadith texts are free translations prepared for this app; please consult the original sources for details.*
