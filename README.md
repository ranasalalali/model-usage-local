# model-usage-local

Small local utility for inspecting OpenClaw model usage directly from session JSONL files.

## What it does

- summarize usage by provider/model
- show the current most recent model usage row
- show recent usage rows
- output either text or JSON for scripting

## Usage

```bash
python3 model_usage_local.py --mode summary
python3 model_usage_local.py --mode current
python3 model_usage_local.py --mode recent --limit 20
python3 model_usage_local.py --mode summary --format json --pretty
python3 model_usage_local.py --agent tars-code --since-days 7
```

## Data source

Defaults to:

```bash
~/.openclaw/agents/*/sessions/*.jsonl
```

It reads assistant messages that contain provider/model/usage metadata.

## Notes

- works without CodexBar
- uses OpenClaw-local data only
- cost numbers are whatever the session logs recorded
