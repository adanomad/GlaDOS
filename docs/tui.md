# Text User Interface

GLaDOS includes a rich terminal interface built with the [Textual](https://textual.textualize.io/) framework. The TUI provides real-time status monitoring, interactive panels, a command palette, and multiple color themes.

## Quick Start

```bash
uv run glados tui
uv run glados tui --config configs/glados_config.yaml --theme matrix
```

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| **F1** | Help screen (shortcut reference) |
| **Ctrl+P** | Command palette (search all commands) |
| **Ctrl+D** | Toggle Dialog panel |
| **Ctrl+L** | Toggle System Log panel |
| **Ctrl+S** | Toggle Status panel |
| **Ctrl+A** | Toggle Autonomy panel |
| **Ctrl+U** | Toggle Queue panel |
| **Ctrl+M** | Toggle MCP panel |
| **Ctrl+I** / **Tab** | Toggle all right-side info panels |
| **Ctrl+R** | Restore all panels |
| **Esc** | Close modal dialogs |

## Layout

The TUI is organized into a two-column layout:

```
┌─────────────────────────────────────────────────────────────┐
│ Header                                              [clock] │
├───────────────────────────────────┬─────────────────────────┤
│ Dialog (Ctrl+D)                   │ Status (Ctrl+S)         │
│ User and GLaDOS conversation      │ ASR/TTS state, mic level│
│                                   ├─────────────────────────┤
│                                   │ Autonomy (Ctrl+A)       │
│                                   │ Workers, queue depth    │
├───────────────────────────────────┤─────────────────────────┤
│ System Log (Ctrl+L)               │ Queues (Ctrl+U)         │
│ Debug output and system messages  │ Priority/Autonomy depth │
│                                   ├─────────────────────────┤
│                                   │ MCP (Ctrl+M)            │
│                                   │ Server status, tools    │
├───────────────────────────────────┴─────────────────────────┤
│ > Type a message...                                         │
└─────────────────────────────────────────────────────────────┘
```

### Panel Details

| Panel | Shortcut | Height | Content |
|-------|----------|--------|---------|
| **Dialog** | Ctrl+D | 2fr | User messages (cyan) and GLaDOS responses (yellow) |
| **System Log** | Ctrl+L | 1fr | System output, debug messages, print capture |
| **Status** | Ctrl+S | 10 lines | ASR/TTS state, autonomy, vision, mic level, speaking indicator |
| **Autonomy** | Ctrl+A | 7 lines | Enabled/disabled, workers, in-flight, queue depth, coalesce |
| **Queues** | Ctrl+U | 4 lines | Priority and autonomy queue depths with wait times |
| **MCP** | Ctrl+M | 5 lines | MCP server status (up to 6 servers: name, online/offline, tool count) |

The right-side panels can all be toggled at once with **Ctrl+I** (or **Tab**).

## Command Palette

Press **Ctrl+P** to open the command palette. Type to filter commands, then press Enter to execute.

### TUI Commands

| Command | Description |
|---------|-------------|
| Theme | Switch TUI theme |
| Context | Show autonomy slot context |
| Messages | Show dialog history |
| Observability | Open live event log |
| Help | Show keyboard shortcuts |

### Engine Commands

Commands can also be typed directly in the input field with a `/` prefix.

| Command | Usage | Description |
|---------|-------|-------------|
| `/help` | `/help` | Show available commands |
| `/status` | `/status` | Show engine status |
| `/tts` | `/tts on\|off` | Control TTS output |
| `/mute-tts` | `/mute-tts` | Mute TTS |
| `/unmute-tts` | `/unmute-tts` | Unmute TTS |
| `/asr` | `/asr on\|off` | Control ASR input |
| `/mute-asr` | `/mute-asr` | Mute ASR |
| `/unmute-asr` | `/unmute-asr` | Unmute ASR |
| `/autonomy` | `/autonomy on\|off` | Toggle autonomy system |
| `/autonomy` | `/autonomy debounce on\|off` | Toggle tick coalescing |
| `/emotion` | `/emotion` | Show current PAD emotional state |
| `/slots` | `/slots` | Show autonomy slots |
| `/minds` | `/minds` | Show active minds (subagents) |
| `/agents` | `/agents` | Show registered subagents |
| `/mcp` | `/mcp status` | Show MCP server status |
| `/context` | `/context` | Show context/token usage |
| `/constitution` | `/constitution` | Show constitutional state and modifiers |
| `/preferences` | `/preferences` | Show user preferences |
| `/vision` | `/vision` | Show latest vision snapshot |
| `/config` | `/config` | Show config summary |
| `/knowledge` | `/knowledge add\|list\|set\|delete\|clear` | Manage local knowledge notes |
| `/memory` | `/memory` | Show long-term memory stats |
| `/observe` | `/observe` | Open observability screen |
| `/quit` | `/quit` | Quit GLaDOS (alias: `/exit`) |

Some commands are hidden from the palette when not applicable (e.g., `/vision` when vision is disabled, `/emotion` when emotion agent is not running).

## Themes

GLaDOS includes five built-in themes:

| Theme | Primary | Background | Style |
|-------|---------|------------|-------|
| **aperture** | Orange/Gold | Dark gray | Default GLaDOS theme |
| **ice** | Light blue | Very dark blue | Cool, minimal |
| **matrix** | Bright green | Black | Terminal/hacker style |
| **mono** | Light gray | Very dark gray | Monochrome |
| **ember** | Orange/Red | Dark brown | Warm, fiery |

### Selecting a Theme

**Via command palette**: Press Ctrl+P, search "Theme", select from the list.

**Via config**:
```yaml
Glados:
  tui_theme: "aperture"
```

**Via CLI**:
```bash
uv run glados tui --theme matrix
```

## Modal Screens

Several modal screens overlay the main interface:

| Screen | Trigger | Description |
|--------|---------|-------------|
| **Help** | F1 | Keyboard shortcuts reference |
| **Context** | Ctrl+P → Context | Autonomy slot contents |
| **Messages** | Ctrl+P → Messages | Full dialog history (up to 500 messages) |
| **Observability** | Ctrl+P → Observability | Live event log with level, source, kind. Updates every 250ms |
| **Theme Picker** | Ctrl+P → Theme | Theme selection list |
| **Info** | Various commands | Generic scrollable output for command results |

All modal screens close with **Esc**.

## Status Indicators

The status panel shows real-time system state:

```
ASR: ACTIVE    TTS: ACTIVE
Autonomy: ON   Jobs: OFF
Vision: OFF
Speaking: ●     (green when speaking)
Microphone: ● 42.3 dB  ████████░░░░░░░░
```

The queue panel shows LLM pipeline health:

```
Priority: 0 queued  wait 0ms
Autonomy: 1 queued  wait 234ms
```

Panels refresh every 300ms from the engine's observability bus.

## Splash Screen

On startup, the TUI displays a splash screen with:
- GLaDOS ASCII art logo
- Model name and endpoint
- Tips for getting started
- "Initializing systems..." until the engine is ready

The splash screen transitions to the main interface automatically when initialization completes.

## Configuration

```yaml
Glados:
  tui_theme: "aperture"  # Theme name (aperture, ice, matrix, mono, ember)
```

The theme can be overridden at runtime via `--theme` CLI flag or the command palette.

## See Also

- [README](../README.md) — Quick start and installation
- [configuration.md](./configuration.md) — Complete configuration reference
- [architecture.md](./architecture.md) — System architecture
