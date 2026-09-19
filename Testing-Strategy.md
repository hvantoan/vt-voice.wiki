# Testing Strategy

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src-tauri/examples/verify_logging_setup.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/examples/verify_logging_setup.rs)
- [src-tauri/tests/hotkey_tests.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/tests/hotkey_tests.rs)
- [tests/history.test.ts](https://github.com/hvantoan/vt-voice/blob/main/tests/history.test.ts)
- [tests/toast.test.ts](https://github.com/hvantoan/vt-voice/blob/main/tests/toast.test.ts)

</details>



## Purpose and Scope

The `vt-voice` codebase employs a tiered testing strategy across its frontend and backend components. This strategy includes Bun-powered unit and integration tests for the React 19 frontend (`tests/`), native Rust integration tests for core system logic (`src-tauri/tests/`), and standalone Rust verification probes (`src-tauri/examples/`) that act as static analysis guards against regression in logging and configuration invariants.

Sources: `[tests/history.test.ts:1-173]`, `[src-tauri/tests/hotkey_tests.rs:1-112]`, `[src-tauri/examples/verify_logging_setup.rs:1-66]`

---

## 1. Frontend Test Suite (Bun & TypeScript)

Frontend tests execute via the Bun test runner, validating localization parity, data models, state reducers, and UI hook contracts.

### History Lifecycle and Localization Testing
`[tests/history.test.ts:1-173]()` exercises the voice transcription history lifecycle and localization coverage. It verifies that required keys exist in both English (`en.json`) and Vietnamese (`vi.json`) locale dictionaries, and that the `HistoryItem` schema matches the camelCase serialization expected from the Rust backend.

Key validation checks include:
- **Search Filtering:** `[tests/history.test.ts:70-98]()` asserts case-insensitive matching across both `rawText` and `polishedText`.
- **Capacity Trimming & Ordering:** `[tests/history.test.ts:100-127]()` confirms that new transcription records prepend to the list and that list length is strictly capped at 50 items.
- **Deduplication:** `[tests/history.test.ts:129-155]()` verifies that re-emitted items sharing an `id` update in place rather than duplicate.
- **Data Invariants:** `[tests/history.test.ts:165-171]()` ensures `totalDurationMs >= sttDurationMs` and `totalDurationMs >= llmDurationMs`.

### Toast Notification System
`[tests/toast.test.ts:1-89]()` validates the Shadcn UI toast primitives (`[src/components/ui/toast.tsx]()`), the `Toaster` component (`[src/components/ui/toaster.tsx]()`), and the hook state machine (`[src/hooks/use-toast.ts]()`). It tests the `reducer` function handling state transitions for `ADD_TOAST`, `UPDATE_TOAST`, `DISMISS_TOAST`, and `REMOVE_TOAST`.

```mermaid
graph TD
    A["BunTestRunner"] --> B["history.test.ts"]
    A --> C["toast.test.ts"]
    B --> D["HistoryTab Data Contract"]
    B --> E["Localization Parity en/vi"]
    C --> F["useToast Hook Reducer"]
    C --> G["Toast Primitives"]

    subgraph "Frontend Code Space"
    D --> H["HistoryItem Schema"]
    F --> I["reducer ADD/UPDATE/DISMISS/REMOVE"]
    end
```
*Figure 1: Frontend Test Execution and Component Mapping.*

Sources: `[tests/history.test.ts:1-173]`, `[tests/toast.test.ts:1-89]`

---

## 2. Rust Integration Tests & Decision Logic

Rust integration tests run via `cargo test` inside `src-tauri/tests/`. They validate subsystem state management, serialization round-trips, and low-level decision rules without requiring live operating system window handles.

### Hotkey Multi-Binding and Swallow Decision Rules
`[src-tauri/tests/hotkey_tests.rs:1-112]()` tests the multi-binding hotkey refactor by exercising pure decision helpers exported from `vt_voice_lib::hotkey`.

Key tests in `[src-tauri/tests/hotkey_tests.rs:1-112]()` include:
- `registry_holds_two_actions`: `[src-tauri/tests/hotkey_tests.rs:23-35]()` checks `HotkeyRegistry` serialization round-trips preserving `stt_mode`, `stt_binding`, and `translate_binding`.
- `stt_binding_not_swallowed`: `[src-tauri/tests/hotkey_tests.rs:38-50]()` ensures bare STT push-to-talk key events do not trigger translate swallow decisions.
- `translate_main_key_swallowed_down_and_up`: `[src-tauri/tests/hotkey_tests.rs:53-62]()` verifies key-down and key-up event swallowing for custom translation bindings (e.g., `Alt+T`).
- `combo_fires_once_on_full_release`: `[src-tauri/tests/hotkey_tests.rs:77-92]()` asserts that shortcut combos fire precisely once when fully released and do not re-fire on subsequent key-up events.

```mermaid
graph TD
    A["CargoTestRunner"] --> B["hotkey_tests.rs"]
    B --> C["registry_holds_two_actions"]
    B --> D["translate_swallow_decide"]
    B --> E["combo_fires_once_on_full_release"]

    subgraph "Backend Code Space"
    C --> F["HotkeyRegistry"]
    D --> G["HotkeyMode"]
    E --> H["HotkeyAction"]
    end
```
*Figure 2: Hotkey Decision Pipeline and Integration Test Mapping.*

Sources: `[src-tauri/tests/hotkey_tests.rs:1-112]`

---

## 3. Manual Probes & Verification Examples (`verify_*`)

Stand-alone Rust verification probes reside in `src-tauri/examples/`. These scripts execute during development or release checks to statically inspect source files for architectural and security invariants that unit tests cannot easily capture.

### Logging and Secret Sanitization Probe
`[src-tauri/examples/verify_logging_setup.rs:1-66]()` verifies configuration invariants in `src/lib.rs` and the AI subsystem (`src/ai/`). 

The probe performs static code analysis to assert:
- **Log Rotation Policy:** `[src-tauri/examples/verify_logging_setup.rs:23-29]()` checks for a 5 MiB max file size, `RotationStrategy::KeepSome(3)`, `TargetKind::LogDir`, Info level filtering, and `reqwest` log level downgraded to `Warn`.
- **Structured Logging Namespaces:** `[src-tauri/examples/verify_logging_setup.rs:40-54]()` scans `src/ai/` files to verify log targets reference `vt_voice::ai::stt`, `vt_voice::ai::polish`, or `vt_voice::ai::translate`.
- **Banned Patterns:** `[src-tauri/examples/verify_logging_setup.rs:55-57]()` asserts that raw `eprintln!` macros are absent from the AI layer to prevent bypassing structured logging and redaction.
- **Secret Leak Guard:** `[src-tauri/examples/verify_logging_setup.rs:59-64]()` ensures base URLs are sanitized with log-safe formatters rather than raw normalizers that could leak query or userinfo credentials.

Sources: `[src-tauri/examples/verify_logging_setup.rs:1-66]`

---
