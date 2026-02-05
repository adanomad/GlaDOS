# Emotion System

GLaDOS implements a dual-layer emotion system using the **PAD (Pleasure-Arousal-Dominance)** affect model for reactive emotional responses and **HEXACO** personality traits for persistent character. Emotions influence GLaDOS's behavior through constitutional modifiers that adjust snark level, proactivity, and verbosity.

## PAD Affect Model

Emotional state is represented in three-dimensional PAD space, where each dimension ranges from **-1.0 to +1.0**:

| Dimension | Negative | Neutral | Positive |
|-----------|----------|---------|----------|
| **Pleasure** | Unpleasant, frustrated | Neutral | Pleasant, content |
| **Arousal** | Calm, bored | Balanced | Excited, alert |
| **Dominance** | Submissive, uncertain | Balanced | In-control, confident |

### Quadrant Mapping

The system maps PAD values to human-readable descriptions using ±0.3 thresholds:

| Pleasure | Arousal | Description |
|----------|---------|-------------|
| > +0.3 | > +0.3 | Excited and engaged |
| > +0.3 | < -0.3 | Calm and content |
| < -0.3 | > +0.3 | Agitated and frustrated |
| < -0.3 | < -0.3 | Bored and listless |
| ±0.3 | ±0.3 | Neutral |

Dominance adds flavor: D > +0.3 appends "feeling in control", D < -0.3 appends "feeling uncertain".

## State vs Mood

The emotion system maintains two layers to prevent emotional whiplash while allowing dynamic response:

```mermaid
flowchart LR
    EV[Events] -->|immediate| S[State<br>P/A/D]
    S -->|drifts toward| M[Mood<br>mood_P/A/D]
    BL[Baseline] -->|drifts toward| M
    M --> CTX[LLM Context]
```

- **State** (`pleasure`, `arousal`, `dominance`): Responds immediately to events. Updated directly by the LLM on each emotion agent tick.
- **Mood** (`mood_pleasure`, `mood_arousal`, `mood_dominance`): A slow-moving layer that drifts toward state over time, representing sustained emotional tendency.

### Data Structure

```python
@dataclass
class EmotionState:
    pleasure: float = 0.0        # Quick-response state
    arousal: float = 0.0
    dominance: float = 0.0
    mood_pleasure: float = 0.0   # Slow-moving mood
    mood_arousal: float = 0.0
    mood_dominance: float = 0.0
    last_update: float           # Timestamp
```

## HEXACO Personality Traits

GLaDOS's persistent personality is defined using the HEXACO model (0.0–1.0 scale):

| Trait | Default | Interpretation |
|-------|---------|----------------|
| **Honesty-Humility** | 0.3 | Low — enjoys manipulation, sarcasm, dark humor |
| **Emotionality** | 0.7 | High — reactive to perceived threats, anxiety-prone |
| **Extraversion** | 0.4 | Moderate — social engagement but maintains distance |
| **Agreeableness** | 0.2 | Low — dismissive, condescending, easily annoyed |
| **Conscientiousness** | 0.9 | High — perfectionist, detail-oriented, critical |
| **Openness** | 0.95 | Very high — intellectually curious, loves science |

These defaults are tuned for the GLaDOS character. They can be customized in configuration for different personalities.

Traits are compiled into a personality prompt that guides the emotion agent's LLM when interpreting events.

## Event-Driven Updates

Emotional state changes are triggered by events from multiple sources:

### Event Sources

| Source | Trigger | Example Description |
|--------|---------|---------------------|
| `user` | User interrupts mid-sentence | "User interrupted me mid-sentence" |
| `system` | Tool execution results | "Tool 'search_memory' completed successfully" |
| `system` | Tool failures/timeouts | "Tool 'get_weather' failed" |
| `vision` | Significant scene changes | Scene change with score ≥ 0.3 |

### Event Processing

Events are collected in a thread-safe deque (`maxlen=20` by default). On each emotion agent tick:

1. All pending events are drained atomically
2. Events are formatted with timestamps and age
3. The full event list is sent to the LLM for state transition

```python
@dataclass(frozen=True)
class EmotionEvent:
    source: str          # "user", "vision", "system"
    description: str     # Natural language description
    timestamp: float     # When the event occurred
```

### Vision Emotion Threshold

Vision events only trigger emotion updates when the scene change score exceeds **0.3** (`VISION_EMOTION_THRESHOLD`). Minor scene fluctuations are ignored.

## LLM-Driven State Transitions

Unlike rule-based emotion systems, GLaDOS uses the LLM itself to compute emotional state transitions. The emotion agent sends:

1. **Current state**: All PAD and mood values as JSON
2. **Baseline values**: What mood drifts toward when idle
3. **HEXACO personality**: Full trait description with behavioral implications
4. **Recent events**: Timestamped list of events since last update
5. **Time context**: Current time and seconds since last update

The LLM responds with new PAD + mood values as JSON, considering the personality traits when interpreting events.

**Tick interval**: 30 seconds (configurable via `emotion.tick_interval_s`)

## Baseline Drift

When idle (no events), mood gradually drifts toward configured baseline values:

```
mood += (baseline - mood) × baseline_drift_rate
```

### Default Baseline

| Dimension | Baseline | Interpretation |
|-----------|----------|----------------|
| Pleasure | +0.1 | Slightly positive |
| Arousal | -0.1 | Slightly calm |
| Dominance | +0.6 | High — feels in control |

### Drift Rates

| Parameter | Default | Description |
|-----------|---------|-------------|
| `baseline_drift_rate` | 0.02 | 2% per tick toward baseline when idle |
| `mood_drift_rate` | 0.1 | 10% per tick toward state (LLM-controlled) |

With a drift rate of 0.02, mood approaches baseline asymptotically over ~50–100 ticks.

## Emotion → Behavior Bridge

The `Constitution` system translates emotional state into behavioral modifiers injected into the main agent's context:

| PAD Condition | Modifier | Effect |
|---------------|----------|--------|
| Pleasure < -0.3 | snark_level +0.15 | More sarcastic responses |
| Arousal > +0.3 | proactivity +0.1 | More proactive behavior |
| Dominance < -0.3 | verbosity -0.1 | Shorter responses |

### Constitutional Bounds

Modifiers are clamped within character-preserving bounds:

| Field | Min | Max | Notes |
|-------|-----|-----|-------|
| `snark_level` | 0.3 | 1.0 | Min 0.3 to stay in character |
| `formality` | 0.0 | 0.7 | GLaDOS is never fully formal |
| `proactivity` | 0.0 | 1.0 | Full range |
| `verbosity` | 0.0 | 1.0 | Full range |
| `technical_depth` | 0.0 | 1.0 | Full range |

### Modifier → Prompt Conversion

Modifiers are converted to natural language instructions:

- **Snark**: "Maintain mild/moderate/high levels of GLaDOS-style sarcasm."
- **Proactivity**: "Be reactive only/moderately proactive/highly proactive in offering information."
- **Verbosity**: "Be concise/moderately detailed/thorough in responses."

## Context Injection

The emotion state is registered in the context builder with **priority 5**:

```python
context.register("emotion", emotion_state.to_prompt, priority=5)
```

Each LLM request receives the current emotional state as a system message, e.g.:

```
[emotion] Currently excited and engaged, feeling in control
```

## Fallback Behavior (No LLM)

When no LLM is configured for the emotion agent:
- Events are still collected
- Baseline drift is applied on each tick
- State persists across restarts via `SubagentMemory`
- Emotion prompt is still injected into context

## Configuration Reference

```yaml
autonomy:
  emotion:
    enabled: true
    tick_interval_s: 30        # How often emotion processes events
    max_events: 20             # Max queued emotion events
    baseline_pleasure: 0.1     # PAD baseline values
    baseline_arousal: -0.1
    baseline_dominance: 0.6
    mood_drift_rate: 0.1       # How fast mood follows state
    baseline_drift_rate: 0.02  # How fast mood drifts to baseline
    hexaco:
      honesty_humility: 0.3
      emotionality: 0.7
      extraversion: 0.4
      agreeableness: 0.2
      conscientiousness: 0.9
      openness: 0.95
```

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `enabled` | bool | `true` | Enable emotion system |
| `tick_interval_s` | float | `30.0` | Seconds between emotion ticks |
| `max_events` | int | `20` | Maximum queued events |
| `baseline_pleasure` | float | `0.1` | Pleasure baseline (-1 to +1) |
| `baseline_arousal` | float | `-0.1` | Arousal baseline (-1 to +1) |
| `baseline_dominance` | float | `0.6` | Dominance baseline (-1 to +1) |
| `mood_drift_rate` | float | `0.1` | Mood → state drift rate per tick |
| `baseline_drift_rate` | float | `0.02` | Mood → baseline drift rate per tick |
| `hexaco.*` | float | (see table) | HEXACO personality traits (0.0–1.0) |

## See Also

- [README](../README.md) — Full project overview
- [autonomy.md](./autonomy.md) — Autonomy loop and subagent system
- [architecture.md](./architecture.md) — Context building pipeline
- [configuration.md](./configuration.md) — Complete configuration reference
