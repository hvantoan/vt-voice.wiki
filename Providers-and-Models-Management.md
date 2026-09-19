# Providers & Models Management

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src-tauri/src/storage/models_store.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/storage/models_store.rs)
- [src/App.tsx](https://github.com/hvantoan/vt-voice/blob/main/src/App.tsx)
- [src/components/settings/ModelsTab.tsx](https://github.com/hvantoan/vt-voice/blob/main/src/components/settings/ModelsTab.tsx)
- [src/components/settings/ProvidersTab.tsx](https://github.com/hvantoan/vt-voice/blob/main/src/components/settings/ProvidersTab.tsx)
- [src/components/settings/providers/FeatureBindingCard.tsx](https://github.com/hvantoan/vt-voice/blob/main/src/components/settings/providers/FeatureBindingCard.tsx)
- [src/components/settings/providers/ModelAllowlistModal.tsx](https://github.com/hvantoan/vt-voice/blob/main/src/components/settings/providers/ModelAllowlistModal.tsx)
- [src/components/settings/providers/ProviderDialog.tsx](https://github.com/hvantoan/vt-voice/blob/main/src/components/settings/providers/ProviderDialog.tsx)
- [src/components/settings/providers/ProviderManager.tsx](https://github.com/hvantoan/vt-voice/blob/main/src/components/settings/providers/ProviderManager.tsx)

</details>



### Purpose and Scope
This page documents the technical implementation of the AI provider configuration subsystem, model allowlists, and feature binding profiles (`stt`, `polish`, `translate`) in `vt-voice`. It covers the React frontend settings components (`ProviderManager`, `ProviderDialog`, `FeatureBindingCard`, `ModelAllowlistModal`, `ModelsTab`) and their interaction with the Rust backend storage catalog (`models_store.rs`) and Tauri IPC command surface.

---

## 1. Core Data Structures & Backend Catalog Store

The backend defines the canonical schemas for provider configurations, individual model definitions, and discoverable capabilities. These structures are serialized to `models.json` in the application configuration directory.

*   `ModelEntry`: Represents an AI model with an `id`, human-readable `name`, and a list of string `capabilities` (e.g., `"stt"`, `"chat"`). Defined in `[src-tauri/src/storage/models_store.rs:11-17]().`
*   `ProviderConfig`: Represents an endpoint provider containing an `id`, `name`, `base_url`, `is_builtin` boolean flag, and a vector of `ModelEntry` items. Defined in `[src-tauri/src/storage/models_store.rs:20-28]().`
*   `ModelsCatalog`: Container structure holding the schema `version` and a vector of `ProviderConfig` entries. Defined in `[src-tauri/src/storage/models_store.rs:30-34]().`

The backend automatically seeds default providers (Groq, OpenRouter, Self-hosted/Custom, and optional Custom Translate Endpoints) if `models.json` does not exist on disk [src-tauri/src/storage/models_store.rs:141-155]().

```mermaid
graph TD
    A["ModelsCatalog"] -->|Contains| B["ProviderConfig"]
    B -->|Has fields| C["id, name, base_url, is_builtin"]
    B -->|Contains vector| D["ModelEntry"]
    D -->|Has fields| E["id, name, capabilities"]
    
    style A fill:none,stroke:#333,stroke-width:2px
    style B fill:none,stroke:#333,stroke-width:2px
    style D fill:none,stroke:#333,stroke-width:2px
```
*Sources: [src-tauri/src/storage/models_store.rs:11-34]()*

---

## 2. Provider Manager & Dialog Components

The `ProviderManager` component (`[src/components/settings/providers/ProviderManager.tsx:26-30]()`) renders the list of configured AI providers, supports ping latency testing against endpoints, and controls the invocation of modals for adding, editing, or managing model allowlists.

### Provider Latency Testing & Vault Integration
When testing latency or saving credentials:
1. `ProviderManager` invokes `test_provider_endpoint_cmd` via Tauri IPC, passing the provider's `base_url` [src/components/settings/providers/ProviderManager.tsx:64-68]().
2. The `ProviderDialog` component (`[src/components/settings/providers/ProviderDialog.tsx:37-42]()`) manages API key input, securely fetching masked keys via `get_masked_provider_api_key` [src-tauri/src/storage/models_store.rs:NA, src/components/settings/providers/ProviderDialog.tsx:80-82]() and committing new secrets to the Windows Credential Vault via `save_provider_api_key` [src/components/settings/providers/ProviderDialog.tsx:200-203]().

```mermaid
sequenceDiagram
    participant UI as "ProviderManager.tsx"
    participant Dialog as "ProviderDialog.tsx"
    participant IPC as "Tauri IPC Bridge"
    participant Core as "models_store.rs"

    UI->>Dialog: "handleOpenEdit(p)"
    Dialog->>IPC: invoke("get_masked_provider_api_key", {provider: id})
    IPC-->>Dialog: "Masked Key String"
    User->>Dialog: "Input API Key & Save"
    Dialog->>IPC: invoke("save_provider", {provider: updatedProvider})
    Dialog->>IPC: invoke("save_provider_api_key", {provider: id, key: apiKey})
    IPC->>Core: "Persist to Disk & Vault"
    Core-->>UI: "onSaved(updatedProvider)"
```
*Sources: [src/components/settings/providers/ProviderManager.tsx:57-81](), [src/components/settings/providers/ProviderDialog.tsx:37-124]()*

---

## 3. Model Discovery & Allowlisting

The `ModelAllowlistModal` (`[src/components/settings/providers/ModelAllowlistModal.tsx:40-45]()`) allows users to query remote provider endpoints for available models and explicitly allowlist them for local use.

*   `fetch_provider_models`: Backend IPC command invoked to retrieve discoverable models from active endpoints [src/components/settings/providers/ModelAllowlistModal.tsx:79-81]().
*   `add_models_to_provider` / `remove_model_from_provider`: Commands used to mutate the allowlist array inside `ProviderConfig` [src/components/settings/providers/ModelAllowlistModal.tsx:104-107, 136-139]().

```mermaid
graph TD
    A["ModelAllowlistModal.tsx"] -->|User Clicks Fetch| B["invoke('fetch_provider_models')"]
    B -->|Query API Endpoint| C["DiscoveredModel[]"]
    C -->|User Selects Models| D["invoke('add_models_to_provider')"]
    D -->|Update State| E["ProviderConfig.models"]
    
    style A fill:none,stroke:#333,stroke-width:2px
    style B fill:none,stroke:#333,stroke-width:2px
    style C fill:none,stroke:#333,stroke-width:2px
    style D fill:none,stroke:#333,stroke-width:2px
    style E fill:none,stroke:#333,stroke-width:2px
```
*Sources: [src/components/settings/providers/ModelAllowlistModal.tsx:40-159]()*

---

## 4. Feature Profiles & FeatureBindingCard

The `ModelsTab` component (`[src/components/settings/ModelsTab.tsx:34-47]()`) and `FeatureBindingCard` (`[src/components/settings/providers/FeatureBindingCard.tsx:42-53]()`) handle the binding of specific AI models and providers to core application capabilities:
1. **STT (`stt`)**: Speech-to-text transcription engine binding [src/components/settings/providers/FeatureBindingCard.tsx:30]()
2. **Grammar Polish (`polish`)**: Post-processing LLM correction pass [src/components/settings/providers/FeatureBindingCard.tsx:30]()
3. **Translation (`translate`)**: Translate overlay model binding, supporting `google_free` as a built-ion option [src/components/settings/providers/FeatureBindingCard.tsx:30, 50-57]()

Each `FeatureBindingCard` maintains a 4-step selection and validation flow: selecting a provider, choosing an allowlisted model, testing endpoint connectivity, and persisting the profile via `set_feature_profile` [src/components/settings/providers/FeatureBindingCard.tsx:144-147]().

```mermaid
graph TD
    subgraph "Feature Profiles UI Space"
        A["ModelsTab.tsx"] -->|Renders 3 Cards| B["FeatureBindingCard.tsx"]
        B -->|Configures| C["stt profile"]
        B -->|Configures| D["polish profile"]
        B -->|Configures| E["translate profile"]
    end

    subgraph "Tauri IPC & Backend Space"
        B -->|invoke('set_feature_profile')| F["AppState / Config Store"]
    end

    style A fill:none,stroke:#333,stroke-width:2px
    style B fill:none,stroke:#333,stroke-width:2px
    style F fill:none,stroke:#333,stroke-width:2px
```
*Sources: [src/components/settings/ModelsTab.tsx:34-147](), [src/components/settings/providers/FeatureBindingCard.tsx:42-148]()*

---
