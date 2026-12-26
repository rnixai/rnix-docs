# Security & Self-Healing

Rnix limits what an agent can reach, watches agent behavior for anomalies, and can hand a failing task over to a similar agent.

---

## Tool and Device Limits

- A Skill's `allowed-tools` limit the tools and devices of the agents that use it. See [Agents & Skills](/guide/agents-and-skills).
- `rnix --tools` and the `tools` field in compose files narrow the tools of a single agent further.
- A child process never gets more than its parent: its limits are always intersected with the parent's.
- An MCP server mounted for one process cannot be used by another.

A refused call returns a `PERMISSION` error to the agent.

::: warning Scope
These limits, and the file, command and network rules below, apply to Rnix's own tools. CLI providers (`claude-cli`, `codex-cli`, `cursor-cli`, `qwen-cli`) run the tools of the external CLI, which follow that CLI's own permission settings.
:::

---

## File Access

| Rule | Applies to |
|------|------------|
| Credential stores such as `~/.ssh`, `~/.gnupg`, `~/.aws`, `~/.azure`, `~/.kube`, `~/.config/gcloud`, `~/.config/gh`, `~/.netrc` and `~/.git-credentials` cannot be read | `Read`, `Glob`, `Grep` |
| The global Rnix configuration cannot be read, except its `skills/` and `agents/` | `Read`, `Glob`, `Grep` |
| `/proc` of the host cannot be read | `Read`, `Glob`, `Grep` |
| Files can only be written inside the working directory; symbolic links are resolved first | `Write`, `Edit` |
| `.rnix/` (except compose files), `.git/hooks` and `.git/config` cannot be written | `Write`, `Edit` |

These rules cover the file tools only. Commands run with `Bash` have the permissions of the user who runs the daemon.

---

## Shell Commands

`Bash` refuses commands that would damage the machine by accident, such as deleting `/` or the home directory, formatting or overwriting a disk, shutting down, fork bombs, or piping a download into a shell.

This check guards against mistakes; it is not a security boundary. To restrict an agent, do not give it `Bash`.

---

## Network Access

`WebFetch` does not open local or private network addresses. The check uses the address that is actually connected to, so a public name that points to a private address is refused too. To allow private addresses, set this in the global `~/.config/rnix/config.yaml` and restart the daemon:

```yaml
web:
  allow_private_network: true
```

Link-local addresses stay blocked even then. A project's own configuration cannot change this setting.

---

## API Keys and Data

- Programs started by agents (`Bash` and MCP servers) do not receive the API keys that Rnix uses. If an MCP server needs a key, pass it explicitly with `${NAME}` in its `env`.
- A project's `providers.yaml` cannot send a key used by the global configuration to an address the global configuration does not use it for. Keys from the project's own `.env` files are not restricted.
- Process data is stored in files that only the current user can read (`0600`, directories `0700`).

---

## Spawn Safety

When an agent uses the `Agent` tool to create a child process, two rules keep the process tree safe:

**Limits are inherited.** A child's devices and tools are always a subset of its parent's, so an agent cannot start a helper to reach something it was denied.

**Depth is bounded.** Each `Agent` call goes one level deeper, up to `MaxSpawnDepth` (4). Beyond that the call is rejected:

```
spawn rejected: maximum spawn depth 4 reached (current depth 4). Child processes inherit your device restrictions and cannot gain new permissions by spawning deeper. Use complete to report your results with the devices you have
```

**Repeated failures stop the process.** A process ends after 3 consecutive tool errors of the same kind (8 for timeouts), or 6 errors accumulated across different kinds, so an agent that keeps failing does not run forever.

---

## Immune System Configuration

The immune system learns the normal behavior of each agent and reports processes that deviate from it. It is **enabled by default in warn-only mode**: anomalies are recorded, but processes keep running.

To suspend anomalous processes automatically, turn off `warn_only` in the global configuration and restart the daemon:

```yaml
# ~/.config/rnix/config.yaml
immune:
  enabled: true
  warn_only: false            # suspend on anomaly
  deviation_threshold: 3.0
  min_samples: 5
```

### Configuration Fields

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | `bool` | `true` | Enable or disable the immune system |
| `warn_only` | `bool` | `true` | Record anomalies without suspending processes |
| `deviation_threshold` | `float` | `3.0` | Number of standard deviations above the mean that counts as an anomaly |
| `min_samples` | `int` | `5` | Successful runs needed before detection begins (at least 2) |
| `reinforcement_threshold` | `int` | `5` | Interactions after which a collaboration path is marked as reinforced |
| `min_migration_similarity` | `float` | `0.3` | Minimum similarity for capability migration (0–1) |
| `threat_ttl_days` | `int` | `30` | Threat signatures older than this are dropped at startup; `0` = never expire |
| `max_threats` | `int` | `500` | Maximum stored threat signatures per project (newest kept); `0` = no cap |

### Operating Modes

| Mode | `enabled` | `warn_only` | Behavior |
|------|-----------|-------------|----------|
| **Observation** (default) | `true` | `true` | Monitor, record anomalies and threat signatures; never suspend |
| **Enforce** | `true` | `false` | Also suspend the anomalous process and its descendants (SIGPAUSE) |
| **Disabled** | `false` | — | No monitoring |

The immune system is part of the `full` [feature profile](/guide/configuration#feature-profiles), which is the default. The `baseline`, `core` and `adaptive` profiles turn it off.

---

## Immune Daemon

### Behavior Baseline

For each agent template, and separately for each project, the system builds a profile from earlier successful runs:

| Metric | Use |
|--------|-----|
| Calls per run for each syscall (mean, standard deviation, maximum) | Anomaly detection |
| Token rate and duration | Shown in `rnix immune status` |

Only calls made by the process itself are counted, such as `Open`, `Write` and `Spawn`. Failed runs are not included. Processes started without an agent are not profiled.

### Anomaly Detection

While a process runs, its call counts are compared with the profile. An alert requires all three conditions:

- the count is above `mean + 3σ` (`deviation_threshold`)
- the count is above 5
- the count is more than 1.5× the largest value seen in the baseline

After an alert, the same syscall is reported again only when its count has doubled.

### Threat Memory

Each new kind of anomaly is stored as a threat signature, per project. A known signature **annotates** an alert (`matches known threat <id>`) but never raises one on its own.

The threat memory is cleaned when the daemon starts: duplicates are removed, and `threat_ttl_days` and `max_threats` are applied.

### Commands

```bash
$ rnix immune status
Immune Daemon: running (uptime: 2h15m)
Mode: warn-only
Security: 1 alerts
Profiles: 2
Active Monitors: 3
Threat Memory: 1 signatures

AGENT TEMPLATE       SAMPLES  TOKEN RATE (avg)  DURATION (avg)  LAST UPDATED  PROJECT
code-analyst              12        85.3 tok/s           42.1s  2026-03-10    my-app-1a2b3c4d
doc-writer                 8        60.7 tok/s            1.5m  2026-03-12    my-app-1a2b3c4d

ALERTS (1):
  PID 7: syscall_freq - Open count 40 exceeds baseline 8.0 by 5.0x (2026-03-13 10:42:07)
    Actions: rnix immune resume 7 | rnix kill 7
```

```bash
rnix immune resume <pid>                       # Resume a suspended process and clear its alert
rnix immune forget <template>                  # Remove the signatures of one agent
rnix immune forget <template> --metric <name>  # Remove the signature of one syscall
rnix immune forget --all                       # Remove all signatures
```

Use `forget` for signatures learned from a false positive.

---

## Capability Migration

When a supervised child exceeds the supervisor's restart limit, its task can be handed over to a similar agent. This requires the immune system to be enabled.

1. Rnix looks for agents whose similarity to the failed agent is at least `min_migration_similarity`
2. Candidates are ranked by similarity (60%) and [reputation](/guide/token-economy) (40%)
3. The best candidate is started with the same intent. The conversation of the failed process is not transferred

The supervisor then records a `SupervisorMigration` event and keeps running. If there is no suitable agent, the supervisor stops its remaining children and exits.

### Similarity Matrix

Similarity combines the overlap of the agents' Skills (70%) and how often they worked together (30%). Only agents that have been run with Skills are compared:

```bash
$ rnix immune similarity code-analyst
Capability Similarity for "code-analyst":

AGENT                SIMILARITY       SKILL
security-scanner           0.65        0.50
doc-writer                 0.35        0.50
```

---

## Collaboration Topology

Rnix records which agents start each other and which send each other messages:

```bash
$ rnix topology
Collaboration Topology (3 agents, 2 edges)

NODES:
AGENT                REPUTATION  CONNECTIONS
code-analyst               0.82            2
doc-writer                 0.75            1
security-scanner           0.90            1

EDGES:
AGENT                AGENT                SPAWN  MSG  TOTAL  REINFORCED
code-analyst         security-scanner         6    1      7  *
code-analyst         doc-writer               2    0      2

REINFORCED PATHS (1):
  code-analyst <-> security-scanner (7 interactions)
```

Edges have no direction: each pair is listed once, in alphabetical order. A path is marked as reinforced after `reinforcement_threshold` interactions. The topology is for observation; the counts also feed the similarity matrix.

---

## Related Documentation

- [Intelligence Emergence](/guide/emergence) — How these mechanisms work together
- [Monitoring & Supervisor](/guide/monitoring) — Process monitoring and restart strategies
- [Token Economy](/guide/token-economy) — Budgets and reputation
- [Autonomous Agents](/guide/autonomous-agents) — Unified reasoning loop
- [Compose Orchestration](/guide/compose) — Multi-agent DAG workflows
