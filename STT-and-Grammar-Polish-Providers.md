# STT & Grammar Polish Providers

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src-tauri/examples/verify_logging_safety.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/examples/verify_logging_safety.rs)
- [src-tauri/examples/verify_provider_auth.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/examples/verify_provider_auth.rs)
- [src-tauri/src/ai/groq.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/ai/groq.rs)
- [src-tauri/src/ai/openrouter.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/ai/openrouter.rs)
- [src-tauri/src/ai/provider.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/ai/provider.rs)

</details>



## Purpose and Scope
This page documents the speech-to-text (STT) and grammar polishing provider layer within the `vt-voice` Rust backend (`src-tauri/src/ai/`). It covers provider abstraction (`AiProvider`), Groq and OpenRouter/custom OpenAI-compatible endpoint integrations, transcription dispatching (`transcribe_with_provider`, `transcribe_openrouter`), the execution pipeline (`run_pipeline`), base URL normalization, zero-PII logging safety guards, and automatic fallback mechanisms.

---

## 1. Provider Architecture & Enum Dispatch

The backend abstracts AI providers using the `AiProvider` enum, which supports Groq, OpenRouter, and arbitrary OpenAI-compatible custom endpoints with optional path overrides.

```rust
pub enum AiProvider {
    Groq,
    OpenRouter,
    Custom(Option<String>),
}
```

Provider parsing and string serialization are handled via `AiProvider::from_str` and `AiProvider::as_str`, mapping configuration identifiers to specific integration pathways.

```mermaid
graph TD
    A["ConfigInput"] --> B["AiProvider::from_str"]
    B --> C["AiProvider::Groq"]
    B --> D["AiProvider::OpenRouter"]
    B --> E["AiProvider::Custom(Option<String>)"]
    C --> F["groq::transcribe"]
    D --> G["openrouter::transcribe_openrouter"]
    E --> H["provider::transcribe_with_endpoint"]

    subgraph "Code Entity Space"
    B
    C
    D
    E
    F
    G
    H
    end
```
*Sources: [src-tauri/src/ai/provider.rs:5-10](), [src-tauri/src/ai/provider.rs:40-56]()*

---

## 2. Audio Transcription Subsystem

Audio capture buffers are converted into WAV format and submitted to provider APIs. Transcription functions enforce minimum audio length constraints (44-byte WAV header plus at least 300ms of 16kHz 16-bit mono PCM, totaling 4,844 bytes) to prevent empty API requests.

- **Groq STT (`groq::transcribe`)**: Posts multipart form data to `https://api.groq.com/openai/v1/audio/transcriptions` using `whisper-large-v3-turbo` with `temperature: 0.0` and Vietnamese (`vi`) language hints combined with custom vocabulary prompts.
- **OpenRouter & Custom STT (`openrouter::transcribe_openrouter`)**: Targets `https://openrouter.ai/api/v1/audio/transcriptions` or a normalized custom endpoint, attaching required HTTP referer headers for OpenRouter routing.
- **Unified Dispatch (`provider::transcribe_with_endpoint`)**: Wraps arbitrary endpoint calls with telemetry, timing, and error classification.

```mermaid
graph TD
    A["AudioWavBytes"] --> B["transcribe"]
    B --> C{"AudioLengthCheck"}
    C -->|"< 4844 bytes"| D["AiError::AudioTooShort"]
    C -->|">= 4844 bytes"| E["ReqwestMultipartForm"]
    E --> F["GroqOrOpenRouterApiEndpoint"]
    F --> G["WhisperResponseJson"]
    G --> H["TextOutput"]

    subgraph "Code Entity Space"
    B
    C
    D
    E
    F
    G
    H
    end
```
*Sources: [src-tauri/src/ai/groq.rs:25-84](), [src-tauri/src/ai/openrouter.rs:32-122](), [src-tauri/src/ai/provider.rs:142-191]()*

---

## 3. Grammar Polishing Pipeline & Local Fallback

The complete execution workflow is coordinated by `run_pipeline`, which sequences transcription followed by LLM-based grammar polishing. If the remote LLM polish call fails, the pipeline automatically degrades to a deterministic local polisher (`LocalPolisher`).

```rust
pub struct AiPipelineResult {
    pub raw_text: String,
    pub polished_text: String,
    pub duration_ms: u64,
}
```

1. **Step 1**: Transcribe audio bytes via `transcribe`. If the raw transcript is empty, the pipeline returns immediately.
2. **Step 2**: Polish text via `polish_grammar` (targeting `llama-3.3-70b-versatile` on Groq or equivalent chat completion endpoints).
3. **Step 3**: Catch any `AiError` during polishing, log a warning with `error_kind`, and invoke `LocalPolisher::polish(&raw_text)`.

*Sources: [src-tauri/src/ai/groq.rs:13-17](), [src-tauri/src/ai/groq.rs:134-172]()*

---

## 4. Base URL Normalization & Endpoint Routing

Custom OpenAI-compatible endpoints can be supplied with varying suffixes (e.g., `/models`, `/audio/transcriptions`, `/chat/completions`, or trailing slashes). The `normalize_base_url` utility strips these suffixes iteratively to guarantee a consistent root URL before appending API paths.

```rust
pub fn normalize_base_url(base_url: &str) -> String {
    const SUFFIXES: &[&str] = &[
        "/audio/transcriptions",
        "/chat/completions",
        "/models",
    ];
    // Strips matching suffixes and trailing slashes
}
```

*Sources: [src-tauri/src/ai/provider.rs:75-96](), [src-tauri/examples/verify_provider_auth.rs:18-39]()*

---

## 5. Zero-PII Logging & Credential Masking

To ensure user transcripts, prompts, and API keys are never exposed in log output, the AI provider layer implements strict zero-PII logging rules and error sanitization:

- **`error_kind`**: Maps detailed `AiError` variants into sanitized category strings (`missing_api_key`, `audio_too_short`, `timeout`, `network`, `bad_request`, `rate_limit`, etc.).
- **`sanitize_base_url_for_log`**: Rebuilds URLs to include only `scheme://host[:port]/path`, discarding query parameters, fragments, and user credentials (`user:pass@`).
- **`sanitize_error_message`**: Redacts active API keys from raw HTTP response error bodies (`[REDACTED_API_KEY]`).
- **Audit Rules**: Static assertions check that log macro invocations only interpolate metadata labels (`base_url`, `model`, `duration_ms`, `error_kind`, `text_len`, `audio_size_bytes`) and never raw transcripts or credentials.

```mermaid
graph TD
    A["RawErrorOrResponse"] --> B["error_kind"]
    A --> C["sanitize_base_url_for_log"]
    A --> D["sanitize_error_message"]
    B --> E["SanitizedErrorKindString"]
    C --> F["SafeLoggableBaseUrl"]
    D --> G["RedactedApiKeyMessage"]
    E --> H["LogMacroInvocation"]
    F --> H
    G --> H

    subgraph "Code Entity Space"
    B
    C
    D
    E
    F
    G
    H
    end
```
*Sources: [src-tauri/src/ai/provider.rs:12-38](), [src-tauri/src/ai/provider.rs:61-71](), [src-tauri/src/ai/openrouter.rs:21-29](), [src-tauri/examples/verify_logging_safety.rs:24-64]()*

---
