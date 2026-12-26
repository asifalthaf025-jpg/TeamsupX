# 🚀 TeamsupX

**Powered by Codra, Spectra, Spectra Thin 4.1, and Spectra Sculpt 2.1 — Agentic IDE, On-Device Assistant, 3D Studio, and Google Workspace Hub for Android.**

[![Platform](https://img.shields.io/badge/Android-6.0%2B%20(API%2023--30)-3DDC84?logo=android&logoColor=white)](#compatibility--tech-stack)
[![Package](https://img.shields.io/badge/package-com.asiflabsco.teamsup-4285F4)](#compatibility--tech-stack)
[![Version](https://img.shields.io/badge/version-1.0%20(build%201)-blue)](#download--installation-guide)
[![APK Size](https://img.shields.io/badge/APK%20size-2.72%20MiB%20(2.85%20MB)-orange)](#download--installation-guide)
[![AndroidX](https://img.shields.io/badge/AndroidX-0%20classes%20(Pure%20SDK)-success)](#compatibility--tech-stack)
[![License](https://img.shields.io/badge/license-Proprietary-red)](#security-privacy--license)
[![Creator](https://img.shields.io/badge/Creator-A.Mohamed%20Asif%20(8th%20Student)-purple)](#creator)

> **Build Provenance (embedded web runtime `assets/index.html`):** `TSX-108113F42FEA` · `v103 Protected` & `v104 Protected` · `TeamsupX · Asif Labs Co.`
> **Created by:** **A.Mohamed Asif** — 8th Student (Asif Labs Co.)

---

## 📑 Table of Contents

- [✨ TeamsupX Features](#-teamsupx-features)
- [🔮 Spectra / Spectra 2.0 Features](#-spectra--spectra-20-features)
- [🧭 Usage Guide](#-usage-guide)
- [📲 Download & Installation Guide](#-download--installation-guide)
- [⚙️ Compatibility & Tech Stack](#️-compatibility--tech-stack)
- [🛡️ Security, Privacy & License](#️-security-privacy--license)
- [❓ Troubleshooting & FAQ](#-troubleshooting--faq)

---

## ✨ TeamsupX Features

Every feature listed below is verified directly against `TeamsupX-co04zj.apk` (`AndroidManifest.xml`, `classes.dex`, and embedded `assets/index.html`).

### 💬 Chat, Auth & Multi-Provider AI
- **AI Chat & Persistent Composer:** Clean, fast conversational experience (`tsV39GeminiCleanJs`, `tsV43PersistentComposerJs`, `tsChat20AgentsAndCloseGuardJs`) built around **Codra**, **Spectra Thin 4.1**, and **Spectra Sculpt 2.1**.
- **Flexible Authentication:** Supports email, username, Supabase OAuth, and Google OAuth flows (`tsEmailAuthV9Js`, `tsSupabaseOAuthV8Js`, `tsV64UsernameAuthJs`, `tsV102GoogleOAuthMainLoginJs`, `tsV103LiveWebAndChromeOAuthFixJs`).
- **25 AI Providers / Runtimes Referenced:**
  - Cloud APIs: **Gemini**, **OpenAI / ChatGPT**, **Anthropic / Claude**, **Groq**, **OpenRouter**, **Mistral**, **DeepSeek**, **Cerebras**, **Cohere**, **Perplexity**, **xAI / Grok**, **HuggingFace**, **NVIDIA NIM**, **SambaNova**, **Together**, **Fireworks**, **Qwen**, **GLM**, **Kimi / Moonshot**, **GitHub Models**, **Cloudflare Workers AI**, **Vertex**
  - Local Runtimes: **Ollama**, **LM Studio**, **`llama-server`** *(note: see Local LLM note below)*

### 🌐 Built-In Browser Agents & Native HTTP/CLI
- **Headless & Visible Native Browsers:** Exposed via `TeamsupNativeBridge` (`browsePageHeadless`, `openVisibleBrowser`, `closeVisibleBrowser`, `loadHtmlInVisibleBrowser`, `readVisibleBrowserPage`, `runJsInVisibleBrowser`, `isNativeBrowserReady`).
- **Web Browser Agent Modules:** `tsV57ChromiumToggleJs`, `tsV59InfAndCloudBrowserJs`, `tsV60DirectBrowserJs`, `tsV62OnDeviceBrowserJs`, `tsV63SnapshotBrowserAgentJs`, plus `tsV103LiveWebAndChromeOAuthFixJs`.
- **Native Networking & Commands:** `httpGet`, `nativeHttpRequest`, `nativeHttpRequestAsync`, `runNativeCliCommand`, and `getLocalAssetOrigin`.

### ☁️ Google Workspace Hub & Native Google Bridge
- **Workspace Hub UI (`tsV104GoogleWorkspaceHubJs`, `tsV65GoogleServicesJs`):** References **Gmail**, **Drive**, **Calendar**, **Tasks**, **Docs**, **Contacts**, **Sheets**, **Slides**, and **Verification**.
- **Native Google Services Bridge (`TeamsupGoogleBridge` — `10` methods):** Backed by `CalendarBridge`, `DocsBridge`, `DriveBridge`, `GoogleBridgeCallbacks`, `GoogleBridgeManager`, and `YouTubeBridge`:
  - `createCalendarEvent`, `createCalendarEventWithLocation`, `openCalendar`
  - `openDocs`, `openDrive`, `openDocumentPickerByType`, `openSelectedDocument`
  - `openYouTube`, `searchYouTube`, `getServicesAvailability`
- **Google OAuth Worker (`gokuasif`):** Defaults to `https://gokuasif.asifalthaf025.workers.dev` so the web client does not need raw Google OAuth client secrets embedded in the APK.

> **Version Skew Note (for this specific APK):** The embedded `assets/index.html` includes `tsV103` references to `openInChrome`, `openExternalUrl`, and `teamsup://auth/callback`, but this compiled native shell (`AndroidManifest.xml` + `classes.dex`) does **not** yet implement `openInChrome`, `openExternalUrl`, or a `teamsup://` deep-link intent filter. Those native Chrome OAuth hooks are present only in the web asset layer of this build.

### 🧑‍💻 Codra Agentic IDE, MCP & Offline Knowledge
- **Codra Agentic IDE Suite:** `codra-1-0-runtime`, `codra-agent-2-0-ext`, `codra-daemon-bridge`, `codra-realtime-teacher`, `tsV30AgenticIdeJs`, `tsV38CodraBrowserJs`, `tsV46CodraAgentsSkillsJs`, `tsV47CodraSubagentsJs`, `tsV48CodraGoalLoopJs`, `tsV49CodraVisualPinJs`, `tsV50CodraBugbotJs`, `tsV51CodraTimelineJs`, `tsV52CodraSelfTeachJs`, and `tsHarnessIdeV22Js`.
- **MCP Integration:** Extensive Model Context Protocol references (`130` uppercase / `67` lowercase) paired with native `SpectraMcpPolicy` (`isToolAllowed`, `setToolBlocked`).
- **Offline Knowledge & ONNX Modules:** `tsV58UnieOnnxMasterJs`, `tsV66LocalModelMakeDefaultJs`, `tsOfflineKbJson`, `teamsupKnowledgeCoreV30Json`, and `teamsupDistill12000Json`.

### 🧠 Local LLM (`LlamaServerService`)
- `LlamaServerService` is included as a native wrapper that starts a local HTTP `llama-server` on `http://127.0.0.1:<port>` (`startLlamaServer`, `stopLlamaServer`, `isLlamaServerRunning`) if an ARM64 binary is present (`libllama_server.so`, `libllama-server.so`, `/bin/llama-server`, or `/llama-server`).
- **Not bundled in this APK:** `TeamsupX-co04zj.apk` contains **0 native `.so` libraries**, so `llama-server` is not pre-packaged inside the APK itself.

### 🎭 Gary Floating Assistant, Calls & Reminders
- **Floating Doll / Orb:** `GaryFloatingService`, `GaryOverlayService`, `GaryDollView`, `GaryCircleOverlayView`, and Quick Settings tile **`"Carry Gary"`** (`GaryTileService`).
- **Controls & Customization:** `carryGary`, `setGaryCamouflage`, `setOrbName`, `setOrbTheme`, `setWakeWord`, `updateDollMood`, `showGuideRing`, `openFloatingQuickChat`, `replyOverlayChat`.
- **Universal Call & Alarm Support:** `GaryIncomingCallActivity` (lockscreen-aware), `GaryUniversalCallService` (`NotificationListenerService`), `GaryCallReceiver` (`PHONE_STATE`), `GarySelfCallReceiver`, `TeamsupAlarmReceiver`, `callContact`, `callMyPhoneNow`, `scheduleGarySelfCall`, `scheduleReminder`, `openDialer`.

### 🎮 3D Modeling & Game Sandbox
- **Three.js 3D Studio:** Powered by Three.js r128 templates (`tsV19Genie3DStudio`, `tsCity3DAssetLibV31Js`, `tsCity3DAssetsStudioV31Js`, `tsV29ClaySculptAssetSuite`, `tsV32RevueltoAssetSuite`, `tsV34MasterSculpt3DAiSuite`, `tsV41MapChat3DJs`, `tsV42Fix3DStructuresBasesJs`, `tsV45Preview3DPickerJs`, `tsDevsParkAiVsAiFixedJs`).
- **Offline Chess:** Built-in offline chess integration (`deliverOfflineChessMove`).

### 📤 Android Share Target & Voice Role
- Receives shared `text/plain`, `application/pdf`, and `image/*` via `MainActivity` (`android.intent.action.SEND`).
- Registers `AssistantActivity` (`ASSIST`, `VOICE_ASSIST`), `TeamsupVoiceInteractionService`, `TeamsupVoiceInteractionSessionService`, and `TeamsupRecognitionService` (`"TeamsupX Speech"`).

---

## 🔮 Spectra / Spectra 2.0 Features

For the complete native method & class reference, see **[`docs/SPECTRA_FEATURES.md`](docs/SPECTRA_FEATURES.md)**.

- **Dual Accessibility Services:**
  - `TeamsupAccessibilityService` (`"TeamsupX"`, `100ms` timeout)
  - `SkydiveAccessibilityService` (`"TeamsupX Skydive Vision"`, `60ms` timeout)
  - Both support `canRetrieveWindowContent="true"` and `canPerformGestures="true"`.
- **Spectra 2.0 Safety & Execution Engine (6 Native Classes):**
  - `SpectraActionExecutor` — validated execution via **8 adapters** (`AccessibilityAction`, `AppLaunch`, `FeedbackNotification`, `PermissionPrompt`, `ScreenObservation`, `Scroll`, `TextInput`, `AdapterBundle`).
  - `SpectraSafetyGate` — risk classification, task lifecycle (`registerTask`/`closeTask`), single-use approval tokens, sensitive app detection, and emergency stop.
  - `SpectraAuditStore` — **hash-chained SHA-256 audit log** with automatic sensitive-data redaction (`verifyChainIntegrity`, `getTailJson`).
  - `SpectraMcpPolicy` — per-tool allow/block policy (`isToolAllowed`, `setToolBlocked`).
  - `SpectraPerceptionManager` — accessibility tree snapshots with explicit screen-capture consent gating and ephemeral buffer clearing.
  - `SpectraVoiceLocalManager` — mic session lifecycle, transcript processing, voice config, and local hardware evaluation.
- **Expressive Overlays & Number Badges:** `drawWithCursorJson`, `expressFeelingJson`, `clearExpressiveOverlay`, `drawSpectraGuideHint`, `showSpectraCursor` / `hideSpectraCursor`, `spectraShowNumberBadges` / `spectraHideNumberBadges`, `spectraTapNumber`, and `startSpectraLookupLoop` / `stopSpectraLookupLoop` *(note: `drawSpectraStrokesJson` is not present in this APK)*.
- **Preemption Hooks:** `isSpectra2TaskActiveStatic`, `notifySpectra2PreemptionStatic`, and `Spectra2NativeBridge.clearPreemptionJson`.
- **Skydive Automation & Live Stream:** `skydiveClickByText`, `skydiveGetActiveApp`, `skydiveGetScreenText`, `skydiveScreenshot`, `skydiveScroll`, `skydiveTypeText`, `skydiveLongPress`, `skydiveLockScreen`, `skydiveNotifications`, `skydiveQuickSettings`, `skydiveRecents`, `skydiveToggleQuickDock`, `executeSkydiveBatchJson`, `showSkydiveAnnotations`, `setSkydiveSpeedProfile`, `startSkydiveLiveStream`, `stopSkydiveLiveStream`.
- **Universal Copy & Screen Cast:** `copyTextFromAnyAppJson`, `getUniversalCopyHistoryJson`, `captureScreenBase64`, `captureScreenForVision`, and `TeamsupScreenCastService`.
- **Hidden Agent Helper (`HiddenAgentBridge`):** Localhost-only helper on `127.0.0.1:28789` protected by `OriginGuard` and rotating tokens for background display actions.

---

## 🧭 Usage Guide

1. **First Launch:** Open **TeamsupX** from your app drawer. It loads the embedded runtime directly offline/locally with zero extra asset download required.
2. **Sign In & AI Setup:** Choose your preferred auth flow (Email, Username, Supabase, or Google OAuth) and configure your API key(s) for any supported AI provider—or connect a local **Ollama** / **LM Studio** endpoint.
3. **Google Workspace Hub:** Use the **Workspace Hub** panel to access Gmail, Drive, Calendar, Tasks, Docs, Contacts, Sheets, and Slides workflows. Calendar, Docs, Drive, and YouTube also have native bridge hooks via `TeamsupGoogleBridge`. *(Note: see the Chrome OAuth version-skew note above for this build.)*
4. **Activate Gary Floating Assistant:**
   - Grant **Display over other apps** permission.
   - Launch Gary from inside the app, or add the **"Carry Gary"** Quick Settings tile (`GaryTileService`).
   - Customize name, theme, camouflage, wake word, and mood.
5. **Activate Spectra / Skydive:**
   - Enable **TeamsupX** and/or **TeamsupX Skydive Vision** under **Settings → Accessibility**.
   - Grant **Screen Capture** consent only when prompted for vision/projection tasks.
   - Use **Emergency Stop** anytime to immediately halt active Spectra 2.0 actions.

---

## 📲 Download & Installation Guide

Full step-by-step instructions (including ADB and Android 13+ restricted settings) are in **[`docs/INSTALL.md`](docs/INSTALL.md)**.

### Quick Download
- **APK File:** [`releases/TeamsupX-co04zj.apk`](releases/TeamsupX-co04zj.apk)
- **Exact Size:** `2,852,729` bytes (`2.72 MiB` / `2.85 MB` decimal)
- **SHA-256 Checksum:**
  ```text
  609a5fb7df6d3c0241f6ce9fda22d0c1b4a1c65fb571154c817d372080d518ed
  ```

### Step-by-Step Sideloading
1. **Verify checksum (optional, recommended):**
   ```bash
   sha256sum TeamsupX-co04zj.apk
   ```
   Confirm the output equals `609a5fb7df6d3c0241f6ce9fda22d0c1b4a1c65fb571154c817d372080d518ed`.
2. **Allow "Install unknown apps":**
   Go to **Settings → Apps → Special app access → Install unknown apps**, pick your browser or file manager, and toggle **Allow from this source** **ON**.
3. **Install & Handle Google Play Protect:**
   - Because `TeamsupX-co04zj.apk` is a sideloaded indie APK signed with a debug certificate (`CN=Android Debug`) and requests assistant permissions (Overlay & Accessibility), **Google Play Protect** may display a warning or block it.
   - **Recommended:** When the warning appears, tap **More details → Install anyway**.
   - **If blocked with no "Install anyway" option:** Open **Google Play Store → Profile icon → Play Protect → Settings gear**, temporarily turn **Scan apps with Play Protect** **OFF**, install `TeamsupX-co04zj.apk`, and then **turn Play Protect back ON** immediately afterward.
4. **Grant Optional Permissions:** Enable **Display over other apps** and **Accessibility** services (`TeamsupX` / `TeamsupX Skydive Vision`) only if you want floating overlay and Spectra/Skydive screen automation.

### Key Android Permissions Explained (`41` declared)
| Category | Permissions | Why It's Declared |
|---|---|---|
| **Overlay & Foreground** | `SYSTEM_ALERT_WINDOW`, `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_DATA_SYNC`, `FOREGROUND_SERVICE_MEDIA_PROJECTION`, `FOREGROUND_SERVICE_MICROPHONE` | Floating Gary orb, Spectra overlays, screen cast/vision, background tasks |
| **Camera & Audio** | `CAMERA`, `FLASHLIGHT`, `RECORD_AUDIO`, `MODIFY_AUDIO_SETTINGS` | Voice input, live assistant, visual capture |
| **Network & Connectivity** | `INTERNET`, `ACCESS_NETWORK_STATE`, `ACCESS_WIFI_STATE`, `CHANGE_WIFI_STATE`, `BLUETOOTH` (≤ API 30), `BLUETOOTH_CONNECT` | AI provider requests, web browsing, Workspace Hub, audio routing |
| **Power & System** | `WAKE_LOCK`, `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`, `RECEIVE_BOOT_COMPLETED`, `WRITE_SETTINGS`, `SET_ALARM`, `SCHEDULE_EXACT_ALARM`, `QUERY_ALL_PACKAGES` | Reliable reminders, launching apps by name, background continuity |
| **Storage & Media** | `READ_MEDIA_IMAGES`, `READ_MEDIA_VIDEO`, `READ_MEDIA_AUDIO`, `READ_MEDIA_VISUAL_USER_SELECTED`, `READ_EXTERNAL_STORAGE` / `WRITE_EXTERNAL_STORAGE` (≤ API 32) | Attachments, file saving, sharing |
| **Location & Calendar** | `ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`, `READ_CALENDAR`, `WRITE_CALENDAR` | Location context and native Calendar event creation |
| **Notifications, Calls & SMS** | `POST_NOTIFICATIONS`, `USE_FULL_SCREEN_INTENT`, `VIBRATE`, `READ_CONTACTS`, `CALL_PHONE`, `READ_PHONE_STATE`, `ANSWER_PHONE_CALLS`, `READ_CALL_LOG`, `SEND_SMS` | Gary call hub, reminders, contact calling, SMS actions |

---

## ⚙️ Compatibility & Tech Stack

| Property | Verified Value |
|---|---|
| **Package Name** | `com.asiflabsco.teamsup` |
| **Application Label** | `TeamsupX` |
| **Version** | `1.0` (`versionCode` `1`) |
| **Min SDK** | `23` (Android 6.0 Marshmallow) |
| **Target / Compile SDK** | `30` (Android 11) |
| **APK Architecture** | Pure Java / Android SDK — **0 native `.so` libraries** |
| **AndroidX / Support Libs** | **`0` classes** (100% pure Android framework SDK) |
| **DEX Stats (`classes.dex`)** | `790,044` bytes · `562` classes (`41` outer, `521` inner) |
| **Embedded Web Asset** | `assets/index.html` (`7,538,140` bytes · `126,758` lines · `169` named `<script>` blocks) |
| **Manifest Components** | `4` Activities · `13` Services (2 exported `AccessibilityService`) · `3` Receivers · `41` Permissions |
| **Signing Certificate** | `CN=Android Debug, O=Android, C=US` (`SHA1withRSA`, 2048-bit RSA) |
| **Cert SHA-256** | `3F:E5:79:67:C1:5F:81:EE:39:EA:2B:9B:88:DD:96:A7:50:6C:1B:5B:90:32:60:6E:CB:EA:04:BB:DB:15:EE:3C` |

---

## 🛡️ Security, Privacy & License

- **Zero Hardcoded Secrets:** Static audit confirmed **0 real hardcoded API keys or credentials** in `classes.dex` and `assets/index.html` (pattern hits in the web asset are synthetic test vectors inside `scanProjectSecurity` / `redactSecrets`).
- **Token Hygiene via Worker:** Google OAuth worker defaults to `https://gokuasif.asifalthaf025.workers.dev` rather than embedding raw Google client secrets in the APK.
- **Anti-Tamper & Provenance:** Embedded web asset includes `__tsSecGuard` (`tsSecGuardJs`), `<meta name="robots" content="noai, noimageai">`, and build provenance markers (`Build TSX-108113F42FEA | v103 Protected` & `v104 Protected`).
- **Native Security Controls:**
  - `android:allowBackup="false"`
  - `HiddenAgentBridge$OriginGuard` + token rotation on `127.0.0.1:28789`
  - `SpectraSafetyGate`, `SpectraAuditStore` (hash-chained, redacting audit log), and `SpectraMcpPolicy`
  - `GoogleBridgeCallbacks.isTrustedOrigin` and URL allowlists in `DocsBridge` / `YouTubeBridge`
- **Build Transparency Notice:** This release APK is built with `android:debuggable="true"`, signed with `CN=Android Debug`, and uses `android:usesCleartextTraffic="true"` (`cleartextTrafficPermitted="true"` in `network_security_config.xml`). Public Play Store releases should use a production keystore, disable `debuggable`, target current Play SDK requirements, and restrict cleartext strictly to `127.0.0.1`/`localhost`.
- **License:** Proprietary — All Rights Reserved. See [`LICENSE`](LICENSE).  
  **Copyright © 2026 TeamsupX · Asif Labs Co.**

---

## ❓ Troubleshooting & FAQ

**Q: Why did Google Play Protect warn or block `TeamsupX-co04zj.apk`?**  
Play Protect warns on sideloaded APKs not distributed via the Play Store, especially those signed with a debug certificate (`CN=Android Debug`) or requesting Accessibility/Overlay permissions. Verify the SHA-256 checksum above, then tap **More details → Install anyway** (or temporarily pause Play Protect scanning and re-enable it right after install).

**Q: The Accessibility toggle is grayed out on Android 13 / 14 / 15 ("Restricted setting").**  
Go to **Settings → Apps → TeamsupX → ⋮ (top-right) → Allow restricted settings**, authenticate with your PIN/biometrics, and then return to **Settings → Accessibility** to enable **TeamsupX** or **TeamsupX Skydive Vision**.

**Q: Is a local LLM (`llama-server`) included in this APK?**  
The native service wrapper (`LlamaServerService`) is included, so the app can spawn an external ARM64 `llama-server` binary on `http://127.0.0.1:<port>`, but **no `.so` binary is bundled** in `TeamsupX-co04zj.apk`.

**Q: Does this build handle `teamsup://auth/callback` deep links natively?**  
No. While `assets/index.html` (`tsV103`) references `openInChrome`, `openExternalUrl`, and `teamsup://auth/callback`, this compiled APK's `AndroidManifest.xml` and `classes.dex` do not yet include those native handlers or the deep-link intent filter.

**Q: How do I stop an active Spectra 2.0 action immediately?**  
Use the **Emergency Stop** control (`SpectraSafetyGate.triggerEmergencyStop` / `emergencyStopJson`). You can also revoke the Accessibility toggle in Android Settings at any time.

---

## 👨‍💻 Creator

- **Name:** A.Mohamed Asif
- **Role / Info:** 8th Student · Founder of **Asif Labs Co.**
- **Project:** **TeamsupX** & **Spectra 2.0**
- **Contact:** `asifalthaf025@gmail.com`

---

<p align="center"><b>TeamsupX · Asif Labs Co.</b> — Created by <b>A.Mohamed Asif</b> (8th Student) · All Rights Reserved</p>
