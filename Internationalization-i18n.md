# Internationalization (i18n)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [AGENTS.md](https://github.com/hvantoan/vt-voice/blob/main/AGENTS.md)
- [plans/journals/2026-09-07-i18n-architecture-implementation.md](https://github.com/hvantoan/vt-voice/blob/main/plans/journals/2026-09-07-i18n-architecture-implementation.md)
- [plans/journals/2026-09-07-i18n-architecture-planning.md](https://github.com/hvantoan/vt-voice/blob/main/plans/journals/2026-09-07-i18n-architecture-planning.md)
- [plans/journals/2026-09-07-pr-3-review-feedback-remediation.md](https://github.com/hvantoan/vt-voice/blob/main/plans/journals/2026-09-07-pr-3-review-feedback-remediation.md)
- [plans/research/260907-i18n-architecture.md](https://github.com/hvantoan/vt-voice/blob/main/plans/research/260907-i18n-architecture.md)
- [src/components/TranslateOverlay.tsx](https://github.com/hvantoan/vt-voice/blob/main/src/components/TranslateOverlay.tsx)
- [src/locales/en.json](https://github.com/hvantoan/vt-voice/blob/main/src/locales/en.json)
- [src/locales/vi.json](https://github.com/hvantoan/vt-voice/blob/main/src/locales/vi.json)
- [tests/ui-localization.test.ts](https://github.com/hvantoan/vt-voice/blob/main/tests/ui-localization.test.ts)

</details>



## Purpose and Scope
This page details the internationalization (i18n) architecture of `vt-voice`. It covers zero-dependency typed JSON namespaces (`en` and `vi` parity), the frontend `useI18n` hook implementation, runtime locale switching and persistence via `AppConfig`, backend system tray menu localization in Rust, and automated localization test suites.

---

## 1. Locale JSON Namespaces & Dictionary Schema

The application uses zero-dependency structured JSON dictionaries located in `src/locales/` for both English (`en.json`) and Vietnamese (`vi.json`) [plans/journals/2026-09-07-i18n-architecture-implementation.md:18-20](). The dictionaries are partitioned into logical namespaces: `common`, `settings`, `general`, `audio`, `ai`, `history`, `hotkey`, `overlay`, `tray`, and `errors`.

```mermaid
graph TD
  subgraph "NaturalLanguageSpace"
    NL1["User Interface Text & Tabs"]
    NL2["Settings & Provider Metadata"]
    NL3["System Tray & Tooltips"]
  end

  subgraph "CodeEntitySpace"
    CE1["src/locales/en.json"]
    CE2["src/locales/vi.json"]
    CE3["src/lib/i18n.tsx"]
    CE4["src-tauri/src/daemon/tray.rs"]
  end

  NL1 --> CE1
  NL1 --> CE2
  NL2 --> CE1
  NL2 --> CE2
  CE1 --> CE3
  CE2 --> CE3
  NL3 --> CE4
```

Sources: `[src/locales/en.json:1-158]`, `[src/locales/vi.json:1-157]`, `[src-tauri/src/daemon/tray.rs:1-172]`, `[plans/journals/2026-09-07-i18n-architecture-implementation.md:1-37]()`.

---

## 2. Frontend i18n Engine & Hook Architecture

The frontend localization engine is built around a lightweight React context in `src/lib/i18n.tsx` rather than heavy external libraries like `react-i18next`, ensuring zero runtime bloat and seamless compatibility with React 19 [plans/journals/2026-09-07-i18n-architecture-planning.md:14]().

### Language Resolution & Precedence
Language detection evaluates configuration precedence in a deterministic sequence:
1. **User Explicit Preference**: Stored in `AppConfig.locale` (`"system" | "vi" | "en"`).
2. **OS System Locale**: Fallback queried via WebView2 / browser navigator language (`navigator.language`).
3. **Fallback Default**: Hardcoded to `"vi"` if detection fails.

```mermaid
graph TD
  subgraph "CodeEntitySpace"
    GT["src/components/settings/GeneralTab.tsx"]
    INV["tauri::core invoke save_app_config"]
    CFG["src-tauri/src/storage/config.rs"]
    TRY["src-tauri/src/daemon/tray.rs"]
    EVT["tauri event locale-changed"]
    PRV["src/lib/i18n.tsx useI18n"]
  end

  GT -->|"setLocale(newLocale)"| INV
  INV -->|"Persists to settings.json"| CFG
  CFG -->|"Updates tray state"| TRY
  TRY -->|"Emits event"| EVT
  EVT -->|"Triggers state reload"| PRV
```

Sources: `[src/components/TranslateOverlay.tsx:103-111]`, `[src/locales/en.json:42-49]`, `[src/locales/vi.json:42-49]`, `[plans/journals/2026-09-07-i18n-architecture-implementation.md:18-31]`.

---

## 3. Backend Tray Integration & IPC Error Mapping

Because native Windows Win32 system tray menus are rendered by the operating system, they cannot read DOM nodes or React context directly. The Rust backend manages tray localization dynamically.

### Tray State Synchronization & Thread Safety
The Rust daemon (`src-tauri/src/daemon/tray.rs`) maintains a thread-safe update lock (`TRAY_UPDATE_LOCK`) to prevent race conditions when updating tray menus and tooltips during active recording or processing cycles [tests/ui-localization.test.ts:166-172]().

- **Error Mapping**: Backend errors (e.g., `Result<_, String>`) emitted across the IPC boundary are intercepted by `src/lib/ipcErrorMapper.ts` and localized via `translateIpcError(err, t)` [plans/journals/2026-09-07-pr-3-review-feedback-remediation.md:19-21]().

Sources: `[tests/ui-localization.test.ts:157-172]`, `[src/components/TranslateOverlay.tsx:14-16]`, `[plans/journals/2026-09-07-pr-3-review-feedback-remediation.md:13-26]`.

---

## 4. Localization Parity & Test Suite

To guarantee parity between English (`en.json`) and Vietnamese (`vi.json`) and prevent regressions, the test suite `tests/ui-localization.test.ts` validates key coverage, zero legacy bilingual strings, and component hook integration [tests/ui-localization.test.ts:7-175]().

| Test Category | Target Validation | Code Reference |
| :--- | :--- | :--- |
| **Dictionary Parity** | Ensures settings tabs, group titles, languages, and overlay statuses exist in both dictionaries. | `[tests/ui-localization.test.ts:10-74]()` |
| **Zero Bilingual Strings** | Audits frontend component files to ensure no hardcoded legacy strings (e.g., `"Chế độ phím tắt (Hotkey Mode)"`) remain. | `[tests/ui-localization.test.ts:76-123]()` |
| **Hook Usage Audit** | Verifies target settings tabs and overlays import and utilize `useI18n`. | `[tests/ui-localization.test.ts:125-139]()` |
| **Daemon Tray Safety** | Confirms Rust tray daemon handles error states and serializes locale updates under `TRAY_UPDATE_LOCK`. | `[tests/ui-localization.test.ts:157-172]()` |

Sources: `[tests/ui-localization.test.ts:1-175]`, `[src/locales/en.json:1-158]`, `[src/locales/vi.json:1-157]()`.

---
