# model-usage-local

Local-first replacement for the bundled OpenClaw `model-usage` skill dependency on CodexBar.

This tool reads OpenClaw session JSONL files directly and summarizes model usage without any external dependency on CodexBar.

## Why this exists

On this Intel x64 Mac, the `codexbar` Homebrew cask is not usable, so the bundled skill cannot run as intended.

This project keeps the useful behavior:
- current / most recent model
- usage summary by model
- token totals by model
- cost totals by model when available
- per-agent breakdown
- daily summary
- JSON output for scripting

## Data source

Primary source:

```bash
~/.openclaw/agents/*/sessions/*.jsonl
```

See `DISCOVERY.md` for field-level notes and reliability assessment.

## CLI

```bash
uv run model-usage-local current
uv run model-usage-local summary
uv run model-usage-local agents
uv run model-usage-local daily --limit 20
uv run model-usage-local recent --limit 20
uv run model-usage-local summary --json --pretty
uv run model-usage-local summary --agent tars-code --since-days 7
```

## Commands

- `summary` — grouped by provider/model
- `current` — most recent usage row
- `recent` — latest N rows, newest first
- `rows` — raw recent rows
- `agents` — grouped by agent
- `daily` — grouped by day and model

## Notes

- local-first
- no CodexBar dependency
- small and pragmatic
- intended to be easy to turn into a standalone repo later
