# How it is built

[← Home](README.en.md) · [Türkçe](ARCHITECTURE.md)

This document explains how the app is put together, which decisions were made and what was learned along the way. It contains no code.

## 1. The big picture

```mermaid
flowchart TD
    subgraph Phone["Phone (everything runs here)"]
        UI["Flutter UI<br/>(one codebase for Android + iOS)"]
        Core["Pure Dart logic<br/>prayer times · qibla · hijri/rumi · Qibla hour"]
        Store[("Shared storage<br/>SharedPreferences / App Group")]
        AND["Native Android layer (Kotlin)<br/>alarms · foreground service · widgets"]
        IOS["Native iOS layer (Swift)<br/>WidgetKit widgets"]
        UI --> Core
        UI --> Store
        Store --> AND
        Store --> IOS
    end
    Net["Internet (optional)<br/>weather · Quran text and audio · map tiles"]
    UI -.-> Net
```

There are three layers:

1. **Flutter (Dart):** all screens and business logic. Both platforms run the same code.
2. **Native Android (Kotlin):** the jobs Flutter cannot do reliably on its own: exact alarms, the foreground service that plays the adhan, the lock-screen alarm and dhikr activities, and the home-screen widgets.
3. **Native iOS (Swift):** SwiftUI widgets built with WidgetKit. On iOS, notifications are scheduled from Flutter.

## 2. Offline-first design

A worship app should work without internet. So the core calculations live on the device:

| Calculation | How |
|---|---|
| Prayer times | Astronomical calculation from the sun's position (the `adhan` library). The default in Turkey is the **Diyanet (Presidency of Religious Affairs)** angles with the standard asr; Muslim World League, Umm al-Qura, Egyptian, Karachi and other methods can be chosen in settings. |
| Qibla direction | The great-circle (shortest path) bearing from where you are to the Kaaba, shown with the sensor compass and on a map. |
| Hijri and Rumi dates | Computed on the device. |
| Qibla hour | The moment on a given day when the sun's azimuth (NOAA solar position formulas) lines up with the Qibla direction. Near the poles this moment may not exist, and that case is handled explicitly. |
| Cities and location | Built-in city and coordinate data, or the device location if you allow it. Nearby provinces are found from distances between coordinates. |

The app has no server of its own. Only these come from the internet:

- **Weather:** the open forecast service of MET Norway. The last data is stored and shown when offline.
- **Quran text, meanings and audio:** open Quran services. The text can be downloaded once and read offline.
- **Map tiles:** OpenStreetMap (for the Qibla map view).

## 3. Alarms: the hardest part

"Actually ringing when the time comes" is harder on mobile than it looks, because every vendor and every OS version restricts background work to save battery.

**Android:**
- An exact alarm per prayer (`setExactAndAllowWhileIdle`), falling back to a looser alternative if the exact-alarm permission is not granted.
- When the alarm fires, a broadcast receiver starts a **foreground service** that plays the sound: a phone ringtone or the user's own mp3 file.
- Optionally, a full-screen alarm activity on the lock screen.

**iOS:**
- iOS does not let an app that is not running ring like a phone. Instead a sound-enabled local notification is scheduled for each prayer; they are set up 7 days ahead so they keep working even if the app is not opened, and refreshed whenever the app is opened.

Every prayer has its own setting: on time, 1–60 minutes before or after, and which sound. For example, an alert set 45 minutes after sunrise tells you the disliked time has ended.

## 4. Widgets

Two different widget systems show the same data:

```mermaid
flowchart LR
    A["App<br/>(data for today and the next days)"] -->|writes JSON| B[("Shared storage")]
    B --> C["Android widgets<br/>RemoteViews"]
    B --> D["iOS widgets<br/>WidgetKit timeline"]
    C -->|midnight alarm| C
    D -->|"timeline: after midnight"| D
```

- The app writes the next 30 days of data (prayer times, dates, leaf) into shared storage once. The widget **picks the right day's entry itself**, so even if the app is never opened the page and times roll over correctly at midnight. A widget cannot calculate prayer times, so the countdown runs dry when this window ends; we first wrote 7 days and, when a widget showed "--:--:--" for an app left closed for over a week, raised it to 30.
- Widget types: prayer times, dhikr counter and Daily Leaf. On Android the prayer widget comes in two sizes (compact and full); on iOS the prayer, dhikr and leaf widgets are separate.
- On Android every widget has a **settings button**: appearance options such as colors, text color and transparency are stored per widget ID.
- iOS widgets are redrawn by the system; the app asks for the timeline to be refreshed when the data changes.

## 5. UI and accessibility

- 8 themes; drifting clouds in the Sky theme, high contrast and a very large countdown in the Easy Reading theme.
- Adjustable text size; on narrow screens, text that does not fit shrinks instead of overflowing, so readability is kept.
- Verse and hadith sharing: the wrapping and size of the Arabic text are calculated to render an image card.
- Turkish and English interface; dates and numbers are formatted per language.

## 6. Privacy and business model

- No sign-up; location does not leave the device (prayer times and Qibla are computed on it).
- The app has no server of its own.
- To understand which features are used there is **anonymous** usage measurement (Firebase Analytics); no personal data is collected.
- It is free, supported by a small ad banner (AdMob).
- Privacy policy: <https://mtuzun.github.io/kiblem/>

## 7. Quality, build and release

- Calculation logic (method selection, Qibla geometry, leaf data, widget settings and more) is covered by unit tests; static analysis runs on every build.
- **iOS:** because it needs a Mac, builds run in the cloud (Codemagic); signing and the upload to App Store Connect are automatic.
- **Android:** a signed AAB is produced with Gradle and uploaded to Play Console.
- Store images, promo videos and texts are also kept under version control.

## 8. Lessons learned

A few notes from real life:

- **Two home screens after a widget tap:** Flutter's Android deep-link feature opened the address sent by the widget as a separate page, and pressing Back showed a crash screen. The fix was turning that feature off and handling the widget tap with our own logic.
- **No transparent widget on iOS:** iOS draws the widget background itself, and a "transparent" option did not look the way it should. So that option deliberately exists only on Android.
- **Hanafi and other asr:** to match the Diyanet calendar the default asr is the standard one; Hanafi asr comes about 45 minutes later and is a separate option.
- **Dependencies break too:** a Firebase package asked for a sub-version that had never been published to the package index, and the iOS build could not resolve. The fix was pinning the packages to the previous working version. Pinning versions and reading build logs is the quiet but necessary part of mobile work.
- **Store rules are part of the design:** location, notification, full-screen alarm and ad permissions, plus privacy labels and data-safety forms, have to be kept up to date together with the product.

## 9. Sources and thanks

- Prayer time calculation: the open-source `adhan` library.
- Weather: MET Norway.
- Quran text and audio: open Quran services (recitation by Mishary Rashid Alafasy).
- Meanings: Diyanet (Presidency of Religious Affairs), Elmalılı Hamdi Yazır; English: Sahih International.
- Map: © OpenStreetMap contributors.
- Hadith: compiled from sources such as Bukhari, Muslim, Tirmidhi, Abu Dawud and Ibn Majah; the source is shown below each hadith. The Turkish and English texts are free translations prepared for this app.
