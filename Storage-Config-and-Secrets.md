# Storage, Config & Secrets

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.gitignore](https://github.com/hvantoan/vt-voice/blob/main/.gitignore)
- [plans/journals/2026-09-08-pr-5-review-feedback-remediation.md](https://github.com/hvantoan/vt-voice/blob/main/plans/journals/2026-09-08-pr-5-review-feedback-remediation.md)
- [src-tauri/src/ai/catalog.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/ai/catalog.rs)
- [src-tauri/src/storage/config.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/storage/config.rs)
- [src-tauri/src/storage/history.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/storage/history.rs)
- [src-tauri/src/storage/keyring.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/storage/keyring.rs)
- [src-tauri/src/storage/mod.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/storage/mod.rs)
- [src-tauri/src/storage/models_store.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/storage/models_store.rs)

</details>



## Purpose and Scope
This page documents the persistent storage, configuration management, model catalogs, and secure secret vault subsystems in `vt-voice`. These modules reside in `src-tauri/src/storage/` and interface with the Windows filesystem and operating system credential vaults. The scope covers `AppConfig` serialization and migration, transcription history ring-buffers, the models and provider catalog store, and the OS keyring (DPAPI) API key manager.

---

## 1. AppConfig Persistence & Migration

The configuration subsystem manages user settings, hotkey bindings, feature profiles, and runtime preferences. Configuration is serialized as JSON and stored in the user's local application directory under `.vt-voice/settings.json`.

### Core Data Structures
- `AppConfig`: The root configuration structure containing all application preferences [src-tauri/src/storage/config.rs:81-113]().
- `FeatureProfile`: Maps a feature identifier (`stt`, `polish`, `translate`) to a specific `provider_id` and optional `model_id` [src-tauri/src/storage/config.rs:13-18]().
- `KeyBinding` and `HotkeyMode`: Define keyboard shortcuts and activation modes (Push-to-Talk vs Toggle) [src-tauri/src/storage/config.rs:7-8]() [src-tauri/src/storage/config.rs:83-84]().

### Migration Logic
To ensure backward compatibility with older configurations or empty profiles, `AppConfig::ensure_feature_profiles_migrated` inspects the configuration state upon startup, injecting default feature profiles or migrating legacy `active_provider` and `stt_model` settings into the `feature_profiles` map [src-tauri/src/storage/config.rs:155-206]().

```mermaid
graph TD
    Start["Startup Load"] --> Check["AppConfig::ensure_feature_profiles_migrated"]
    Check -->|"feature_profiles.is_empty()"| MigrateLegacy["Map active_provider & stt_model to stt/polish/translate profiles"]
    Check -->|"missing specific keys"| InsertDefault["Insert missing feature profiles"]
    MigrateLegacy --> Save["Save settings.json"]
    InsertDefault --> Save
    Save --> Ready["Config Ready in AppState"]

    classDef default stroke:#333,stroke-width:2px;
```
*Figure 1.1: Configuration Migration Flow bridging runtime initialization to `AppConfig` and `ensure_feature_profiles_migrated`.*

Sources: [src-tauri/src/storage/config.rs:1-206]()

---

## 2. Transcription History Store

The transcription history subsystem stores completed audio transcriptions, raw text, polished outputs, and performance metrics (STT duration, LLM duration, total duration) [src-tauri/src/storage/history.rs:9-19]().

### Data Structures & Limits
- `HistoryItem`: Represents a single transcription record with camelCase JSON field renaming [src-tauri/src/storage/history.rs:9-19]().
- `MAX_HISTORY_ITEMS`: Hard limit set to `50` items to prevent unbounded disk growth [src-tauri/src/storage/history.rs:7]().

### Concurrency and Atomic Writes
To prevent data corruption during sudden power loss or application crashes, history persistence uses an atomic write-and-rename pattern in `save_history`:
1. Serializes items to a temporary file `history.json.tmp` using `serde_json::to_writer_pretty` [src-tauri/src/storage/history.rs:54-62]().
2. Flushes the buffer and performs an atomic filesystem rename to `history.json` via `fs::rename` [src-tauri/src/storage/history.rs:63]().

Additionally, to minimize UI thread blocking, history vector mutation occurs inside a mutex lock, whereas heavy disk I/O persistence is executed outside the lock.

```mermaid
graph TD
    Trigger["Transcription Completed"] --> Lock["Acquire State Mutex Lock"]
    Lock --> Push["history::push_history_item"]
    Push --> Truncate["Truncate to MAX_HISTORY_ITEMS (50)"]
    Truncate --> Clone["Clone History Snapshot"]
    Clone --> Unlock["Release Mutex Lock"]
    Unlock --> SaveDisk["history::save_history (Async/Background)"]
    SaveDisk --> Temp["Write to history.json.tmp"]
    Temp --> Rename["Atomic fs::rename to history.json"]

    classDef default stroke:#333,stroke-width:2px;
```
*Figure 2.1: History Appending & Atomic Disk Write connecting execution flow to `push_history_item` and `save_history`.*

Sources: [src-tauri/src/storage/history.rs:1-85](), [plans/journals/2026-09-08-pr-5-review-feedback-remediation.md:1-44]()

---

## 3. Providers & Models Catalog Store

The providers and models store manages AI provider endpoints, built-in flags, and discoverable models, persisting them to `models.json` [src-tauri/src/storage/models_store.rs:1-206]().

### Data Structures
- `ModelsCatalog`: Holds version info and a vector of `ProviderConfig` [src-tauri/src/storage/models_store.rs:30-34]().
- `ProviderConfig`: Defines a provider's unique `id`, human-readable `name`, `base_url`, `is_builtin` status, and an allowlist vector of `ModelEntry` items [src-tauri/src/storage/models_store.rs:20-28]().
- `DiscoveredModel`: Used by online fetching routines in `src-tauri/src/ai/catalog.rs` to parse `/v1/models` responses from OpenAI-compatible endpoints [src-tauri/src/ai/catalog.rs:11-18]().

### Seeding and Caching
When `load_models_catalog` runs and no `models.json` exists on disk, it seeds default providers (`groq`, `openrouter`, `custom`, and optional `translate`) by inspecting legacy endpoints from `settings.json` [src-tauri/src/storage/models_store.rs:58-189](). Online model fetching (`fetch_openai_models`) supports 1-hour TTL caching and offline fallback catalogs (`get_groq_fallback_models`, `get_openrouter_fallback_models`, `get_custom_fallback_models`) [src-tauri/src/ai/catalog.rs:1-75]().

Sources: [src-tauri/src/storage/models_store.rs:1-206](), [src-tauri/src/ai/catalog.rs:1-75]()

---

## 4. Keyring & DPAPI API Key Vault

API keys for AI providers (`groq`, `openrouter`, `custom`, `translate`) are stored securely using the operating system's native credential store via the `keyring` crate [src-tauri/src/storage/keyring.rs:1-84](). On Windows, this leverages the Windows Credential Manager (DPAPI encryption).

### Account Mapping & CRUD Operations
- `get_account_name`: Maps provider strings (case-insensitive) to secure Windows Credential Vault account names (e.g., `"groq"` -> `"groq_api_key"`) [src-tauri/src/storage/keyring.rs:14-22]().
- `set_provider_key`: Stores a trimmed API key into the vault under service name `"vt-voice"` [src-tauri/src/storage/keyring.rs:44-49]().
- `get_provider_key`: Retrieves the stored password, returning `None` if no entry exists [src-tauri/src/storage/keyring.rs:52-66]().
- `delete_provider_key`: Removes credentials from the vault [src-tauri/src/storage/keyring.rs:76-84]().

### UI Key Masking
To prevent credential leakage in the frontend UI, `mask_key` processes API keys according to length rules:
- Keys with $> 6$ characters preserve the first 3 and last 3 characters, replacing intermediate characters with an equal count of asterisks (`*`) [src-tauri/src/storage/keyring.rs:28-35]().
- Keys with $\le 6$ characters are fully masked with asterisks [src-tauri/src/storage/keyring.rs:36-40]().

Sources: [src-tauri/src/storage/keyring.rs:1-154]()

---
