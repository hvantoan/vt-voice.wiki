# Daemon, Overlays & Tray

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/architecture.md](https://github.com/hvantoan/vt-voice/blob/main/docs/architecture.md)
- [docs/research/06-openrouter-local-model-runner.md](https://github.com/hvantoan/vt-voice/blob/main/docs/research/06-openrouter-local-model-runner.md)
- [docs/research/07-pure-stt-vietnamese-english-code-switching.md](https://github.com/hvantoan/vt-voice/blob/main/docs/research/07-pure-stt-vietnamese-english-code-switching.md)
- [index.html](https://github.com/hvantoan/vt-voice/blob/main/index.html)
- [src-tauri/src/ai/translate.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/ai/translate.rs)
- [src-tauri/src/daemon/translate_overlay.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/daemon/translate_overlay.rs)
- [src-tauri/src/daemon/tray.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/daemon/tray.rs)
- [src-tauri/src/daemon/win32.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/daemon/win32.rs)

</details>



## Purpose and Scope
This document details the native daemon infrastructure of `vt-voice`, focusing on the overlay pill controller, the translate overlay window, Win32 non-activating window styling, system tray management, and dynamic locale updates. It covers the inter-process communication (IPC) event flows, native Win32 window positioning algorithms, and localization subsystems operating within the Rust backend (`src-tauri/src/daemon/`).

---

## 1. Overlay Pill & Translate Overlay Architecture

The overlay subsystem manages floating UI components that appear above active windows without stealing input focus. The translation overlay window is governed by `TranslateOverlayController`, which handles window discovery, positioning, visibility states, and event emission [src-tauri/src/daemon/translate_overlay.rs:34-90]().

### IPC Events and Payloads
`TranslateOverlayController` broadcasts state transitions to the webview via Tauri's event emitter (`app.emit`). Two primary structures define the contract between Rust backend controllers and the React frontend overlay components:
*   `TranslatePayload`: Emitted when translation initializes, conveying source text, source/target language codes, loading status, and optional error strings [src-tauri/src/daemon/translate_overlay.rs:14-20]().
*   `TranslateResult`: Emitted upon successful completion, carrying the translated string, completion flag, detected source language, and target language [src-tauri/src/daemon/translate_overlay.rs:25-32]().

### Physical Sizing and HiDPI Handling
To prevent clipping on HiDPI displays, `TranslateOverlayController::show_at_cursor` queries the webview window's physical pixel dimensions using `window_size_physical()` before positioning [src-tauri/src/daemon/translate_overlay.rs:62-67](). This function inspects `outer_size()` and falls back to scaling a logical dimension (`400x270`) by the window's scale factor if outer size dimensions are unavailable [src-tauri/src/daemon/translate_overlay.rs:94-106]().

```mermaid
graph TD
    A["UserTriggerTranslate"] --> B["TranslateOverlayController::show_at_cursor"]
    B --> C["TranslateOverlayController::get_window"]
    C --> D["window_size_physical"]
    D --> E["position_overlay_at_cursor"]
    E --> F["show_window_no_activate"]
    F --> G["set_translate_visible(true)"]
    
    style A fill:none,stroke:#000,stroke-width:2px
    style G fill:none,stroke:#000,stroke-width:2px
```
*Sources: [src-tauri/src/daemon/translate_overlay.rs:34-106]()*

---

## 2. Win32 Non-Activating Window Styles & Positioning

Window behavior on Windows OS is managed via direct Win32 API calls in `src-tauri/src/daemon/win32.rs`. Overlay windows must remain visible above other applications without stealing input focus or activating the taskbar.

### Extended Window Styles
`apply_overlay_styles()` retrieves the existing extended window style using `GetWindowLongPtrW` with `GWL_EXSTYLE` and injects three critical flags [src-tauri/src/daemon/win32.rs:151-160]():
*   `WS_EX_NOACTIVATE`: Prevents the window from taking focus when clicked or shown.
*   `WS_EX_TOOLWINDOW`: Hides the window from the Alt-Tab window switcher.
*   `WS_EX_TOPMOST`: Ensures the window floats above standard application windows.

The window is subsequently positioned with `SetWindowPos` using `HWND_TOPMOST` and `SWP_NOMOVE | SWP_NOSIZE | SWP_NOACTIVATE` [src-tauri/src/daemon/win32.rs:162-170](). Non-activating visibility is enforced via `ShowWindow` with `SW_SHOWNOACTIVATE` [src-tauri/src/daemon/win32.rs:175-179]().

```mermaid
graph TD
    A["apply_overlay_styles(hwnd)"] --> B["GetWindowLongPtrW(hwnd, GWL_EXSTYLE)"]
    B --> C["Bitwise OR: WS_EX_NOACTIVATE | WS_EX_TOOLWINDOW | WS_EX_TOPMOST"]
    C --> D["SetWindowLongPtrW(hwnd, GWL_EXSTYLE, target_style)"]
    D --> E["SetWindowPos(hwnd, HWND_TOPMOST, ..., SWP_NOACTIVATE)"]
    E --> F["show_window_no_activate(hwnd)"]
    F --> G["ShowWindow(hwnd, SW_SHOWNOACTIVATE)"]

    style A fill:none,stroke:#000,stroke-width:2px
    style G fill:none,stroke:#000,stroke-width:2px
```
*Sources: [src-tauri/src/daemon/win32.rs:151-179]()*

### Work-Area Clamping and Edge Flipping
When positioning popovers at the cursor via `position_overlay_at_cursor`, the backend queries the cursor position (`GetCursorPos`), determines the active monitor (`MonitorFromPoint`), and retrieves the monitor work area rectangle (`GetMonitorInfoW`) [src-tauri/src/daemon/win32.rs:44-56](). 

The core calculation is delegated to the pure, unit-testable function `clamp_position()` [src-tauri/src/daemon/win32.rs:18-41]():
1.  Offsets the coordinate below-right of the cursor (`OFFSET_X = 12`, `OFFSET_Y = 20`) [src-tauri/src/daemon/win32.rs:24-28]().
2.  Clamps the horizontal coordinate `x` within `work.left` and `work.right - width` [src-tauri/src/daemon/win32.rs:31]().
3.  Evaluates vertical overflow: if `y + height > work.bottom`, the popover flips above the cursor (`cursor.1 - height - OFFSET_Y`) [src-tauri/src/daemon/win32.rs:34-36]().
4.  Clamps vertical coordinate `y` into `work.top` and `work.bottom - height` [src-tauri/src/daemon/win32.rs:38]().

---

## 3. System Tray Management & Dynamic Localization

The system tray resides in `src-tauri/src/daemon/tray.rs`, providing a background persistence anchor with a localized context menu and dynamic tooltips.

### Tray Lifecycle and State Synchronization
`TrayManager::build()` constructs the system tray icon, binds left-click handlers to restore and focus the main application window, and maps menu item identifiers (`settings`, `quit`) to their respective actions [src-tauri/src/daemon/tray.rs:118-161]().

Localization is managed by `TrayStrings` and `CURRENT_LOCALE` / `CURRENT_STATE` thread-safe mutexes [src-tauri/src/daemon/tray.rs:8-11](). When locale configuration updates, `update_tray_locale()` acquires `TRAY_UPDATE_LOCK`, resolves effective language strings, rebuilds the tray menu, and updates the active tooltip [src-tauri/src/daemon/tray.rs:165-181]().

```mermaid
graph TD
    A["update_tray_locale(app, locale)"] --> B["TrayStrings::resolve_locale(locale)"]
    B --> C["TrayStrings::for_locale(effective)"]
    C --> D["TrayManager::create_menu(app, strings)"]
    D --> E["TRAY_UPDATE_LOCK.lock()"]
    E --> F["tray.set_menu(Some(menu))"]
    F --> G["tray.set_tooltip(tooltip_text)"]

    style A fill:none,stroke:#000,stroke-width:2px
    style G fill:none,stroke:#000,stroke-width:2px
```
*Sources: [src-tauri/src/daemon/tray.rs:165-181]()*

---

## 4. Translation Engine Integration

Supporting the translation overlay, `src-tauri/src/ai/translate.rs` provides dual execution paths: the free Google Translate RPC endpoint and OpenAI-compatible LLM chat completion fallbacks [src-tauri/src/ai/translate.rs:18-164]().

### Google Translate RPC and Response Parsing
`translate_google_with_langs` builds a URL targeting `translate.googleapis.com` with percent-encoded query parameters (`sl`, `tl`, `dt=t`, `q=`) and executes an HTTP GET request with a 60-second timeout [src-tauri/src/ai/translate.rs:25-70](). 

`parse_google_response_with_lang` extracts both the translated text segments from array index `0` and the detected source language code from array index `2` [src-tauri/src/ai/translate.rs:124-149]() yielding a `TranslationResult` struct [src-tauri/src/ai/translate.rs:8-13]().

```mermaid
graph TD
    A["translate_google_with_langs"] --> B["urlencode(trimmed_text)"]
    B --> C["HTTP GET translate.googleapis.com"]
    C --> D["parse_google_response_with_lang"]
    D --> E["Extract segments from index 0"]
    D --> F["Extract detected lang from index 2"]
    E --> G["TranslationResult{translated_text, detected_lang}"]
    F --> G

    style A fill:none,stroke:#000,stroke-width:2px
    style G fill:none,stroke:#000,stroke-width:2px
```
*Sources: [src-tauri/src/ai/translate.rs:25-149]()*

---
