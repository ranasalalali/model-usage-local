# Discovery: local OpenClaw model usage data

This project is a local replacement for the bundled `model-usage` skill's CodexBar-based behavior.

## Goal of discovery

Identify which local files actually contain reliable data for:
- model names
- token counts
- usage/cost information
- recent session information

## Files inspected

### 1. Session event logs
Path pattern:

```bash
~/.openclaw/agents/*/sessions/*.jsonl
```

These are the **primary data source**.

Observed reliable fields in assistant message events:
- top-level event:
  - `type == "message"`
  - `timestamp`
- nested message object:
  - `message.role == "assistant"`
  - `message.provider`
  - `message.model`
  - `message.usage.input`
  - `message.usage.output`
  - `message.usage.cacheRead`
  - `message.usage.cacheWrite`
  - `message.usage.totalTokens`
  - `message.usage.cost.input`
  - `message.usage.cost.output`
  - `message.usage.cost.cacheRead`
  - `message.usage.cost.cacheWrite`
  - `message.usage.cost.total`

These logs also indirectly provide:
- recent session activity via event timestamps
- agent/session ownership via file location

### 2. Session index metadata
Path pattern:

```bash
~/.openclaw/agents/*/sessions/sessions.json
```

Useful for:
- mapping current chat/session keys to session IDs
- finding `updatedAt`
- finding `sessionFile`
- seeing current model/provider at session level in some cases

Not the best source for usage totals, but useful for session discovery.

Observed useful fields:
- `sessionId`
- `updatedAt`
- `sessionFile`
- `modelProvider`
- `model`
- `inputTokens`
- `outputTokens`
- `estimatedCostUsd`

This file looks useful for metadata, but the JSONL session logs remain the more granular source of truth.

### 3. Agent model registry/config
Path pattern:

```bash
~/.openclaw/agents/*/agent/models.json
```

Useful for:
- configured providers/models
- static cost metadata where present
- model context window/max token info

This is **not usage history**.

Observed useful fields:
- provider names
- model IDs / names
- configured cost metadata
- context windows / max tokens

### 4. Workspace / config state
Examples:

```bash
~/.openclaw/workspace/.openclaw/workspace-state.json
~/.openclaw/logs/config-audit.jsonl
```

These are not useful primary sources for model usage summaries.

## Reliability assessment

### Best source for actual usage summaries
**`~/.openclaw/agents/*/sessions/*.jsonl`**

Why:
- contains per-response provider/model info
- contains token counts
- contains per-response cost totals when available
- local-first, no CodexBar dependency
- scriptable JSONL

### Best source for "most recent session" metadata
**`~/.openclaw/agents/*/sessions/sessions.json`**

Why:
- quick session discovery
- useful pointers to the actual JSONL session file

### Best source for configured model metadata
**`~/.openclaw/agents/*/agent/models.json`**

Why:
- explains what models/providers exist locally
- helpful for enriching summaries later

## Practical conclusion

Build the tool around session JSONL parsing first.

That gives us enough to support:
- `current` / most recent model
- `summary` by provider/model
- token totals by model
- cost totals by model where available
- JSON output for scripting

Avoid building around CodexBar or any external dependency on this machine.
