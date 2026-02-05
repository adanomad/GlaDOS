# Configuration Reference

GLaDOS is configured through YAML files validated by Pydantic. The default configuration lives in `configs/glados_config.yaml`, and custom configs can be loaded via the `--config` CLI flag.

## YAML Structure

All configuration is nested under a top-level `Glados:` key:

```yaml
Glados:
  llm_model: "llama3.2"
  completion_url: "http://localhost:11434/api/chat"
  voice: "glados"
  # ... other options
```

## Loading Configuration

### Via CLI

```bash
# Default config
uv run glados start

# Custom config file
uv run glados start --config ~/my_config.yaml

# TUI with custom config
uv run glados tui --config configs/assistant_config.yaml
```

### CLI Overrides

Command-line flags override config file values:

```bash
uv run glados start --input-mode text --asr-muted --tts-disabled
uv run glados tui --theme matrix --input-mode both
```

### Programmatic

```python
from glados.core.engine import Glados, GladosConfig

config = GladosConfig.from_yaml("configs/glados_config.yaml")
glados = Glados.from_config(config)
glados.run()
```

## Complete Configuration Reference

### Core Settings

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `llm_model` | string | required | LLM model name (e.g., `"llama3.2"`, `"qwen3:4b-instruct-2507-q4_K_M"`) |
| `completion_url` | string (URL) | required | OpenAI-compatible endpoint URL |
| `api_key` | string/null | `null` | API key for the LLM service |
| `llm_headers` | dict/null | `null` | Extra HTTP headers for LLM requests |
| `interruptible` | bool | required | Allow user to interrupt mid-response |
| `audio_io` | string | required | Audio backend: `"sounddevice"` |
| `input_mode` | string | `"audio"` | Input mode: `"audio"`, `"text"`, or `"both"` |

### Audio Settings

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `voice` | string | required | TTS voice: `"glados"` or Kokoro voice name |
| `asr_engine` | string | required | ASR engine: `"tdt"` (best) or `"ctc"` (faster) |
| `tts_enabled` | bool | `true` | Enable TTS output at startup |
| `asr_muted` | bool | `false` | Start with ASR muted |
| `wake_word` | string/null | `null` | Wake word for activation |
| `announcement` | string/null | `null` | Startup announcement text (empty string to disable) |

### UI Settings

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `tui_theme` | string/null | `null` | TUI theme: `"aperture"`, `"ice"`, `"matrix"`, `"mono"`, `"ember"` |

### Tool Settings

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `tool_timeout` | float | `30.0` | Tool execution timeout in seconds |
| `slow_clap_audio_path` | string | `"data/slow-clap.mp3"` | Path to slow clap audio file |

## Personality Preprompt

The personality defines GLaDOS's character through a sequence of system, user, and assistant messages:

```yaml
Glados:
  personality_preprompt:
    - system: "You are GLaDOS, a sarcastic and cunning artificial intelligence..."
    - user: "How do I make a cup of tea?"
    - assistant: "So, you still haven't figured out tea yet? Boil water, add a tea bag..."
    - user: "What should my next hobby be?"
    - assistant: "Could I suggest juggling handguns?"
```

Each entry must have exactly one key (`system`, `user`, or `assistant`). These are converted to OpenAI-compatible chat messages: `{"role": "system", "content": "..."}`.

The system message defines the character. User/assistant pairs provide few-shot examples of the desired tone and style.

## LLM Backend Setup

### Ollama (Local)

```yaml
Glados:
  completion_url: "http://localhost:11434/api/chat"
  llm_model: "llama3.2"
  api_key: null
```

### OpenAI-Compatible API

```yaml
Glados:
  completion_url: "https://api.openai.com/v1/chat/completions"
  llm_model: "gpt-4"
  api_key: "sk-..."
```

### OpenRouter

```yaml
Glados:
  completion_url: "https://openrouter.ai/api/v1/chat/completions"
  llm_model: "openai/gpt-4"
  api_key: "sk-or-v1-..."
  llm_headers:
    HTTP-Referer: "https://myapp.com"
    X-Title: "GLaDOS"
```

## Voice Selection

### GLaDOS Voice

```yaml
voice: "glados"  # Signature GLaDOS voice (Piper VITS, 22050 Hz)
```

### Kokoro Voices

```yaml
voice: "af_bella"  # Female voice
voice: "am_adam"   # Male voice
```

Available voice prefixes:
- `af_` — Female: `af_bella`, `af_alloy`, `af_nova`, `af_shimmer`
- `am_` — Male: `am_adam`, `am_echo`, `am_orion`, `am_sage`

## Autonomy Configuration

```yaml
Glados:
  autonomy:
    enabled: false
    tick_interval_s: 10
    cooldown_s: 20
    autonomy_parallel_calls: 2
    autonomy_queue_max: null
    coalesce_ticks: true
```

See [autonomy.md](./autonomy.md) for full autonomy configuration details.

## Emotion Configuration

```yaml
Glados:
  autonomy:
    emotion:
      enabled: true
      tick_interval_s: 30
      baseline_pleasure: 0.1
      baseline_arousal: -0.1
      baseline_dominance: 0.6
      hexaco:
        honesty_humility: 0.3
        emotionality: 0.7
        extraversion: 0.4
        agreeableness: 0.2
        conscientiousness: 0.9
        openness: 0.95
```

See [emotion.md](./emotion.md) for full emotion system documentation.

## Token Management

```yaml
Glados:
  autonomy:
    tokens:
      token_threshold: 8000
      preserve_recent_messages: 10
      model_context_window: null
      target_utilization: 0.6
      estimator: "simple"
      chars_per_token: 4.0
```

See [memory.md](./memory.md) for compaction and memory configuration.

## Background Jobs

```yaml
Glados:
  autonomy:
    jobs:
      enabled: false
      poll_interval_s: 1
      hacker_news:
        enabled: false
        interval_s: 1800
        top_n: 5
        min_score: 200
      weather:
        enabled: false
        interval_s: 3600
        latitude: null
        longitude: null
        timezone: "auto"
        temp_change_c: 4.0
        wind_alert_kmh: 40.0
```

## Vision Configuration

```yaml
Glados:
  vision:
    enabled: true
    model_dir: "models/Vision"
    camera_index: 0
    capture_interval_seconds: 5.0
    resolution: 384
    scene_change_threshold: 0.05
    max_tokens: 200
```

See [vision.md](./vision.md) for vision setup and model download instructions.

## MCP Server Configuration

```yaml
Glados:
  mcp_servers:
    - name: "system_info"
      transport: "stdio"
      command: "python"
      args: ["-m", "glados.mcp.system_info_server"]

    - name: "memory"
      transport: "stdio"
      command: "python"
      args: ["-m", "glados.mcp.memory_server"]

    - name: "home_assistant"
      transport: "http"
      url: "http://homeassistant.local:8123/mcp"
      token: "YOUR_TOKEN"
      allowed_tools: ["light.*"]
```

See [mcp.md](./mcp.md) for MCP integration details.

## CLI Commands

```bash
# Download required model files
uv run glados download

# Start voice assistant
uv run glados start [--config PATH] [--input-mode audio|text|both]
                     [--asr-muted|--asr-unmuted]
                     [--tts-enabled|--tts-disabled]

# Start with TUI
uv run glados tui [--config PATH] [--input-mode audio|text|both]
                  [--asr-muted|--asr-unmuted]
                  [--tts-enabled|--tts-disabled]
                  [--theme THEME]

# Text-to-speech only
uv run glados say "text to speak"
```

## Sample Configurations

GLaDOS ships with several sample configs in `configs/`:

| File | Description |
|------|-------------|
| `glados_config.yaml` | Default GLaDOS personality with autonomy and MCP |
| `assistant_config.yaml` | Friendly assistant personality (Bella voice) |
| `glados_vision_config.yaml` | GLaDOS with vision enabled |

## See Also

- [README](../README.md) — Quick start and installation
- [architecture.md](./architecture.md) — System architecture overview
- [autonomy.md](./autonomy.md) — Autonomy loop configuration
- [mcp.md](./mcp.md) — MCP server configuration
- [emotion.md](./emotion.md) — Emotion system configuration
