# pi-meridian-extension

Use your **Claude Max subscription** through [pi](https://github.com/earendil-works/pi) via [Meridian](https://github.com/rynfar/meridian) — a local proxy that bridges the Anthropic Messages API with Claude Code SDK authentication.

Without this extension, pi's default system prompt triggers an `"You're out of extra usage"` error on Claude Opus 4.6 (and potentially other models) when routed through Meridian. This extension rewrites the system prompt **only for Meridian requests** to avoid that issue, while leaving all other providers untouched.

## What it does

- **Registers a `meridian` provider** with the current Meridian Claude models, including Opus 5.5, Sonnet 5.5, Haiku 5.5, Fable 5.2, and Mythos 5.1
- **Rewrites the system prompt** to avoid the extra-usage error, preserving project context and working directory. Fable 5 keeps its full prompt.
- **Sends Pi's session ID** as `x-session-affinity` so Meridian can identify tool-result continuations. Explicit affinity headers are preserved.
- **Auto-starts Meridian** on session start if the local proxy isn't running. Remote URLs never trigger local startup.
- **Adds commands**: `/meridian` (health check), `/meridian start`, `/meridian version`

## Models

| ID | Name |
|----|------|
| `meridian/claude-sonnet-5-5` | Claude Sonnet 5.5 |
| `meridian/claude-sonnet-5` | Claude Sonnet 5 |
| `meridian/claude-sonnet-4-6` | Claude Sonnet 4.6 |
| `meridian/claude-opus-5-5` | Claude Opus 5.5 |
| `meridian/claude-opus-5` | Claude Opus 5 |
| `meridian/claude-opus-4-6` | Claude Opus 4.6 |
| `meridian/claude-opus-4-7` | Claude Opus 4.7 |
| `meridian/claude-opus-4-8` | Claude Opus 4.8 |
| `meridian/claude-fable-5` | Claude Fable 5 |
| `meridian/claude-fable-5-1` | Claude Fable 5.1 |
| `meridian/claude-fable-5-2` | Claude Fable 5.2 |
| `meridian/claude-mythos-5-1` | Claude Mythos 5.1 (Project Glasswing) |
| `meridian/claude-haiku-5-5` | Claude Haiku 5.5 |
| `meridian/claude-haiku-4-5` | Claude Haiku 4.5 |

Use them with `--model`, e.g. `--model meridian/claude-fable-5-1:xhigh`.

Mythos 5.1 is invitation-only for Project Glasswing customers. Fable 5.1 and Mythos 5.1 use Anthropic's $10/$50 per-million-token rates and $0.25 per-million-token cache reads. Fable 5.2 uses $8/$40 rates and $0.20 cache reads. Opus 5.5 uses $4/$20 rates, $0.20 cache reads, and $5 five-minute cache writes. Sonnet 5.5 uses $2/$10 rates and $0.10 cache reads. Haiku 5.5 uses $0.10/$0.50 rates, rising to $0.50/$2.50 for requests above 100k input tokens. Opus 5.5, Sonnet 5.5, Haiku 5.5, Fable 5.1, Fable 5.2, and Mythos 5.1 require always-on adaptive thinking; the extension removes unsupported sampling fields, and removes forced tool choices for every one of them except Haiku 5.5, which accepts them. Anthropic binds their thinking blocks to the model and conversation: keep prompts and tools unchanged mid-session, and start a fresh Pi session when switching models if those turns include one of these models.

Opus, Sonnet 5.5, Haiku 5.5, Fable, and Mythos models start with a conservative 200k context window and refresh from Meridian's `/v1/models` catalog. Eligible subscriptions then advertise the 1M tier; without a successful catalog, the extension keeps the safe 200k baseline. After a successful refresh, Pi retains the last-known catalog during an aborted refresh.

## Install

```bash
pi install npm:pi-meridian-extension
```

Requires pi 0.81.1 or newer and [Meridian](https://github.com/rynfar/meridian) 1.90.0 or newer installed globally:

```bash
npm install -g @rynfar/meridian
```

## Configuration

| Env var | Default | Description |
|---------|---------|-------------|
| `MERIDIAN_BASE_URL` | `http://127.0.0.1:3456` | Meridian proxy URL |
| `MERIDIAN_API_KEY` | `meridian` | Bearer token sent to Meridian. Set this to the same value as the Meridian daemon when upstream API-key auth is enabled. |
| `MERIDIAN_PROFILE` | unset | Optional Meridian profile ID sent as `x-meridian-profile` for multi-profile setups. |
| `MERIDIAN_PASSTHROUGH` | enabled by Meridian's Pi adapter | Keep passthrough enabled so Pi executes its own tools. Setting `0` switches to internal mode and may hide Pi-owned tools. |

### Passthrough behavior

The extension identifies Pi with `x-meridian-agent: pi`. Meridian's Pi adapter uses passthrough by default: Pi executes its own tools and Meridian forwards the tool calls. Claude.ai MCP connectors are intentionally unavailable in passthrough because those tools run inside the proxy process, not in Pi. The `/meridian` health command warns when a healthy daemon reports internal mode.

## Subagent Compatibility

When using pi-subagents with custom agent definitions (`.md` files in `~/.pi/agent/agents/`), you must add the meridian extension to each agent's `extensions:` frontmatter. Without this, user-defined agents spawn with `--no-extensions`, which strips all global extensions — including this one — so the `meridian` provider won't be available.

Add the meridian extension path to your agent's frontmatter:

```yaml
---
name: my-agent
extensions: /path/to/other/extension.ts, /opt/homebrew/lib/node_modules/pi-meridian-extension/extensions/index.ts
---
```

> **Note**: This is only needed for user-defined agents with explicit `extensions:` in their frontmatter. Builtin agents (like `delegate`) inherit global extensions automatically.

## Switch to Meridian

After installing, switch your model in pi:

```
/model meridian/claude-opus-5-5:high
```

Or use it for a single command:

```bash
pi --model meridian/claude-opus-5-5:high
```

## Commands

- `/meridian` — health check (connection status, runtime version, auth, mode)
- `/meridian start` — start the local Meridian daemon if not running
- `/meridian version` — check installed vs latest version, update availability

## How the prompt rewrite works

For `meridian/claude-fable-5`, the extension preserves the serialized system prompt, including orchestration instructions and cache metadata. Thinking and sampling normalization still applies.

For other Meridian models, the extension hooks `before_provider_request` and replaces the full system prompt with a concise version that:

1. Identifies as Claude Code operating through Meridian for pi
2. Preserves your `<project_context>` section from the original prompt (and legacy `# Project Context` prompts)
3. Preserves `Current date:` and `Current working directory:` lines
4. Drops pi's heavy default prompt that triggers the extra-usage error
5. Adds guidance for short user replies and clarification answers, respects requests to wait, and distinguishes tool results from user instructions

All other providers continue to use pi's default system prompt unchanged.
