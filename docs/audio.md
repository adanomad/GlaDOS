# Audio Pipeline

GLaDOS uses a fully local audio pipeline with ONNX-based models for voice activity detection, speech recognition, and text-to-speech synthesis. All inference runs on-device with no cloud dependencies.

## Pipeline Overview

```mermaid
flowchart LR
    MIC[Microphone<br>16kHz mono] --> VAD[Silero VAD<br>32ms chunks]
    VAD -->|speech detected| BUF[Pre-activation<br>Buffer 800ms]
    BUF --> ASR[ASR Engine<br>Parakeet ONNX]
    ASR -->|text| LLM[LLM Processor]
    LLM -->|text| TTS[TTS Engine<br>GLaDOS / Kokoro]
    TTS -->|audio| SP[SpeechPlayer<br>sounddevice]
    SP --> SPKR[Speaker]
```

## Voice Activity Detection (VAD)

GLaDOS uses **Silero VAD** (ONNX) to detect when the user is speaking.

| Parameter | Value |
|-----------|-------|
| Model | Silero VAD (ONNX) |
| Sample rate | 16,000 Hz |
| Chunk size | 32ms (512 samples) |
| Trigger threshold | 0.8 (configurable) |
| Audio format | 16-bit mono float32 |

The VAD processes audio in 32ms chunks. When the VAD confidence exceeds the threshold (default 0.8), the system transitions to recording mode and begins accumulating audio for ASR.

### Pre-Activation Buffer

A rolling buffer captures audio **before** VAD triggers, preventing the loss of word beginnings:

- **Buffer size**: 800ms (25 chunks at 32ms each)
- **Implementation**: `deque(maxlen=25)` of 32ms audio chunks
- When VAD triggers, the buffer contents are prepended to the recording

### Speech Segmentation

Speech is segmented by silence gaps:

- **Pause limit**: 640ms of silence ends a speech segment
- When the gap counter exceeds `PAUSE_LIMIT / VAD_SIZE` (20 chunks), the accumulated audio is sent to ASR

## ASR Engines

GLaDOS supports two NVIDIA Parakeet ASR engines, selectable via the `asr_engine` config option.

### Parakeet TDT (Token and Duration Transducer)

The default and recommended engine, offering the best accuracy.

| Aspect | Value |
|--------|-------|
| Config value | `asr_engine: "tdt"` |
| Architecture | Encoder + Decoder + Joiner (transducer) |
| Model size | 0.6B parameters |
| Models | `parakeet-tdt-0.6b-v3_encoder.onnx`, `_decoder.onnx`, `_joiner.onnx` |
| Sample rate | 16,000 Hz |
| Backend | ONNX Runtime (CPU/CUDA) |

### Parakeet CTC (Connectionist Temporal Classification)

A lighter alternative with faster inference at the cost of some accuracy.

| Aspect | Value |
|--------|-------|
| Config value | `asr_engine: "ctc"` |
| Architecture | Single encoder with CTC head |
| Model size | 110M parameters |
| Model | `nemo-parakeet_tdt_ctc_110m.onnx` |
| Sample rate | 16,000 Hz |
| Backend | ONNX Runtime (CPU/CUDA) |

Both engines use mel spectrogram preprocessing (16kHz, configurable n_fft, window size, and number of mel bins from model config YAML).

## TTS Engines

The TTS engine is selected by the `voice` config option. Setting `voice: "glados"` uses the GLaDOS engine; any other value selects a Kokoro voice.

### GLaDOS Voice (Piper VITS)

The signature GLaDOS voice from the Portal games.

| Aspect | Value |
|--------|-------|
| Config value | `voice: "glados"` |
| Architecture | Piper VITS (ONNX) |
| Model | `models/TTS/glados.onnx` |
| Sample rate | 22,050 Hz |
| Phonemizer | Custom ONNX phonemizer (`phomenizer_en.onnx`) |
| Pipeline | Text → Phonemizer → VITS → Audio |

### Kokoro (Multi-Voice)

A multi-voice TTS engine supporting various voice styles.

| Aspect | Value |
|--------|-------|
| Config value | `voice: "<voice_name>"` (e.g., `af_bella`, `am_adam`) |
| Architecture | Kokoro ONNX |
| Model | `models/TTS/kokoro-v1.0.fp16.onnx` |
| Sample rate | 24,000 Hz |
| Max phoneme length | 510 |
| Default voice | `af_alloy` |

Available voice prefixes:
- `af_` — Female voices (e.g., `af_bella`, `af_alloy`, `af_nova`, `af_shimmer`)
- `am_` — Male voices (e.g., `am_adam`, `am_echo`, `am_orion`, `am_sage`)

## Interruption Handling

When `interruptible: true` (default), user speech interrupts GLaDOS mid-response:

```mermaid
sequenceDiagram
    participant U as User
    participant VAD as VAD
    participant SP as SpeechPlayer
    participant LLM as LLMProcessor
    participant E as EmotionAgent

    SP->>SP: Playing GLaDOS response
    U->>VAD: Starts speaking
    VAD->>SP: Stop playback
    SP->>SP: Record percentage spoken
    SP->>LLM: Clip response at interruption point
    SP->>E: EmotionEvent("user", "User interrupted me mid-sentence")
    VAD->>LLM: New user input (priority lane)
```

Key behaviors:
1. **Playback stops immediately** when VAD detects speech during output
2. **Response is clipped** — the conversation history records only the portion that was actually spoken
3. **Emotion event fires** — the emotion agent receives an interruption event, which may increase arousal
4. **Priority lane** ensures the new user input is processed immediately

## Wake Word Support

When `wake_word` is configured, GLaDOS only processes speech that contains the wake word.

- **Matching**: Uses Levenshtein distance (edit distance) for fuzzy matching
- **Threshold**: A word matches if its Levenshtein distance to the wake word is small enough
- **Case-insensitive**: Both the transcription and wake word are lowercased before comparison
- **Per-word check**: Each word in the transcription is checked independently

```yaml
wake_word: "glados"  # Only respond when "glados" (or similar) is spoken
```

If the wake word is not detected in the transcription, the input is silently discarded.

## Audio I/O Backend

GLaDOS uses the `sounddevice` library for audio I/O, wrapped in the `AudioProtocol` interface.

```python
class AudioProtocol(Protocol):
    def __init__(self, vad_threshold: float | None = None) -> None: ...
    def start_speaking(self, audio_data, sample_rate=None, text="") -> None: ...
    def measure_percentage_spoken(self, total_samples, sample_rate=None) -> tuple[bool, int]: ...
    def is_speaking(self) -> bool: ...
    def stop_speaking(self) -> None: ...
```

The protocol-based design allows swapping audio backends. Currently `sounddevice` is the only implementation; a `websocket` backend is planned.

## Configuration Reference

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `voice` | string | required | TTS voice: `"glados"` or any Kokoro voice name |
| `asr_engine` | string | required | ASR engine: `"tdt"` (best) or `"ctc"` (faster) |
| `audio_io` | string | required | Audio backend: `"sounddevice"` |
| `interruptible` | bool | required | Allow user to interrupt mid-response |
| `wake_word` | string/null | `null` | Optional wake word for activation |
| `asr_muted` | bool | `false` | Start with ASR muted |
| `tts_enabled` | bool | `true` | Enable TTS output |
| `announcement` | string/null | `null` | Text to speak on startup |

## See Also

- [README](../README.md) — Full project overview
- [architecture.md](./architecture.md) — System architecture and thread model
- [configuration.md](./configuration.md) — Complete configuration reference
