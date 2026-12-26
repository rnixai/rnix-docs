# Skill Packages

Install, search, update, and manage Skills from the community registry. Rnix follows the [agentskills.io](https://agentskills.io/) four-path model for cross-tool skill interoperability.

---

## Directory Layout & Priority

Rnix uses a **dual-scope × dual-namespace** four-path model per the agentskills.io specification:

| Path | Scope | Namespace | Purpose | Priority | Install Trigger |
|------|-------|-----------|---------|----------|----------------|
| `<projectDir>/.rnix/skills/` | project | native | Project-local Rnix skills | 1 (highest) | `skill install <name>` (in `.rnix/` project, no flag) |
| `<projectDir>/.agents/skills/` | project | agents | Project-local cross-tool shared skills | 2 | `skill install <name> --shared` (in `.rnix/` project) |
| `~/.config/rnix/skills/` | user | native | User-global Rnix skills | 3 | `skill install <name> -g`; or no project + no flag |
| `~/.agents/skills/` | user | agents | User-global cross-tool shared skills | 4 (lowest) | `skill install <name> -g --shared` |

> The skills shipped with Rnix (`code-analysis`, `decompose`, `using-rnix`) are placed in `~/.config/rnix/skills/` by `rnix init`. After an upgrade the daemon updates them at startup, except those you have changed.

### Priority Rules

- **Cross-scope**: `project > user`: a project skill with the same name **completely replaces** the user skill. No field-level merging.
- **Same-scope**: `native > agents` — Rnix-native path (`~/.config/rnix/skills/`) takes precedence over cross-tool agents path (`~/.agents/skills/`).
- **Shadow replace**: The winning copy fully replaces the shadowed copy. The shadowed copy is **not** shown in `skill list`; it appears only as a stderr warning.

### Project Directory

`<projectDir>` is the nearest directory that contains `.rnix/`, searching upwards from the current directory. In a monorepo you can therefore work in a subdirectory and still use the skills at the root:

```
~/monorepo/
  .rnix/skills/
    code-analysis/SKILL.md
  packages/
    my-pkg/         ← rnix skill list run here finds code-analysis
```

The search stops at your home directory. If a subdirectory has its own `.rnix/`, that one is the project and the root's skills are not used. Directories that do not exist are skipped.

---

## CLI Commands

The skill subcommand family: `install`, `update`, `list`, `search`. The first three work on the four directories above; `search` only queries the remote registry.

### skill install

`rnix skill install <name> [name...]` fetches from the community registry (default `https://registry.rnix.ai`) and extracts to a directory that depends on the flags:

| Condition | Target Path | Scope · Namespace |
|-----------|-------------|-------------------|
| In `.rnix/` project, no flag | `<projectDir>/.rnix/skills/<name>/` | project · native |
| Not in `.rnix/` project, no flag | `~/.config/rnix/skills/<name>/` | user · native |
| `-g` / `--global` (any cwd) | `~/.config/rnix/skills/<name>/` | user · native |
| In `.rnix/` project, `--shared` | `<projectDir>/.agents/skills/<name>/` | project · agents |
| Not in `.rnix/` project, `--shared` | `~/.agents/skills/<name>/` | user · agents |
| `-g --shared` (any cwd) | `~/.agents/skills/<name>/` | user · agents |

The two flags are orthogonal: `-g` switches scope (project ↔ user), `--shared` switches namespace (native ↔ agents). Multiple skills go to the **same** directory:

```bash
rnix skill install code-analysis                     # project/native or user/native
rnix skill install code-analysis -g                  # force user/native
rnix skill install code-analysis --shared            # agents namespace
rnix skill install code-analysis pr-reviewer --force # overwrite existing
rnix skill install code-analysis --json              # JSON output
```

The package is unpacked and checked in a temporary directory first, so a broken package never replaces a working skill. A skill that is already installed is left alone unless you pass `--force`; files you added to its directory are kept.

### skill update

`rnix skill update [name...]` upgrades installed community skills. Update writes back to the **same scope** where the skill was found:

```bash
rnix skill update code-analysis              # single skill (writes to origin scope)
rnix skill update code-analysis pr-reviewer  # multiple skills
rnix skill update                            # all community skills across all scopes
rnix skill update code-analysis --json       # JSON output
```

- `rnix skill update foo` updates the copy that wins in the priority order, in place.
- When the registry has an older version than the installed one, the installed one is kept.
- `rnix skill update` (no args) traverses **all** scopes, updating each community skill in place.
- Skills that did not come from the registry are not part of the bulk update.

### skill list

`rnix skill list` shows the deduplicated view across all four paths. Output is a 6-column table:

| Column | Source | Description |
|--------|--------|-------------|
| `NAME` | SKILL.md frontmatter `name` | Skill identifier |
| `VERSION` | `.registry.yaml` | Installed version, for registry skills |
| `SOURCE` | `local` / `community` | `community` = installed from the registry; `local` = everything else: the skills that come with rnix and those you wrote yourself |
| `SCOPE` | `project` / `user` | Scope of the winning copy |
| `NAMESPACE` | `native` / `agents` | Namespace of the winning copy |
| `DESCRIPTION` | SKILL.md frontmatter `description` | Truncated to 40 chars |

```bash
rnix skill list           # all scopes
rnix skill list -p        # project scope only (.rnix/skills + .agents/skills)
rnix skill list -g        # user scope only (~/.config/rnix/skills + ~/.agents/skills)
rnix skill list --json    # JSON output (includes diagnostics node)
rnix skill list --quiet   # names only, one per line (for shell piping)
```

`-g` and `-p` are mutually exclusive. Shadowed copies do **not** appear in the table — each name shows only its winning copy.

When there are no skills at all, the scanned directories are listed:

```text
[skill] No skills found. Scanned paths:
[skill]   - /home/user/project/.rnix/skills (not-found)
[skill]   - /home/user/project/.agents/skills (existed-but-empty)
[skill]   - /home/user/.config/rnix/skills (existed-but-empty)
[skill]   - /home/user/.agents/skills (not-found)
[skill] Tip: skill search <keyword> to discover more skills.
```

### skill search

`rnix skill search [keyword]` queries the remote community registry only:

```bash
rnix skill search code           # search keyword "code"
rnix skill search                # browse all available skills
rnix skill search code --json    # JSON output
```

---

## Conflict Resolution & Shadow Warnings

When the same skill name exists in multiple paths, shadow resolution applies:

### Resolution Order

`project/native > project/agents > user/native > user/agents`

A winning copy **completely replaces** shadowed copies — no field merging. The shadowed copy is not shown in `skill list`; instead, a warning is emitted to stderr:

```text
[skill] warning: shadowed skill "code-analysis": winner=/home/user/project/.rnix/skills/code-analysis (project/native); shadowed=/home/user/.config/rnix/skills/code-analysis (user/native)
```

### Multiple Shadow

If a name exists in 3 or 4 paths, each shadow event gets its **own warning line** — not merged. This ensures users can identify each shadowed source individually.

JSON mode places shadow warnings in `diagnostics.warnings[]`:

```json
{
  "skill_name": "code-analysis",
  "winning_path": "/home/user/project/.rnix/skills/code-analysis",
  "winning_scope": "project",
  "winning_ns": "native",
  "shadowed_path": "/home/user/.config/rnix/skills/code-analysis",
  "shadowed_scope": "user",
  "shadowed_ns": "native"
}
```

---

## Lenient Validation

Rnix loads SKILL.md with lenient validation per the agentskills.io spec. Two tiers of tolerance:

| Condition | Behavior | Diagnostic Channel |
|-----------|----------|-------------------|
| `name` mismatch with parent directory | **Warn but load** — cosmetic, content is usable | `diagnostics.lenient[]` |
| `name` exceeds 64 chars | **Warn but load** | `diagnostics.lenient[]` |
| `name` missing or empty | **Skip** — cannot identify skill | `diagnostics.skipped[]` |
| `description` missing or empty | **Skip** — the description is needed to pick the skill | `diagnostics.skipped[]` |
| YAML frontmatter unparseable | **Skip** — no metadata available | `diagnostics.skipped[]` |

**Warn-but-load**: skill appears in `skill list` and can be loaded by agents; the warning appears on stderr or in the JSON output.
**Skip**: skill is completely hidden — not in list, not loadable by agents.

---

## Trust Check

Project-scope skills (`.rnix/skills/` + `.agents/skills/`) come from the repository — a malicious repo could inject agent instructions via SKILL.md. The `rnix skill` commands therefore print a warning. It is **warn-only**, and starting an agent does not check it:

| Scenario | Behavior |
|----------|----------|
| `<projectDir>/.rnix/state/trusted` exists (regular file) | No trust warning; project skills load normally |
| Trust marker absent | Trust warning on stderr (list/install/update); **skills still load** (warn-only, not blocking) |
| CWD not in a `.rnix/` project (user scope only) | No trust check (user scope is always trusted) |

The trust marker is a regular file at `<projectDir>/.rnix/state/trusted`. **Symlinks are rejected**.

### Trust Warning Format

```
[skill] warning: untrusted project "/home/user/project": 2 skill root(s) will load — untrusted repo can inject agent instructions. Policy: warn-only (not blocking). To dismiss this warning, run: touch /home/user/project/.rnix/state/trusted (a future 'rnix trust <dir>' command is planned)
```

### Dismiss Options

- **Ad-hoc**: `touch <projectDir>/.rnix/state/trusted` — suppress warning locally
- **Commit to git**: add `.rnix/state/trusted` to the repo so all cloners are trusted
- **Per-developer opt-in**: add `.rnix/state/trusted` to `.gitignore` so each developer must `touch` it themselves

### Projects Without .rnix/

The marker always lives in `.rnix/state/`. In a repository that only has `.agents/skills/`, create that directory first: `mkdir -p .rnix/state && touch .rnix/state/trusted`.

---

## Cross-Tool Compatibility (agentskills.io)

Skills in the `agents` namespace (`.agents/skills/` or `~/.agents/skills/`) follow the [agentskills.io](https://agentskills.io/) standard and can be read by other tools that use the same directory, such as Cursor and OpenCode. A skill installed with `rnix skill install --shared` is therefore visible to them too — one install, multiple clients.

---

## Creating Custom Skills

Create skills locally without publishing to the registry:

```bash
mkdir -p .rnix/skills/my-custom-skill

cat > .rnix/skills/my-custom-skill/SKILL.md << 'EOF'
---
name: my-custom-skill
description: "My custom analysis workflow"
allowed-tools: Read Glob Grep Bash
metadata:
  version: "0.1.0"
---

# My Custom Skill

## When to Use
When you need to perform custom analysis on Go source files.

## Workflow
1. Find and read the target files with Glob, Grep and Read
2. Run go vet with Bash
3. Compile findings into a report
EOF
```

The skill appears in `rnix skill list` with an empty `VERSION`, and agents can use it right away.

---

## Skill Loading During Spawn

When an agent is spawned, skills are loaded through the four-path resolution:

1. The `skills` list is read from `agent.yaml`. The default agent has none and picks skills that match the intent instead
2. Each name is looked up in the four directories, in priority order; a name that cannot be found makes the spawn fail
3. The `allowed-tools` of all listed skills, plus the agent's own `tools`, become the tools the process may use. Skills the default agent picked do not restrict it
4. The skill bodies are added to the system prompt, followed by any matching `synergy` instructions

See [Agents & Skills](/guide/agents-and-skills#allowed-tools-permission-model) for the permission rules.

---

## Related Documentation

- [Agents & Skills](/guide/agents-and-skills) — Agent and SKILL.md definition format
- [Configuration](/guide/configuration) — Skill directory paths and config
- [Core Concepts](/guide/concepts) — Progressive loading strategy
- [Web Search](/guide/web-search) — `/dev/web` device for web-capable skills
