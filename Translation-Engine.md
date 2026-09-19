# Translation Engine

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src-tauri/examples/verify_translate_negotiation.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/examples/verify_translate_negotiation.rs)
- [src-tauri/src/ai/translate.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/ai/translate.rs)
- [src-tauri/src/daemon/translate_overlay.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/daemon/translate_overlay.rs)
- [src-tauri/tests/translate_tests.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/tests/translate_tests.rs)

</details>



The translation engine subsystem (`src-tauri/src/ai/translate.rs`) provides multi-provider text translation capabilities for `vt-voice`. It supports two distinct translation backends: a zero-configuration Google Translate RPC client (`translate_google_with_langs`) and an OpenAI-compatible LLM chat translation client (`translate_chat_with_lang`). This subsystem also manages language mappings, detected language parsing, robust timeout handling, IPC event emission through the translation overlay daemon (`src-tauri/src/daemon/translate_overlay.rs`), and verification workflows.

---

## 1. Google Translate RPC & Language Mapping

The Google Translate RPC implementation accesses the public endpoint `https://translate.googleapis.com/translate_a/single` using a custom query parameter serializer (`urlencode`) to avoid external percent-encoding dependencies [src-tauri/src/ai/translate.rs:51-56, src-tauri/src/ai/translate.rs:109-121]().

### Core Functions & Data Structures
* `TranslationResult`: Struct containing `translated_text` (`String`) and `detected_lang` (`Option<String>`) [src-tauri/src/ai/translate.rs:9-13]().
* `translate_google`: Backward-compatible wrapper targeting Vietnamese (`vi`) with automatic source language detection (`auto`) [src-tauri/src/ai/translate.rs:18-22]().
* `translate_google_with_langs`: Main asynchronous function executing the HTTP GET request with a 60-second timeout (`TRANSLATE_TIMEOUT_SECS`) [src-tauri/src/ai/translate.rs:25-70]().
* `parse_google_response_with_lang`: Parses the multi-dimensional JSON response array, extracting text chunks from index `0` and the detected source language code from index `2` [src-tauri/src/ai/translate.rs:124-149]().

```mermaid
graph TD
    InputText["UserInputText"] -->|translate_google_with_langs| UrlEncode["urlencode(trimmed)"]
    UrlEncode -->|HttpGet| GoogleEndpoint["https://translate.googleapis.com/translate_a/single"]
    GoogleEndpoint -->|HttpResponse| ParseResp["parse_google_response_with_lang"]
    ParseResp -->|ExtractRows| ExtractText["Extract Translated Segments"]
    ParseResp -->|ExtractIndex2| DetectLang["Extract detected_lang"]
    ExtractText --> Result["TranslationResult"]
    DetectLang --> Result
```
*Sources: [src-tauri/src/ai/translate.rs:25-149]()*

---

## 2. LLM Chat Translation & Reasoning-Content Handling

When users configure OpenAI-compatible custom endpoints or commercial providers (such as Groq, OpenRouter, or local LLMs) for translation, `vt-voice` routes requests through `translate_chat_with_lang` [src-tauri/src/ai/translate.rs:168-189]().

### Implementation Details
* **API Key Validation**: Rejects empty API keys immediately with `AiError::MissingApiKey` [src-tauri/src/ai/translate.rs:176-185]().
* **Content Negotiation**: Ensures proper JSON content type handling to prevent gateways from defaulting to Server-Sent Events (`text/event-stream`), which previously caused `AiError::ParseError` regressions [src-tauri/examples/verify_translate_negotiation.rs:1-10]().
* **Error Mapping**: Integrates with `AiHttpClient` and `sanitize_error_message` to standardize network, timeout, and API errors [src-tauri/src/ai/translate.rs:4-6]().

```mermaid
graph TD
    ChatInput["translate_chat_with_lang"] --> ValidateKey["Verify API Key"]
    ValidateKey -->|Valid| BuildPayload["Construct Chat Completion Payload"]
    BuildPayload -->|AiHttpClient| Endpoint["POST /v1/chat/completions"]
    Endpoint -->|Response| ParseJSON["Parse JSON Choices"]
    ParseJSON --> ExtractContent["Extract message.content"]
    ExtractContent --> TrimmedOutput["Trimmed Translated String"]
```
*Sources: [src-tauri/src/ai/translate.rs:168-189]()*

---

## 3. Translate Overlay & Daemon Integration

The translation overlay window (`translate-overlay`) is managed by `TranslateOverlayController` in `src-tauri/src/daemon/translate_overlay.rs` [src-tauri/src/daemon/translate_overlay.rs:35-90](). It provides a non-activating popover UI that displays source text, target language state, loading indicators, and translation outcomes.

### Key Controller Methods & Payloads
* `TranslatePayload`: Emitted via Tauri IPC (`translate:payload`) when a translation task initiates, carrying `sourceText`, `sourceLang`, `targetLang`, `isLoading`, and `error` [src-tauri/src/daemon/translate_overlay.rs:12-20, src-tauri/src/daemon/translate_overlay.rs:74-76]().
* `TranslateResult`: Emitted via IPC (`translate:result`) upon completion, containing `translatedText`, `isLoading`, `detectedLang`, and `targetLang` [src-tauri/src/daemon/translate_overlay.rs:22-32, src-tauri/src/daemon/translate_overlay.rs:78-80]().
* `TranslateOverlayController::show_at_cursor`: Applies physical window sizing (`window_size_physical`), calculates cursor position via Win32 interop, assigns handle IDs (`set_translate_overlay_hwnd`), and displays the window non-activatably [src-tauri/src/daemon/translate_overlay.rs:60-72, src-tauri/src/daemon/translate_overlay.rs:94-106]().

```mermaid
graph TD
    TriggerEvent["Translate Shortcut Triggered"] --> Controller["TranslateOverlayController::show_at_cursor"]
    Controller --> GetWindow["AppHandle::get_webview_window(translate-overlay)"]
    GetWindow --> GetHwnd["window.hwnd()"]
    GetHwnd --> ApplyStyles["apply_overlay_styles"]
    GetHwnd --> CalcSize["window_size_physical"]
    CalcSize --> Position["position_overlay_at_cursor"]
    Position --> Show["show_window_no_activate"]
    Show --> EmitPayload["Emit translate:payload"]
    EmitPayload --> EmitResult["Emit translate:result"]
```
*Sources: [src-tauri/src/daemon/translate_overlay.rs:35-90]()*

---

## 4. Testing Strategy & Verification Examples

The translation engine is validated via unit tests, hermetic canned response checks, and end-to-end integration probes.

### Test Suites & Probes
* `src-tauri/tests/translate_tests.rs`: Contains hermetic unit tests (`google_parser_canned`, `chat_parser_canned`) using hardcoded JSON payloads to verify parser resilience without live network dependencies, alongside `#[ignore]` live test stubs (`google_live`, `chat_live`) [src-tauri/tests/translate_tests.rs:1-39]().
* `src-tauri/examples/verify_translate_negotiation.rs`: An end-to-end integration probe (`cargo run --example verify_translate_negotiation`) that tests content negotiation against live OpenAI-compatible proxies (such as 9router), ensuring requests properly negotiate `Accept: application/json` and avoid SSE parse errors [src-tauri/examples/verify_translate_negotiation.rs:1-155]().

```mermaid
graph TD
    TestRunner["Test Suite Execution"] --> HermeticTests["src-tauri/tests/translate_tests.rs"]
    TestRunner --> LiveProbes["src-tauri/examples/verify_translate_negotiation.rs"]
    HermeticTests --> CannedGoogle["google_parser_canned"]
    HermeticTests --> CannedChat["chat_parser_canned"]
    LiveProbes --> GatewayCheck["verify_translate_negotiation"]
    GatewayCheck --> PolishEndpoint["polish_with_endpoint"]
    GatewayCheck --> ChatWithLang["translate_chat_with_lang"]
```
*Sources: [src-tauri/tests/translate_tests.rs:1-53](), [src-tauri/examples/verify_translate_negotiation.rs:1-125]()*

---
