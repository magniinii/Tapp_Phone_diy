# TapBlok setup: block apps with an NFC tag

[TapBlok](https://github.com/cajdata/TapBlok) is a free, open-source Android app (Apache-2.0).
You tap your phone on an NFC tag to start blocking distracting apps, and tap it again to stop.

- **Cost:** free. No subscription, in-app purchases, ads, account or tracking.
- **Version checked:** v1.5.1 (6 July 2026). The last change to the code was on 11 July 2026.
- **Download:** only from [GitHub Releases](https://github.com/cajdata/TapBlok/releases), not from Google Play or F-Droid. You won't get automatic updates, so check that page now and then.

## What you need

- An Android phone with **Android 7.0 or newer** and **NFC**.
- NFC stickers of type **NTAG213, NTAG215 or NTAG216**. NTAG215 is the developer's suggestion. They cost under €1 each, and a pack of 10 costs a few euros.
- No sticker yet? A printed QR code from the app works too.

## 1. Install the app

1. Turn on NFC: **Settings → Connected devices (or Connections) → NFC → On**.
2. On the phone, open <https://github.com/cajdata/TapBlok/releases> and download `TapBlok-v1.5.1.apk` (about 2.4 MB).
3. Optional check: the release page lists this SHA-256 for v1.5.1:
   `dec91775b28a5d0d77ebb1ce23307281a0fdff157dcebb99aaafd273aaad399e`
4. Open the APK. When Android asks, allow **Install unknown apps** for your browser or file manager.

## 2. Grant permissions

TapBlok asks for these itself:

| Permission | Why it's needed |
|---|---|
| Usage access (required) | To see which app is open |
| Display over other apps (required) | To put the block screen over a blocked app |
| Notifications (Android 13 and newer) | For the session notification |
| Camera (only for QR) | To scan the QR code |

If a prompt doesn't appear, go to **Settings → Apps → Special app access**, open **Usage access** and **Display over other apps**, find TapBlok and set it to **Allow**. The exact menu names differ between phone brands.

## 3. Choose apps to block

Tap **Manage Blocked Apps** and select the apps you want blocked, such as Instagram or TikTok. You can search the list.
Phone, SMS, camera, settings and the home screen can't be blocked, so you can't lock yourself out of the basics.

## 4. Write the NFC tag

1. In TapBlok, tap **Write NFC Tag**.
2. Hold the sticker flat against the **back of the phone** until the app confirms.
   The NFC reader is usually in the middle or upper half of the back. If nothing happens, move the tag around slowly, and take off a thick or metal case.
3. Put the tag somewhere you have to walk to, like another room or a desk drawer, not next to where you use your phone. That extra walk is the point.

**QR instead of a tag:** tap **Show QR Code**, then print it or take a screenshot. Each install makes its own code.

> **Write NFC Tag** and **Show QR Code** are greyed out while a session is running.

## 5. Use it

| What | How |
|---|---|
| Start blocking | Tap **Start Monitoring**, or tap the tag |
| Stop blocking | Tap the phone on the tag again (there's no stop button) |
| Emergency | Hold the emergency stop button. Set how long you have to hold it (30 s up to 15 min, or off) in **Settings** |
| Breaks | Up to five 5-minute breaks per session |
| Schedules | **Settings → Scheduled Blocking** |

**Strict Mode** (Settings, off by default): the tag only ends a session while TapBlok is open on screen. Scanning on the block screen unlocks just that one app for 1, 5, 10 or 30 minutes.
Settings are locked while a session is running.

## Troubleshooting

- **The tag isn't detected:** check that NFC is on, try another spot on the back of the phone, and take off the case.
- **Blocked apps still open:** check Usage access and Display over other apps again (step 2). Some phones (Xiaomi, Huawei, Samsung) also need battery optimisation turned off for TapBlok: **Settings → Apps → TapBlok → Battery → Unrestricted**.
- **Old QR code doesn't work:** codes made before v1.5.0, or on another install, are no longer valid. Make a new one with **Show QR Code**.

## Sources

- <https://github.com/cajdata/TapBlok>
- <https://github.com/cajdata/TapBlok/releases>
- <https://tapblok.com/>
