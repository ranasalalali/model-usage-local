# model-usage-local

[![CI](https://github.com/ranasalalali/model-usage-local/actions/workflows/ci.yml/badge.svg)](https://github.com/ranasalalali/model-usage-local/actions/workflows/ci.yml)

Local-first OpenClaw model usage inspection without CodexBar.

A small Python/uv CLI that reads OpenClaw session JSONL files and summarizes model usage by provider, model, agent, and day.

## Why this exists

The bundled OpenClaw `model-usage` skill depends on `codexbar`. This project is a practical replacement for the useful behavior of that workflow when direct local session-log inspection is preferred or when CodexBar is unavailable.

It focuses on:
- current / most recent model
- usage summary by model
- token totals by model
- cost totals by model when available
- scriptable JSON output

## Data source

Primary source:

```bash
~/.openclaw/agents/*/sessions/*.jsonl
```

These session logs contain reliable local fields for:
- provider
- model
- input/output/cache token counts
- total tokens
- per-response cost totals when recorded
- timestamps

See `DISCOVERY.md` for a fuller field inventory and reliability notes.

## Installation / usage

Run directly with uv:

```bash
uv run --project . model-usage-local current
uv run --project . model-usage-local summary
uv run --project . model-usage-local agents
uv run --project . model-usage-local daily --limit 20
uv run --project . model-usage-local summary --json --pretty
```

Or install locally in an environment of your choice.

## Commands

### `current`
Show the most recent usage row.

### `summary`
Group usage by provider/model.

### `agents`
Group usage by agent.

### `daily`
Group usage by day and model.

### `recent`
Show recent rows, newest first.

### `rows`
Emit raw recent rows.

## Examples

```bash
uv run --project . model-usage-local current
uv run --project . model-usage-local summary --since-days 7
uv run --project . model-usage-local agents --json --pretty
uv run --project . model-usage-local daily --limit 10
uv run --project . model-usage-local summary --agent tars-code --provider openai-codex
```

## Example output

```text
Rows: 613
Models:
- openai-codex / gpt-5.4: $31.0239, 36,988,527 tokens, 394 calls
- ollama / kimi-k2.5:cloud: $0.0000, 5,973,013 tokens, 212 calls
- openclaw / delivery-mirror: $0.0000, 0 tokens, 1 calls
```

## Design goals

- local-first
- small and pragmatic
- no CodexBar dependency
- scriptable
- clean enough to extend or publish as a standalone utility
