# Glossary

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src-tauri/examples/verify_hotkey.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/examples/verify_hotkey.rs)
- [src-tauri/examples/verify_provider_auth.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/examples/verify_provider_auth.rs)
- [src-tauri/src/ai/groq.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/ai/groq.rs)
- [src-tauri/src/ai/openrouter.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/ai/openrouter.rs)
- [src-tauri/src/ai/provider.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/ai/provider.rs)
- [src-tauri/src/hotkey/hook.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/hotkey/hook.rs)
- [src-tauri/src/hotkey/types.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/hotkey/types.rs)
- [src-tauri/src/lib.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/lib.rs)
- [src/components/TranslateOverlay.tsx](https://github.com/hvantoan/vt-voice/blob/main/src/components/TranslateOverlay.tsx)
- [src/components/settings/AudioTab.tsx](https://github.com/hvantoan/vt-voice/blob/main/src/components/settings/AudioTab.tsx)
- [src/locales/en.json](https://github.com/hvantoan/vt-voice/blob/main/src/locales/en.json)
- [src/locales/vi.json](https://github.com/hvantoan/vt-voice/blob/main/src/locales/vi.json)

</details>



## Purpose and Scope
This section serves as the comprehensive technical glossary for `vt-voice`, documenting key architectural concepts, data structures, Windows Win32 integration patterns, and AI pipeline terminology. Each entry defines the term's functional role, how it operates within the Rust backend (`src-tauri/src/`) or React frontend (`src/`), and cites the primary files and line ranges implementing the behavior.

Sources: `[src-tauri/src/lib.rs:1-32]`, `[src/locales/en.json:1-158]`

---

## Core System Terms & Data Structures

### AppConfig
The central configuration structure holding user preferences, hotkey bindings, selected audio devices, API provider settings, and feature profiles. It is persisted to disk and synchronized across the Tauri backend and React frontend.
- **Implementation**: Defined and loaded via storage utilities (`[src-tauri/src/lib.rs:21-21]`, `[src-tauri/src/lib.rs:103-133]()`).

Sources: `[src-tauri/src/lib.rs:21-133]`

### HistoryItem
A data record representing a completed voice-to-text transcription event, including raw audio stats, transcription timestamps, and final polished text. Stored in memory via `AppState` and persisted locally.
- **Implementation**: Managed inside `AppState` (`[src-tauri/src/lib.rs:31-31]`, `[src-tauri/src/lib.rs:35-63]()`).

Sources: `[src-tauri/src/lib.rs:31-63]`

---

## Hotkey & Interaction Terms

### PTT (Push-to-Talk)
A hotkey operating mode where speech recording initiates immediately when the user depresses the designated key combination and terminates instantly upon key release, triggering the AI transcription and polish pipeline.
- **Implementation**: Handled in `HotkeyMode::PushToTalk` (`[src-tauri/src/hotkey/types.rs:5-9]`, `[src-tauri/src/hotkey/hook.rs:91-106]()`).

Sources: `[src-tauri/src/hotkey/types.rs:5-9]`, `[src-tauri/src/hotkey/hook.rs:91-106]`

### Toggle
An alternative hotkey mode where pressing the activation shortcut once starts recording, and pressing it a second time stops recording and initiates the processing pipeline.
- **Implementation**: Handled in `HotkeyMode::Toggle` (`[src-tauri/src/hotkey/types.rs:5-9]`, `[src-tauri/src/hotkey/hook.rs:107-126]()`).

Sources: `[src-tauri/src/hotkey/types.rs:5-9]`, `[src-tauri/src/hotkey/hook.rs:107-126]`

### Swallowing (Key Swallowing)
The low-level hook mechanism where the Windows keyboard hook (`WH_KEYBOARD_LL`) intercepts a key event and returns a non-zero result via `CallNextHookEx`, preventing the active foreground application from receiving the keystroke (e.g., stopping the translation popover's `Enter` or `Esc` keys from leaking into a text editor).
- **Implementation**: Evaluated in `handle_translate_input_event` (`[src-tauri/src/hotkey/hook.rs:129-169]()`).

Sources: `[src-tauri/src/hotkey/hook.rs:129-169]`

---

## Audio & Processing Terms

### VAD (Voice Activity Detection) Timeout
A silence duration threshold (in milliseconds) used in Toggle mode or auxiliary audio capture streams to automatically finalize recording when user speech ceases.
- **Implementation**: Configurable via `AudioTab` (`[src/components/settings/AudioTab.tsx:25-35]`, `[src/locales/en.json:92-95]()`).

Sources: `[src/components/settings/AudioTab.tsx:25-35]`, `[src/locales/en.json:92-95]`

### Pure STT
A performance optimization mode that bypasses the Large Language Model (LLM) grammar polishing step. Transcribed audio is converted directly into text and injected at the cursor in under 300ms.
- **Implementation**: Configured in UI settings (`[src/locales/en.json:142-143]()`).

Sources: `[src/locales/en.json:142-143]`

---

## Security & Privacy Terms

### DPAPI / Keyring Vault
The operating system's native secure credential storage facility (Windows Credential Manager / DPAPI) used to encrypt and store third-party API keys (Groq, OpenRouter, Custom endpoints) securely on disk without plain-text exposure.
- **Implementation**: Exposed via Tauri commands (`[src-tauri/src/lib.rs:141-185]`, `[src/locales/en.json:120-128]()`).

Sources: `[src-tauri/src/lib.rs:141-185]`, `[src/locales/en.json:120-128]`

### Zero-PII Logging
A strict logging invariant enforced across the Rust backend where user voice transcriptions, prompt content, raw audio buffers, and API keys are systematically excluded from log outputs. Only sanitized error kinds, duration metrics, and redacted base URLs are recorded.
- **Implementation**: Sanitization guards in `error_kind` and `sanitize_base_url_for_log` (`[src-tauri/src/ai/provider.rs:12-71]`, `[src-tauri/src/ai/openrouter.rs:21-29]()`).

Sources: `[src-tauri/src/ai/provider.rs:12-71]`, `[src-tauri/src/ai/openrouter.rs:21-29]`

---

## UI & Window Management Terms

### Feature Profile
A configuration grouping that associates specific AI models and prompt configurations with distinct workflows (e.g., separate settings profiles for STT transcription, grammar polishing, and translation).
- **Implementation**: Migrated and validated in `save_app_config` (`[src-tauri/src/lib.rs:113-120]()`).

Sources: `[src-tauri/src/lib.rs:113-120]`

### Allowlisted Models
An explicit catalog of validated AI models permitted for selection within the provider configuration dialogs, ensuring compatibility with expected response schemas.
- **Implementation**: Managed in settings models UI (`[src/locales/en.json:140-141]()`).

Sources: `[src/locales/en.json:140-141]`

### Translate Overlay
A dedicated secondary Tauri window that appears near selected text or via shortcut to display instant translations, language detection chips, and copy actions.
- **Implementation**: Event listeners and UI controllers in `TranslateOverlay.tsx` (`[src/components/TranslateOverlay.tsx:1-31]`, `[src/components/TranslateOverlay.tsx:113-156]()`).

Sources: `[src/components/TranslateOverlay.tsx:1-31]`, `[src/components/TranslateOverlay.tsx:113-156]`

### Non-Activating Window
A Win32 window style configuration (`WS_EX_NOACTIVATE`) applied to overlay windows so they render on top of active applications without stealing keyboard focus from the user's current editor.
- **Implementation**: Controlled via daemon window controllers (`[src-tauri/src/lib.rs:188-192]()`).

Sources: `[src-tauri/src/lib.rs:188-192]`

---

## Architecture-to-Code Mapping Diagrams

To bridge natural language concepts to concrete codebase entities, the following diagrams associate system subsystems with their defining Rust and TypeScript modules.

### Diagram: Hotkey Subsystem Entity Flow
```mermaid
graph TD
    User["User Keypress"] --> WinHook["WH_KEYBOARD_LL hook\n[src-tauri/src/hotkey/hook.rs]"]
    WinHook --> ModeEval{"Mode Evaluation\n[src-tauri/src/hotkey/types.rs]"}
    ModeEval -->|PushToTalk| PTT["IS_HELD Atomic\n[src-tauri/src/hotkey/hook.rs]"]
    ModeEval -->|Toggle| TGL["IS_TOGGLED_ON Atomic\n[src-tauri/src/hotkey/hook.rs]"]
    PTT --> ThreadMsg["PostThreadMessageW\n[src-tauri/src/hotkey/hook.rs]"]
    TGL --> ThreadMsg
    ThreadMsg --> HotkeyMgr["HotkeyManager Dispatch\n[src-tauri/src/lib.rs]"]
```
Sources: `[src-tauri/src/hotkey/hook.rs:1-127]`, `[src-tauri/src/hotkey/types.rs:1-152]`, `[src-tauri/src/lib.rs:121-125]`

### Diagram: AI Pipeline & Zero-PII Log Sanitization
```mermaid
graph TD
    Request["AI API Call\n[src-tauri/src/ai/provider.rs]"] --> ResultCheck{Outcome}
    ResultCheck -->|Success| SuccessLog["log::info!(duration_ms, text_len)\n[src-tauri/src/ai/provider.rs]"]
    ResultCheck -->|Error| ErrKind["error_kind(e)\n[src-tauri/src/ai/provider.rs]"]
    ErrKind --> Sanitize["sanitize_base_url_for_log()\n[src-tauri/src/ai/provider.rs]"]
    Sanitize --> SafeLog["log::error!(error_kind, sanitized_url)\n[src-tauri/src/ai/provider.rs]"]
    SafeLog --> Note["Zero PII Guarantee:\nNo keys or transcripts logged"]
```
Sources: `[src-tauri/src/ai/provider.rs:12-191]`, `[src-tauri/src/ai/openrouter.rs:21-29]`

---

## Summary Table of Key Entities

| Term | Domain | Primary Code Symbol / File | Role |
| :--- | :--- | :--- | :--- |
| **AppConfig** | Storage | `[src-tauri/src/lib.rs:21-30]()` | Global state configuration container |
| **HistoryItem** | Storage | `[src-tauri/src/lib.rs:31-31]()` | Transcription audit log entry |
| **PushToTalk / Toggle** | Hotkey | `[src-tauri/src/hotkey/types.rs:3-9]()` | Speech recording trigger behaviors |
| **Swallowing** | Hotkey | `[src-tauri/src/hotkey/hook.rs:129-151]()` | Win32 low-level key interception |
| **DPAPI Keyring** | Security | `[src-tauri/src/lib.rs:141-185]()` | Secure OS-level credential vault |
| **Zero-PII Logging** | Logging | `[src-tauri/src/ai/provider.rs:12-38]()` | Sanitized logging guardrails |
| **TranslateOverlay** | Frontend | `[src/components/TranslateOverlay.tsx:63-63]()` | Floating translation React component |

Sources: `[src-tauri/src/lib.rs:21-185]`, `[src-tauri/src/hotkey/types.rs:3-9]`, `[src-tauri/src/hotkey/hook.rs:129-151]`, `[src-tauri/src/ai/provider.rs:12-38]`, `[src/components/TranslateOverlay.tsx:63-63]`
