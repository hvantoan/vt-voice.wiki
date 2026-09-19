# Text Injection & Selection Capture

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src-tauri/src/daemon/mod.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/daemon/mod.rs)
- [src-tauri/src/hotkey/mod.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/hotkey/mod.rs)
- [src-tauri/src/injection/mod.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/injection/mod.rs)
- [src-tauri/src/injection/selection.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/injection/selection.rs)
- [src-tauri/tests/selection_tests.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/tests/selection_tests.rs)

</details>



## Purpose & Scope

The text injection and selection capture subsystem handles two-way interaction with the active foreground Windows application:
1. **Text Injection**: Inserting transcribed or processed text at the current text cursor location (`inject_text_at_cursor`) [src-tauri/src/injection/mod.rs:6]().
2. **Selection Capture**: Automatically capturing highlighted or selected text from the foreground application to feed translation or AI processing pipelines (`capture_selected_text`) [src-tauri/src/injection/selection.rs:94-98]().

This module incorporates safety checks for Windows User Interface Privilege Isolation (UIPI) via `is_foreground_elevated()` [src-tauri/src/injection/selection.rs:97-99]() and robust clipboard management to prevent data loss (e.g., preserving non-text clipboard items like images or files) [src-tauri/src/injection/selection.rs:81-86]().

Sources: `[src-tauri/src/injection/mod.rs:1-8]`, `[src-tauri/src/injection/selection.rs:81-99]`

---

## Clipboard Guard & Management

When interacting with the clipboard to capture selected text or inject via clipboard-paste fallback, the application must ensure that existing user data (such as an image or file copied to the clipboard) is not wiped out or corrupted.

The pure helper `should_restore` determines whether an original clipboard state should be restored after a snapshot capture [src-tauri/src/injection/selection.rs:81-86](). If the original clipboard contained text (`Some`), it is restored [src-tauri/src/injection/selection.rs:122-126](). If it was `None` (non-text payload such as an image, file, or HTML-only block), restoration is skipped to prevent calling `EmptyClipboard` and destroying the user's data [src-tauri/tests/selection_tests.rs:15-20]().

```rust
// Example decision logic unit-tested in tests/selection_tests.rs
pub fn should_restore(original_clip: &Option<Vec<u16>>) -> bool {
    original_clip.is_some()
}
```

Sources: `[src-tauri/src/injection/selection.rs:81-86]`, `[src-tauri/tests/selection_tests.rs:1-21]`

---

## Selection Capture Flow

Selection capture triggers when the user invokes a shortcut (such as a translation hotkey over selected text). The function `capture_selected_text` coordinates a sequence of low-level Win32 inputs and clipboard monitoring [src-tauri/src/injection/selection.rs:94-138]().

```mermaid
graph TD
    Start["User Triggers Selection Capture"] --> CheckElevated{is_foreground_elevated}
    CheckElevated -- "Yes" --> RetElevated["Return SelectionResult::TargetElevated"]
    CheckElevated -- "No" --> Snapshot["clipboard.snapshot_text and GetClipboardSequenceNumber"]
    Snapshot --> Synth["synthesize_ctrl_c"]
    Synth --> Poll["Poll GetClipboardSequenceNumber with 120ms timeout"]
    Poll --> Changed{Sequence Changed?}
    Changed -- "No / Timeout" --> RetEmpty["Return SelectionResult::EmptySelection"]
    Changed -- "Yes" --> ReadNew["clipboard.snapshot_text new text"]
    ReadNew --> RestoreCheck{should_restore original_clip}
    RestoreCheck -- "True" --> DoRestore["clipboard.restore_text"]
    RestoreCheck -- "False" --> SkipRestore["Skip Restore to Protect Media"]
    DoRestore --> ParseText["String::from_utf16_lossy and trim"]
    SkipRestore --> ParseText
    ParseText --> CheckEmpty{Text Empty?}
    CheckEmpty -- "Yes" --> RetEmpty2["Return SelectionResult::EmptySelection"]
    CheckEmpty -- "No" --> RetCaptured["Return SelectionResult::Captured { text }"]

    classDef default fill:#f9f9f9,stroke:#333,stroke-width:1px;
```
*Figure 1: Natural Language to Code Entity Space mapping for `capture_selected_text`.*

### Key Functions and Error Handling
* `capture_selected_text(clipboard: Arc<ClipboardManager>)`: Asynchronous routine executing the capture workflow [src-tauri/src/injection/selection.rs:94-98]().
* `synthesize_ctrl_c()`: Clears active modifiers (`VK_CONTROL`, `VK_MENU`, `VK_SHIFT`) to prevent stuck keys, then dispatches `VK_CONTROL` + `VK_C` using `SendInput` [src-tauri/src/injection/selection.rs:47-79]().
* `SelectionResult`: Enumeration representing outcomes including `Captured { text }`, `TargetElevated`, and `EmptySelection` [src-tauri/src/injection/selection.rs:13-21]().
* `SelectionError`: Encapsulates errors from `ClipboardError` or `SendInputFailed` [src-tauri/src/injection/selection.rs:23-29]().

Sources: `[src-tauri/src/injection/selection.rs:1-139]`

---

## Text Injection & Cursor Paste

Once transcription or translation generation finishes, `vt-voice` inserts the final string into the active window. 

```mermaid
graph TD
    Start["Transcription Ready"] --> CheckElevated["is_foreground_elevated check"]
    CheckElevated --> SetClip["Populate Clipboard with UTF-16 Text"]
    SetClip --> SynthV["synthesize_ctrl_v via SendInput"]
    SynthV --> TargetApp["Foreground Application Receives Paste Event"]
    TargetApp --> Cleanup["Restore Previous Clipboard State if Needed"]

    classDef default fill:#f9f9f9,stroke:#333,stroke-width:1px;
```
*Figure 2: Natural Language to Code Entity Space mapping for text injection (`inject_text_at_cursor` & `synthesize_ctrl_v`).*

### Injection Implementation Details
* `inject_text_at_cursor`: Main entry point for inserting generated strings at the current caret position [src-tauri/src/injection/mod.rs:6]().
* `synthesize_ctrl_v`: Programmatically fires the `Ctrl+V` keyboard shortcut using Windows `SendInput` APIs after loading the payload into the clipboard manager [src-tauri/src/injection/mod.rs:6]().
* `is_foreground_elevated`: Evaluates whether the target window runs at a higher integrity level (such as Administrator privileges), which blocks low-to-high process injection via UIPI rules [src-tauri/src/injection/mod.rs:6]().

Sources: `[src-tauri/src/injection/mod.rs:1-8]`, `[src-tauri/src/injection/selection.rs:97-99]`

---
