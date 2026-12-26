# Agents & Skills

Agents define "who I am" (identity, model preferences). Skills define "how to do X" (procedural knowledge, tool permissions). This separation enables reusable, composable agent capabilities.

---

## Agent Definition

Each agent lives in `agents/<name>/` (global: `~/.config/rnix/agents/`, project: `.rnix/agents/`) with two files:

```
agents/code-analyst/
├── agent.yaml        # Identity, model preferences, skill references
└── instructions.md   # Role definition (system prompt)
```

### agent.yaml

```yaml
name: security-reviewer
description: "Reviews source code for security problems"
models:
  provider: deepseek        # a provider name from providers.yaml
  preferred: deepseek-flash
  fallback: deepseek-v4-pro
skills:
  - code-analysis           # must exist in one of the skill directories
mcp:
  - github                  # a server defined in mcp.yaml
max_steps: 50
```

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Unique identifier (required) |
| `description` | string | Human-readable description |
| `models.provider` | string | LLM provider name; empty = the default provider |
| `models.preferred` | string | Preferred model; empty = the provider's default model |
| `models.fallback` | string | Model to use when the preferred one fails |
| `models.fallback_provider` | string | Provider of the fallback model; empty = the same provider |
| `models.reasoning_effort` | string | Reasoning effort, passed to the provider unchanged |
| `skills` | []string | Skills to load; a skill that cannot be found makes loading fail |
| `tools` | []string | Additional tools the agent may use, on top of its skills' `allowed-tools` |
| `mcp` | []string | Names of MCP servers defined in `mcp.yaml` |
| `context_budget` | int | Token limit for the prompt of a single step; empty = 90% of the model's context window |
| `max_steps` | int | Maximum reasoning steps (0 = no limit) |
| `max_tokens` / `max_cost` | int / float | Token and cost (USD) budget of the whole process (0 = no limit) |
| `planning` | bool | Planning capability: `true` (default) or `false` |
| `project_doc` | bool | Inject the project's `AGENTS.md` into the system prompt: `true` (default) or `false` |

The [reference](/reference/agents-skills) lists every field.

A project agent with the same name as a global one is merged over it field by field, so `.rnix/agents/<name>/agent.yaml` only needs the fields you want to change.

The built-in agents are `code-analyst`, `orchestrator`, `playwright-demo` and `stem`, the default used when you give no `--agent`.

### instructions.md

Plain Markdown file with the agent's role definition, injected as part of the LLM system prompt. It is required: an agent directory without it does not load.

### AGENTS.md Injection

At spawn, Rnix also reads `AGENTS.md` from the project root and adds it to the system prompt, **after the agent's instructions and before the memory section**. This follows the cross-tool AGENTS.md convention.

- **Only `AGENTS.md`** is recognized — it never falls back to reading `CLAUDE.md`.
- **64 KiB cap** — larger files are truncated, with a marker at the end.
- **Read once at spawn** — later changes to the file do not affect a running process, which keeps the provider's prompt cache valid.
- **Opt-out** — set `project_doc: false` in `agent.yaml` (enabled by default).
- **Optional** — without an `AGENTS.md`, or when it cannot be read, the section is left out and the spawn goes on.

The injected body is visible in `process-meta.json` under `system_prompt` as a `# Project Instructions (AGENTS.md)` block. See [docs/agents-md-injection.md](https://github.com/rnixai/rnix/blob/main/docs/agents-md-injection.md) for the details.

---

## Skill Definition

Skills follow the [agentskills.io](https://agentskills.io/) standard — YAML frontmatter + Markdown body in `SKILL.md`. Rnix looks for a skill in four places (project/user × native/agents):

| Priority | Path | Scope | Namespace |
|----------|------|-------|-----------|
| 1 (highest) | `<project>/.rnix/skills/<name>/SKILL.md` | project | native |
| 2 | `<project>/.agents/skills/<name>/SKILL.md` | project | agents |
| 3 | `~/.config/rnix/skills/<name>/SKILL.md` | user | native |
| 4 (lowest) | `~/.agents/skills/<name>/SKILL.md` | user | agents |

Resolution rules: `project > user` (cross-scope), `native > agents` (same-scope). The winning copy **completely replaces** all shadowed copies — no field merging. The `rnix skill` commands print a warning about shadowed copies on stderr; they do not appear in `skill list`.

`<project>` is the nearest directory with a `.rnix/` directory, searching upwards from where you run the command. A skill is found by its **directory name**, so keep it equal to `name`.

### SKILL.md Format

```markdown
---
name: code-analysis
description: >
  Analyze code quality, identify bugs, performance issues
  and security vulnerabilities.
allowed-tools: Read Write Edit Glob Grep Bash
metadata:
  author: rnix
  version: "1.0"
synergy:
  - with: security-scan      # another skill, by name
    instruction: |
      When combined with security-scan, correlate code quality
      issues with security implications.
---

# Code Analysis

## When to Use
Use this skill when asked to review, analyze, or audit code.

## Workflow
1. Read source files with Read / Glob / Grep
2. Run analysis tools with Bash
3. Generate structured report
```

| Frontmatter Field | Type | Description |
|-------------------|------|-------------|
| `name` | string | Unique identifier (required) |
| `description` | string | What the skill does and when to use it (required). The default agent picks skills by the words in `name` and `description` |
| `allowed-tools` | string or list | Tool names, separated by spaces or commas, or a YAML list (e.g. `Read Write Bash`) |
| `metadata` | map | Arbitrary key-value pairs; Rnix does not use them |
| `synergy` | list | Entries of `with` (another skill) and `instruction`; the instruction is added to the system prompt when both skills are loaded |
| `search_hint` | string | Extra keywords for `ToolSearch` |

### allowed-tools (Permission Model)

`allowed-tools` lists tool names such as `Read`, `Write`, `Edit`, `Glob`, `Grep`, `Bash`, `WebFetch` and `WebSearch`. An agent can only use the tools listed by its skills and by its own `tools` field, and each tool is granted separately: `Read` does not authorize `Write`.

```
Agent loads: [skill-a, skill-b]
  skill-a: Read Grep Bash
  skill-b: Read
  → allowed tools = [Bash, Grep, Read]  (union)
```

- If neither the skills nor `tools` declare anything, the agent is not restricted.
- Unknown names are ignored. If tools are declared but **none** of them is recognized, the spawn fails. Patterns such as `Bash(git:*)` are not supported.
- A child process never gets more than its parent has. `--tools` and the `tools` field of a Compose node narrow the set further.
- Skills that the default agent picks by itself only add instructions; they do not restrict its tools. Loading a skill with the `Skill` tool does: an unrestricted process is then limited to the tools that skill declares.
- CLI providers (`claude`, `cursor`, …) run their own tools and are not bound by this list.

::: tip Device paths
The device-path form (`/dev/fs /dev/shell`) is still accepted: a path stands for all tools of that device, so `/dev/fs` means `Read Write Edit Glob Grep`. Use tool names in new skills.
:::

---

## Four-Layer Capability Model

```
┌──────────────────────────────────────┐
│      Process (Runtime Instance)      │
│  PID, State, FDTable, DebugChan      │
├──────────────────────────────────────┤
│         Agent (Who I Am)             │
│  name, models, context_budget        │
│  instructions.md → System prompt     │
├──────────────────────────────────────┤
│     Skill A          Skill B         │
│  allowed-tools:    allowed-tools:    │
│  Read Grep         Read              │
│  Bash              Write             │
├──────────────────────────────────────┤
│      VFS Device Layer                │
│  /dev/fs  /dev/shell  /dev/llm/...   │
│  /mnt/mcp/*  /proc/*                 │
└──────────────────────────────────────┘
```

### Progressive Loading

A skill's full text only takes up context once it is needed:

| Phase | What's Loaded |
|-------|---------------|
| Discovery | Name, description and tool names |
| Activation | The whole Markdown body, added to the system prompt |

Skills listed under `skills` are activated at spawn. Skills listed under `deferred_skills` are only announced; the agent finds them with `ToolSearch` and loads them with the `Skill` tool while it runs.

---

## Skill Package Management

Install, search, update, and list Skills from the community registry with multi-scope support:

```bash
# Install: the flags decide where the skill goes
$ rnix skill install code-analysis          # project/native (in .rnix/ project)
$ rnix skill install code-analysis -g       # user/native (~/.config/rnix/skills/)
$ rnix skill install code-analysis --shared # agents namespace (.agents/skills/)

# List: deduplicated view across four paths
$ rnix skill list              # all scopes (6-column table)
$ rnix skill list -p           # project scope only
$ rnix skill list -g           # user scope only
$ rnix skill list --json       # JSON with diagnostics node
$ rnix skill list --quiet      # names only, one per line

# Update: writes back to origin scope
$ rnix skill update code-analysis    # single skill (origin scope)
$ rnix skill update                  # all community skills across all scopes

# Search: remote registry only
$ rnix skill search "security"       # search by keyword
```

Key behaviors:
- `-g` and `-p` are **mutually exclusive** on `skill list`
- Update preserves the skill's origin scope (does not migrate across scopes)
- Shadowed skills appear only as stderr warnings, never in `skill list`
- Bulk `skill update` only covers skills installed from the registry
- `skill search` only queries the remote registry

See [Skill Packages](/guide/skill-packages) for the complete reference: directories, trust check, lenient validation, cross-tool compatibility, and JSON diagnostics.

---

## Related Documentation

- [Skill Packages](/guide/skill-packages) — Install/search/update
- [Token Economy](/guide/token-economy) — Reputation and synergy
- [Autonomous Agents](/guide/autonomous-agents) — Unified reasoning and stem cell
- [MCP Integration](/guide/mcp-integration) — MCP server configuration
- [Agents & Skills Reference](/reference/agents-skills) — Complete agent.yaml and SKILL.md field reference
