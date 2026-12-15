# DEEPSEEK: run Claude Code on DeepSeek V4.1 Flash

From the reel: *"DeepSeek just made your Claude Code 26x cheaper, but only if you change three lines."*

DeepSeek V4.1 Flash (update V4.1-Flash-1214) serves an Anthropic-format API, so Claude Code runs on it with no other change. Per million input tokens, Opus costs $4 and Flash costs $0.15 off-peak ($0.30 at peak). Below are DeepSeek's own setup lines for macOS, Linux and Windows.

## Before you start

- **Your code goes to DeepSeek.** Every file Claude Code reads is sent to DeepSeek's API. Check what your repo is allowed to send before you point it at a work project.
- **This is not an Anthropic setup.** Anthropic does not support routing Claude Code to other models, so treat it as an experiment.
- Get an API key from the DeepSeek Platform. Never paste it into a file you commit.

## The three lines

These are the three from the reel. They switch the main model:

```
ANTHROPIC_BASE_URL=https://api.deepseek.com/anthropic
ANTHROPIC_AUTH_TOKEN=<your DeepSeek API Key>
ANTHROPIC_MODEL=deepseek-flash[1m]
```

## Set the other model lines too

Claude Code also calls models by their Opus, Sonnet and Haiku names in the background. DeepSeek maps any `claude-opus` name to deepseek-v4-pro, which is billed at the V4 Pro price, not the Flash price. So set every model line, as DeepSeek's docs do.

### macOS and Linux

```bash
export ANTHROPIC_BASE_URL=https://api.deepseek.com/anthropic
export ANTHROPIC_AUTH_TOKEN=<your DeepSeek API Key>
export ANTHROPIC_MODEL=deepseek-flash[1m]
export ANTHROPIC_DEFAULT_OPUS_MODEL=deepseek-flash[1m]
export ANTHROPIC_DEFAULT_SONNET_MODEL=deepseek-flash[1m]
export ANTHROPIC_DEFAULT_HAIKU_MODEL=deepseek-flash
export CLAUDE_CODE_SUBAGENT_MODEL=deepseek-flash
export CLAUDE_CODE_EFFORT_LEVEL=max
export CLAUDE_CODE_AUTO_COMPACT_WINDOW=786432
```

### Windows (PowerShell)

```powershell
$env:ANTHROPIC_BASE_URL="https://api.deepseek.com/anthropic"
$env:ANTHROPIC_AUTH_TOKEN="<your DeepSeek API Key>"
$env:ANTHROPIC_MODEL="deepseek-flash[1m]"
$env:ANTHROPIC_DEFAULT_OPUS_MODEL="deepseek-flash[1m]"
$env:ANTHROPIC_DEFAULT_SONNET_MODEL="deepseek-flash[1m]"
$env:ANTHROPIC_DEFAULT_HAIKU_MODEL="deepseek-flash"
$env:CLAUDE_CODE_SUBAGENT_MODEL="deepseek-flash"
$env:CLAUDE_CODE_EFFORT_LEVEL="max"
$env:CLAUDE_CODE_AUTO_COMPACT_WINDOW="786432"
```

Then start it in your project:

```
cd /path/to/my-project
claude
```

These lines only last for that terminal window. Open a new window and you're back on your normal Claude Code, which is the easiest way to switch between the two.

## Why effort is set to max

On Terminal-Bench run inside Claude Code (DeepSeek's own table), Flash scored 61 against 66 for Opus, but only at max effort. On high effort it drops to about 51. Keep `CLAUDE_CODE_EFFORT_LEVEL=max` if you want the 61.

## What I'd run on it

| Task | Model |
|---|---|
| Refactors | Flash |
| Writing and fixing tests | Flash |
| Hard bugs, design calls | Opus |

## Sources

- DeepSeek API docs, "Integrate with Claude Code" (api-docs.deepseek.com/quick_start/agent_integrations/claude_code)
- DeepSeek API docs, "Using the Anthropic API": model name mapping (api-docs.deepseek.com/guides/anthropic_api)
- DeepSeek change log, V4.1-Flash-1214 (api-docs.deepseek.com/updates)
- Prices as listed on 2026-12-15. Check DeepSeek's pricing page before you rely on them.
