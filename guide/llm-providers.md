# LLM Providers & Serve Gateway

Rnix supports multiple LLM providers through declarative configuration and exposes them as an OpenAI-compatible HTTP API gateway.

---

## Multi-Provider Configuration

### providers.yaml

Define LLM providers declaratively in `~/.config/rnix/providers.yaml` (global) or `.rnix/providers.yaml` (project, see [Project-Level Provider Overrides](#project-level-provider-overrides)). Each provider becomes a VFS device at `/dev/llm/<name>`. The global file is read when the daemon starts, the project file at every spawn.

```yaml
version: "1"
default_provider: deepseek

providers:
  - name: claude
    driver: claude-cli
    default_model: haiku

  - name: cursor
    driver: cursor-cli
    command: agent              # CLI binary name (default: "agent")

  - name: ollama
    driver: openai
    base_url: http://localhost:11434/v1
    default_model: llama3

  - name: groq
    driver: openai
    base_url: https://api.groq.com/openai/v1
    api_key_env: GROQ_API_KEY
    default_model: llama-3.3-70b-versatile

  - name: deepseek
    driver: openai
    base_url: https://api.deepseek.com
    api_key_env: DEEPSEEK_API_KEY
    default_model: deepseek-flash
    models:
      deepseek-flash: {context_window: 1000000}

  - name: gemini
    driver: gemini
    api_key_env: GOOGLE_API_KEY
    default_model: gemini-2.0-flash

  - name: openai
    driver: openai-responses     # Responses API — tools + reasoning on current OpenAI models
    api_key_env: OPENAI_API_KEY
    default_model: gpt-5.1

  - name: anthropic-api
    driver: anthropic
    api_key_env: ANTHROPIC_API_KEY
    default_model: claude-sonnet-5-5
    reasoning_effort: high       # thinking_mode left empty → adaptive

  - name: qwen
    driver: qwen-cli
    default_model: qwen3-coder
```

### Driver Types

| Driver | How It Works | Examples |
|--------|-------------|----------|
| `claude-cli` | Invokes Claude Code CLI (`claude -p`) | Anthropic Claude |
| `cursor-cli` | Invokes Cursor CLI (`agent --print`) | Cursor |
| `qwen-cli` | Invokes Qwen Code CLI (`qwen --output-format json …`) | Qwen Code |
| `codex-cli` | Invokes OpenAI Codex CLI | OpenAI Codex |
| `openai` | Chat Completions via the official OpenAI SDK (`openai-go/v3`); serves every OpenAI-compatible endpoint | OpenAI, DeepSeek, Ollama, Groq, OpenRouter, GLM |
| `openai-responses` | OpenAI Responses API (`POST /responses`), stateless, with tools and reasoning replay | Current OpenAI reasoning models |
| `gemini` | Native Gemini API (`google.golang.org/genai`) | Google Gemini |
| `anthropic` | Official Anthropic SDK (`anthropic-sdk-go`) | Claude (via API, not CLI); DeepSeek `/anthropic` endpoint |
| `replay` | Serves scripted responses for deterministic tests | `rnix agtest` (not for production use) |

### CLI Command Alias

CLI drivers invoke a binary to interact with the LLM. Use the `command` field to override the default binary name:

| Driver | Default Command |
|--------|----------------|
| `claude-cli` | `claude` |
| `cursor-cli` | `agent` |
| `qwen-cli` | `qwen` |
| `codex-cli` | `codex` |

```yaml
- name: cursor
  driver: cursor-cli
  command: cursor-agent   # Override default "agent"
```

### Provider Resolution

When spawning an agent, the provider is resolved:

1. `--provider` CLI flag (highest priority)
2. `agent.yaml` → `models.provider`
3. `default_provider` of the merged `providers.yaml`, or its first provider if unset

Without any `providers.yaml`, a built-in list applies: `deepseek` (the default), `claude` and `cursor`.

### Provider Fallback

An agent can name a second model for requests that the primary one cannot answer:

```yaml
# agent.yaml
models:
  provider: groq
  preferred: llama-3.3-70b-versatile
  fallback: llama3               # model name
  fallback_provider: ollama      # empty = same provider
```

- The fallback is tried when a request fails for good: errors that may pass, such as a dropped connection, are retried first. An exhausted quota [suspends the process](#rate-limits-and-quotas) instead.
- It applies to that one request; the next step starts with the primary model again.
- `--fallback-model` and `--fallback-provider` override the manifest for one run.
- If `--provider` selects a different provider than the manifest, the fallback of the manifest is not used.

### Health Check

The daemon checks HTTP providers when it starts and checks failed ones again later. `rnix daemon status` lists the result at the end of its output:

```
providers:
  claude       unchecked (claude-cli)
  deepseek     healthy (openai)
  groq         unconfigured (openai)
  ollama       unhealthy (openai)
```

| Status | Meaning |
|--------|---------|
| `healthy` | The endpoint answered |
| `unhealthy` | The endpoint could not be reached or reported an error |
| `unconfigured` | The variable in `api_key_env` is not set in the environment of the daemon |
| `unchecked` | Not checked, for example CLI providers |

The status is informational; it does not keep a provider from being used. To check configuration, keys and CLI programs in detail, including the `.env` files of the current project, run `rnix doctor`. With `--probe` it also sends a small request to each provider, which costs a few tokens.

### Advanced Provider Options

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `mode` | `string` | `"stream"` | Response mode: `"stream"` for SSE streaming, `"call"` for single-shot response |
| `max_tokens` | `int` | `0` | Maximum output tokens per LLM call; `0` = driver default |
| `cost_per_token` | `float64` | `0` | Per-token cost in USD for budget tracking; `0` disables cost tracking |
| `thinking_budget` | `int` | `0` | Legacy thinking budget in tokens (`gemini` ≤2.5, `anthropic` extended thinking on Claude 4.5); `0` disables. Newer models use `reasoning_effort` |
| `reasoning_effort` | `string` | `""` | Discrete reasoning strength passed through to the provider (see below); empty uses the provider's native default |
| `extra_args` | `string[]` | `[]` | Additional CLI arguments passed to the binary (`claude-cli`, `qwen-cli`, `codex-cli` only) |
| `timeout_sec` | `int` | `0` | How long the provider may stay silent before the request is cancelled, in seconds. With `mode: call` it limits the whole request. `0` = default (5 min for HTTP drivers, 15 min for CLI drivers) |
| `grace_sec` | `int` | `0` | CLI grace period between `SIGTERM` and `SIGKILL`; `0` = driver default (20s) |
| `max_concurrency` | `int` | `0` | Maximum concurrent requests to this provider across all processes. `0` = 4 for HTTP drivers, no limit for CLI drivers |
| `permission_mode` | `string` | `bypassPermissions` | `claude-cli` only, see [Permission Mode](#permission-mode) |
| `sandbox_mode` | `string` | `workspace-write` | `codex-cli` only, see [Codex Sandbox Mode](#codex-sandbox-mode) |
| `max_tokens_field` | `string` | `max_tokens` | `openai` only: write the output cap into `max_tokens` or `max_completion_tokens` (use the latter for OpenAI reasoning models) |
| `thinking_mode` | `string` | `""` | `anthropic` only: passed through to `thinking.type`. Empty = `adaptive` if an effort is set, `enabled` if a budget is set, otherwise not sent. Reserved `omit` = never send a thinking field |
| `thinking_display` | `string` | `summarized` | `anthropic` only: `thinking.display` for adaptive/enabled thinking |
| `thinking_binding` | `string` | `""` | `anthropic` only: `error` enables the strict thinking-block prefix check (see below) |
| `reasoning_summary` | `string` | `auto` | `openai-responses` only: `reasoning.summary`; reserved `off` = send none |
| `models` | `map` | `{}` | Per-model metadata keyed by model name: `<model>: {context_window: N}`. Drives context budget, usage display and compaction thresholds |

CLI drivers use the login and settings of their own CLI and ignore `api_key_env`, `base_url`, `max_tokens` and `thinking_budget`.

**Example** — Gemini with thinking budget:

```yaml
- name: gemini-thinking
  driver: gemini
  api_key_env: GOOGLE_API_KEY
  default_model: gemini-2.5-pro
  thinking_budget: 8192
```

**Example** — DeepSeek in thinking mode:

```yaml
- name: deepseek-think
  driver: openai
  base_url: https://api.deepseek.com
  api_key_env: DEEPSEEK_API_KEY
  default_model: deepseek-flash
  reasoning_effort: high
```

::: tip DeepSeek
HTTP 402 (insufficient balance) is treated as quota exhaustion.
:::

### Reasoning Effort

Newer models from OpenAI, Anthropic, and Gemini express reasoning strength as a discrete **effort level** rather than a token budget. The `reasoning_effort` field is passed through to each provider verbatim — Rnix does not validate, map, or rename the value, so new vendor levels keep working without a Rnix update.

```yaml
- name: gpt-high
  driver: openai
  api_key_env: OPENAI_API_KEY
  default_model: gpt-5.1
  reasoning_effort: high      # OpenAI / Anthropic levels are lowercase

- name: gemini-high
  driver: gemini
  api_key_env: GOOGLE_API_KEY
  default_model: gemini-3-pro
  reasoning_effort: HIGH      # Gemini levels are UPPERCASE
```

::: warning Case matters
Effort is passed through without case normalization. Gemini expects uppercase (`HIGH`), while OpenAI and Anthropic expect lowercase (`high`). An incorrectly-cased value is rejected by the provider, not by Rnix.
:::

**Driver support** — `openai`, `openai-responses`, `anthropic`, `gemini`, `claude-cli`, and `codex-cli` forward the value to their native surface. `cursor-cli` and `qwen-cli` have no effort parameter; a configured value is ignored with a warning.

**Per-spawn override.** Effort can also be set per process, resolved through a four-tier fallback (highest non-empty wins):

1. Per-spawn — CLI `--reasoning-effort`, `compose.yaml`, or AgentShell `spawn --effort`
2. Agent manifest — `models.reasoning_effort` in `agent.yaml`
3. Provider — `reasoning_effort` in `providers.yaml`
4. The provider's native default

```bash
# Override effort for a single run
rnix -i "audit this module for races" --reasoning-effort high
```

::: tip
Once `reasoning_effort` is set on a provider it becomes that provider's effective floor — tiers 1 and 2 can raise or change it, but if nothing else specifies a value, the provider value applies rather than the API's native default.
:::

::: warning OpenAI Chat Completions and tools
On GPT-5.4 and later, Chat Completions cannot combine tool calls with a reasoning effort other than `none`. Use the `openai-responses` driver for those models.
:::

See [Reasoning Effort](/guide/configuration#reasoning-effort) notes in the configuration guide for the relationship with the legacy `thinking_budget`.

### Claude Thinking Modes

With the `anthropic` driver, effort and thinking type are independent settings:

| Setting | Result |
|---------|--------|
| `reasoning_effort` set, `thinking_mode` empty | `thinking.type: adaptive` (Claude 5.x) |
| `thinking_budget` set, `thinking_mode` empty | `thinking.type: enabled` with that budget (Claude 4.5 extended thinking) |
| `thinking_mode: <value>` | Sent verbatim (`adaptive`, `enabled`, `disabled`, …) |
| `thinking_mode: omit` | No thinking field at all — only the effort is sent |

`thinking_display` defaults to `summarized`, so reasoning stays visible in the Dashboard. If `max_tokens` is not configured, the output limit is 32000 when streaming. In `call` mode it is 16000 with thinking and 4096 without. Without thinking, compatible endpoints get 8192 and Claude 3 models 4096.

```yaml
- name: claude-api
  driver: anthropic
  api_key_env: ANTHROPIC_API_KEY
  default_model: claude-sonnet-5-5
  reasoning_effort: high
```

::: warning Claude 4.5 and compatible endpoints
Claude 4.5 and earlier do not accept `adaptive` and return HTTP 400. If such a provider configures only `reasoning_effort`, set `thinking_mode: enabled` with a `thinking_budget`, or `thinking_mode: omit`.
:::

### Thinking-Block Prefix Binding (Claude 5.x)

On Claude 5.x, a thinking block's signature is bound to the prompt prefix it was produced with. Rnix rewrites the prefix itself — compaction, clearing old tool output, dynamic system-prompt sections — which would make the API reject old blocks (`The block is bound to a different conversation`) or silently reuse stale reasoning.

- **Proactive**: the kernel fingerprints every request and detects when it is not "previous request + appended messages". The first request after a resume always counts as changed. When the history contains signed thinking blocks, the `anthropic` driver sends the `thinking-binding-controls` beta header with `drop_block`, so the API drops only the invalidated blocks. This applies when the endpoint supports the control (`api.anthropic.com`, or `thinking_binding: error` configured) and the thinking mode resolves to `adaptive`. Otherwise the request is unchanged.
- **On error**: if the API still returns the mismatch error, the process latches into recovery mode — every later request asks for `drop_block` (or strips thinking blocks when the mode is not adaptive) — and retries once without spending its retry budget. The latch is persisted across resume.
- **Strict mode** (optional): `thinking_binding: error` makes every adaptive request ask the API to fail instead of silently degrading, so staleness becomes visible and is then recovered the same way.

Both paths emit `ThinkingBinding` events (`prefix_rewritten`, `drop_block_latched`, `dropped`) visible in `rnix strace`.

### OpenAI Responses Driver

`driver: openai-responses` talks to `POST /responses`:

```yaml
- name: openai
  driver: openai-responses
  api_key_env: OPENAI_API_KEY
  default_model: gpt-5.1
  reasoning_effort: high
  reasoning_summary: auto     # default; "off" sends no summary
```

- **Stateless** — every request sends `store: false` and the full history. Rnix compacts, clears, resumes and falls back by rewriting history, so server-side state could not keep up.
- **Tools and reasoning across turns** — reasoning items (including encrypted reasoning) are replayed in their original order. A turn is rebuilt from plain history instead when its tool calls changed, when a different model is requested, or when an archived reasoning item has no encrypted content.
- **Errors inside a 200 stream** are classified like HTTP errors (rate limit, quota, server overload, context length). A stream that ends without a terminal event counts as incomplete and is retried; partial text is never returned as a success.

### Stop Reasons and Reasoning Tokens

The `anthropic`, `openai`, `openai-responses` and `gemini` drivers record the provider's stop reason (`max_tokens`, `length`, `refusal`, …) for every step; abnormal stops emit an event, so truncation is visible. Reasoning token counts reported by the provider are stored per step (`reasoning_tokens`) and shown in the Dashboard inspector. They are for observation only and are not added to token totals or cost.

### Rate Limits and Quotas

- **Server-declared waits** — when a rate-limit response says when to retry (`Retry-After`), the process waits that long instead of retrying inside the same window.
- **Quota suspension** — when the provider reports an exhausted quota window, or a wait longer than the in-process retry budget, the process is suspended (`suspend_reason: quota_exhausted`) with its state preserved. If the provider declared when the window resets, the process resumes automatically at that time (`resume_at_ms`); otherwise resume it with `rnix resume`. Supervisors leave quota-suspended children alone.
- **Concurrency gate** — `max_concurrency` (default 4 for HTTP drivers) caps in-flight requests per provider across all processes, so simultaneous retries do not pile up.
- **SDK retries** — 429/503/529 responses bypass the SDKs' own retries and go straight to the handling above; 5xx and network errors keep the SDKs' backoff retries.

### Codex Sandbox Mode

The `codex-cli` driver runs shell commands inside a sandbox whose strength is selected explicitly with the `sandbox_mode` field. The driver emits `codex exec --sandbox <mode>`. On Linux, `workspace-write` cannot run commands in a worktree whose protected paths, such as `.agents`, are symlinks; use `danger-full-access` there if you trust the project.

```yaml
- name: codex
  driver: codex-cli
  default_model: gpt-5.1-codex
  sandbox_mode: workspace-write   # read-only | workspace-write | danger-full-access
```

| Value | Behavior |
|-------|----------|
| `read-only` | Codex may read the workspace but cannot write |
| `workspace-write` | Read/write within the workspace (**default** when `sandbox_mode` is empty) |
| `danger-full-access` | Sandboxing fully disabled — logs a warning; use only for trusted projects/worktrees |

::: warning codex-cli only
`sandbox_mode` applies **only** to the `codex-cli` driver. Setting it on any other provider is ignored with a warning — it is never mapped to Claude's `permission_mode`. For a worktree that needs no sandbox, prefer `sandbox_mode: danger-full-access` over a raw `extra_args: [--yolo]`, which can conflict with `--sandbox`.
:::

---

## CLI Driver Capabilities

CLI drivers (`claude-cli`, `cursor-cli`, `qwen-cli`, `codex-cli`) run an external agent CLI, which uses its own tools and login. The rest of this section is about `claude-cli`, which adapts to the installed CLI version.

### Capability Probing

On first use, the Claude CLI driver runs `claude -p --help` (5s timeout) and scans the output to detect optional flags:

| Capability | Flag | Effect |
|------------|------|--------|
| `partialMessages` | `--include-partial-messages` | Enable streaming of partial LLM responses |
| `addDir` | `--add-dir` | Make the skills of the agent available to the CLI |
| `permissionMode` | `--permission-mode` | Control tool execution permissions |

A successful result is kept until the daemon restarts. If the probe times out or fails, all capabilities count as unsupported and the probe is repeated after 30 seconds at the earliest.

### Fallback Binary Resolution

The driver looks for `claude` first and then for `openclaude`. Each is searched in `PATH`, then in `~/.local/bin`, the newest Node.js version installed by nvm, and `~/.bun/bin`.

If `command` is set in the provider configuration, only that program is used.

### Driver Metadata

The `claude-cli` driver records which program it runs and what it supports:

| Key | Description | Example |
|-----|-------------|---------|
| `resolved_bin` | Absolute path to resolved binary | `/usr/local/bin/claude` |
| `permission_mode` | Active permission mode | `bypassPermissions` |
| `cap_partial_messages` | Streaming support detected | `"true"` / `"false"` |
| `cap_add_dir` | Directory bundling support | `"true"` / `"false"` |
| `cap_permission_mode` | Permission mode support | `"true"` / `"false"` |
| `fallback_candidates` | Program names that were searched | `claude,openclaude` |
| `probe_duration_ms` | Duration of the probe in milliseconds | `120` |

This metadata is recorded in strace events (`claude_cli.resolve`, `claude_cli.capabilities`) and visible in the dashboard's process detail view.

### Prompt Context Injection

The `claude-cli` driver prepends a short `# Instructions` block to the first prompt whenever the process has a project directory or skills — so the model knows where it is and what skills it has without spending a tool call to discover them:

```
# Instructions

Working directory: /path/to/project

Accessible skill bundle: <skills directory>: code-review, web-research

# User request

<the actual intent>
```

The directory with the skill files is passed with `--add-dir`. If the CLI does not support that option, only the skill names are listed. If neither a project directory nor skills are set, the raw intent is sent unmodified.

### Permission Mode

The `claude-cli` driver runs under a configurable permission mode, set per provider in `providers.yaml`:

```yaml
providers:
  - name: claude
    driver: claude-cli
    default_model: sonnet
    permission_mode: bypassPermissions   # default
```

| Mode | Behavior |
|------|----------|
| `bypassPermissions` | Skip all permission confirmations (default) |
| `acceptEdits` | Accept file edits; other operations that would need a confirmation are refused |
| `plan` | Planning only — no real operations are executed |
| `default` | Use the Claude CLI's native default behavior |

Rnix processes run in the background, where nobody can answer a permission prompt, so the default skips them.

::: warning Tool restrictions do not apply to CLI drivers
The CLI runs its own tools, which are limited only by its permission mode (or, for `codex-cli`, its sandbox mode). `allowed-tools` of a skill, `--tools` and other tool limits of Rnix have no effect on it; Rnix prints a warning when a process has such limits. Use an HTTP driver if you rely on them.
:::

If the installed CLI does not support `--permission-mode`, the option is left out.

### Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Streaming partial messages never appear; output arrives all at once | Installed CLI lacks `--include-partial-messages` | `claude -p --help \| grep include-partial-messages`; update via `npm update -g @anthropic-ai/claude-code` |
| The CLI reports that it lacks permission for a tool | The CLI does not support `--permission-mode`, or `permission_mode` is stricter than the task needs | Check `claude -p --help \| grep permission-mode`; update the CLI or change `permission_mode` |
| The process fails with `no claude-compatible CLI found in PATH: tried [claude openclaude]` | Binary not on PATH or any extended search path | Install (`npm install -g @anthropic-ai/claude-code`), verify with `which claude`, or pin `command: /full/path/claude` in `providers.yaml` |
| Dashboard detail pane shows no `Binary:` / `Capabilities:` lines | The process does not use the `claude-cli` driver | Expected; only this driver records the metadata |

---

## Prompt Caching

### Anthropic Native Caching

When using the `anthropic` driver, Rnix automatically injects `cache_control` breakpoints at three positions to maximize cache reuse across reasoning steps:

1. **System prompt** — the full agent system prompt (instructions + skills)
2. **Tool definitions** — the tools offered to the agent
3. **Conversation** — the last message, so each step reuses the history of the previous one

No configuration is required.

**Cache hit rate semantics** — the dashboard reports per-step cache hit rate. For the `anthropic` and `claude-cli` drivers, the formula is:

```
hit_rate = CacheReadInputTokens / (input_tokens + CacheReadInputTokens)
```

For all other drivers, the formula is:

```
hit_rate = cached_tokens / input_tokens   (OpenAI convention: input includes cached)
```

The Meta view of the [Step Inspector](/guide/dashboard#step-inspector) shows it for each step.

### Enabling the Anthropic Driver

```yaml
- name: anthropic-api
  driver: anthropic
  api_key_env: ANTHROPIC_API_KEY
  default_model: claude-sonnet-5-5
```

Set `ANTHROPIC_API_KEY` in your environment or project `.env` file.

### API Key Management

HTTP providers reference API keys via environment variables — keys are never stored in config files:

```yaml
- name: groq
  driver: openai
  api_key_env: GROQ_API_KEY   # Reads $GROQ_API_KEY at runtime
```

Keys are looked up in this order:

1. **Project `.env` files** — loaded from the project root when `.rnix/` exists (`.env` → `.env.local` → `.env.{RNIX_ENV}` → `.env.{RNIX_ENV}.local`)
2. **Environment of the daemon**

If the variable is set in neither, the request fails with an authentication error and nothing is sent.

This means you can define API keys per-project without polluting the daemon's global environment. See [Configuration > Environment Files](/guide/configuration#environment-files-env) for `.env` syntax and loading order.

### Project-Level Provider Overrides

A project can override or extend global providers by placing a `providers.yaml` in `.rnix/`:

```
myproject/.rnix/providers.yaml
```

Project providers are **deep-merged** with global providers — you can override specific fields (like `api_key_env` or `default_model`) without redefining the entire provider list. Project-level providers that don't exist globally are added as new providers available only in that project.

::: warning Global keys stay with global addresses
A project cannot send a key used by your global `providers.yaml` to an address that the global file does not use with this key. Such a request is refused. If you trust the address, put its key in the project's `.env` file, or add a provider with this `base_url` to the global `providers.yaml`. `rnix doctor` reports such providers.
:::

---

## LLM Serve Gateway

### Overview

`rnix serve` starts an OpenAI-compatible HTTP server for your LLM providers. External tools (editor extensions, web UIs, other applications) can then use them through one address and one key.

```bash
$ rnix serve --port 8080
Serving 4 providers on http://127.0.0.1:8080
API key for this run: <key> (set RNIX_SERVE_TOKEN to keep the same key)
```

| Flag | Default | Description |
|------|---------|-------------|
| `--port` | `8080` | HTTP listen port |

The command runs in the foreground until you press Ctrl-C.

### Authentication

Every request except `GET /health` must send the key:

```
Authorization: Bearer <key>
```

By default a new key is generated at each start and printed as shown above. To keep the same key, choose it yourself:

```bash
export RNIX_SERVE_TOKEN=<your-key>
rnix serve
```

In OpenAI-compatible clients, set the base URL to `http://127.0.0.1:8080/v1` and enter this key as the API key.

The server listens only on `127.0.0.1` and rejects requests that come from other websites or use another host name. The request body is limited to **4 MB**.

### Endpoints

#### POST /v1/chat/completions

Standard OpenAI Chat Completions API. The `model` parameter selects the provider and model:

**Request body:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `model` | `string` | Yes | Model identifier (provider name or `provider:model`) |
| `messages` | `array` | Yes | Message array (`{role, content}`), at least 1 message. `content` must be a string |
| `stream` | `bool` | No | Enable SSE streaming response |
| `temperature` | `float64` | No | Sampling temperature |
| `max_tokens` | `int` | No | Maximum tokens to generate |

Tool calls and images are not supported.

```bash
curl http://localhost:8080/v1/chat/completions \
  -H "Authorization: Bearer $RNIX_SERVE_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "ollama",
    "messages": [{"role": "user", "content": "Hello"}]
  }'
```

**Model routing:**

| Model String | Resolution |
|-------------|------------|
| `"ollama"` | Provider `ollama` with its `default_model` |
| `"groq:llama-3.3-70b"` | Provider `groq` with this model |
| `"llama-3.3-70b"` | Reverse lookup: finds a provider whose `default_model` matches |
| `"unknown-model"` | Falls back to `default_provider`, input treated as model name |

If the provider in `provider:model` does not exist, the server returns `404` with the list of available providers.

**Streaming** — set `"stream": true` for SSE responses:

```bash
curl http://localhost:8080/v1/chat/completions \
  -H "Authorization: Bearer $RNIX_SERVE_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"model": "ollama", "messages": [{"role": "user", "content": "Hello"}], "stream": true}'
```

Stream terminates with `data: [DONE]\n\n` per OpenAI SSE spec.

**Response format (non-streaming):**

```json
{
  "id": "chatcmpl-1234567890",
  "object": "chat.completion",
  "created": 1711600000,
  "model": "ollama",
  "choices": [
    {
      "index": 0,
      "message": {"role": "assistant", "content": "Hello! How can I help?"},
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 10,
    "completion_tokens": 25,
    "total_tokens": 35
  }
}
```

#### GET /v1/models

Lists the providers and their default models. Providers that failed their health check or lack their API key are left out. Each provider with a `default_model` generates two entries:

```json
{
  "object": "list",
  "data": [
    {"id": "claude", "object": "model", "created": 1711600000, "owned_by": "claude"},
    {"id": "claude:haiku", "object": "model", "created": 1711600000, "owned_by": "claude"},
    {"id": "ollama", "object": "model", "created": 1711600000, "owned_by": "ollama"},
    {"id": "ollama:llama3", "object": "model", "created": 1711600000, "owned_by": "ollama"}
  ]
}
```

#### GET /health

Reports that the server is running and how many providers are configured. No key is needed:

```json
{"providers": 4, "status": "ok"}
```

### Error Responses

All errors follow the OpenAI error format:

```json
{
  "error": {
    "message": "Provider 'xyz' not found. Available providers: claude, cursor",
    "type": "invalid_request_error",
    "code": "model_not_found"
  }
}
```

| HTTP Status | Code | Scenario |
|-------------|------|----------|
| `400` | `invalid_request` | Invalid JSON, missing `model` or `messages` |
| `401` | `invalid_api_key` | Key missing or wrong |
| `403` | `forbidden_host`, `forbidden_origin` | Request for another host name, or from another website |
| `404` | `model_not_found` | Provider not found |
| `502` | `upstream_error` | The provider returned an error or an empty response |
| `504` | `timeout` | The provider did not answer in time |

An error in the middle of a stream is sent as a `data:` event with the code `stream_error`.

### Provider Configuration

`rnix serve` runs independently of the daemon and loads the providers itself when it starts: from `providers.yaml` in the current directory if there is one, otherwise from `~/.config/rnix/providers.yaml`. It does not read the `.rnix/` directory or the `.env` files of a project, so the API keys of the providers must be set in the environment in which you start it. Restart it after changing the configuration.

---

## Related Documentation

- [Configuration](/guide/configuration) — All configuration files
- [Agents & Skills](/guide/agents-and-skills) — Provider selection in agent manifests
- [Reference Manual](/reference/) — VFS path specification for /dev/llm/*
