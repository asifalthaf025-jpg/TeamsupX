# 🔮 Spectra, Spectra 2.0, Skydive & Gary — Deep-Dive Reference

This document details every **verified** Spectra, Spectra 2.0, Skydive, Overlay, Safety, Audit, Perception, and Voice capability present inside `TeamsupX-co04zj.apk` (`com.asiflabsco.teamsup`), based on static inspection of `AndroidManifest.xml`, `classes.dex`, and `assets/index.html`.

---

## 1. Architecture Overview

TeamsupX separates its on-device assistant and UI automation stack into pure-Java Android framework components (**0 AndroidX / `android.support` classes**) connected to the embedded web UI (`assets/index.html`) via JavaScript bridges:

| Layer | Components | Responsibility |
|---|---|---|
| **Web Runtime (`assets/index.html`)** | `tsV61SpectraJs`, `tsV65SpectraCarryGaryJs`, `tsV70SpectraVoiceMacroJs`, `tsV74GaryCarryAroundSpectra`, `tsV79GarySpectraSkydiveSyncJs`, `tsV81SpectraLookUpJs`, `tsV91SkydiveLiveWsJs`, `tsV92Spectra2FoundationJs`–`tsV98Spectra2BridgeJs`, `tsV98SpectraThinkDrawEngineJs`, `tsV99SpectraThink42UpgradeJs`, `tsV100SpectraSculpt21Js`, `tsV101SpectraAutoSculptJs`, `tsGaryCallHubJs`, `tsGaryOsAgentV32Js` | Agent orchestration, voice macros, Think/Draw & AutoSculpt logic, Skydive live sync, Gary hub UI |
| **Spectra 2.0 Bridge** | `MainActivity$Spectra2NativeBridge` (`23` methods) | Validated action execution, safety approval dialogs, preemption/emergency stop, audit chain verification, voice session control |
| **Core Native Bridge** | `MainActivity$TeamsupNativeBridge` (`119` methods) | Expressive cursor/overlay drawing, number badges, lookup loop, Skydive actions, Gary floating orb & calls, screen capture |
| **Spectra 2.0 Core Engine** | `SpectraActionExecutor`, `SpectraAuditStore`, `SpectraMcpPolicy`, `SpectraPerceptionManager`, `SpectraSafetyGate`, `SpectraVoiceLocalManager` | Adapter execution, hash-chained audit logging, MCP tool allow/block policy, accessibility perception, risk gating, local voice/hardware evaluation |
| **Accessibility & Overlay Services** | `TeamsupAccessibilityService`, `SkydiveAccessibilityService`, `SkydiveOverlayService`, `GaryFloatingService`, `GaryOverlayService`, `GaryTileService`, `TeamsupScreenCastService` | Window tree capture, gesture injection, floating doll/orb UI, foreground projection & mic handling |
| **Hidden Agent Bridge** | `HiddenAgentBridge` (`23` methods) + `TeamsupHiddenAgent` | Localhost helper bridge on `127.0.0.1:28789` with origin/token guards and background display input actions |

---

## 2. Spectra 2.0 Native Core Classes

### `SpectraActionExecutor`
Executes validated actions through **8 dedicated adapters**:
- `AccessibilityAction`
- `AppLaunch`
- `FeedbackNotification`
- `PermissionPrompt`
- `ScreenObservation`
- `Scroll`
- `TextInput`
- `AdapterBundle`

Exposed to JS via `Spectra2NativeBridge.executeValidatedActionJson`.

### `SpectraSafetyGate`
Enforces risk classification, user approval tokens, sensitive-app detection, task registration, and emergency stop:
- `classifyRisk` — assigns risk level before action execution
- `evaluate` — evaluates action against active task/policy/emergency-stop state
- `registerTask` / `closeTask` — task lifecycle tracking
- `issueApprovalToken` / `consumeApproval` — single-use/scoped approval token flow
- `isSensitiveApp` — detects sensitive target applications
- `triggerEmergencyStop` / `clearEmergencyStop` / `isEmergencyStopped` — immediate kill-switch for active automation

Exposed to JS via `registerTaskJson`, `closeTaskJson`, `requestUserApprovalDialog`, `revokeAllApprovals`, and `emergencyStopJson`.

### `SpectraAuditStore`
Tamper-evident, **hash-chained** local audit log stored in preferences:
- `record` — appends an event with sensitive-field redaction
- `redactSensitive` — strips sensitive values before persistence
- `sha256Hex` — computes SHA-256 link hashes
- `verifyChainIntegrity` — validates the full hash chain
- `getTailJson` — fetches recent audit entries
- `loadFromPrefs` / `persistToPrefs` — durable storage across restarts

Exposed to JS via `getAuditTailJson` and `verifyAuditChainJson`.

### `SpectraMcpPolicy`
Per-tool policy gate for MCP tool execution:
- `isToolAllowed` — checks whether a tool may execute
- `setToolBlocked` — blocks/unblocks individual tools

### `SpectraPerceptionManager`
Manages on-device screen perception and consent gating:
- `captureFromAccessibilityJson` — reads structured UI state from accessibility trees
- `getLastSnapshot` — retrieves the most recent perception snapshot
- `clearEphemeralBuffers` — clears temporary perception data from memory
- `isScreenCaptureConsentActive` / `setScreenCaptureConsent` — explicit consent gating for screen capture

Exposed to JS via `observeScreenJson` and `setScreenCaptureConsentJson`.

### `SpectraVoiceLocalManager`
Manages voice sessions and local hardware readiness checks:
- `configureVoice` — updates voice configuration
- `evaluateLocalHardware` — inspects device capability for local AI (`evaluateLocalAiJson`)
- `getVoiceStateJson` — reports current voice state
- `processTranscript` — handles voice transcripts
- `startMicSession` / `stopMicSession` — manages active microphone sessions

Exposed to JS via `configureVoiceJson`, `evaluateLocalAiJson`, `getVoiceStateJson`, `startVoiceSessionJson`, and `stopVoiceSessionJson`.

---

## 3. Spectra 2.0 Preemption & Task Status

Static coordination hooks verified in `classes.dex`:
- `isSpectra2TaskActiveStatic` (`1` occurrence in DEX) — allows native components/services to check if a Spectra 2.0 task is actively running.
- `notifySpectra2PreemptionStatic` (`1` occurrence in DEX) — notifies active Spectra 2.0 workflows when preempted.
- `Spectra2NativeBridge.clearPreemptionJson` — clears preemption state from the web bridge.

---

## 4. Expressive Overlays, Cursors & Number Badges

Native bridge methods on `TeamsupNativeBridge` and `Spectra2NativeBridge`:

| Method | Purpose |
|---|---|
| `drawWithCursorJson` | Renders guided cursor-driven strokes on the overlay |
| `expressFeelingJson` | Displays expressive visual mood/feeling overlays |
| `clearExpressiveOverlay` | Clears active expressive drawings/overlays |
| `drawSpectraGuideHint` | Draws visual guidance hints on screen |
| `showSpectraCursor` / `hideSpectraCursor` | Controls the on-screen Spectra pointer |
| `spectraShowNumberBadges` / `spectraHideNumberBadges` | Displays/hides numbered touch targets |
| `spectraTapNumber` | Taps the UI element mapped to a displayed badge number |
| `startSpectraLookupLoop` / `stopSpectraLookupLoop` | Starts/stops the continuous lookup loop |
| `interruptSpectraLookup` / `getSpectraLookupGen` / `setSpectraLookupState` | Controls lookup generation and interruption state |
| `startSpectraService` / `stopSpectraService` | Lifecycle control for Spectra service |

> **Symbol Note (verified in this APK):** This build exposes `drawWithCursorJson`, `expressFeelingJson`, and `clearExpressiveOverlay` in `classes.dex`. The method name `drawSpectraStrokesJson` is **not** present in this APK's manifest, DEX, or `assets/index.html`.

---

## 5. Accessibility & Skydive Services

Two exported `AccessibilityService` components are declared in `AndroidManifest.xml`, both configured with `canRetrieveWindowContent="true"` and `canPerformGestures="true"`:

| Service | Label | Feedback Timeout | Config Resource |
|---|---|---|---|
| `TeamsupAccessibilityService` | `TeamsupX` | `100ms` | `@xml/accessibility_service_config` |
| `SkydiveAccessibilityService` | `TeamsupX Skydive Vision` | `60ms` | `@xml/skydive_accessibility_config` |

Companion overlay service: `SkydiveOverlayService` (`foregroundServiceType=0xa1`: `dataSync` + `mediaProjection` + `microphone`).

### Verified Skydive Native Bridge Methods
- **Reading & Inspection:** `getLiveUiTreeJson`, `getScreenTree`, `skydiveGetActiveApp`, `skydiveGetScreenText`, `skydiveScreenshot`
- **Interactions:** `performAction`, `performTapAt`, `performSwipe`, `skydiveClickByText`, `skydiveLongPress`, `skydiveScroll`, `skydiveTypeText`, `executeSkydiveBatchJson`
- **System Controls:** `performGlobalBack`, `performGlobalHome`, `skydiveLockScreen`, `skydiveNotifications`, `skydiveQuickSettings`, `skydiveRecents`, `skydiveToggleQuickDock`
- **Overlay & Streaming:** `showSkydiveAnnotations`, `setSkydiveSpeedProfile`, `startSkydiveLiveStream`, `stopSkydiveLiveStream`

---

## 6. Gary Floating Assistant & Universal Call Handling

### Native Classes
- **Services:** `GaryFloatingService` (`foregroundServiceType=0xa1`), `GaryOverlayService`, `GaryTileService` (Quick Settings tile `"Carry Gary"`), `GaryUniversalCallService` (`NotificationListenerService`, label `"TeamsupX Call Handler"`)
- **UI & Views:** `GaryDollView`, `GaryCircleOverlayView`, `GaryIncomingCallActivity` (`showWhenLocked=true`, `turnScreenOn=true`)
- **Calls & Speech:** `GaryCallManager`, `GaryCallReceiver` (`PHONE_STATE`), `GarySelfCallReceiver`, `GarySpeechFixer`, `GaryVoiceEngine`

### Key Bridge Methods
- **Floating Doll & Theme:** `carryGary`, `setGaryCamouflage`, `setOrbName`, `setOrbTheme`, `setWakeWord`, `updateDollMood`, `showGuideRing`
- **Overlay Lifecycle & Chat:** `startOverlay`, `stopOverlay`, `updateOverlay`, `closeOverlay`, `openFloatingQuickChat`, `replyOverlayChat`, `sendOverlayVoiceTranscript`
- **Calls & Reminders:** `callContact`, `callMyPhoneNow`, `scheduleGarySelfCall`, `scheduleReminder`, `openDialer`

---

## 7. Universal Copy, Screen Cast & Voice Input

- **Universal Copy:** `copyTextFromAnyAppJson`, `getUniversalCopyHistoryJson` (available on both `TeamsupNativeBridge` and `Spectra2NativeBridge`)
- **Screen Cast / Vision:** `hasScreenCastPermission`, `requestScreenCastPermission`, `startScreenCast`, `startScreenCastWithOverlay`, `stopScreenCast`, `captureScreenBase64`, `captureScreenForVision` (`TeamsupScreenCastService`, `foregroundServiceType=0xa0`)
- **Voice & TTS:** `speak`, `stopSpeak`, `startNativeVoice`, `startNativeVoiceInput` (backed by `TeamsupVoiceInteractionService`, `TeamsupVoiceInteractionSessionService`, and `TeamsupRecognitionService`)

---

## 8. Hidden Agent Localhost Helper (`HiddenAgentBridge`)

A localhost-only bridge (`127.0.0.1:28789`, `23` methods) paired with `TeamsupHiddenAgent`:
- **Security Guards:** `OriginGuard`, `isAuthorizedOrigin`, `isAllowedPath`, `getOrCreateToken`, `rotateToken`
- **Background Display Actions:** `launchInBackground`, `tapInBackground`, `tapTextInBackground`, `swipeInBackground`, `typeInBackground`, `stopBackgroundDisplay`

---

## Back to Overview

- [README.md](../README.md) — Main documentation & feature summary
- [Installation Guide](INSTALL.md) — Android sideloading, Play Protect, and permissions setup
