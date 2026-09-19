# History Tab

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [bun.lock](https://github.com/hvantoan/vt-voice/blob/main/bun.lock)
- [src/components/settings/HistoryTab.tsx](https://github.com/hvantoan/vt-voice/blob/main/src/components/settings/HistoryTab.tsx)
- [src/components/ui/confirm.tsx](https://github.com/hvantoan/vt-voice/blob/main/src/components/ui/confirm.tsx)
- [tests/confirm.test.ts](https://github.com/hvantoan/vt-voice/blob/main/tests/confirm.test.ts)
- [tests/history.test.ts](https://github.com/hvantoan/vt-voice/blob/main/tests/history.test.ts)

</details>



## Purpose and Scope

The History Tab provides the user interface for viewing, searching, copying, exporting, and clearing past voice-to-text transcriptions and grammar-polished outputs. It implements local state filtering, interaction with Tauri backend storage commands via IPC, and uses a promise-based confirmation dialog component for destructive clear operations.

Sources: `src/components/settings/HistoryTab.tsx:1-25`, `tests/history.test.ts:1-35`

---

## Data Model & Interface Contract (`HistoryItem`)

Transcription records are modeled as `HistoryItem` entries containing timing metrics and text payloads. These match the camelCase serialization contract emitted by the Rust backend.

```typescript
export interface HistoryItem {
  id: string;
  timestamp: string;
  rawText: string;
  polishedText: string;
  sttDurationMs: number;
  llmDurationMs: number;
  totalDurationMs: number;
}
```

Key invariants enforced by the data contract:
* `totalDurationMs` must be greater than or equal to both `sttDurationMs` and `llmDurationMs`.
* Empty or whitespace-only transcription strings are rejected and guarded before recording.
* Entries are uniquely identified by an `id` starting with the `hist_` prefix.

Sources: `src/components/settings/HistoryTab.tsx:12-20`, `tests/history.test.ts:37-68`, `tests/history.test.ts:157-171`

---

## User Interface & Search Filtering (`HistoryTab`)

The `HistoryTab` React component renders a search bar, export button, clear button, and a scrollable list of transcription cards (`Card`, `CardContent`). 

```mermaid
graph TD
    A["HistoryTabProps"] --> B["HistoryTab"]
    B --> C["Input[searchQuery]"]
    B --> D["Button[handleExport]"]
    B --> E["Button[handleClearClick]"]
    B --> F["filteredHistory.map"]
    F --> G["Card[HistoryItem]"]
    G --> H["Button[handleCopy]"]
    
    style A fill:#fff,stroke:#333,stroke-width:2px
    style B fill:#fff,stroke:#333,stroke-width:2px
    style C fill:#fff,stroke:#333,stroke-width:2px
    style D fill:#fff,stroke:#333,stroke-width:2px
    style E fill:#fff,stroke:#333,stroke-width:2px
    style F fill:#fff,stroke:#333,stroke-width:2px
    style G fill:#fff,stroke:#333,stroke-width:2px
    style H fill:#fff,stroke:#333,stroke-width:2px
```
*Figure 1: Component hierarchy and user action handlers within `HistoryTab`.*

Sources: `src/components/settings/HistoryTab.tsx:27-111`, `src/components/settings/HistoryTab.tsx:149-181`

### Search and Filtering Logic
The component maintains local `searchQuery` state. The history array is filtered case-insensitively against both `polishedText` and `rawText`:

```typescript
const filteredHistory = history.filter(
  (item) =>
    item.polishedText.toLowerCase().includes(searchQuery.toLowerCase()) ||
    item.rawText.toLowerCase().includes(searchQuery.toLowerCase())
);
```

Sources: `src/components/settings/HistoryTab.tsx:29-29`, `src/components/settings/HistoryTab.tsx:75-79`, `tests/history.test.ts:70-98`

---

## Event-Driven Updates & Storage Capping

When new transcription events are captured, the application updates the history list with specific constraints:
1. **Prepending:** New items are placed at index 0.
2. **Deduplication:** If an item with an existing `id` is re-emitted, it updates in place.
3. **Capping:** The list is hard-capped at a maximum of 50 items using `.slice(0, 50)`.

```mermaid
graph TD
    A["IncomingHistoryItem"] --> B["FilterExistingID"]
    B --> C["PrependNewItem"]
    C --> D["SliceMax50Items"]
    D --> E["UpdatedHistoryState"]
    
    style A fill:#fff,stroke:#333,stroke-width:2px
    style B fill:#fff,stroke:#333,stroke-width:2px
    style C fill:#fff,stroke:#333,stroke-width:2px
    style D fill:#fff,stroke:#333,stroke-width:2px
    style E fill:#fff,stroke:#333,stroke-width:2px
```
*Figure 2: State transformation pipeline for incoming history entries.*

Sources: `tests/history.test.ts:100-155`

---

## Exporting & Clearing (Confirm Dialog Component)

### Exporting History
Exporting invokes the Rust backend command `export_transcription_history_json` via Tauri's `invoke` API, displaying success or error toasts.

```typescript
const path = await invoke<string>("export_transcription_history_json");
```

Sources: `src/components/settings/HistoryTab.tsx:57-73`

### Clearing History & Confirmation Dialog
Clearing history is protected by a modal confirmation dialog built with `react-confirm` and Radix UI primitives (`ConfirmationDialog`).

```typescript
export const confirm = createConfirmation(confirmable(ConfirmationDialog), 300);
```

The `confirm` helper returns a promise resolving to a boolean (`true` on confirmation, `false` on cancellation). `HistoryTab` uses a ref (`isConfirmingRef`) to prevent duplicate confirmation dialog triggers.

Sources: `src/components/settings/HistoryTab.tsx:32-55`, `src/components/ui/confirm.tsx:13-66`

---

## Testing Suite

Comprehensive unit and integration tests validate the history tab logic, data contracts, and confirmation dialog behavior.

* **`tests/history.test.ts`**: Verifies localization key parity between English (`en.json`) and Vietnamese (`vi.json`), `HistoryItem` schema validation, case-insensitive search queries, 50-item capping, deduplication, and duration invariants.
* **`tests/confirm.test.ts`**: Tests export contracts, function signatures, `ConfirmOptions` property types, and boolean delivery of the `proceed` callback in `ConfirmationDialog`.

Sources: `tests/history.test.ts:1-173`, `tests/confirm.test.ts:1-41`

---
