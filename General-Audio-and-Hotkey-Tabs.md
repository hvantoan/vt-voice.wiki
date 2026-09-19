# General, Audio & Hotkey Tabs

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src-tauri/examples/verify_hotkey.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/examples/verify_hotkey.rs)
- [src-tauri/src/hotkey/hook.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/hotkey/hook.rs)
- [src-tauri/src/hotkey/types.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/hotkey/types.rs)
- [src/components/settings/AudioTab.tsx](https://github.com/hvantoan/vt-voice/blob/main/src/components/settings/AudioTab.tsx)
- [src/components/settings/GeneralTab.tsx](https://github.com/hvantoan/vt-voice/blob/main/src/components/settings/GeneralTab.tsx)
- [src/components/settings/HotkeyRecorder.tsx](https://github.com/hvantoan/vt-voice/blob/main/src/components/settings/HotkeyRecorder.tsx)
- [tests/general-tab-logs.test.ts](https://github.com/hvantoan/vt-voice/blob/main/tests/general-tab-logs.test.ts)

</details>



This technical wiki page covers the implementation details of the Settings window tabs within the React frontend of `vt-voice`: **GeneralTab** (application preferences, locale selection, log diagnostics), **HotkeyRecorder** (capture engine for single keys, combinations, and mouse shortcuts), and **AudioTab** (input device selection, real-time microphone level meter, mic testing streams, and VAD timeout configuration).

---

## 1. General Tab & Application Preferences

The `GeneralTab` component (`[src/components/settings/GeneralTab.tsx:35-48]()`) provides controls for UI localization, recording behavior modes, and system shortcuts.

### Localization & Language Selection
Localization preferences are managed via a dropdown backed by the `useI18n` hook (`[src/components/settings/GeneralTab.tsx:49-106]()`). Supported options include system default, Vietnamese (`vi`), and English (`en`). Localization strings are verified via unit tests ensuring absolute key parity and proper diacritic rendering (`[tests/general-tab-logs.test.ts:25-43]()`).

### Hotkey Modes
Users can select between two voice capture paradigms (`[src/components/settings/GeneralTab.tsx:109-164]()`):
*   **Push-to-Talk (`push_to_talk`)**: Voice capture begins immediately upon hotkey press and terminates upon release (`[src-tauri/src/hotkey/types.rs:5-8]()`).
*   **Toggle (`toggle`)**: A single press starts capture; a subsequent press stops capture (`[src-tauri/src/hotkey/types.rs:5-8]()`).

### Shortcut Collision Detection & Resets
The settings UI tracks shortcut collisions between the primary speech-to-text hotkey and the translation hotkey (`[src/components/settings/GeneralTab.tsx:51-57]()`). If codes and modifier masks match identically, an error warning is surfaced. Reset buttons allow restoring factory defaults (`[src/components/settings/GeneralTab.tsx:59-66]`).

Sources:
- `[src/components/settings/GeneralTab.tsx:1-396]()`
- `[tests/general-tab-logs.test.ts:1-43]()`

---

## 2. HotkeyRecorder & Key Binding Architecture

The `HotkeyRecorder` component (`[src/components/settings/HotkeyRecorder.tsx:121-126]()`) captures keyboard and mouse inputs, mapping browser-native `KeyboardEvent` codes to Windows virtual key (VK) structures used by the backend hook (`[src-tauri/src/hotkey/types.rs:11-32]`).

### Data Structures & Default Bindings
Key bindings are represented by the `KeyBinding` struct on both frontend and backend (`[src/components/settings/HotkeyRecorder.tsx:6-13]()`, `[src-tauri/src/hotkey/types.rs:11-19]()`):
*   `code`: Numeric virtual-key code (e.g., `0xA5` for Right Alt, `0x54` for `T`).
*   `name`: Human-readable string representation.
*   `ctrl`, `alt`, `shift`, `win`: Modifier flag booleans.

Default configurations are predefined for STT (`DEFAULT_HOTKEY_BINDING` = Right Alt `0xA5`) and Translation (`DEFAULT_TRANSLATE_BINDING` = `Ctrl+Alt+T` or similar combos) (`[src/components/settings/HotkeyRecorder.tsx:21-37]()`).

### Key Code & Modifier Mapping
During recording, DOM `KeyboardEvent` instances are intercepted (`[src/components/settings/HotkeyRecorder.tsx:165-218]()`). Standalone modifiers (`[src/components/settings/HotkeyRecorder.tsx:71-82]()`) and special keys (`[src/components/settings/HotkeyRecorder.tsx:84-119]()`) are mapped to specific Windows VK codes (e.g., `Space` -> `0x20`, `CapsLock` -> `0x14`).

### Backend Matching & Verification Tests
The Rust backend evaluates press and release events via `KeyBinding::matches_press` and `KeyBinding::matches_release` (`[src-tauri/src/hotkey/types.rs:55-151]()`). Unit tests verify single keys, modifier handling, mouse buttons (`0x05`, `0x06`), and state preservation (`should_reset_hotkey_state`) (`[src-tauri/examples/verify_hotkey.rs:10-181]()`).

```mermaid
graph TD
  UserAction[""User Presses Hotkey""] --> DomEvent[""DOM KeyboardEvent / MouseEvent""]
  DomEvent --> HotkeyRecorder[""HotkeyRecorder.tsx:121""]
  HotkeyRecorder --> MapKey[""Map to KeyBinding struct (types.rs)""]
  MapKey --> TauriSync[""Sync via AppConfig persistence""]
  TauriSync --> RustHook[""hook.rs WH_KEYBOARD_LL hook proc""]
  RustHook --> StateEval[""KeyBinding::matches_press / matches_release""]

  style UserAction fill:none,stroke:#333,stroke-width:2px
  style HotkeyRecorder fill:none,stroke:#333,stroke-width:2px
  style RustHook fill:none,stroke:#333,stroke-width:2px
```
Sources:
- `[src/components/settings/HotkeyRecorder.tsx:1-452]()`
- `[src-tauri/src/hotkey/types.rs:1-175]()`
- `[src-tauri/src/hotkey/hook.rs:1-525]()`
- `[src-tauri/examples/verify_hotkey.rs:1-181]()`

---

## 3. AudioTab, Device Enumeration & VAD Control

The `AudioTab` component (`[src/components/settings/AudioTab.tsx:30-36]()`) manages audio input selection, real-time volume feedback, microphone test streams, and Voice Activity Detection (VAD) timeout parameters.

### Device Enumeration
Upon mounting, `AudioTab` invokes the Tauri backend command `get_audio_devices` to populate available capture devices (`[src/components/settings/AudioTab.tsx:51-62]()`). If no device is explicitly selected, the system default is automatically assigned.

### Real-Time Microphone Level Meter & Test Streams
Users can initiate a microphone test stream via `start_test_mic` and terminate it via `stop_test_mic` (`[src/components/settings/AudioTab.tsx:85-109]()`). While active, the frontend listens to backend `"audio-level"` Tauri events (`[src/components/settings/AudioTab.tsx:65-74]()`), normalizing floating-point amplitude values between `0.0` and `1.0` to render a gradient volume bar (`[src/components/settings/AudioTab.tsx:181-185]()`).

```mermaid
graph TD
  AudioTabMount[""AudioTab Component Mount""] --> InvGetDev[""invoke('get_audio_devices')""]
  InvGetDev --> SelectDev[""Select Audio Device""]
  SelectDev --> ToggleTest[""toggleTestMic()""]
  ToggleTest --> InvStart[""invoke('start_test_mic')""]
  InvStart --> EventListen[""listen('audio-level', e => setCurrentLevel)""]
  EventListen --> LevelMeter[""Render Level Meter UI""]
  ToggleTest -- Stop --> InvStop[""invoke('stop_test_mic')""]

  style AudioTabMount fill:none,stroke:#333,stroke-width:2px
  style InvGetDev fill:none,stroke:#333,stroke-width:2px
  style EventListen fill:none,stroke:#333,stroke-width:2px
```

Sources:
- `[src/components/settings/AudioTab.tsx:1-244]()`

---

## 4. Summary of IPC Commands and Events

| Action / Component | Type | Target / Symbol | Description |
| :--- | :--- | :--- | :--- |
| Audio Device Listing | Tauri Command | `get_audio_devices` | Enumerates available cpal input devices. |
| Mic Test Start | Tauri Command | `start_test_mic` | Spawns a background audio stream for testing levels. |
| Mic Test Stop | Tauri Command | `stop_test_mic` | Terminates the active microphone test stream. |
| Audio Level Stream | Tauri Event | `audio-level` | Pushes real-time normalized audio RMS levels (`f32`) to frontend. |
| Hotkey Dispatch | Windows Hook | `WH_KEYBOARD_LL` | Low-level hook thread evaluating `KeyBinding` matches (`[src-tauri/src/hotkey/hook.rs:14-16]()`). |

Sources:
- `[src/components/settings/AudioTab.tsx:51-109]()`
- `[src-tauri/src/hotkey/hook.rs:1-66]()`

---
