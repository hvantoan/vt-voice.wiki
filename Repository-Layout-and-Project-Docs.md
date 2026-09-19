# Repository Layout & Project Docs

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.impeccable/config.json](https://github.com/hvantoan/vt-voice/blob/main/.impeccable/config.json)
- [.impeccable/design.json](https://github.com/hvantoan/vt-voice/blob/main/.impeccable/design.json)
- [.omp/skills/gitnexus/gitnexus-cli/SKILL.md](https://github.com/hvantoan/vt-voice/blob/main/.omp/skills/gitnexus/gitnexus-cli/SKILL.md)
- [.omp/skills/gitnexus/gitnexus-debugging/SKILL.md](https://github.com/hvantoan/vt-voice/blob/main/.omp/skills/gitnexus/gitnexus-debugging/SKILL.md)
- [.omp/skills/gitnexus/gitnexus-exploring/SKILL.md](https://github.com/hvantoan/vt-voice/blob/main/.omp/skills/gitnexus/gitnexus-exploring/SKILL.md)
- [.omp/skills/gitnexus/gitnexus-guide/SKILL.md](https://github.com/hvantoan/vt-voice/blob/main/.omp/skills/gitnexus/gitnexus-guide/SKILL.md)
- [.vscode/extensions.json](https://github.com/hvantoan/vt-voice/blob/main/.vscode/extensions.json)
- [AGENTS.md](https://github.com/hvantoan/vt-voice/blob/main/AGENTS.md)
- [DESIGN.md](https://github.com/hvantoan/vt-voice/blob/main/DESIGN.md)
- [PRODUCT.md](https://github.com/hvantoan/vt-voice/blob/main/PRODUCT.md)
- [README.md](https://github.com/hvantoan/vt-voice/blob/main/README.md)
- [docs/brainstorm-contract.md](https://github.com/hvantoan/vt-voice/blob/main/docs/brainstorm-contract.md)
- [docs/design-guidelines.md](https://github.com/hvantoan/vt-voice/blob/main/docs/design-guidelines.md)
- [docs/research/01-audio-hotkey-insertion.md](https://github.com/hvantoan/vt-voice/blob/main/docs/research/01-audio-hotkey-insertion.md)
- [plans/reports/orchestrate-20260916-style-sync/report.md](https://github.com/hvantoan/vt-voice/blob/main/plans/reports/orchestrate-20260916-style-sync/report.md)
- [public/tauri.svg](https://github.com/hvantoan/vt-voice/blob/main/public/tauri.svg)
- [public/vite.svg](https://github.com/hvantoan/vt-voice/blob/main/public/vite.svg)
- [src-tauri/.gitignore](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/.gitignore)
- [tests/ui-localization.test.ts](https://github.com/hvantoan/vt-voice/blob/main/tests/ui-localization.test.ts)

</details>



## Purpose and Scope
This page provides a comprehensive structural map of the `vt-voice` codebase [AGENTS.md:54-57](). It outlines the organization of frontend directories (`src/`), backend core (`src-tauri/`), documentation (`docs/`), planning and orchestration reports (`plans/`), GitNexus knowledge graph skills (`.omp/`), and core project guidelines (`AGENTS.md`, `DESIGN.md`, `PRODUCT.md`). It serves as the primary navigation reference for developers exploring the repository layout, architectural conventions, design token contracts, and underlying research notes.

---

## 1. Directory Structure & Codebase Map

The `vt-voice` repository is structured into a Tauri v2 monorepo layout separating the React 19 frontend from the native Rust backend core (`vt_voice_lib`) [AGENTS.md:56-87]().

```mermaid
graph TD
  Root["vt-voice root"] --> Src["src/ (React 19 Frontend)"]
  Root --> SrcTauri["src-tauri/ (Rust Backend Core)"]
  Root --> Docs["docs/ (Research & Specifications)"]
  Root --> Plans["plans/ (Orchestration Reports)"]
  Root --> Omp[" .omp/ (GitNexus Skills & AI Context)"]
  
  Src --> SrcComponents["components/ (UI Primitives & Windows)"]
  Src --> SrcLocales["locales/ (i18n en.json, vi.json)"]
  
  SrcTauri --> TauriSrc["src/ (Rust Subsystems)"]
  TauriSrc --> TauriHotkey["hotkey/ (WH_KEYBOARD_LL)"]
  TauriSrc --> TauriAudio["audio/ (cpal WASAPI + rubato)"]
  TauriSrc --> TauriAi["ai/ (Groq, OpenRouter, Google RPC)"]
  TauriSrc --> TauriDaemon["daemon/ (Tray & Overlay Pill)"]
  TauriSrc --> TauriStorage["storage/ (AppConfig & DPAPI Keyring)"]

  Sources: [AGENTS.md:56-94](), [PRODUCT.md:48-49]()
```

### Key Top-Level Directories
- **`src/`**: Contains the React 19 + TypeScript + Vite UI application. Key subdirectories include `components/` (shadcn-based UI primitives, settings tabs, and overlay windows) and `locales/` (`en.json`, `vi.json`) [tests/ui-localization.test.ts:4-5,92-105]().
- **`src-tauri/`**: Houses the native Rust backend (`vt_voice_lib`), Tauri configuration (`tauri.conf.json`), and Cargo manifests [AGENTS.md:56, 86-93]().
- **`docs/`**: Technical research, architecture blueprints, and design guides (e.g., `docs/research/01-audio-hotkey-insertion.md`) [docs/research/01-audio-hotkey-insertion.md:1-4]().
- **`plans/`**: Execution reports from architectural synchronization tasks and feature migration plans (e.g., `plans/reports/orchestrate-20260916-style-sync/report.md`) [plans/reports/orchestrate-20260916-style-sync/report.md:1-15]().
- **`.omp/`**: GitNexus code intelligence skills, query guides, debugging workflows, and CLI integration specs [AGENTS.md:42-49](), [.omp/skills/gitnexus/gitnexus-guide/SKILL.md:6-30]().

Sources: [AGENTS.md:56-94](), [tests/ui-localization.test.ts:4-5,92-105](), [docs/research/01-audio-hotkey-insertion.md:1-4](), [plans/reports/orchestrate-20260916-style-sync/report.md:1-15]()

---

## 2. AGENTS.md Conventions & GitNexus Code Intelligence

The project enforces strict coding conventions and code intelligence workflows governed by `AGENTS.md` and the GitNexus MCP integration [AGENTS.md:1-33]().

### Language & Communication Rules
- **User Communication & Comments**: MUST use Vietnamese with diacritics (`tiếng Việt có dấu`) when communicating with users and writing source code comments [AGENTS.md:5-7]().
- **Identifiers & Code**: MUST use standard English for all naming conventions, identifiers, classes, functions, methods, commit messages, and commit bodies [AGENTS.md:5-8]().

### Mandatory GitNexus Impact Analysis Workflow
Before modifying any symbol (function, class, or method), contributors and AI agents must adhere to strict graph-backed safety checks [AGENTS.md:18-33]():
1. **Impact Analysis**: Run `impact({target: "symbolName", direction: "upstream"})` before making edits to report direct callers, affected execution flows, and risk level [AGENTS.md:18-20]().
2. **High/Critical Warning**: If impact analysis returns `HIGH` or `CRITICAL` risk, the user must be explicitly warned before proceeding with edits [AGENTS.md:20-22]().
3. **Change Verification**: Run `detect_changes()` prior to committing to ensure changes are restricted to expected scopes and execution flows [AGENTS.md:21,32]().
4. **No Direct Renaming**: Never use simple find-and-replace for renaming symbols; use the graph-aware `rename` tool [AGENTS.md:31]().

Sources: [AGENTS.md:1-33]()

---

## 3. Design Guidelines & Product Specifications

The UI and product behavior adhere to strict design systems defined in `DESIGN.md`, `PRODUCT.md`, and `.impeccable/design.json` [PRODUCT.md:1-81](), [DESIGN.md:1-87](), [.impeccable/design.json:1-55]().

### Visual & Architectural Design Philosophy ("Sonic Precision")
- **Ambient Translucency**: Simulated Windows 11 Acrylic & Frosted Glass material with dark obsidian canvases (`#09090b`) and hairline glass rim highlights (`rgba(255, 255, 255, 0.08)`) [DESIGN.md:95-103]().
- **Zero-Occlusion Etiquette**: Floating overlays (`OverlayPill`, `TranslateOverlay`) enforce Win32 `WS_EX_NOACTIVATE` styles to prevent stealing focus from active IDEs, terminals, or browsers [PRODUCT.md:27-28]().
- **Diacritics Safety**: Vertical padding and line heights (e.g., avoiding `leading-none` on Vietnamese text) are strictly maintained to prevent truncation of Vietnamese diacritic marks and tone indicators [PRODUCT.md:50]().

### Token Mapping Table

| Token Category | Canonical Token Name | Value / Specification | Role & Purpose |
| :--- | :--- | :--- | :--- |
| **Color** | `primary` (Electric Emerald) | `#10b981` | Success states, save actions, primary button accent [DESIGN.md:112](). |
| **Color** | `recording` (Sonic Rose) | `#f43f5e` | Active recording beacon, error state highlights [DESIGN.md:115](). |
| **Color** | `processing` (Amber Shimmer) | `#fbbf24` | AI grammar polishing and computation loader [DESIGN.md:116](). |
| **Color** | `canvas-dark` (Deep Obsidian) | `#09090b` | Main application background and window shell [DESIGN.md:121](). |
| **Typography** | `display` / `body` | Plus Jakarta Sans | Tab titles, card headers, and UI reading text [DESIGN.md:137-138](). |
| **Typography** | `mono` | JetBrains Mono | Keyboard shortcuts, latency numbers, and telemetry [DESIGN.md:139](). |

Sources: [PRODUCT.md:24-60](), [DESIGN.md:93-139](), [.impeccable/design.json:1-55]()

---

## 4. Research Notes & Technical References

The architectural choices for low-level platform integration are documented in `docs/research/01-audio-hotkey-insertion.md` [docs/research/01-audio-hotkey-insertion.md:1-10]().

```mermaid
graph TD
  Research["docs/research/01-audio-hotkey-insertion.md"] --> Audio["Audio Capture: cpal WASAPI"]
  Research --> Hotkey["Global Hotkey: WH_KEYBOARD_LL"]
  Research --> Insertion["Text Insertion: Simulated Ctrl+V Paste"]

  Audio --> AudioDetail["Bypasses WebView2 throttling, resamples 48kHz to 16kHz mono PCM"]
  Hotkey --> HotkeyDetail["Captures WM_KEYDOWN/UP for true push-to-talk & modifier keys"]
  Insertion --> InsertionDetail["Bypasses Vietnamese IME (Unikey/EVKey) corruption safely"]

  Sources: [docs/research/01-audio-hotkey-insertion.md:1-56]()
```

### Key Research Findings
1. **Audio Capture**: Relies on native `cpal` (WASAPI backend) rather than Webview `MediaRecorder`, preventing energy throttling when windows are hidden and eliminating JSON/IPC serialization overhead [docs/research/01-audio-hotkey-insertion.md:11-16]().
2. **Global Hotkeys**: Utilizes a low-level Windows keyboard hook (`WH_KEYBOARD_LL`) rather than `tauri-plugin-global-shortcut` (`RegisterHotKey`) to accurately capture key-up events required for Hold-to-Talk (Push-to-Talk) and standalone modifier keys (`Right Alt`) [docs/research/01-audio-hotkey-insertion.md:28-36]().
3. **Cursor Text Insertion**: Employs simulated clipboard paste (`Ctrl+V`) with asynchronous clipboard restoration (80-100ms delay) rather than `SendInput KEYEVENTF_UNICODE`, completely avoiding severe character corruption caused by Vietnamese IMEs (Unikey, EVKey) [docs/research/01-audio-hotkey-insertion.md:44-65]().

Sources: [docs/research/01-audio-hotkey-insertion.md:1-79]()

---
