# Hotkey Hook Subsystem

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src-tauri/examples/translate_overlay_key_probe.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/examples/translate_overlay_key_probe.rs)
- [src-tauri/examples/verify_hotkey.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/examples/verify_hotkey.rs)
- [src-tauri/src/hotkey/hook.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/hotkey/hook.rs)
- [src-tauri/src/hotkey/types.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/hotkey/types.rs)
- [src-tauri/tests/hotkey_tests.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/tests/hotkey_tests.rs)
- [src/components/settings/AudioTab.tsx](https://github.com/hvantoan/vt-voice/blob/main/src/components/settings/AudioTab.tsx)

</details>



## Purpose and Scope

The Hotkey Hook Subsystem manages low-level Windows keyboard and mouse hooks (`WH_KEYBOARD_LL` and `WH_MOUSE_LL`) to capture global shortcuts in `vt-voice`. It supports separate bindings for Speech-to-Text (STT) and Translation features, handling Push-to-Talk (PTT), Toggle modes, and one-shot translation triggers. Additionally, it implements key-swallowing logic to prevent hotkeys or popover keys (such as `Escape` and `Enter`) from leaking into active editor windows.

Sources: `[src-tauri/src/hotkey/types.rs:1-175]()`, `[src-tauri/src/hotkey/hook.rs:1-74]()`

---

## Data Structures & Types (`KeyBinding`, `HotkeyMode`, `HotkeyAction`)

The subsystem defines core configuration and event types in `src-tauri/src/hotkey/types.rs`.

- **`HotkeyMode`**: Determines how STT recording is activated, supporting `PushToTalk` and `Toggle` modes.
- **`KeyBinding`**: Represents a physical key or key combination containing a virtual-key `code`, display `name`, and modifier flags (`ctrl`, `alt`, `shift`, `win`).
- **`HotkeyAction`**: Categorizes high-level actions (`SttPushToTalk`, `SttToggle`, `Translate`).
- **`HotkeyEvent`**: Internal event variants including `Pressed`, `Released`, `TranslateTrigger`, `TranslateHide`, and `TranslateCopy`.

```rust
pub enum HotkeyMode {
    PushToTalk,
    Toggle,
}

pub struct KeyBinding {
    pub code: u32,
    pub name: String,
    pub ctrl: bool,
    pub alt: bool,
    pub shift: bool,
    pub win: bool,
}
```

Sources: `[src-tauri/src/hotkey/types.rs:1-175]()`

---

## Low-Level Windows Hooks & Thread Architecture

The subsystem operates on a dedicated background thread running a Win32 message loop with installed `WH_KEYBOARD_LL` and `WH_MOUSE_LL` hooks (`src-tauri/src/hotkey/hook.rs`). It uses process-wide static variables protected by `parking_lot::Mutex` and atomics to share state between the low-level hook callback and the main application daemon.

Key static synchronization primitives include:
- `STT_BINDING`: Active STT `KeyBinding`.
- `STT_MODE`: Active `HotkeyMode` (`PushToTalk` or `Toggle`).
- `TRANSLATE_BINDING`: Active translation `KeyBinding`.
- `TRANSLATE_ARMED`: Atomic boolean tracking whether the translate combo down-state has been verified.
- `TRANSLATE_VISIBLE`: Atomic boolean tracking if the translate overlay popover is active (enabling Esc/Enter swallowing).
- `HOOK_THREAD_ID`: Win32 thread ID used for posting `WM_HOTKEY_EVENT` messages via `PostThreadMessageW`.

Sources: `[src-tauri/src/hotkey/hook.rs:1-66]()`

---

## Push-to-Talk vs Toggle Logic

The STT hotkey evaluation function `handle_stt_input_event` processes key down and up states according to the configured `HotkeyMode`:

1. **`PushToTalk`**:
   - On key press matching `binding.matches_press(...)`, sets `IS_HELD` to `true` and posts a `Pressed` event (`1`) to the hook thread.
   - On key release matching `binding.matches_release(...)`, sets `IS_HELD` to `false` and posts a `Released` event (`2`).

2. **`Toggle`**:
   - On key press matching `binding.matches_press(...)`, toggles `IS_TOGGLED_ON`. If transitioning to active, posts `Pressed` (`1`); if inactive, posts `Released` (`2`).

Sources: `[src-tauri/src/hotkey/hook.rs:75-127]()`

---

## Translate Trigger & Swallowing Logic

Translation hotkeys use a release-triggered model (`Translate` action). The helper `translate_swallow_decide` evaluates modifier states alongside main key events.

Because low-level hooks execute *before* asynchronous key states update, checking `GetAsyncKeyState` directly on the current event's virtual key would yield stale results. The subsystem bypasses this by trusting the event's own down/up state for the active key while querying `GetAsyncKeyState` for complementary modifiers.

When the translate popover is visible (`TRANSLATE_VISIBLE`), keys like `Escape` and `Enter` are intercepted and swallowed (`return 1` in the hook procedure) to prevent leaking newlines or escape codes into background applications.

Sources: `[src-tauri/src/hotkey/hook.rs:128-169]`, `[src-tauri/tests/hotkey_tests.rs:1-112]()`

---

## Architecture & Data Flow Diagrams

### Natural Language Space to Code Entity Space: Hotkey Interception Flow

```mermaid
graph TD
    UserAction["User Presses Physical Key or Combo"] --> LowLevelHook["WH_KEYBOARD_LL / WH_MOUSE_LL Hook in hook.rs"]
    LowLevelHook --> MatchCheck["KeyBinding::matches_press / matches_release in types.rs"]
    MatchCheck --> ModeBranch{"Determine Action Type"}
    
    ModeBranch -->|SttPushToTalk| SttLogic["handle_stt_input_event in hook.rs"]
    ModeBranch -->|SttToggle| SttLogic
    ModeBranch -->|Translate| TranslateLogic["handle_translate_input_event & translate_swallow_decide"]

    SttsPost["PostThreadMessageW(WM_HOTKEY_EVENT)"] --> RxLoop["Receiver Channel Fan-Out"]
    TranslateLogic --> RxLoop
    
    RxLoop --> ActionDispatch["Trigger Transcription Pipeline or Translate Overlay"]

    sub5["Code Entities"]
    click LowLevelHook href "https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/hotkey/hook.rs" "hook.rs"
    click MatchCheck href "https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/hotkey/types.rs" "types.rs"
    click SttLogic href "https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/hotkey/hook.rs" "hook.rs"
    click TranslateLogic href "https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/hotkey/hook.rs" "hook.rs"
```

Sources: `[src-tauri/src/hotkey/types.rs:1-175]`, `[src-tauri/src/hotkey/hook.rs:1-169]()`

### State Transition & Event Dispatch Flow

```mermaid
graph TD
    Idle["Idle State (IS_HELD = false)"] -->|KeyDown + Match| PressedState["Active State (IS_HELD = true)"]
    PressedState -->|Post Pressed Event| SttStart["Start Audio Capture Pipeline"]
    PressedState -->|KeyUp + Match| ReleasedState["Idle State (IS_HELD = false)"]
    ReleasedState -->|Post Released Event| SttStop["Stop Audio Capture & Transcribe"]

    ToggleIdle["Toggle Mode: Off"] -->|KeyDown + Match| ToggleOn["Toggle Mode: On"]
    ToggleOn -->|Post Pressed Event| StartStream["Start Transcription Stream"]
    ToggleOn -->|KeyDown + Match| ToggleOff["Toggle Mode: Off"]
    ToggleOff -->|Post Released Event| StopStream["Stop Transcription Stream"]

    sub6["Code Entities"]
    click Idle href "https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/hotkey/hook.rs" "hook.rs"
    click PressedState href "https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/hotkey/hook.rs" "hook.rs"
    click ReleasedState href "https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/hotkey/hook.rs" "hook.rs"
```

Sources: `[src-tauri/src/hotkey/hook.rs:75-127]()`

---

## Verification and Testing Examples

The subsystem includes standalone verification scripts and regression tests that validate single-key matching, combination matching, state preservation on config autosave, and popover key handling.

- **`verify_hotkey.rs`**: Exercises 13 test cases covering single keys (`F2`, `Space`, Right/Left Alt, Ctrl, Shift, CapsLock), mouse buttons (`Mouse 4`, `Mouse 5`), modifier combinations, and `should_reset_hotkey_state` logic.
- **`hotkey_tests.rs`**: Integration regression tests verifying multi-binding registry serialization, non-swallowing of STT keys against translate bindings, main-key combo swallowing, and single-fire release guarantees.
- **`translate_overlay_key_probe.rs`**: Standalone runtime proof validating `translate_overlay_key_decide` for `Escape` hiding, `Enter` copying, and key repeat swallowing.

Sources: `[src-tauri/examples/verify_hotkey.rs:1-181]`, `[src-tauri/tests/hotkey_tests.rs:1-113]`, `[src-tauri/examples/translate_overlay_key_probe.rs:1-56]()`

---
