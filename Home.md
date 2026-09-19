# Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CHANGELOG.md](https://github.com/hvantoan/vt-voice/blob/main/CHANGELOG.md)
- [package.json](https://github.com/hvantoan/vt-voice/blob/main/package.json)
- [src-tauri/Cargo.lock](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/Cargo.lock)
- [src-tauri/Cargo.toml](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/Cargo.toml)
- [src-tauri/capabilities/default.json](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/capabilities/default.json)
- [src-tauri/src/lib.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/lib.rs)
- [src-tauri/tauri.conf.json](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/tauri.conf.json)

</details>



## Purpose and Scope

**vt-voice** is a high-performance Windows desktop voice-to-text and translation utility built with Tauri v2 [`src-tauri/tauri.conf.json:3-5`] and React 19 [`package.json:35-35`]. It bridges voice input and multi-provider AI text processing by capturing global hotkeys [`src-tauri/src/lib.rs:16-19`], recording audio streams via `cpal` [`src-tauri/src/lib.rs:14`], communicating through a Rust backend command surface [`src-tauri/src/lib.rs:34-194`], and rendering native-feeling overlays and a comprehensive settings suite. 

This page serves as a high-level architectural entry point. Detailed technical breakdowns are delegated to the child pages:
- [Getting Started & Build Setup](Getting-Started-and-Build-Setup)
- [Repository Layout & Project Docs](Repository-Layout-and-Project-Docs)

Sources: `src-tauri/tauri.conf.json:3-5`, `package.json:35-35`, `src-tauri/src/lib.rs:14-19`, `src-tauri/src/lib.rs:34-194`

---

## High-Level Architecture

The application adopts a hybrid architecture separating high-frequency system hooks and audio/AI network operations in a Rust core from a reactive user interface built in TypeScript and React. Tauri v2 coordinates IPC messaging between the web view and the `vt_voice_lib` crate [`src-tauri/Cargo.toml:14`].

### System Architecture Overview

```mermaid
graph TD
    UI["ReactFrontend (package.json)"] -->|"TauriIPCCommands"| Lib["RustLibCore (src-tauri/src/lib.rs)"]
    Lib -->|"StateManagement"| State["AppStateStruct (src-tauri/src/lib.rs:23-32)"]
    Lib -->|"AudioCapture"| Audio["AudioRecorder (src-tauri/src/audio)"]
    Lib -->|"LowLevelHooks"| Hotkey["HotkeyManager (src-tauri/src/hotkey)"]
    Lib -->|"AIProviders"| Ai["AiHttpClient (src-tauri/src/ai)"]
    Lib -->|"TextInjection"| Injection["ClipboardManager (src-tauri/src/injection)"]
    Lib -->|"PersistentStorage"| Storage["AppConfigAndHistory (src-tauri/src/storage)"]
```

Sources: `package.json:35-35`, `src-tauri/src/lib.rs:23-32`, `src-tauri/Cargo.toml:14`

---

## Window Topology & Core Subsystems

`vt-voice` manages three distinct window entities declared within the Tauri configuration manifest, operating under unified capability profiles [`src-tauri/capabilities/default.json:5-18`]. 

### Window Layout and Capability Mapping

```mermaid
graph TD
    Config["TauriConfigManifest (src-tauri/tauri.conf.json)"] --> WinMain["SettingsWindow (main)"]
    Config --> WinOverlay["PillOverlay (overlay)"]
    Config --> WinTranslate["TranslateOverlay (translate-overlay)"]
    Caps["CapabilitiesPolicy (src-tauri/capabilities/default.json)"] --> WinMain
    Caps --> WinOverlay
    Caps --> WinTranslate
```

The application leverages several foundational subsystems managed by `AppState` [`src-tauri/src/lib.rs:23-32`]:
- **Hotkey Hook Subsystem**: Low-level Windows hook listeners handling push-to-talk, toggle, and translation triggers.
- **Audio Capture Pipeline**: WASAPI/cpal streaming, ring buffers, sample rate conversion, and Voice Activity Detection (VAD).
- **AI Provider Layer**: Multi-provider client dispatch supporting STT, grammar polish, and translation engines (Groq, OpenRouter, custom OpenAI-compatible endpoints, and Google Translate RPC).
- **Daemon, Overlays & Tray**: Non-activating Win32 pill and translation overlays synchronized with system tray actions and locale updates.
- **Text Selection & Injection**: Clipboard management and active cursor text pasting.
- **Storage & Secret Management**: Encrypted credential storage via Windows DPAPI/keyring and JSON serialization for app configuration and transcription history.

Sources: `src-tauri/tauri.conf.json:13-54`, `src-tauri/capabilities/default.json:5-18`, `src-tauri/src/lib.rs:23-32`

---

## Child Pages & Further Reading

For deep technical specifications, implementation guides, and file maps, refer to the child sections:
- **1.1 Getting Started & Build Setup**: Bun scripts, Vite config, Tauri dev/build workflows, and security capabilities [`src-tauri/capabilities/default.json:1-19`].
- **1.2 Repository Layout & Project Docs**: Directory tree map for `src/`, `src-tauri/`, `docs/`, `.omp/` skills, and `AGENTS.md` conventions.

Sources: `src-tauri/capabilities/default.json:1-19`

---
