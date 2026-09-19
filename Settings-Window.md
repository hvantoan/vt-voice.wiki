# Settings Window

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [image.png](https://github.com/hvantoan/vt-voice/blob/main/image.png)
- [plans/journals/2026-09-04-settings-ui-migration-to-shadcn-ui.md](https://github.com/hvantoan/vt-voice/blob/main/plans/journals/2026-09-04-settings-ui-migration-to-shadcn-ui.md)
- [src/components/settings/SettingsLayout.tsx](https://github.com/hvantoan/vt-voice/blob/main/src/components/settings/SettingsLayout.tsx)

</details>



## Purpose and Scope

The Settings Window serves as the primary configuration and management interface for `vt-voice`. Built as a dedicated Tauri window using React 19, Vite, Tailwind CSS, and shadcn/ui primitives, it manages global application preferences, audio capture devices, global hotkeys, AI provider credentials, model allowlists, and transcription history. 

This page provides a high-level overview of the `SettingsLayout` shell, configuration synchronization, debounced auto-saving, tab navigation, and custom window controls. For granular implementation details on specific tabs, refer to the child pages:
- [General, Audio & Hotkey Tabs](General-Audio-and-Hotkey-Tabs)
- [Providers & Models Management](Providers-and-Models-Management)
- [History Tab](History-Tab)

Sources: [src/components/settings/SettingsLayout.tsx:1-53]()

---

## SettingsLayout Shell & Custom Titlebar

The root component for the window is `SettingsLayout`, which coordinates layout composition, tab state, and window-level IPC listeners. Because Tauri windows can be configured with transparent or custom decorations, `SettingsLayout` implements a custom draggable titlebar integrated with window control actions (minimize, maximize, and close) utilizing Tauri's window utilities (`getCurrentWindow`).

```mermaid
graph TD
    A["Settings Window Initialization"] --> B["getCurrentWindow src-tauri"]
    B --> C["SettingsLayout Shell src/components/settings/SettingsLayout.tsx"]
    C --> D["Custom Titlebar Controls"]
    D --> E["Minimize Window"]
    D --> F["Maximize Window"]
    D --> G["Close Window"]
```
*Figure 1: Architecture mapping between the window manager and the `SettingsLayout` component.*

Sources: [src/components/settings/SettingsLayout.tsx:1-33](), [src/components/settings/SettingsLayout.tsx:119-212]()

---

## AppConfig Synchronization & Auto-save

Application state is governed by the `AppConfig` interface, which encapsulates hotkey modes, key bindings, active audio devices, autostart flags, active AI providers, model selections, custom system prompts, vocabulary lists, and VAD timeouts.

```mermaid
graph TD
    A["User Input Component"] -->|State Change| B["hasConfigChanges src/components/settings/SettingsLayout.tsx:77-117"]
    B -->|Modified| C["saveConfigPatch src/components/settings/SettingsLayout.tsx:193-212"]
    C -->|Debounce Timer| D["Tauri IPC invoke save_config"]
    D --> E["Rust Backend Config Store"]
```
*Diagram 2: AppConfig synchronization and debounced auto-save flow.*

To prevent redundant IPC traffic, changes are evaluated via `hasConfigChanges`, which performs shallow and deep equality checks on complex fields such as `KeyBinding` objects and custom vocabulary arrays. Once validated, updates are debounced and dispatched to the Rust backend.

Sources: [src/components/settings/SettingsLayout.tsx:34-117](), [src/components/settings/SettingsLayout.tsx:193-212]()

---

## Tab Navigation Architecture

The settings window organizes its features into five core tabs using shadcn `Tabs` primitives:
1. **General**: Application startup preferences, locale settings, and log management.
2. **Audio**: Audio input device selection, microphone level meters, and Voice Activity Detection (VAD) sliders.
3. **Models**: Feature profile assignments (STT, grammar polish, translation) and model allowlists.
4. **Providers**: API key vault management and custom OpenAI-compatible endpoint configurations.
5. **History**: Transcription history logs with search, export, and clearing capabilities.

The active tab is tracked via the `TabId` union type (`"general" | "audio" | "models" | "providers" | "history"`), synchronizing view rendering with user selections.

Sources: [src/components/settings/SettingsLayout.tsx:26-32](), [src/components/settings/SettingsLayout.tsx:119-125]()

---

## Child Pages Overview

For further details on specific subsections of the settings interface, consult the respective child documentation:
- **[General, Audio & Hotkey Tabs](General-Audio-and-Hotkey-Tabs)**: Covers `GeneralTab`, `HotkeyRecorder` configuration, audio device enumeration, and VAD parameter adjustment.
- **[Providers & Models Management](Providers-and-Models-Management)**: Covers `ProviderManager`, `ProviderDialog`, `FeatureBindingCard`, and allowlisted model profiles.
- **[History Tab](History-Tab)**: Covers transcription record persistence, event-driven updates, filtering, and export tools.

Sources: [src/components/settings/SettingsLayout.tsx:19-25]()

---
