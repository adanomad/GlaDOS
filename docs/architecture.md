# System Architecture

GLaDOS is built on Marvin Minsky's **Society of Mind** architecture, where multiple specialized agents contribute to a unified intelligence. Rather than a single monolithic AI, GLaDOS assembles a dynamic context from independent subagents (emotion, memory, observation) for each LLM interaction.

## Society of Mind Overview

Each subagent runs its own loop, processes its domain independently, and writes outputs to shared **slots**. The main agent reads all slot contents as part of its context, giving it awareness of emotional state, environment, memory, and more — without coupling these systems together.

```mermaid
flowchart TB
    subgraph Minds["Subagents (Minds)"]
        E[Emotion Agent]
        O[Observer Agent]
        C[Compaction Agent]
        W[Weather / News]
    end

    subgraph Slots["Shared Slots"]
        S1["[emotion] excited, engaged"]
        S2["[observer] modifiers active"]
        S3["[weather] 22°C, sunny"]
    end

    Minds --> Slots
    Slots --> CTX[Context Builder]
    CTX --> LLM[Main LLM Agent]
    USER[User Input] --> LLM
    LLM --> TTS[Speech Output]
```

## Two-Lane LLM Orchestration

GLaDOS separates user-facing and background inference into two independent lanes:

```mermaid
flowchart LR
    A[User Input<br>speech / text] --> B[Priority Lane<br>1 dedicated worker]
    C[Autonomy Loop<br>subagents / jobs] --> D[Autonomy Lane<br>N pooled workers]
    B --> E[TTS → Audio]
    D --> E
```

- **Priority lane**: A single dedicated LLM worker that handles user input. User requests are never blocked by background work.
- **Autonomy lane**: A configurable pool of 1–16 workers (default 2) for background processing — autonomy ticks, subagent LLM calls, and background jobs.

Both lanes share the TTS and audio output pipeline.

## Thread Architecture

All components run in dedicated threads connected by `queue.Queue` instances.

| Thread | Class | Daemon | Shutdown Priority | Purpose |
|--------|-------|--------|-------------------|---------|
| `SpeechListener` | `SpeechListener` | Yes | INPUT | VAD → ASR transcription |
| `TextListener` | `TextListener` | Yes | INPUT | stdin / TUI text input |
| `LLMProcessor` | `LanguageModelProcessor` | No | PROCESSING | Priority lane LLM inference |
| `LLMProcessorAutonomy-N` | `LanguageModelProcessor` | No | PROCESSING | Autonomy lane LLM inference (1–16 workers) |
| `ToolExecutor` | `ToolExecutor` | No | PROCESSING | Native + MCP tool dispatch |
| `TTSSynthesizer` | `TextToSpeechSynthesizer` | No | OUTPUT | Text → audio synthesis |
| `AudioPlayer` | `SpeechPlayer` | No | OUTPUT | Audio playback via sounddevice |
| `AutonomyLoop` | `AutonomyLoop` | Yes | BACKGROUND | Autonomy tick orchestration |
| `AutonomyTicker` | (timer thread) | Yes | BACKGROUND | Periodic tick generation |
| `VisionProcessor` | `VisionProcessor` | Yes | BACKGROUND | Camera capture → FastVLM inference |

**Daemon vs non-daemon**: Daemon threads (`True`) are stateless input threads that can be killed immediately. Non-daemon threads (`False`) have in-flight state (conversation updates, pending audio) and must complete gracefully.

## Queue-Based Message Flow

```mermaid
flowchart LR
    SL[SpeechListener] -->|text| PQ[llm_queue_priority]
    TL[TextListener] -->|text| PQ
    AL[AutonomyLoop] -->|tick| AQ[llm_queue_autonomy]

    PQ --> LLM1[LLMProcessor]
    AQ --> LLM2[LLMProcessor<br>Autonomy 1..N]

    LLM1 -->|tool calls| TCQ[tool_calls_queue]
    LLM2 -->|tool calls| TCQ
    TCQ --> TE[ToolExecutor]
    TE -->|results| PQ
    TE -->|results| AQ

    LLM1 -->|text| TQ[tts_queue]
    LLM2 -->|text| TQ
    TQ --> TTS[TTSSynthesizer]
    TTS -->|audio| AAQ[audio_queue]
    AAQ --> AP[AudioPlayer]
```

### Queue Details

| Queue | Type | Bounded | Connects |
|-------|------|---------|----------|
| `llm_queue_priority` | `Queue[dict]` | Unbounded | Input → Priority LLM worker |
| `llm_queue_autonomy` | `Queue[dict]` | Configurable | Autonomy → Autonomy LLM workers |
| `tool_calls_queue` | `Queue[dict]` | Unbounded | LLM → ToolExecutor |
| `tts_queue` | `Queue[str]` | Unbounded | LLM → TTSSynthesizer |
| `audio_queue` | `Queue[AudioMessage]` | Unbounded | TTSSynthesizer → AudioPlayer |

## Shutdown Orchestration

Shutdown proceeds in priority phases, each fully completing before the next begins:

```mermaid
flowchart LR
    A["1. INPUT<br>Stop listeners"] --> B["2. PROCESSING<br>Drain LLM + tools"]
    B --> C["3. OUTPUT<br>Drain TTS + audio"]
    C --> D["4. BACKGROUND<br>Abandon autonomy"]
    D --> E["5. CLEANUP<br>Final teardown"]
```

| Phase | Priority | Components | Behavior |
|-------|----------|------------|----------|
| INPUT | 1 | SpeechListener, TextListener | Stop accepting new work |
| PROCESSING | 2 | LLMProcessor, ToolExecutor | Complete in-flight work, drain queues |
| OUTPUT | 3 | TTSSynthesizer, AudioPlayer | Complete pending output |
| BACKGROUND | 4 | AutonomyLoop, VisionProcessor | Can safely abandon |
| CLEANUP | 5 | (final operations) | Final teardown |

The `ShutdownOrchestrator` manages this process with configurable timeouts (global: 30s, per-phase: 10s). For each group, it drains component queues first, then joins threads.

## Context Building Pipeline

Each LLM request assembles context from registered sources, ordered by priority (higher = earlier in context):

| Priority | Source | Content |
|----------|--------|---------|
| 10 | `preferences` | User preferences (name, language, etc.) |
| 8 | `slots` | Autonomy slot summaries (weather, news, etc.) |
| 7 | `memory` | Relevant long-term memories |
| 5 | `emotion` | Current PAD emotional state |
| 5 | `knowledge` | Local knowledge notes |
| 3 | `constitution` | Constitutional behavioral modifiers |

The `ContextBuilder` calls each source function on every request. Sources returning `None` are skipped. The resulting system messages are prepended to the conversation before sending to the LLM.

The full message assembly order:
1. Personality preprompt (system/user/assistant messages)
2. Context builder system messages (table above)
3. MCP resource messages (cached, TTL-based)
4. Conversation history
5. Current user message

## Component Interaction Overview

```mermaid
flowchart TB
    subgraph Input
        MIC[Microphone] --> VAD[VAD] --> ASR[ASR Engine]
        KB[Keyboard/TUI] --> TL[TextListener]
        CAM[Camera] --> VP[VisionProcessor]
    end

    subgraph Processing
        ASR --> SL[SpeechListener]
        SL --> LLM[LLMProcessor<br>Priority]
        TL --> LLM
        VP --> AL[AutonomyLoop]
        AL --> LLMA[LLMProcessor<br>Autonomy]
        LLM --> TE[ToolExecutor]
        LLMA --> TE
        TE --> MCP[MCP Servers]
        TE --> NT[Native Tools]
    end

    subgraph Output
        LLM --> TTS[TTSSynthesizer]
        LLMA --> TTS
        TTS --> SP[SpeechPlayer]
        SP --> SPKR[Speaker]
    end

    subgraph Background
        SM[SubagentManager] --> EA[EmotionAgent]
        SM --> OA[ObserverAgent]
        SM --> CA[CompactionAgent]
        EA --> SS[SlotStore]
        OA --> SS
        SS --> CTX[ContextBuilder]
        CTX --> LLM
        CTX --> LLMA
    end
```

## See Also

- [README](../README.md) — Full project overview
- [autonomy.md](./autonomy.md) — Autonomy loop and subagent details
- [mcp.md](./mcp.md) — MCP tool system
- [audio.md](./audio.md) — Audio pipeline details
