# Rust Backend Core

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src-tauri/src/daemon/mod.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/daemon/mod.rs)
- [src-tauri/src/hotkey/mod.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/hotkey/mod.rs)
- [src-tauri/src/injection/mod.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/injection/mod.rs)
- [src-tauri/src/lib.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/lib.rs)

</details>



## Purpose and Scope
This page provides a high-level overview of the Rust backend core located in `src-tauri/src`. The backend serves as the orchestration layer for `vt-voice`, managing native hooks, audio capture, AI provider requests, background daemons, system trays, text injection, and persistent configuration. 

For deep technical implementations, refer to the child subsystem pages linked below.

---

## Module Layout & Architecture
The entry point of the Tauri application binds all backend subsystems together [src-tauri/src/lib.rs:1-6](). The Rust codebase is organized into six core modules:
- `ai`: AI client dispatch, STT/grammar polish providers, and translation engine.
- `audio`: `cpal`-based input device enumeration, ring buffering, and voice activity detection (VAD).
- `daemon`: Overlay window controllers, win32 window styles, and system tray management.
- `hotkey`: Low-level Windows keyboard/mouse hooks and shortcut swallowing logic.
- `injection`: Text injection at cursor position and clipboard utilities.
- `storage`: Persistence for `AppConfig`, transcription history, and secure API key vaults.

```mermaid
graph TD
    subgraph NaturalLanguageSpace ["Natural Language Space"]
        A["AI Engine & Providers"]
        B["Audio Recorder"]
        C["UI Daemons & Tray"]
        D["Hotkey Hooks"]
        E["Text Injection"]
        F["Config & Storage"]
    end

    subgraph CodeEntitySpace ["Code Entity Space"]
        MOD_AI["pub mod ai\n[src-tauri/src/lib.rs:1]()"]
        MOD_AUDIO["pub mod audio\n[src-tauri/src/lib.rs:2]()"]
        MOD_DAEMON["pub mod daemon\n[src-tauri/src/lib.rs:3]()"]
        MOD_HOTKEY["pub mod hotkey\n[src-tauri/src/lib.rs:4]()"]
        MOD_INJECTION["pub mod injection\n[src-tauri/src/lib.rs:5]()"]
        MOD_STORAGE["pub mod storage\n[src-tauri/src/lib.rs:6]()"]
    end

    A --> MOD_AI
    B --> MOD_AUDIO
    C --> MOD_DAEMON
    D --> MOD_HOTKEY
    E --> MOD_INJECTION
    F --> MOD_STORAGE
```
*Sources: [src-tauri/src/lib.rs:1-6]*

---

## AppState & Tauri Command Surface
The global application state is encapsulated in `AppState`, which manages thread-safe references (`Arc` and `parking_lot::Mutex`) to core managers, HTTP clients, and configuration [src-tauri/src/lib.rs:23-32](). The backend exposes a rich Tauri command surface to bridge the React frontend with native system capabilities.

```mermaid
graph TD
    subgraph Frontend["Frontend React Layer"]
        CMD_REQ["Tauri Command Invocation"]
    end

    subgraph BackendState ["AppState [src-tauri/src/lib.rs:23-32]"]
        CFG["config: Arc<Mutex<AppConfig>>"]
        REC["audio_recorder: Arc<Mutex<AudioRecorder>>"]
        HOT["hotkey_manager: Arc<Mutex<HotkeyManager>>"]
        HIS["history: Arc<Mutex<Vec<HistoryItem>>>"]
    end

    subgraph Handlers ["Tauri Commands"]
        H1["save_app_config()\n[src-tauri/src/lib.rs:108-133]()"]
        H2["start_test_mic()\n[src-tauri/src/lib.rs:88-93]()"]
        H3["get_transcription_history()\n[src-tauri/src/lib.rs:35-37]()"]
    end

    CMD_REQ --> H1
    CMD_REQ --> H2
    CMD_REQ --> H3

    H1 --> CFG
    H2 --> REC
    H3 --> HIS
```
*Sources: [src-tauri/src/lib.rs:23-133]*

---

## Subsystem Pages

For specific subsystem implementation details, consult the child pages:
- **[Hotkey Hook Subsystem](Hotkey-Hook-Subsystem)** — Low-level Windows keyboard/mouse hooks, KeyBinding/HotkeyMode types, push-to-talk vs toggle, translate trigger, swallowing logic, tests and verify examples.
- **[Audio Capture Pipeline](Audio-Capture-Pipeline)** — cpal capture, ring buffer, resampling, WAV encoding, VAD timeout, mic test streams and device enumeration.
- **[AI Provider Layer](AI-Provider-Layer)** — Overview of src-tauri/src/ai: client, provider dispatch, errors, catalog; links to STT/polish and translation pages.
- **[Daemon, Overlays & Tray](Daemon-Overlays-and-Tray)** — Overlay pill controller, translate overlay window, win32 non-activating window styles, system tray and locale updates.
- **[Text Injection & Selection Capture](Text-Injection-and-Selection-Capture)** — Injecting transcribed text at the cursor, clipboard manager, capturing selected text for translate.
- **[Storage, Config & Secrets](Storage-Config-and-Secrets)** — AppConfig persistence, transcription history store, providers/models store, keyring/DPAPI API key vault.

---
