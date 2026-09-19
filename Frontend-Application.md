# Frontend Application

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/App.tsx](https://github.com/hvantoan/vt-voice/blob/main/src/App.tsx)
- [src/components/OverlayPill.tsx](https://github.com/hvantoan/vt-voice/blob/main/src/components/OverlayPill.tsx)
- [src/components/settings/ModelsTab.tsx](https://github.com/hvantoan/vt-voice/blob/main/src/components/settings/ModelsTab.tsx)
- [src/components/settings/ProvidersTab.tsx](https://github.com/hvantoan/vt-voice/blob/main/src/components/settings/ProvidersTab.tsx)
- [src/components/settings/providers/ModelAllowlistModal.tsx](https://github.com/hvantoan/vt-voice/blob/main/src/components/settings/providers/ModelAllowlistModal.tsx)
- [src/index.css](https://github.com/hvantoan/vt-voice/blob/main/src/index.css)
- [src/main.tsx](https://github.com/hvantoan/vt-voice/blob/main/src/main.tsx)
- [tailwind.config.js](https://github.com/hvantoan/vt-voice/blob/main/tailwind.config.js)

</details>



## Purpose and Scope
This page provides a high-level overview of the React 19 + Vite frontend application layer for `vt-voice`. The UI is built using a multi-window Tauri v2 architecture, a Tailwind CSS styling stack with Windows 11 Fluent Acrylic effects, a shadcn/Radix UI component library, and a comprehensive internationalization (i18n) provider.

This is a **PARENT** page. Detailed implementation specifics for sub-components, configuration tabs, and layout primitives are documented in its child pages:
- [Settings Window](Settings-Window)
- [Overlay Windows (Pill & Translate)](Overlay-Windows-Pill-and-Translate)
- [UI Component Library & Design System](UI-Component-Library-and-Design-System)
- [Internationalization (i18n)](Internationalization-i18n)

---

## Architecture & Entry Points

The React application initializes via `src/main.tsx`, which mounts the root React tree inside `React.StrictMode` [src/main.tsx:8-15](). It wraps the application in the `I18nProvider` for localization and includes global toast notifications via `<Toaster />` [src/main.tsx:5-13]().

Routing between the distinct desktop windows is handled centrally in `src/App.tsx`. By querying the current Tauri webview window label via `getCurrentWebviewWindow()`, `App` dynamically renders either the recording overlay pill, the translation overlay, or the main settings window shell [src/App.tsx:7-29]().

```mermaid
graph TD
  A["Window Launch Event"] --> B["src/main.tsx"]
  B --> C["src/App.tsx"]
  C -->|"windowLabel === 'overlay'"| D["src/components/OverlayPill.tsx"]
  C -->|"windowLabel === 'translate-overlay'"| E["src/components/TranslateOverlay.tsx"]
  C -->|"windowLabel === 'main'"| F["src/components/settings/SettingsLayout.tsx"]
```
*Sources: [src/App.tsx:1-31](), [src/main.tsx:1-15]()*

---

## The Three Windows

`vt-voice` operates across three distinct Tauri webview windows, each serving a specialized role:

1. **Main Settings Window (`main`)**: The primary configuration interface (`SettingsLayout`), housing tabs for general preferences, audio devices, hotkeys, AI providers, allowlisted models (`ModelAllowlistModal`, `ModelsTab`), feature bindings (`FeatureBindingCard`), and transcription history. For details, see [Settings Window](Settings-Window).
2. **Recording Overlay Pill (`overlay`)**: A compact, non-activating floating pill (`OverlayPill`) that tracks recording states (`listening`, `processing`, `pasted`, `error`) and renders real-time audio waveform feedback [src/components/OverlayPill.tsx:8-126](). For details, see [Overlay Windows (Pill & Translate)](Overlay-Windows-Pill-and-Translate).
3. **Translation Overlay (`translate-overlay`)**: A floating window dedicated to presenting real-time translation bubbles and language selection options. For details, see [Overlay Windows (Pill & Translate)](Overlay-Windows-Pill-and-Translate).

```mermaid
graph TD
  subgraph "Rust Backend Daemon"
    R1["AppConfig Store"]
    R2["Hotkey Event Dispatcher"]
  end
  subgraph "React Frontend"
    C1["src/App.tsx"]
    C2["src/components/OverlayPill.tsx"]
    C3["src/components/settings/SettingsLayout.tsx"]
  end
  R2 -->|"overlay-state / audio-level IPC"| C2
  R1 -->|"get_app_config / get_feature_profiles"| C3
```
*Sources: [src/App.tsx:1-31](), [src/components/OverlayPill.tsx:31-49](), [src/components/settings/ModelsTab.tsx:71-80]()*

---

## Styling Stack & Design System

The frontend relies on Tailwind CSS configured in `tailwind.config.js`, featuring custom design tokens for dark-mode interfaces, semantic state colors (`recording`, `processing`, `ai-badge`), and Obsidian palette definitions [tailwind.config.js:10-65](). 

Global styles in `src/index.css` enforce dark color schemes, disable text selection for native desktop app feel, and implement Windows 11 Fluent Acrylic blur effects (`.win11-acrylic` and `.win11-pill`) [src/index.css:7-87]():

```css
.win11-pill {
  background-color: rgba(9, 9, 11, 0.88);
  backdrop-filter: blur(20px) saturate(180%);
  -webkit-backdrop-filter: blur(20px) saturate(180%);
  border: 1px solid rgba(255, 255, 255, 0.12);
  box-shadow: 0 12px 32px -4px rgba(0, 0, 0, 0.7);
}
```
*Sources: [tailwind.config.js:1-80](), [src/index.css:1-102]()*

---

## Child Pages

For comprehensive technical documentation, refer to the child sections:
- **3.1 [Settings Window](Settings-Window)**: SettingsLayout shell, AppConfig sync/auto-save, tab navigation, custom titlebar and window controls.
- **3.2 [Overlay Windows (Pill & Translate)](Overlay-Windows-Pill-and-Translate)**: OverlayPill recording indicator and TranslateOverlay IPC events, auto-resize, language pills, drag/resize handles.
- **3.3 [UI Component Library & Design System](UI-Component-Library-and-Design-System)**: shadcn/Radix primitives in `src/components/ui`, toast system, Tailwind theme tokens and design guidelines.
- **3.4 [Internationalization (i18n)](Internationalization-i18n)**: Locale JSON namespaces, en/vi parity, locale switching via config, localization tests.

---
