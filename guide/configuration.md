# Configuration Guide

Rnix uses a layered configuration system with YAML files, agent definitions, and skill definitions. Run `rnix init` to bootstrap the configuration environment.

---

## Configuration Model

Rnix configuration has three independent dimensions:

### 1. Config Layering (XDG-style)

Configuration files live in two places:

| Tier | Location | Purpose |
|------|----------|---------|
| **Global** | `~/.config/rnix/` (or `$XDG_CONFIG_HOME/rnix/`) | User-wide settings |
| **Project** | `<project>/.rnix/` | Project-specific settings |

Each file has its own rule for combining the two:

| File | Global | Project | How they combine |
|------|--------|---------|------------------|
| `providers.yaml` | Yes | Yes | Merged per provider `name`; project fields win |
| `mcp.yaml` | Yes | Yes | Merged per server name; a project server replaces the global one |
| `web-search.yaml` | Yes | Yes | The project file replaces the global file |
| `config.yaml` | Yes | No | Read only from the global directory |
| `init.yaml` | Yes | No | Read only from the global directory |
| `compose.yaml` | No | Yes | Project only |

The project directory is found by walking up from the current directory until a `.rnix/` directory is found.

### 2. Skill Storage (agentskills.io 2×2 model)

Skills follow the [agentskills.io](https://agentskills.io/) specification's dual-scope × dual-namespace model. Rnix implements **two namespaces per scope**:

| | Native Namespace (Rnix) | Agents Namespace (agentskills.io) |
|---|---|---|
| **Project scope** | `<project>/.rnix/skills/` | `<project>/.agents/skills/` |
| **User scope** | `~/.config/rnix/skills/` | `~/.agents/skills/` |

- **Native namespace** (`.rnix/skills/`, `~/.config/rnix/skills/`): Rnix-specific skills, highest priority within each scope
- **Agents namespace** (`.agents/skills/`, `~/.agents/skills/`): Follows the agentskills.io cross-tool standard — skills placed here are visible to Cursor, OpenCode, Windsurf, and other compatible tools

Priority: `project/native > project/agents > user/native > user/agents`. See [Skill Packages](/guide/skill-packages) for the full resolution model.

### 3. Data Directory (sessions & history)

Runtime data — reasoning steps, checkpoints, events and resumable history — is **not** stored next to your config. It lives in a single global **data directory**, resolved in this order:

| Priority | Source | Resulting path |
|----------|--------|----------------|
| 1 | `RNIX_DATA_DIR` | the value, as-is |
| 2 | `XDG_DATA_HOME` | `$XDG_DATA_HOME/rnix` |
| 3 | (default) | `~/.local/share/rnix` |

Under the data directory, every project gets its own subtree in a **project registry**, keyed by a deterministic, human-readable ID:

```
<data-dir>/
├── global/                      ← processes without a project
└── projects/
    ├── my-api-3f9a1c2b/         ← <sanitized-basename>-<hash8>
    │   └── steps/
    │       └── <uuid>/          ← events.jsonl, proc-info.json, checkpoints
    └── another-repo-7c4e0d11/
        └── steps/
```

The ID is `<sanitized-basename>-<hash8>`, where `hash8` is the first 4 bytes of `sha256(absolute-project-path)`. The hash keeps two projects that share a basename (e.g. two different `api/` folders) from colliding, while the basename keeps the directory readable. Centralizing data this way lets `rnix ps -a`, `rnix record`, `rnix replay`, and `rnix resume` enumerate history **across every project** from one root, and lets [garbage collection](#garbage-collection) apply `retention_days` / `max_entries` globally.

### Directory Structure

```
~/.config/rnix/                  ← Global config
├── providers.yaml               ← created by rnix init
├── config.yaml                  ← created by rnix init (comments only)
├── init.yaml                    ← created by rnix init (no services)
├── mcp.yaml                     ← optional; rnix init --with-mcp-examples
├── web-search.yaml              ← optional
├── agents/                      ← Global agent definitions
│   └── code-analyst/
│       ├── agent.yaml
│       └── instructions.md
└── skills/                      ← User skills (native namespace)
    └── code-analysis/
        └── SKILL.md

~/.agents/skills/                ← User skills (agents namespace, agentskills.io standard)
└── web-research/                ←   Shared with Cursor, OpenCode, etc.
    └── SKILL.md

<project>/.rnix/                 ← Project config
├── providers.yaml               ← optional
├── mcp.yaml                     ← optional
├── web-search.yaml              ← optional
├── compose.yaml                 ← optional
├── agents/                      ← Project agent definitions
├── skills/                      ← Project skills (native namespace)
└── state/                       ← Runtime state

<project>/.agents/skills/        ← Project skills (agents namespace, agentskills.io standard)
└── shared-util/                 ←   Shared across tools in the project
    └── SKILL.md
```

> **Note**: `~/.agents/skills/` and `.agents/skills/` are **not** created by `rnix init`. They are created on first use (`rnix skill install --shared`). This follows agentskills.io convention where the `.agents/` directory belongs to the ecosystem, not any single tool.

### Merge Rules

- **`providers.yaml`**: Deep merge. Providers are matched by `name`, so a project can change one field of a global provider or add a new one. Lists inside a provider are replaced.
- **`mcp.yaml`**: Merged by server name.
- **`web-search.yaml`**: No merging; the project file replaces the global one.
- **Agents** (`agents/`): When project and global define an agent with the same name, their `agent.yaml` files are deep-merged with the project's fields winning (lists are replaced). `instructions.md` comes from the project if it has one, otherwise from the global agent.
- **Skills** (`skills/`): No merging. The copy with the highest priority (`project/native > project/agents > user/native > user/agents`) replaces the others.

> **`config.yaml` and `init.yaml` are global only**: The daemon is a single per-user process, so both are read **only** from `~/.config/rnix/`, when the daemon starts. The same files under `.rnix/` have no effect.

### Initialization

```bash
# Create both the global (~/.config/rnix/) and the project (.rnix/) directory
rnix init

# Also write an example mcp.yaml with a Playwright server to the global directory
rnix init --with-mcp-examples
```

`rnix init` is idempotent: it skips what already exists. The global directory also receives the built-in agents and skills. In the project it creates `agents/`, `skills/`, `data/`, `state/` and a `config.yaml` that contains only comments; add `providers.yaml` and the other files yourself when you need them.

`--with-mcp-examples` never overwrites an existing `mcp.yaml`. See [MCP Integration](/guide/mcp-integration#rnix-init-with-mcp-examples).

---

## config.yaml — Global Configuration

Located at `~/.config/rnix/config.yaml`. It applies to all projects and is read when the daemon starts; after a change, run `rnix daemon stop` and the next command starts a daemon with the new settings.

### Feature Profiles

Feature profiles control which emergent subsystems are active at runtime. They enable **ablation experiments** — selectively disabling capabilities to measure each layer's contribution to overall intelligence emergence.

There are four named presets and a `custom` mode for fine-grained control:

| Profile | Description |
|---------|-------------|
| `baseline` | Foundation only — bare LLM + VFS devices. No planning, spawning, or adaptive mechanisms. |
| `core` | Foundation + core mechanisms — planning, subprocess spawning, context compaction. |
| `adaptive` | Core + feedback loops — runtime learning, skill acquisition, path re-planning. |
| `full` | All capabilities enabled, including immune system. **Default.** |
| `custom` | Per-flag control — any flag not explicitly listed defaults to `true`. |

**Configuration:**

```yaml
# ~/.config/rnix/config.yaml
features:
  profile: full   # baseline | core | adaptive | full | custom
  custom:         # only used when profile is "custom"
    planning: true
    replan: false
    specialize: true
    discover_skill: true
    spawn: true
    diff_memory: false
    stem_matcher: false
    immune: true
    compaction: true
```

**Preset Matrix:**

| Feature | baseline | core | adaptive | full (default) |
|---------|----------|------|----------|----------------|
| `planning` | false | true | true | true |
| `replan` | false | false | true | true |
| `specialize` | false | false | true | true |
| `discover_skill` | false | false | true | true |
| `spawn` | false | true | true | true |
| `diff_memory` | false | false | true | true |
| `stem_matcher` | false | false | true | true |
| `immune` | false | false | false | true |
| `compaction` | false | true | true | true |

**Environment Variable Override:**

Set `RNIX_FEATURE_PROFILE` to override the config file setting. Valid values: `baseline`, `core`, `adaptive`, `full`, `custom`. Invalid values produce a warning and fall back to `full`.

```bash
RNIX_FEATURE_PROFILE=baseline rnix -i "analyze this code"
```

::: warning Read once at daemon startup
`RNIX_FEATURE_PROFILE` is read **once**, when the daemon process starts, via its own environment. Exporting it in your shell has **no effect on an already-running daemon** — the CLI detects the mismatch and prints a warning to stderr. To change the profile of a live daemon, run `rnix daemon stop` and let the next command restart it (a CLI-autostarted daemon inherits the variable and picks it up).
:::

**Custom Mode:**

When `profile: custom`, only the flags explicitly listed under `custom:` are applied. Unlisted flags default to `true` — custom mode is for surgical ablation, not wholesale disabling.

**Inspecting the Active Profile:**

Use `rnix config show` to display the active feature profile and flags. See [CLI Reference](/reference/cli#rnix-config) for details.

See [Feature Profiles & Ablation](/guide/emergence#feature-profiles-ablation) for how profiles map to the emergence stack.

### Garbage Collection

The daemon cleans up and compresses process data in the background. With the default settings, process history is kept forever; only old raw captures are deleted.

```yaml
gc:
  retention_days: 0         # Delete processes that ended more than N days ago
  max_entries: 0            # Keep at most N processes in the history
  interval_seconds: 3600    # Scan period (minimum 60)
  raw_retention_days: 30    # Delete raw.jsonl not written for N days
  raw_max_total_mb: 10240   # Delete the oldest raw.jsonl beyond this total
  compress_after_days: 1    # Compress records not written for N days
```

The values shown are the defaults. Except for `interval_seconds`, `0` turns a rule off.

- `retention_days` and `max_entries` are combined — hitting either makes a process eligible for deletion
- Running and Suspended processes are never deleted
- Deleting `raw.jsonl` does not affect resume
- Compression turns `steps.jsonl`, `events.jsonl` and `raw.jsonl` of finished processes into `.zst` files. Rnix commands read them as before, and resume restores them

```bash
rnix gc --dry-run          # Preview candidates
rnix gc                    # Clean up; asks for confirmation above 100 entries
rnix gc --force            # Skip the confirmation
rnix gc --json             # JSON output (implies --force)
```

See [Process Resume](/guide/process-resume#garbage-collection) for details.

### Raw Capture

Rnix records the raw request and response of every LLM call — the HTTP body for API drivers, and the full command invocation plus output for CLI drivers — so you can verify exactly what was sent (prompts, `reasoning_effort`, temperature, …). Captures are **enabled by default**.

```yaml
raw_capture:
  enabled: true              # default true; false disables raw logging
  max_output_bytes: 4194304  # size limit per record (default 4 MB)
```

| Field | Default | Description |
|-------|---------|-------------|
| `enabled` | `true` | Master switch; `false` stops all processes from writing `raw.jsonl` |
| `max_output_bytes` | `4194304` (4 MB) | Size limit for one record. A larger record has its longest text fields replaced by a `<truncated: …>` marker until it fits, and is marked `truncated: true` |

Behavior:

- Each LLM call appends one NDJSON line to `<data-dir>/.../steps/<uuid>/raw.jsonl`, alongside `steps.jsonl` / `events.jsonl`. The file is created lazily — a driver that never produces a capture leaves no empty file.
- **Failed calls are captured too**, tagged with `outcome: "error"` and the error text, so the request that failed is still recoverable.
- **Credentials are automatically redacted** before writing — authorization and API key headers and matching command-line flags become non-reversible `redacted(len=…,prefix=…,sha256=…)` fingerprints. Reasoning-effort and model flags keep their real values.
- `raw.jsonl` is the largest file of a process, so it has [cleanup limits of its own](#garbage-collection): `raw_retention_days` and `raw_max_total_mb`.
- Raw capture is an **orthogonal kernel-level setting** — independent of the `features` profile, so a `baseline` profile does not turn it off.

Captures are queryable after the fact via `rnix strace <pid> --raw`, the Dashboard inspector's **Raw I/O** view, and the `get_raw_capture` IPC method. See [Debugging › Raw LLM I/O](/guide/debugging#raw-llm-io).

### Other Sections

The values shown are the defaults:

```yaml
checkpoint:                    # how often a running process is saved
  interval_steps: 5            # after this many steps...
  interval_seconds: 30         # ...or this many seconds, whichever comes first

intent:                        # rnix apply
  timeout: "30m"               # per sub-task
  max_steps: 90                # per sub-task
  max_tokens: 1500000          # per sub-task
  max_attempts: 3              # tries per sub-task
  history_max: 200             # finished intents to keep; 0 = all

memory:
  enabled: true
  writeback:
    enabled: true
  recall:
    enabled: true
    max_results: 20
  user_profile:
    enabled: true

immune:
  enabled: true
  warn_only: true              # report anomalies without stopping the process
  threat_ttl_days: 30          # 0 = never expire
  max_threats: 500             # 0 = no limit

shell:
  command_timeout_seconds: 120 # default time limit of the Bash tool

web:
  allow_private_network: false # let WebFetch reach local and private addresses
```

See [Memory System](/guide/memory-system), [Intent System](/guide/intent-system), [Intelligence Emergence](/guide/emergence) and [Web Search](/guide/web-search#local-and-private-addresses).

---

## providers.yaml — LLM Providers

This file defines available LLM providers. Located at `~/.config/rnix/providers.yaml` (global) and optionally `.rnix/providers.yaml` (project, merged over the global file).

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

  - name: groq
    driver: openai
    base_url: https://api.groq.com/openai/v1
    default_model: llama-3.3-70b-versatile
    api_key_env: GROQ_API_KEY

  - name: ollama
    driver: openai
    base_url: http://localhost:11434/v1
    default_model: llama3

  - name: deepseek
    driver: openai
    base_url: https://api.deepseek.com
    default_model: deepseek-flash
    api_key_env: DEEPSEEK_API_KEY
```

### Fields

| Field | Type | Description |
|-------|------|-------------|
| `version` | `string` | Config format version (`"1"`) |
| `default_provider` | `string` | Provider used when none is specified; must be in the list. If unset, the first provider in the list is used |
| `providers[].name` | `string` | Provider name, maps to `/dev/llm/<name>`. Letters, digits, `_` and `-`; must be unique |
| `providers[].driver` | `string` | Driver type (one of 8): `claude-cli`, `cursor-cli`, `qwen-cli`, `codex-cli`, `openai`, `openai-responses`, `gemini`, `anthropic` (plus `replay` for tests) |
| `providers[].command` | `string` | CLI binary name override for CLI drivers |
| `providers[].default_model` | `string` | Default model name |
| `providers[].base_url` | `string` | API base URL (HTTP drivers) |
| `providers[].api_key_env` | `string` | Name of the environment variable that holds the API key (HTTP drivers). CLI drivers use the login of their CLI |
| `providers[].timeout_sec` | `int` | How long the provider may stay silent before the request is cancelled, in seconds. With `mode: call` it limits the whole request. `0` = default (5 min for HTTP drivers, 15 min for CLI drivers) |
| `providers[].grace_sec` | `int` | CLI grace period between `SIGTERM` and `SIGKILL`; `0` = driver default (20s) |
| `providers[].models` | `map` | Per-model metadata, keyed by model name: `<model>: {context_window: N}`. Used to derive `context_budget` (context_window × 0.9) and the token scale for context usage and compaction. Read from both global and project-level `providers.yaml` |

For the full set of advanced provider options (`mode`, `max_tokens`, `cost_per_token`, `max_concurrency`, `thinking_budget`, `thinking_mode`, `thinking_display`, `thinking_binding`, `reasoning_effort`, `reasoning_summary`, `max_tokens_field`, `extra_args`, `permission_mode`, `sandbox_mode`), see [LLM Providers › Advanced Provider Options](/guide/llm-providers#advanced-provider-options).

### Driver Types

| Driver | How It Works | Examples |
|--------|-------------|----------|
| `claude-cli` | Invokes Claude Code CLI (`claude -p`) | Anthropic Claude |
| `cursor-cli` | Invokes Cursor CLI (`agent --print`) | Cursor |
| `qwen-cli` | Invokes Qwen Code CLI | Qwen Code |
| `codex-cli` | Invokes OpenAI Codex CLI | OpenAI Codex |
| `openai` | Chat Completions via the official OpenAI SDK | OpenAI, DeepSeek, Ollama, Groq, OpenRouter, any OpenAI-compatible endpoint |
| `openai-responses` | OpenAI Responses API | Current OpenAI reasoning models (tools + reasoning) |
| `gemini` | Native Gemini API | Google Gemini |
| `anthropic` | Official Anthropic SDK | Claude (via API, not CLI) |

### Provider Resolution Priority

1. `--provider` CLI flag (highest priority)
2. `agent.yaml` → `models.provider` field
3. `default_provider` of the merged `providers.yaml`, or its first provider if unset

Without any `providers.yaml`, Rnix uses a built-in list with `deepseek` (the default), `claude` and `cursor`.

### Model Resolution Priority

1. `--model` CLI flag
2. `agent.yaml` → `models.preferred` field
3. Provider's `default_model`
4. Driver's built-in default

### Reasoning Effort

Set `reasoning_effort` on a provider (or per spawn) to control discrete reasoning strength. The value is passed through to the provider verbatim. It resolves through a four-tier fallback (per-spawn → agent → provider → native default). For Gemini, an effort level and `thinking_budget` are mutually exclusive (the level wins). For Anthropic they are independent: the effort goes to `output_config.effort`, while `thinking_mode` (derived as `adaptive` when an effort is set) selects the thinking type, and `thinking_budget` only applies to Claude 4.5 extended thinking. See [LLM Providers › Reasoning Effort](/guide/llm-providers#reasoning-effort) for details and the case-sensitivity note.

### API Key Management

API keys are referenced via environment variables — never stored directly in config files. They are looked up in the project's `.env` files first, then in the environment of the daemon. If `api_key_env` is set but the variable is not, requests fail with an authentication error and nothing is sent.

A project's `providers.yaml` cannot send a key used by your global `providers.yaml` to an address that the global file does not use with it; such a request is refused. To use another address in a project, put the key in the project's own `.env`, or add a provider with that `base_url` to the global file.

---

## web-search.yaml — Web Search Backends

Configure search backends for the `/dev/web` device. Located at `~/.config/rnix/web-search.yaml` (global) or `.rnix/web-search.yaml` (project, takes priority).

```yaml
version: "1"
default_backend: tavily
backends:
  - name: tavily
    driver: tavily
    api_key_env: TAVILY_API_KEY
    max_results: 5
    search_depth: basic

  - name: exa
    driver: exa
    api_key_env: EXA_API_KEY
    num_results: 5

  - name: local-searxng
    driver: searxng
    base_url: http://localhost:8888
```

The project file fully overrides the global file (no merging). See [Web Search](/guide/web-search) for backend details and quick-start options.

---

## Environment Files (.env)

Put API keys and other variables of a project into `.env` files in the project root (the directory that contains `.rnix/`).

### Loading Order

Later files override earlier ones:

1. `.env` — Base environment
2. `.env.local` — Local overrides (gitignore this)
3. `.env.{RNIX_ENV}` — Environment-specific (e.g., `.env.production`)
4. `.env.{RNIX_ENV}.local` — Environment-specific local overrides

### Syntax

```bash
# comment
GROQ_API_KEY=abc123                  # comment after a space
export EXA_API_KEY=abc123            # "export" is allowed
GREETING="line one\nline two"        # double quotes: \n \t \" \\ are escapes
LITERAL='kept as $written'           # single quotes: no escapes
```

Quoted values may span several lines. `$NAME` is not expanded. A line that cannot be parsed is skipped with a warning that names the line number; the remaining lines are still loaded.

### RNIX_ENV

The `RNIX_ENV` environment variable selects which environment-specific files to load. Default: `development`.

```bash
RNIX_ENV=production rnix -i "deploy the service"
```

### Project Isolation

The files are read again for every spawn and apply only to that process. They are not added to the daemon's environment, so projects that share a daemon do not see each other's variables.

---

## init.yaml — Bootstrap Services & Supervisors

Defines services and supervised agent trees that start when the daemon launches. The daemon is a single per-user process, so bootstrap is a **global concern**: this file is read **only** from `~/.config/rnix/init.yaml`. A project-level `.rnix/init.yaml` is **never** read.

`rnix init` writes a scaffold here that defaults to an empty service list. Two top-level sections are supported: `services` and `supervisors`.

```yaml
services:
  - name: skills
    type: skill_registry
    required: false
    config:
      scan_path: lib/skills

  - name: mcp
    type: mcp_manager
    required: false

supervisors:
  - name: monitors
    strategy: one_for_one
    max_restarts: 3
    max_window: 60s
    required: false
    children:
      - name: health-monitor
        intent: "Monitor system health and report anomalies"
        model: deepseek-flash
        restart: permanent
```

### Services

`services` is a **list**; each item is a `ServiceConfig`.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `name` | `string` | Required | Display name for the service |
| `type` | `string` | Required | Registered service type — one of `skill_registry`, `mcp_manager`, `log_aggregator` |
| `required` | `bool` | `false` | `true` = bootstrap aborts if this service fails; `false` = warn and continue |
| `config` | `map` | `{}` | Type-specific key/value options (`skill_registry` accepts `scan_path`, `mcp_manager` accepts `config_path`) |

> `mcp_manager` is loaded **implicitly** even when omitted, so the servers in the global `mcp.yaml` can always be tested with `rnix mcp test`. A user-declared `mcp_manager` service takes precedence over the implicit one.

### Supervisors

`supervisors` is a **list**; each item is a `SupervisorConfig` describing a long-running supervised agent tree.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `name` | `string` | Required | Display name for the supervisor tree |
| `strategy` | `string` | `one_for_one` | Restart strategy: `one_for_one`, `one_for_all` or `rest_for_one` |
| `max_restarts` | `int` | `3` | Maximum restarts within `max_window` |
| `max_window` | `duration` | `60s` | Sliding window for the restart counter |
| `required` | `bool` | `false` | `true` = bootstrap aborts (and rolls back) on failure; `false` = warn and continue |
| `children` | `[]object` | `[]` | Child processes supervised by this tree |

Each entry under `children` is a `ChildConfig`:

| Field | Type | Description |
|-------|------|-------------|
| `name` | `string` | Child display name |
| `intent` | `string` | Intent string for the child agent |
| `agent` | `string` | Named agent definition (optional; empty = generic) |
| `model` | `string` | Model override |
| `provider` | `string` | Provider override |
| `context_budget` | `int` | Input token limit per LLM call |
| `restart` | `string` | `permanent` (default): always restart; `transient`: only after a failure; `temporary`: never |

---

## compose.yaml — Multi-Agent Workflows

Compose files define DAG-based multi-agent workflows. Located at `.rnix/compose.yaml`.

```yaml
version: "1.0"
intent: "Code review workflow"
model: "deepseek-flash"

agents:
  analyzer:
    intent: "Analyze kernel/kernel.go code quality"
    agent: "code-analyst"

  doc-gen:
    intent: "Generate improvement documentation"
    depends_on:
      analyzer: completed

  checker:
    intent: "Verify analysis and documentation quality"
    depends_on:
      doc-gen: completed
```

### Top-Level Fields

| Field | Type | Description |
|-------|------|-------------|
| `version` | `string` | Required, `"1.0"` |
| `intent` | `string` | Required. Overall workflow description |
| `model` | `string` | Global default model (agents can override) |
| `provider` | `string` | Global default provider (agents can override) |
| `reasoning_effort` | `string` | Spec-level reasoning effort default (passthrough; agents can override) |
| `tools` | `[]string` | Tool limit for agents without their own `tools` |
| `token_budget` | `int` | Tokens shared by all agents of the workflow |
| `max_parallel` | `int` | How many agents may run at once; `0` = no limit |
| `agents` | `map` | Required. Agent definitions |

### Agent Fields

| Field | Type | Description |
|-------|------|-------------|
| `intent` | `string` | Required. Task description for this agent |
| `agent` | `string` | Agent definition to use. Without it, an agent with the name of the node is used if there is one |
| `model` | `string` | Model override for this agent |
| `provider` | `string` | Provider override for this agent |
| `reasoning_effort` | `string` | Reasoning effort override for this agent (passthrough) |
| `tools` | `[]string` | The only tools this agent may use |
| `skills` | `[]string` | Skills to load in addition to those of the agent |
| `priority` | `string` | Share of `token_budget`: `high`, `normal`, `low` |
| `max_tokens` | `int` | Token limit for this agent |
| `timeout_ms` | `int` | Time limit in milliseconds |
| `depends_on` | `map` | Dependencies: `<upstream>: completed` |
| `candidates` | `[]string` | Agents to choose from; the one with the best record runs |
| `sla` | `object` | Expectations that are checked afterwards |

Unknown fields are an error, except names that start with `x-`. See [Compose](/guide/compose) for details.

### Running Compose Workflows

```bash
rnix compose up          # Run the workflow
rnix compose up --json   # Run with JSON output
rnix compose down        # Stop all compose processes
rnix compose resume --node <name>  # Resume a failed DAG node
```

---

## Agent Manifest — agent.yaml

Each agent is defined by an `agent.yaml` file and an `instructions.md` file (both required) in `agents/<name>/` (global: `~/.config/rnix/agents/`, project: `.rnix/agents/`).

```yaml
name: code-analyst
description: "Code quality analysis agent"
models:
  provider: deepseek
  preferred: deepseek-flash
  fallback: deepseek-v4-pro
max_steps: 20
max_tokens: 50000
skills:
  - code-analysis
  - security-scan
mcp:
  - github              # a server defined in mcp.yaml
```

### Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | `string` | Yes | Unique agent identifier |
| `description` | `string` | No | Human-readable description |
| `models` | `object` | No | LLM model preferences |
| `models.provider` | `string` | No | LLM provider name |
| `models.preferred` | `string` | No | Preferred model name |
| `models.fallback` | `string` | No | Fallback model name, used when a request to the primary model fails |
| `models.fallback_provider` | `string` | No | Provider of the fallback model; empty = same provider |
| `models.reasoning_effort` | `string` | No | Agent-level reasoning effort default (passthrough, no validation/case-mapping); empty = defer to provider snapshot |
| `context_budget` | `int` | No | Maximum input tokens in a single LLM call. When a step that still needs tools exceeds it, the context is compacted once; if that is not enough, the process suspends itself with exit code 3 (`context_full`) and can be resumed. Not applied to CLI providers. `0` = auto-derive from `context_window × 0.9`; explicitly set values are clamped to `min(budget, context_window)`. |
| `ctx_size` | `int` | No | Optional cap on the number of messages in context. Unset or `0` = no cap. Not kept across resume |
| `compact_timeout` | `string` | No | Timeout for context compaction, e.g. `"3m"`. Unset = derived from the provider's `timeout_sec` × 4 (minimum 30s). Cannot disable compaction |
| `loop_threshold` | `int` | No | Repeated identical (action, input, result) steps before a loop warning; suspension at 2×. Default `30`; negative disables this track |
| `coarse_loop_threshold` | `int` | No | Repeated (action, tool, result) steps ignoring input before a warning; suspension at 2×. Default `60`; negative disables this track |
| `max_steps` | `int` | No | Maximum reasoning steps. `0` = no limit. |
| `max_tokens` | `int` | No | Maximum total tokens (0 = unlimited) |
| `max_cost` | `float64` | No | Per-process cost budget in USD (0 = unlimited) |
| `step_timeout` | `string` | No | Per-step timeout as a duration string, e.g. `"10m"` (default `"5m"`; `"0"` = disabled) |
| `skills` | `[]string` | No | Referenced skill names |
| `deferred_skills` | `[]string` | No | Skills of which only name and description are loaded; the agent loads the body when it needs it |
| `tools` | `[]string` | No | Agent-level tool declaration, unioned with skill allowed-tools |
| `planning` | `bool` | No | Enable the planning capability (default `true` when unset) |
| `project_doc` | `bool` | No | Inject the project-root `AGENTS.md` into the system prompt (default `true`; set `false` to disable) |
| `language` | `string` | No | Preferred response language (e.g. `Chinese`, `English`); empty = no preference |
| `mcp` | `[]string` | No | Names of the MCP servers to mount, as defined in `mcp.yaml` |

### MCP Servers

`mcp` lists names; the servers themselves are defined in `mcp.yaml` (global or project). A name that is not defined there makes the agent fail to load.

```yaml
# ~/.config/rnix/mcp.yaml or .rnix/mcp.yaml
servers:
  github:
    command: npx
    args: ["-y", "@modelcontextprotocol/server-github"]
    env:
      GITHUB_PERSONAL_ACCESS_TOKEN: "${GITHUB_TOKEN}"
```

See [MCP Integration](/guide/mcp-integration#mcp-yaml-fields) for all fields.

---

## Skill Definition — SKILL.md

Skills are defined as `SKILL.md` files following the [agentskills.io](https://agentskills.io/) standard. Storage uses a four-path model (project/user × native/agents namespace):

| Path | Scope | Namespace | Priority |
|------|-------|-----------|----------|
| `<project>/.rnix/skills/` | project | native | 1 (highest) |
| `<project>/.agents/skills/` | project | agents | 2 |
| `~/.config/rnix/skills/` | user | native | 3 |
| `~/.agents/skills/` | user | agents | 4 (lowest) |

See [Skill Packages](/guide/skill-packages) for the full multi-scope management model.

```markdown
---
name: code-analysis
description: >
  Analyze code quality, identify bugs, performance issues
  and security vulnerabilities.
allowed-tools: Read Grep Bash WebSearch
metadata:
  author: rnix
  version: "1.0"
  tags: "code, quality"
---

# Code Analysis

## When to Use
...

## Workflow
1. Read the source files
2. Run the analysis tools
3. Generate report
```

### Frontmatter Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | `string` | Yes | Unique skill identifier |
| `description` | `string` | Yes | Short description (~100 tokens). A skill without it is skipped |
| `allowed-tools` | `string` or list | No | Tool names or device paths, separated by spaces |
| `metadata` | `map` | No | Arbitrary key-value pairs |
| `search_hint` | `string` | No | Keywords that help an agent find the skill |

### allowed-tools and Security

An agent may use the tools its skills list in `allowed-tools`, plus those in the `tools` field of its `agent.yaml`. An entry is a tool name, or a device path that stands for all tools of the device:

| Device | Tools |
|--------|-------|
| `/dev/fs` | `Read`, `Write`, `Edit`, `Glob`, `Grep` |
| `/dev/shell` | `Bash` |
| `/dev/web` | `WebSearch`, `WebFetch` |
| `/dev/lsp` | `LSP` |
| `/dev/tty` | `AskUserQuestion` |
| `/dev/tasks` | `TaskCreate`, `TaskGet`, `TaskList`, `TaskUpdate` |
| `/dev/cron` | `CronCreate`, `CronDelete`, `CronList` |

- With several skills, the lists are **unioned**.
- If neither the agent nor its skills declare any tools, there is **no restriction**. If tools are declared but none is recognized, the spawn fails.
- A child process never gets more tools than its parent.
- MCP servers listed in `agent.yaml` are allowed automatically.
- CLI providers (`claude-cli`, `codex-cli`, …) run their own tools, so these restrictions do not apply to them. Use their [permission mode](/guide/llm-providers#permission-mode) or [sandbox mode](/guide/llm-providers#codex-sandbox-mode).

---

## Environment Variables

| Variable | Description |
|----------|-------------|
| `RNIX_ENV` | Select environment for `.env` file loading (default: `development`) |
| `RNIX_ASCII` | Set to `1` to force ASCII mode (disable Unicode glyphs) |
| `RNIX_FEATURE_PROFILE` | Feature profile override: `baseline`, `core`, `adaptive`, `full`, `custom` |
| `RNIX_DATA_DIR` | Override the data directory (default: `~/.local/share/rnix`) |
| `RNIX_SERVE_TOKEN` | API key that clients of `rnix serve` must send |
| `XDG_CONFIG_HOME` | Override global config directory (default: `~/.config`) |
| `XDG_DATA_HOME` | Parent of the data directory if `RNIX_DATA_DIR` is not set |
| `XDG_RUNTIME_DIR` | Used to determine socket path |
| `TAVILY_API_KEY` | Tavily search API key (auto-detected for `/dev/web`) |
| `EXA_API_KEY` | Exa search API key (auto-detected for `/dev/web`) |
| `RNIX_SEARCH_URL` | SearXNG instance URL (auto-detected for `/dev/web`) |
| `HTTPS_PROXY`, `HTTP_PROXY`, `NO_PROXY` | Proxy for `WebSearch` and `WebFetch` |

## Socket Path

The daemon socket location follows this priority:

1. `$XDG_RUNTIME_DIR/rnix/rnix.sock` (e.g., `/run/user/1000/rnix/rnix.sock`)
2. `/tmp/rnix-{uid}/rnix.sock` (fallback)

Directory permissions: `0700` (current user only).

---

## Related Documentation

- [Quick Start](/guide/quick-start) — Installation and first run
- [LLM Providers](/guide/llm-providers) — Provider details and serve gateway
- [Web Search](/guide/web-search) — Search backend configuration
- [Skill Packages](/guide/skill-packages) — Multi-scope skill management
- [Process Resume](/guide/process-resume) — GC configuration and process recovery
- [MCP Integration](/guide/mcp-integration) — MCP server configuration
- [Intelligence Emergence](/guide/emergence) — Emergent architecture and feature profile mapping
- [Core Concepts](/guide/concepts) — Process, VFS, Agent/Skill model
- [Reference Manual](/reference/) — Complete API and CLI reference
