# 📲 TeamsupX Android Installation Guide

This guide walks you through downloading, verifying, and sideloading **`TeamsupX-co04zj.apk`** on Android, including how to handle **Google Play Protect** prompts and grant optional Accessibility & Overlay permissions for **Spectra / Spectra 2.0** and **Gary**.

---

## 📦 Release File Details

| Field | Value |
|---|---|
| **File** | [`releases/TeamsupX-co04zj.apk`](../releases/TeamsupX-co04zj.apk) |
| **Exact Size** | `2,852,729` bytes (`2.72 MiB` / `2.85 MB` decimal) |
| **SHA-256** | `609a5fb7df6d3c0241f6ce9fda22d0c1b4a1c65fb571154c817d372080d518ed` |
| **Package Name** | `com.asiflabsco.teamsup` |
| **Version** | `1.0` (`versionCode` `1`) |
| **Android Compatibility** | `minSdkVersion 23` (Android 6.0) · `targetSdkVersion 30` (Android 11) |
| **Signing Certificate** | `CN=Android Debug, O=Android, C=US` (`SHA1withRSA`, 2048-bit RSA) |
| **Cert SHA-256** | `3F:E5:79:67:C1:5F:81:EE:39:EA:2B:9B:88:DD:96:A7:50:6C:1B:5B:90:32:60:6E:CB:EA:04:BB:DB:15:EE:3C` |

---

## 1️⃣ Verify APK Integrity (Recommended)

Before installing, verify that the downloaded APK matches the official SHA-256 checksum:

### Linux / macOS
```bash
sha256sum TeamsupX-co04zj.apk
# Expected:
# 609a5fb7df6d3c0241f6ce9fda22d0c1b4a1c65fb571154c817d372080d518ed  TeamsupX-co04zj.apk
```
*(On macOS, you can also run `shasum -a 256 TeamsupX-co04zj.apk`.)*

### Windows (PowerShell)
```powershell
Get-FileHash .\TeamsupX-co04zj.apk -Algorithm SHA256
# Expected Hash:
# 609A5FB7DF6D3C0241F6CE9FDA22D0C1B4A1C65FB571154C817D372080D518ED
```

### Android
You can check the file size (`2,852,729` bytes) in your file manager or use a checksum app (e.g., Termux `sha256sum TeamsupX-co04zj.apk`) to confirm the hash matches.

---

## 2️⃣ Download the APK

Download [`TeamsupX-co04zj.apk`](../releases/TeamsupX-co04zj.apk) directly onto your Android device (or transfer it from your computer via USB).

---

## 3️⃣ Enable "Install unknown apps"

Android blocks APK installations from browsers or file managers by default. Enable it for whichever app you use to open the APK (e.g., Chrome, Files by Google, or Samsung My Files):

1. Open **Settings** on your Android device.
2. Go to **Apps** → **Special app access** → **Install unknown apps** *(wording varies slightly by manufacturer, e.g., **Apps & notifications** → **Advanced** → **Special app access**)*.
3. Select the app you will use to open the APK (e.g., **Chrome** or **Files**).
4. Toggle **Allow from this source** **ON**.
   *(Alternatively, tap the downloaded APK and Android will prompt you directly to open Settings and allow installation from that source.)*

---

## 4️⃣ Install the APK & Handle Google Play Protect

Because `TeamsupX-co04zj.apk` is an **indie/sideloaded APK signed with a debug certificate (`CN=Android Debug`)** rather than distributed through the Google Play Store—and declares powerful assistant capabilities such as `SYSTEM_ALERT_WINDOW` and Accessibility services—**Google Play Protect** may display a warning or block the install.

### Option A: Bypass the warning during installation (Recommended)
1. Tap `TeamsupX-co04zj.apk` in your Downloads notification or file manager.
2. When prompted, tap **Install**.
3. If **Google Play Protect** shows *"Unsafe app blocked"* or *"Play Protect doesn't recognize this app's developer"*:
   - Tap **More details**.
   - Tap **Install anyway** (confirm with PIN/biometrics if asked).
4. Wait for installation to finish, then tap **Open**.

### Option B: Temporarily disable Play Protect scanning (if "Install anyway" is not shown)
On some Android builds or OEM skins, Play Protect may block the APK without an immediate override button. You can temporarily pause scanning to complete installation:

1. Open the **Google Play Store** app.
2. Tap your **Profile icon** in the top-right corner.
3. Tap **Play Protect**.
4. Tap the **Settings gear icon** (top-right).
5. Toggle **Scan apps with Play Protect** **OFF**, and confirm (**Turn off**).
6. Return to your file manager and install **`TeamsupX-co04zj.apk`**.
7. **Important:** After installation completes, return to **Google Play Store → Profile icon → Play Protect → Settings gear** and toggle **Scan apps with Play Protect** back **ON** to keep your device protected.

> **Why does this happen?** Play Protect automatically flags APKs that aren't published on the Play Store, are signed with a debug keystore (`CN=Android Debug`), or request high-privilege permissions (like Accessibility and Overlay). Always verify the SHA-256 checksum above before proceeding.

---

## 5️⃣ Post-Install Permissions Setup

TeamsupX works as a chat & workspace app right after launch. To unlock **Spectra / Spectra 2.0**, **Skydive**, and **Gary** floating assistant features, enable the permissions below as needed:

### Display Over Other Apps (Overlay)
Required for **Gary floating assistant**, quick chat overlay, guide rings, and Spectra visual overlays.
1. **Settings** → **Apps** → **TeamsupX** → **Display over other apps** *(or **Appear on top**)*.
2. Toggle **Allow display over other apps** **ON**.

### Accessibility Services (Optional — Required for Spectra / Skydive UI Control)
This APK registers **two** Accessibility services:
- **`TeamsupX`** (`TeamsupAccessibilityService`) — window content retrieval & gesture actions (`100ms` timeout).
- **`TeamsupX Skydive Vision`** (`SkydiveAccessibilityService`) — Skydive UI reading & gesture automation (`60ms` timeout).

To enable them:
1. Open **Settings** → **Accessibility**.
2. Find **TeamsupX** (and/or **TeamsupX Skydive Vision** under *Downloaded apps* / *Installed services*).
3. Toggle **ON** and review the Android system prompt before tapping **Allow**.

> **Android 13+ "Restricted setting" note:** If Android grays out the Accessibility toggle for a sideloaded APK, go to **Settings → Apps → TeamsupX**, tap the **⋮ menu** (top-right), select **Allow restricted settings**, verify your PIN/biometrics, and then return to **Accessibility** to enable the service.

### Notification Listener (Optional — Universal Call Handler)
1. **Settings** → **Apps** → **Special app access** → **Notification access** *(or **Device & app notifications**)*.
2. Enable **TeamsupX Call Handler** (`GaryUniversalCallService`) if you want call notification handling.

### Battery Optimization (Recommended for Background Tasks)
1. **Settings** → **Apps** → **TeamsupX** → **Battery** → select **Unrestricted** (or allow when prompted via `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`) so background tasks, reminders, and overlays aren't killed by Android Doze.

### Optional Quick Settings Tile
Pull down your Android Quick Settings shade, tap **Edit (pencil icon)**, and drag the **"Carry Gary"** tile (`GaryTileService`) into your active tiles for one-tap floating assistant access.

### Optional Digital Assistant Role
TeamsupX supports `ASSIST` and `VOICE_ASSIST` (`AssistantActivity`, `TeamsupVoiceInteractionService`, `TeamsupRecognitionService`). You can optionally set it under **Settings → Apps → Default apps → Digital assistant app**.

---

## 6️⃣ Installing via ADB (Developers)

If you have Android SDK Platform-Tools (`adb`) installed on your computer:

```bash
adb install -r releases/TeamsupX-co04zj.apk
```

To verify the installed package details:

```bash
adb shell dumpsys package com.asiflabsco.teamsup | grep -E "versionCode|versionName|minSdk|targetSdk"
```

---

## Back to Overview

- [README.md](../README.md) — Full feature overview, compatibility, security, and FAQ
- [Spectra / Spectra 2.0 Features](SPECTRA_FEATURES.md) — Deep dive into native automation, safety gate, perception, audit log, and voice
