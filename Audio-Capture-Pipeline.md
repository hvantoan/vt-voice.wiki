# Audio Capture Pipeline

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src-tauri/examples/verify_hotkey.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/examples/verify_hotkey.rs)
- [src-tauri/src/hotkey/hook.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/hotkey/hook.rs)
- [src-tauri/src/hotkey/types.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/hotkey/types.rs)
- [src-tauri/src/lib.rs](https://github.com/hvantoan/vt-voice/blob/main/src-tauri/src/lib.rs)
- [src/components/settings/AudioTab.tsx](https://github.com/hvantoan/vt-voice/blob/main/src/components/settings/AudioTab.tsx)

</details>



## Purpose and Scope
The Audio Capture Pipeline subsystem is responsible for microphone device enumeration, real-time audio sample capture using `cpal`, ring-buffering, resampling, WAV container encoding, Voice Activity Detection (VAD) timeout management, and live microphone testing streams. It bridges hardware audio input interfaces with the Tauri backend state (`AppState`) and the frontend settings UI (`AudioTab`).

Sources: `[src-tauri/src/lib.rs:83-100]`, `[src/components/settings/AudioTab.tsx:30-110]()`

---

## 1. Device Enumeration and Selection

The backend exposes a Tauri command `get_audio_devices` which queries the system audio host via `audio::list_input_devices()` to discover available microphone inputs and identify default capture devices.

```
+-----------------------------------+        +-----------------------------------+
| AudioTab.tsx                      |        | lib.rs                            |
| [useEffect]                       |        | [get_audio_devices]               |
+-----------------------------------+        +-----------------------------------+
                  |                                            |
                  |-- invoke<AudioDevice[]>("get_audio_devices") ->|
                  |                                            |-- audio::list_input_devices()
                  |<-- returns Vec<AudioDevice> ---------------|
```

*Title: Device Enumeration Flow*
Sources: `[src-tauri/src/lib.rs:83-85]`, `[src/components/settings/AudioTab.tsx:49-62]()`

The frontend receives a vector of `AudioDevice` structs containing an `id`, human-readable `name`, and an `is_default` boolean flag. If no device is explicitly selected by the user, the component automatically falls back to the system default device.

Sources: `[src/components/settings/AudioTab.tsx:16-20]`, `[src/components/settings/AudioTab.tsx:51-58]()`

---

## 2. Microphone Test Streams and Recorder Control

To allow users to verify their microphone input levels before recording, the backend provides `start_test_mic` and `stop_test_mic` commands. These methods acquire a lock on the `audio_recorder` inside `AppState` and initiate or terminate a cpal capture stream.

```
+-----------------------------------+        +-----------------------------------+
| AudioTab.tsx                      |        | lib.rs & AppState                 |
| [toggleTestMic]                   |        | [start_test_mic]                  |
+-----------------------------------+        +-----------------------------------+
                  |                                            |
                  |-- invoke("start_test_mic", { deviceName }) |
                  |------------------------------------------->|
                  |                                            |-- state.audio_recorder.lock()
                  |                                            |-- recorder.start(App, device)
```

*Title: Microphone Test Stream Activation*
Sources: `[src-tauri/src/lib.rs:88-100]`, `[src/components/settings/AudioTab.tsx:85-109]()`

During a mic test session, the audio recorder streams raw audio chunks, calculates amplitude or RMS levels, and emits real-time events (`audio-level`) to the frontend window.

Sources: `[src-tauri/src/lib.rs:88-93]`, `[src/components/settings/AudioTab.tsx:65-74]()`

---

## 3. Real-Time Metering and Ring Buffer / Resampling Architecture

When capturing audio for transcription or mic testing, incoming PCM frames from `cpal` often arrive at hardware-native sample rates (e.g., 44.1kHz or 48kHz). The capture pipeline handles sample rate conversion (resampling) to target inference requirements (typically 16kHz mono WAV) and utilizes bounded ring buffers to prevent memory bloat during long utterances.

```
+-----------------------------------+
| cpal::Stream                      |
| [HardwareInputBuffer]             |
+-----------------------------------+
                  |
                  v (Raw PCM Frames)
+-----------------------------------+
| audio::AudioRecorder              |
| [RingBuffer & Resampler]          |
+-----------------------------------+
         |                    |
         v (Level Metering)   v (Resampled PCM)
+-------------------+   +-------------------+
| emit("audio-level")|   | WAV Encoder       |
+-------------------+   +-------------------+
         |                    |
         v                    v
+-------------------+   +-------------------+
| AudioTab.tsx      |   | STT / AI Provider |
| [Level Meter Bar] |   | [Payload Delivery]|
+-------------------+   +-------------------+
```

*Title: Audio Capture, Resampling, and Metering Pipeline*
Sources: `[src-tauri/src/lib.rs:88-100]`, `[src/components/settings/AudioTab.tsx:65-74]`, `[src/components/settings/AudioTab.tsx:181-185]()`

The frontend renders this live level via a progress bar element bound to the `currentLevel` state variable, which normalizes incoming float values between `0.0` and `1.0`.

Sources: `[src/components/settings/AudioTab.tsx:39-41]`, `[src/components/settings/AudioTab.tsx:65-68]`, `[src/components/settings/AudioTab.tsx:181-185]()`

---

## 4. WAV Encoding and VAD Timeout Configuration

Once audio is captured and resampled, it is encoded into standard WAV format in memory before being dispatched to STT endpoints. Additionally, the capture pipeline respects Voice Activity Detection (VAD) settings configured by the user.

| Parameter / Setting | Type | Role in Pipeline |
| :--- | :--- | :--- |
| `vadTimeout` | `number` (ms) | Duration of silence before VAD automatically cuts off transcription recording. Managed via `AudioTab` props. |
| `selectedDevice` | `string \| null` | Target microphone input device identifier passed to `start_test_mic` or transcription routines. |
| `AudioDevice` | Struct | Represents hardware properties (`id`, `name`, `is_default`). |

Sources: `[src-tauri/src/lib.rs:83-85]`, `[src/components/settings/AudioTab.tsx:22-36]()`

---
