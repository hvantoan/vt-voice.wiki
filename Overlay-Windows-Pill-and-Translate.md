# Overlay Windows (Pill & Translate)

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [docs/verification-guide.md](https://github.com/hvantoan/vt-voice/blob/main/docs/verification-guide.md)
- [docs/wireframe/index.html](https://github.com/hvantoan/vt-voice/blob/main/docs/wireframe/index.html)
- [docs/wireframe/overlay.html](https://github.com/hvantoan/vt-voice/blob/main/docs/wireframe/overlay.html)
- [src/components/OverlayPill.tsx](https://github.com/hvantoan/vt-voice/blob/main/src/components/OverlayPill.tsx)
- [src/components/TranslateOverlay.tsx](https://github.com/hvantoan/vt-voice/blob/main/src/components/TranslateOverlay.tsx)
- [src/locales/en.json](https://github.com/hvantoan/vt-voice/blob/main/src/locales/en.json)
- [src/locales/vi.json](https://github.com/hvantoan/vt-voice/blob/main/src/locales/vi.json)
- [src/main.tsx](https://github.com/hvantoan/vt-voice/blob/main/src/main.tsx)

</details>



## Purpose and Scope

This document specifies the technical implementation of the frontend overlay windows in `vt-voice`: the **OverlayPill** (`src/components/OverlayPill.tsx`) and the **TranslateOverlay** (`src/components/TranslateOverlay.tsx`). These overlay windows operate as lightweight, non-activating Tauri webviews that provide real-time visual feedback during speech-to-text recording, audio waveform visualization, error reporting, and instant selection translation.

Sources: `src/components/OverlayPill.tsx:1-15` `[src/components/TranslateOverlay.tsx:1-25]()`

---

## 1. OverlayPill Recording Indicator

The `OverlayPill` component functions as a floating status indicator anchored at the bottom-center of the Windows desktop. It reflects state transitions emitted by the Rust backend daemon and visualizes live audio capture via root-mean-square (RMS) level events.

### State Machine & IPC Listeners

The component subscribes to two primary Tauri event streams upon mount:
1. `overlay-state`: Receives `OverlayPayload` objects containing an `OverlayStatus` (`idle`, `listening`, `processing`, `pasted`, or `error`) and optional error messages.
2. `audio-level`: Receives real-time floating-point RMS volume metrics (`0.0` to `1.0`) to animate the active waveform bars.

```mermaid
graph TD
    subcode ["Code Entity Space"]
        RustDaemon["Rust Backend Daemon"] -->| "overlay-state" | ListenState["listen<OverlayPayload> src/components/OverlayPill.tsx"]
        RustAudio["Audio Pipeline / cpal"] -->| "audio-level" | ListenAudio["listen<number> src/components/OverlayPill.tsx"]
        ListenState --> SetStatus["setStatus() & setErrorMessage()"]
        ListenAudio --> SetLevel["setAudioLevel()"]
        SetStatus --> RenderPill ["OverlayPill Component Render"]
        SetLevel --> RenderPill
    end

    sub natural ["Natural Language Space"]
        VoiceTrigger["User Triggers Push-to-Talk"] --> Record["Capture Audio & Stream Levels"]
        Record --> Process["Send to AI Provider & Paste Text"]
    end

    VoiceTrigger -.-> RustDaemon
    Record -.-> RustAudio
```
Sources: `src/components/OverlayPill.tsx:31-49` `[src/components/OverlayPill.tsx:1-14]()`

### Dynamic Waveform Visualization

When the status is set to `listening`, `OverlayPill` calculates heights for a 5-bar visualizer using weighted multipliers across the incoming `audioLevel` value:

```typescript
const calculateBarHeight = (barIndex: number): number => {
  const weights = [0.7, 1.0, 1.3, 0.9, 0.6];
  const baseHeight = 4;
  const maxHeight = 22;
  const dynamic = audioLevel * (maxHeight - baseHeight) * weights[barIndex];
  return Math.min(maxHeight, Math.max(baseHeight, Math.round(baseHeight + dynamic)));
};
```
Sources: `src/components/OverlayPill.tsx:55-63` `[src/components/OverlayPill.tsx:113-126]()`

---

## 2. TranslateOverlay Architecture & IPC Data Flow

The `TranslateOverlay` component provides a draggable, resizable text translation workspace. It listens for translation triggers initiated by hotkeys or context menus.

### IPC Event Subscriptions

The overlay manages incoming translation payloads and results through event listeners mapped to Tauri IPC channels:

```mermaid
sequenceDiagram
    autonumber
    participant Rust as Rust Backend
    participant Win as TranslateOverlay.tsx
    participant UI as React State

    Note over Rust,Win: User triggers Selection Translation Hotkey
    Rust->>Win: emit("translate:payload", TranslatePayload)
    Win->>UI: setSource(), setLoading(true), startTimeRef.now()
    
    Note over Rust,Win: API translation call resolves
    Rust->>Win: emit("translate:result", TranslateResult)
    Win->>UI: setTranslated(), setDetectedLang(), setLoading(false)
```
Sources: `src/components/TranslateOverlay.tsx:113-147` `[src/components/TranslateOverlay.tsx:18-31]()`

---

## 3. Auto-Resize Textarea Mechanics

Both source and translated text display boxes utilize an automated textarea sizing helper (`autoResizeTextarea`) that computes content line height, padding, and border measurements to dynamically expand or contract the component container between 3 and 10 lines of text.

```typescript
const autoResizeTextarea = (textarea: HTMLTextAreaElement | null) => {
  if (!textarea) return;
  textarea.style.height = "auto";
  const style = window.getComputedStyle(textarea);
  const lineHeight = parseFloat(style.lineHeight) || 16;
  const paddingTop = parseFloat(style.paddingTop) || 8;
  const paddingBottom = parseFloat(style.paddingBottom) || 8;
  const borderTop = parseFloat(style.borderTopWidth) || 1;
  const borderBottom = parseFloat(style.borderBottomWidth) || 1;
  const paddingAndBorder = paddingTop + paddingBottom + borderTop + borderBottom;

  const minHeight = Math.ceil(lineHeight * 3 + paddingAndBorder);
  const maxHeight = Math.ceil(lineHeight * 10 + paddingAndBorder);

  const nextHeight = Math.min(Math.max(textarea.scrollHeight, minHeight), maxHeight);
  textarea.style.height = `${nextHeight}px`;
};
```
Sources: `src/components/TranslateOverlay.tsx:78-94` `[src/components/TranslateOverlay.tsx:96-102]()`

---

## 4. Language Pills & Target Selection

The translation overlay features language toggle pills (`TARGET_LANGS`) supporting Vietnamese (`vi`), English (`en`), Japanese (`ja`), Chinese (`zh`), and Korean (`ko`). When a user selects a target language pill, `handleSelectTargetLang` invokes the backend translation pipeline with the updated target code.

```typescript
const TARGET_LANGS = [
  { code: "vi", labelKey: "translate.lang_vi", short: "VI" },
  { code: "en", labelKey: "translate.lang_en", short: "EN" },
  { code: "ja", labelKey: "translate.lang_ja", short: "JA" },
  { code: "zh", labelKey: "translate.lang_zh", short: "ZH" },
  { code: "ko", labelKey: "translate.lang_ko", short: "KO" },
] as const;
```
Sources: `src/components/TranslateOverlay.tsx:43-49` `[src/components/TranslateOverlay.tsx:191-215]()`

---

## 5. Error Mapping & Localization Integration

Errors originating from IPC calls or network timeouts in both `OverlayPill` and `TranslateOverlay` are passed through `translateIpcError` to map raw error codes to localized strings defined in `src/locales/en.json` and `src/locales/vi.json`.

```mermaid
graph TD
    subcode ["Code Entity Space"]
        ErrorString["Raw IPC Error String"] --> Mapper["translateIpcError src/lib/ipcErrorMapper.ts"]
        TFn["useI18n() t() function"] --> Mapper
        LocaleEN["src/locales/en.json"] --> TFn
        LocaleVI["src/locales/vi.json"] --> TFn
        Mapper --> RenderError ["Rendered UI Error Message"]
    end

    sub natural ["Natural Language Space"]
        Failure["AI Provider Connection Timeout / Bad Key"] --> Catch["Catch IPC Exception in Webview"]
        Catch --> Display["Display Localized User-Facing Warning"]
    end

    Failure -.-> ErrorString
```
Sources: `src/components/OverlayPill.tsx:102-109` `[src/locales/en.json:1-21]()` `[src/locales/vi.json:1-21]()`

---
