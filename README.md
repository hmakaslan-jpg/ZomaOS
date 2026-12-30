# ZomaOS

ZomaOS is a launcher app for Android car head units, not firmware. It works on any Android head unit running Android 4.1 or newer. Tested on Android 4.1 and Android 13.

> Independent enthusiast project. Not affiliated with or endorsed by Geely, Google, or any vehicle manufacturer. "Geely" and "Emgrand" are trademarks of their owners and appear here only to describe compatibility.

**Website:** [hmakaslan-jpg.github.io/ZomaOS](https://hmakaslan-jpg.github.io/ZomaOS) — one page per head-unit family (AC8227L, 800x480, 1024x600, FYT UIS7862 / Topway TS10, Rockchip PX5 / PX6, ultrawide), plus the install guide, a compatibility table, the FAQ and real photos. In English, Arabic, Spanish, Portuguese and Russian.

| Electric | Pearl Day | Carbon Sport |
|---|---|---|
| ![Electric theme](docs/screenshots/theme-electric.jpg) | ![Pearl Day theme](docs/screenshots/theme-pearl-day.jpg) | ![Carbon Sport theme](docs/screenshots/theme-carbon-sport.jpg) |

| Emerald | Electric (animated) - night | Electric (animated) - day |
|---|---|---|
| ![Emerald theme](docs/screenshots/theme-emerald.jpg) | ![Electric animated theme at night](docs/screenshots/theme-electric-animated-night.jpg) | ![Electric animated theme in daylight](docs/screenshots/theme-electric-animated-day.jpg) |

| Minimal - night | Minimal - day |
|---|---|
| ![Minimal theme at night](docs/screenshots/theme-minimal-night.jpg) | ![Minimal theme in daylight](docs/screenshots/theme-minimal-day.jpg) |

_Real photos of the developer's own Geely X7 head unit (Android 4.1, 800x480) in the car._

[![Open the demo video](docs/screenshots/demo-poster.jpg)](https://github.com/hmakaslan-jpg/ZomaOS/raw/main/docs/demo/zomaos-demo.mp4)

**Demo video:** [the 56-second recording (MP4, 4.9 MB)](https://github.com/hmakaslan-jpg/ZomaOS/raw/main/docs/demo/zomaos-demo.mp4)

_Real recording from the developer's Geely X7 head unit (Android 4.1, 800x480), uncut._

## Download

| Edition | Link |
|---|---|
| **ZomaOS 18.0 - Latest Version, free with optional Premium (Recommended for New Users)** | [Latest release](https://github.com/hmakaslan-jpg/ZomaOS/releases/latest) |
| **ZomaOS Companion 2.6 - the phone app (screen mirroring and phone GPS; needs Android 7 or newer on the phone, and ZomaOS installed on the unit)** | [ZomaOS-Companion-2.6-vc67.apk](https://github.com/hmakaslan-jpg/ZomaOS/releases/download/V18.0/ZomaOS-Companion-2.6-vc67.apk) |
| **ZomaOS V15.9.1 - Legacy Free Edition** | [Release V15.9.1](https://github.com/hmakaslan-jpg/ZomaOS/releases/tag/V15.9.1) |

**18.0** starts as a free edition with **six free themes**: the four static ones plus **Minimal** and **Minimal 2** (their map cards are Premium), radio, music and the apps list. **Premium activation is optional** and unlocks the animated themes, the Emerald vehicle customization (brand badge, body style, body colour and a custom logo), phone GPS, the map in the gauge and the oil-change reminder on the home screen.

**Premium:** [ZomaOS Premium on Gumroad](https://makaslan.gumroad.com/l/pnqjkf/FOUNDER). Founders offer: $4.99 for the first 30 buyers, then $8.99 (+ tax where applicable). The free edition keeps working without Premium.
**Premium 18:** [Buy on Boosty](https://boosty.to/zomaos/posts/fb00f287-fa9f-4d10-b00b-4634e1ab78e8) for 450 RUB while the launch discount lasts (normally 900 RUB), one-time. It is the same APK; Premium features unlock with an activation code. The free version keeps working without activation.

> **Warning for V15.9.1 users:** 18.0 is signed with a different key, so it cannot update V15.9.1. To upgrade you must **uninstall the old version first**, and your saved settings may be erased.

## Status

**18.0 (freemium) and V15.9.1 (legacy free).** Tested by the author on his original Geely X7 2019 head unit and on an Android 13 head unit. Other cars, other screen sizes and firmware builds are **untested**. Do not assume it works on your unit; see [Compatibility](#compatibility) and help us find out. The feature list below describes V15.9.1.

## Features

- **Three themes:** Carbon (red), Electric (blue), Day (silver)
- **Premium (optional activation):** the three animated themes, the Emerald vehicle customization (brand badge, body style, body colour, custom logo), phone GPS, the map in the gauge and the oil-change reminder
- **Analog clock** (12 or 24 hour) and a bigger, bolder date
- **USB music:** browse folders, play, and resume where you stopped. The unit's steering/panel keys skip USB and local tracks
- **Radio button** opens the head unit's factory radio. After you open it, the music bar shows FM Radio (radio icon, "Factory radio", last source; tap to open)
- **Settings** in clear sections, English by default with an Arabic option, a shortcut to change the default launcher, and settings backup and restore
- **Apps list** with search and sorting
- **Faster home screen** on old units
- **Read-only fault codes** and an engine temperature alert (needs OBD)
- **Optional phone GPS** for the speed gauge, plus weather and prayer-time chips (all off by default)
- **Android Auto launch** through the third-party app [OpenAuto by Jan Ried](https://github.com/JanRi3D/OpenAuto/releases) (you install it yourself; ZomaOS only opens it). See [Android Auto setup](#android-auto-setup)
- **App grid** and quick Wi-Fi / Bluetooth settings
- **OBD2 readout** (speed, RPM, coolant, load, fuel) over a Bluetooth ELM327 adapter or a phone bridge, with a **demo mode** that shows simulated data (clearly labelled "DEMO / NOT REAL DATA")
- Designed for **800 x 480 landscape**, and tested at **1024 x 600**

ZomaOS does **not** add native Android Auto to hardware that lacks it. It needs a compatible app, phone and USB connection.

## Compatibility

| | |
|---|---|
| Verified | Geely X7 2019, original head unit, 800 x 480, Android 4.x |
| Minimum Android | 4.1 (API 16) |
| Android versions | Tested on Android 4.1 and Android 13 |
| Tested screens | 800 x 480 and 1024 x 600 |
| Other screens | Untested |
| Other Geely models | Untested. Reports welcome |

Got a different unit? Open a [compatibility report](../../issues/new?template=compatibility-report.md). It takes two minutes and decides what gets supported next.

## Install

**Before you start**

1. Know your head unit's Android version, firmware and screen resolution.
2. Know how to get back to the factory launcher (see [Rollback](#rollback)).
3. Install **only while parked**. Never configure the launcher while driving.
4. Do not root or flash the head unit for this.

**Steps (as done on the tested unit)**

1. Download the APK from the release you chose: `ZomaOS-18.0-vc1082.apk` from [the latest release](https://github.com/hmakaslan-jpg/ZomaOS/releases/latest), or `ZomaOs.V15.9.1.Release.apk` from [V15.9.1](https://github.com/hmakaslan-jpg/ZomaOS/releases/tag/V15.9.1). Only download from this repository, not from mirrors.
2. Check the file: `sha256sum <file name>` (Windows: `certutil -hashfile <file name> SHA256`) and compare with the SHA-256 shown next to the file on the release page.
3. Format a USB flash drive as **FAT32** and copy the APK onto it.
4. On the head unit, set the date to **1 January 2000**.
5. Open the screen that shows the **barcode**.
6. Tap the barcode **7 times** to reveal the hidden File Manager (works on the tested firmware; yours may differ).
7. In File Manager, open the USB drive, select the APK and install it.
8. Press HOME and choose **ZomaOS**. Pick "Always" only after you have tested it.
9. Test radio, USB music, Bluetooth and steering-wheel buttons before you drive.
10. Set the date back to normal.

If install is blocked, do not bypass security warnings. Report your firmware version in an issue.

Full guide in English, Arabic and Russian: [docs/INSTALLATION_GEELY_X7.md](docs/INSTALLATION_GEELY_X7.md)

## Android Auto setup

ZomaOS does not include Android Auto. The ZomaOS **Android Auto** button opens a separate head-unit app that you install yourself. The author uses **OpenAuto by Jan Ried** (Android package `me.ri3d.openauto`), which supports Android 4.1 and newer.

- Download: [github.com/JanRi3D/OpenAuto/releases](https://github.com/JanRi3D/OpenAuto/releases) (download only from the author's page)
- Tested by the ZomaOS author: **v0.6.0-carplay1** on a Geely X7 2019 (Android 4.1, 800 x 480), Android Auto over a **USB cable**. Wireless and CarPlay are not tested here.
- Install it the same way as ZomaOS (USB drive and the unit's File Manager), then open ZomaOS and tap the Android Auto button.
- Your phone needs the Android Auto app, and the cable must support data.

OpenAuto is a separate project by its own author. ZomaOS is **not affiliated** with it, and does not host or modify it. Please read its page for its terms and for support. It is also not the Raspberry Pi project of the same name by f1x.

## Troubleshooting

### A navigation app says it cannot determine the location

ZomaOS Companion sends the phone's coordinates to the head unit, but Android only shares them with other apps when mock locations are allowed. On units where Developer options are hidden, install **Activity Launcher**, open **Settings -> Developer options**, and tick **Allow mock locations**. Then close the navigation app completely and open it again.

Tested on a 2019 Geely X7 head unit (Android 4.1) with Yandex Navigator and OsmAnd.

This is not needed for the ZomaOS map card or the gauges: they read the phone's fix directly.

## Rollback

If ZomaOS crashes, or HOME stops working:

1. Press HOME, and when asked, choose the factory launcher (do not tick "Always" for ZomaOS until you are sure).
2. Or go to the unit's Settings, Apps, ZomaOS, and **Clear defaults**, then press HOME and pick the factory launcher.
3. Or uninstall ZomaOS from Settings, Apps.

<!-- TODO(author): confirm which of these three works on your unit and delete the rest. -->

## Roadmap

- Scaled layout for other resolutions (1024 x 600 first)
- Compatibility reports from other Geely models

## Support the project

The V15.9.1 edition and the free edition of 18.0 cost nothing. If it helps you, a small donation keeps it going: **[ko-fi.com/zomaos](https://ko-fi.com/zomaos)**. Thank you.

## Languages

English is the main language here. Arabic, Russian and other languages are welcome in issues.

## License

Code: MIT. Artwork and theme images: see [LICENSE](LICENSE) and [ASSETS-LICENSE.md](ASSETS-LICENSE.md).
