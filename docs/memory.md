# Memory & Compaction

GLaDOS implements long-term memory through an MCP memory server and automatic conversation compaction. The memory system follows an "LLM-first" principle: search is simple keyword matching, and the main agent handles semantic interpretation of results.

## Architecture

```mermaid
flowchart TB
    subgraph Runtime
        LLM[Main Agent] -->|store_fact / search_memory| MEM[Memory MCP Server]
        CA[CompactionAgent] -->|store_fact / store_summary| MEM
        CA -->|summarize| LLM2[Autonomy LLM]
    end

    subgraph Storage["~/.glados/memory/"]
        F[facts.jsonl]
        S[summaries.jsonl]
    end

    MEM --> F
    MEM --> S
    MEM -->|search results| LLM
```

## Long-Term Memory (MCP Server)

The memory server (`glados.mcp.memory_server`) is a built-in MCP server providing persistent storage for facts and conversation summaries.

### Memory Tools

| Tool | Parameters | Description |
|------|-----------|-------------|
| `store_fact` | `fact`, `source`, `importance` | Store a fact with source tracking and importance (0.0–1.0) |
| `search_memory` | `query` | Search facts by keyword |
| `list_facts` | `min_importance` | List facts filtered by minimum importance |
| `store_summary` | `summary`, `period` | Store a conversation summary with time period |
| `get_summaries` | `period` | Retrieve summaries by period (session/daily/weekly) |
| `memory_stats` | — | Get statistics about stored memories |

The main agent can call these tools directly during conversation (e.g., "remember that the user prefers dark mode").

## JSONL Storage Format

All memory data is stored as line-delimited JSON in `~/.glados/memory/`:

### Facts (`facts.jsonl`)

Each line contains a fact record:

```json
{
  "fact": "User's name is Jason",
  "source": "user_stated",
  "importance": 0.9,
  "keywords": ["user", "name", "jason"],
  "timestamp": "2025-01-17T14:30:00"
}
```

### Summaries (`summaries.jsonl`)

Each line contains a conversation summary:

```json
{
  "summary": "Discussed home automation setup and configured living room lights",
  "period": "session",
  "timestamp": "2025-01-17T15:00:00"
}
```

## Fact Storage

### Sources

Facts are tagged with their source to track provenance:
- **`user_stated`** — User explicitly shared information
- **`observed`** — Inferred from conversation context
- **`compaction`** — Extracted automatically during compaction

### Importance Scoring

Facts are assigned importance values (0.0–1.0):
- **0.9–1.0** — Critical personal information (name, preferences)
- **0.6–0.8** — Useful context (project details, preferences)
- **0.3–0.5** — Background information
- **0.0–0.2** — Ephemeral or low-value details

## Search Algorithm

The memory search uses keyword matching with importance boost and recency decay:

1. **Word overlap**: Count matching words between query and stored fact keywords
2. **Importance boost**: Higher-importance facts are ranked higher
3. **Recency decay**: Older facts are slightly penalized

The LLM handles semantic interpretation of search results — the search infrastructure intentionally stays simple. This keeps the system lightweight while leveraging the LLM's language understanding capabilities.

## Compaction Agent

The `CompactionAgent` is a subagent that monitors conversation length and compresses history when it exceeds a token threshold.

### How Compaction Works

```mermaid
flowchart LR
    A[Conversation<br>grows] --> B{Tokens ><br>threshold?}
    B -->|no| A
    B -->|yes| C[Preserve recent<br>N messages]
    C --> D[Summarize older<br>messages via LLM]
    D --> E[Extract facts<br>from summary]
    E --> F[Replace history<br>with summary +<br>recent messages]
    F --> G[Store summary<br>and facts in<br>memory server]
```

### Compaction Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `token_threshold` | 8000 | Trigger compaction at this token count |
| `preserve_recent_messages` | 10 | Keep this many recent messages uncompacted |
| `model_context_window` | null | Model's context window size (optional) |
| `target_utilization` | 0.6 | Target context usage when window is set |
| `estimator` | `"simple"` | Token estimator: `"simple"` (chars/4) or `"tiktoken"` |
| `chars_per_token` | 4.0 | Ratio for the simple estimator |

### Compaction Process

1. **Token check**: The compaction agent monitors conversation token count on each tick
2. **Threshold exceeded**: When tokens exceed the threshold, compaction begins
3. **Message preservation**: The most recent N messages are preserved unchanged
4. **Summarization**: Older messages are sent to the autonomy LLM for summarization
5. **Fact extraction**: The LLM also extracts important facts from the summarized content
6. **History replacement**: The conversation store replaces old messages with the summary
7. **Memory storage**: The summary and extracted facts are stored via the memory MCP server

### Automatic Fact Extraction

During compaction, the LLM is prompted to extract notable facts from the conversation:
- Personal information shared by the user
- Preferences and settings discussed
- Important decisions or outcomes
- Technical details mentioned

Extracted facts are stored with `source: "compaction"` and appropriate importance levels.

## Context Injection

Memory is registered in the context builder with **priority 7**:

```python
context.register("memory", memory_context.as_prompt, priority=7)
```

Relevant memories are included in the LLM context as system messages, giving the agent access to previously stored facts and summaries.

## Configuration Reference

```yaml
autonomy:
  tokens:
    token_threshold: 8000
    preserve_recent_messages: 10
    model_context_window: null
    target_utilization: 0.6
    estimator: "simple"
    chars_per_token: 4.0

mcp_servers:
  - name: "memory"
    transport: "stdio"
    command: "python"
    args: ["-m", "glados.mcp.memory_server"]
```

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `tokens.token_threshold` | int | `8000` | Token count that triggers compaction |
| `tokens.preserve_recent_messages` | int | `10` | Messages to keep during compaction |
| `tokens.model_context_window` | int/null | `null` | Model context window (enables utilization targeting) |
| `tokens.target_utilization` | float | `0.6` | Target context utilization (0.0–1.0) |
| `tokens.estimator` | string | `"simple"` | Token estimator: `"simple"` or `"tiktoken"` |
| `tokens.chars_per_token` | float | `4.0` | Characters per token for simple estimator |

## See Also

- [README](../README.md) — Full project overview
- [mcp.md](./mcp.md) — MCP integration and memory server tools
- [autonomy.md](./autonomy.md) — Subagent system and compaction agent
- [configuration.md](./configuration.md) — Complete configuration reference
