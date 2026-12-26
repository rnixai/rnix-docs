## 3. Agent and Skill Manifests

### 3.1 agent.yaml Field Descriptions

An agent is a directory `agents/<name>/` with two files, `agent.yaml` and `instructions.md`. Both are required. `agent.yaml` has these fields:

| Field | Type | Required | Description |
|------|------|---------|------|
| `name` | `string` | Required | Agent name (unique identifier) |
| `description` | `string` | Optional | Agent description |
| `models` | `AgentModels` | Optional | LLM model preferences (see [3.2](#_3-2-agentmodels-sub-structure)) |
| `skills` | `[]string` | Optional | Skills to load at spawn. A skill that cannot be found makes loading fail |
| `deferred_skills` | `[]string` | Optional | Skills that are only announced at spawn; the agent finds them with `ToolSearch` and loads them with `Skill` |
| `tools` | `[]string` | Optional | Tools the agent may use, unioned with the `allowed-tools` of its skills |
| `mcp` | `[]string` | Optional | Names of MCP servers defined in `mcp.yaml` |
| `planning` | `bool` | Optional | Enable the planning capability (unset = `true`) |
| `max_steps` | `int` | Optional | Max reasoning steps (`0` = no limit, the default) |
| `max_tokens` | `int64` | Optional | Per-process token budget (`0` = unlimited) |
| `max_cost` | `float64` | Optional | Per-process cost budget in USD (`0` = unlimited) |
| `context_budget` | `int` | Optional | Token limit for the prompt of one step; unset = 90% of the model's `context_window`. Beyond it the context is compacted once, then the process is suspended. Not applied to CLI providers |
| `ctx_size` | `int` | Optional | Cap on the number of context messages (`0` = no cap, the default) |
| `compact_timeout` | `string` | Optional | Compaction timeout (e.g. `"3m"`); unset = provider `timeout_sec` × 4, minimum 30s |
| `loop_threshold` | `int` | Optional | Fine-grained loop-detection threshold (default `30`, suspension at 2×; negative = disabled) |
| `coarse_loop_threshold` | `int` | Optional | Coarse loop-detection threshold (default `60`, suspension at 2×; negative = disabled) |
| `step_timeout` | `string` | Optional | Per-step heartbeat timeout (e.g. `"10m"`; default `"5m"`; `"0"` = disabled) |
| `language` | `string` | Optional | Preferred response language (e.g. `Chinese`, `English`) |
| `project_doc` | `bool` | Optional | Inject the project-root `AGENTS.md` into the system prompt (unset = enabled) |

### 3.2 AgentModels Sub-structure

| Field | Type | Description |
|------|------|------|
| `provider` | `string` | LLM provider — a provider name defined in `providers.yaml` |
| `preferred` | `string` | Preferred model (e.g., `deepseek-flash`) |
| `fallback` | `string` | Fallback model (e.g., `deepseek-v4-pro`) |
| `fallback_provider` | `string` | Provider of the fallback model; empty = same provider |
| `reasoning_effort` | `string` | Default reasoning effort of the agent; passed through verbatim (empty = the provider's setting) |

**Model Selection Priority:** CLI `--model` flag > Agent manifest `preferred` > the provider's default model

**Provider Selection Priority:** CLI `--provider` flag > Agent manifest `models.provider` > `default_provider` in `providers.yaml`

If there is no `providers.yaml`, the built-in configuration is used, with `deepseek` as the default provider.

### 3.3 instructions.md Format

A plain Markdown file containing the Agent's role definition. The content becomes part of the LLM system prompt.

**Order in the system prompt:** the agent's `instructions.md`, then the body of each skill, then the instructions of matching `synergy` entries. Each skill body is preceded by the line `Base directory for this skill: <dir>`, so that a skill can refer to files next to its `SKILL.md`.

### 3.4 Agent Loading Process

Agents are looked up in `.rnix/agents/` of the project and in `~/.config/rnix/agents/`.

1. **Read agent.yaml** — if both directories have the agent, the project file is merged over the global one, field by field
2. **Read instructions.md** — the project file if there is one, otherwise the global one
3. **Validate** — `name` must be non-empty
4. **Load the skills** — a skill in `skills` or `deferred_skills` that does not exist is an error
5. **Resolve the MCP servers** — a name in `mcp` that `mcp.yaml` does not define is an error

An unknown agent gives `agent directory not found: <name> (searched [...])`. A missing skill gives:

```
failed to load skill "x" referenced by agent "y": skill "x" not found (searched [...])
```

### 3.5 SKILL.md Format

SKILL.md follows the Agent Skills industry standard format: YAML frontmatter + Markdown body.

```markdown
---
name: skill-name
description: >
  What the skill does and when to use it
allowed-tools: Read Glob Grep
metadata:
  key: value
---

# Markdown Body (Procedural Knowledge)

Operation guides, workflow descriptions, etc.
```

**Parsing Rules:**

1. File must start with `---`
2. Content between the two `---` markers is the YAML frontmatter
3. Content after the second `---` is the Markdown body
4. Not starting with `---` -> error `"SKILL.md must start with ---"`
5. Missing closing `---` -> error `"SKILL.md missing closing ---"`

A skill is looked up by its directory name. See [Skill Packages](/guide/skill-packages) for the directories and their priority.

### 3.6 SkillManifest Fields

| YAML Key | Type | Required | Description |
|---------|------|---------|------|
| `name` | `string` | Required | Skill name; keep it equal to the directory name |
| `description` | `string` | Required | Skill description. The default agent picks skills by the words in `name` and `description` |
| `allowed-tools` | `string` or list | Optional | Tool names, separated by spaces or commas, or a YAML list |
| `metadata` | `map` | Optional | Arbitrary key-value pairs; not used by Rnix |
| `synergy` | list | Optional | Entries of `with` (another skill) and `instruction`; the instruction is added to the system prompt when both skills are loaded |
| `search_hint` | `string` | Optional | Extra keywords for `ToolSearch` |

**How `allowed-tools` is applied:**

- The names are those of the tools: `Read`, `Write`, `Edit`, `Glob`, `Grep`, `Bash`, `WebFetch`, `WebSearch` and so on.
- A device path stands for all tools of the device: `/dev/fs` means `Read Write Edit Glob Grep`.
- The process may use the union of what its skills and the agent's `tools` declare. If nothing is declared, it is not restricted.
- Unknown names are ignored. If tools are declared but none is recognized, the spawn fails:

```
agent "x" declares allowed tools [...] but none is a known tool name (use names such as Read, Bash; patterns like Bash(git:*) are not supported)
```

- Skills that the default agent picks by itself do not restrict its tools.

### 3.7 Progressive Loading Strategy

| Phase | Loaded Content | Use Case |
|------|---------|------|
| Discovery | YAML frontmatter only | Listing skills, picking skills for an intent, `deferred_skills` |
| Activation | frontmatter + Markdown body | Skills in `skills`, and those loaded with the `Skill` tool |

### 3.8 Complete Example

**agent.yaml Example (`agents/my-analyst/agent.yaml`):**

```yaml
name: my-analyst
description: "Analyzes code quality and suggests improvements"
models:
  provider: deepseek
  preferred: deepseek-flash
  fallback: deepseek-v4-pro
skills:
  - code-analysis
```

The skill `code-analysis` ships with Rnix. Its file starts like this:

```markdown
---
name: code-analysis
description: >
  Analyze code quality, identify bugs, performance issues and security
  vulnerabilities. Use when the user wants to review code files or
  find problems in source code.
allowed-tools: Read Write Edit Glob Grep Bash
metadata:
  author: rnix
  version: "1.0"
---
```

---
