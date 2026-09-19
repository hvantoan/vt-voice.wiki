# AI Provider Layer

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src-tauri/src/ai/client.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/ai/client.rs)
- [src-tauri/src/ai/mod.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/ai/mod.rs)

</details>



## Purpose and Scope

The `src-tauri/src/ai` module provides the unified AI integration layer for `vt-voice`. It manages HTTP communication, error types, model catalogs, provider abstraction, and dispatches requests to specialized pipelines for speech-to-text (STT), grammar polishing, and text translation. 

As a parent page, this section outlines the core infrastructure (`AiHttpClient` and `AiError`) and module layouts, while delegating deep technical specifics of pipelines and translation engines to its child pages.

Sources: [src-tauri/src/ai/mod.rs:1-25](), [src-tauri/src/ai/client.rs:1-64]()

---

## Architecture and Core Infrastructure

The provider layer centers around `AiHttpClient`, which wraps a configured `reqwest::Client` with robust connection pooling and default `application/json` headers [src-tauri/src/ai/client.rs:23-51](). Setting explicit accept headers prevents OpenAI-compatible gateways from returning Server-Sent Events (SSE) by default [src-tauri/src/ai/client.rs:30-37](). 

Errors across all providers are unified under the `AiError` enum, handling scenarios ranging from missing credentials and short audio payloads to upstream HTTP status codes and timeouts [src-tauri/src/ai/client.rs:4-20]().

```mermaid
graph TD
    sub-title["Natural Language Space to Code Entity Space: AI Client & Error Infrastructure"]
    ClientReq["User Audio / Text Payload"] -->|Dispatches via| HttpClient[AiHttpClient]
    HttpClient -->|Executes HTTP Request| ReqwestClient["reqwest::Client"]
    ReqwestClient -->|Returns Response| ErrorHandler{{"AiError Handling"}}
    ErrorHandler -->|Missing Credentials| MissingApiKey["AiError::MissingApiKey"]
    ErrorHandler -->|Buffer < 300ms| AudioShort["AiError::AudioTooShort"]
    ErrorHandler -->|HTTP Failures| ApiErr["AiError::Api { status, message }"]
    ErrorHandler -->|Timeouts| Timeout["AiError::Timeout"]
```
Sources: [src-tauri/src/ai/client.rs:1-64]()

```mermaid
graph TD
    sub-title["Module Decomposition of src-tauri/src/ai"]
    ModRoot["src-tauri/src/ai/mod.rs"] --> Client["client.rs: AiHttpClient & AiError"]
    ModRoot --> Provider["provider.rs: AiProvider dispatch"]
    ModRoot --> Catalog["catalog.rs: Model discovery"]
    ModRoot --> Groq["groq.rs: STT & Pipeline"]
    ModRoot --> OpenRouter["openrouter.rs: OpenRouter integration"]
    ModRoot --> Translate["translate.rs: Translation engine"]
    ModRoot --> Fallback["fallback.rs: LocalPolisher"]
    ModRoot --> Prompts["prompts.rs: System prompts"]
```
Sources: [src-tauri/src/ai/mod.rs:1-25]()

---

## Subsystems & Child Pages

The AI provider layer delegates its heavy lifting to two primary child subsystems:

1. **STT & Grammar Polish Providers**: Handles Groq, OpenRouter, and custom OpenAI-compatible endpoints, implementing `transcribe_with_provider`, `run_pipeline`, base URL normalization, zero-PII logging, and local fallback mechanisms. For details, see [STT & Grammar Polish Providers](STT-and-Grammar-Polish-Providers).
2. **Translation Engine**: Manages Google Translate RPC calls and LLM-backed chat translations, language code mapping, and reasoning-content extraction. For details, see [Translation Engine](Translation-Engine).

Sources: [src-tauri/src/ai/mod.rs:10-25]()

---
