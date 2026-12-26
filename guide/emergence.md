# Intelligence Emergence

In Rnix, several simple mechanisms (stem cell differentiation, reputation, synergy, immune monitoring, collaboration topology) record what processes do. Some of these records influence later decisions, so the system adapts to your work over time.

This page explains how they fit together, and which of them only observe.

---

## The Emergence Stack

```
┌─────────────────────────────────────────────────┐
│          Effects                                │
│  Natural selection · Memory acceleration        │
│  Neuroplasticity · Self-monitoring              │
├─────────────────────────────────────────────────┤
│          Feedback Loops                         │
│  Skill success rate → Stem Match re-ranking     │
│  DiffMemory → skill recall                      │
│  Similarity + Reputation → migration target     │
│  Immune → behavior profiles                     │
├─────────────────────────────────────────────────┤
│          Core Mechanisms                        │
│  Stem Cell       │ Reputation │ Synergy Matrix  │
│  Differentiation │            │                 │
│  DiffMemory      │ Immune     │ Collaboration   │
│  Lineage         │ Daemon     │ Topology        │
├─────────────────────────────────────────────────┤
│          Foundation                             │
│  Process Model · VFS · Unified Reasoning Loop   │
└─────────────────────────────────────────────────┘
```

Each layer builds on the one below: the foundation runs the processes, the core mechanisms record what they do, and the feedback loops use these records for later decisions.

---

## Feature Profiles & Ablation

Feature profiles switch these capabilities on and off, so you can compare how the same task runs with and without them:

| Profile | Capabilities | What You Can Compare |
|---------|-------------------|------------------|
| `baseline` | Reasoning loop and tools only | Lower bound |
| `core` | + planning, child processes, compaction | The effect of planning, spawning and context compaction |
| `adaptive` | + replanning, loading and searching skills, automatic skill matching, DiffMemory | The effect of choosing skills at runtime |
| `full` | + immune monitoring | The complete system (the default) |

To compare them, run the same task under each profile and look at the result, tokens and time. Use the `custom` profile to switch single capabilities. The profile is read when the daemon starts, so restart the daemon after changing it.

Reputation and synergy results are recorded under every profile.

See [Feature Profiles](/guide/configuration#feature-profiles) for configuration details and the preset matrix.

---

## Five Emergent Effects

### 1. Natural Selection

Skills that lead to better results are preferred for future tasks.

- When a process ends, its skills, its success (exit code 0) and its tokens are recorded in the synergy matrix
- When a new intent matches several skills, their order depends on how well they match and on how often each one succeeded **on its own**
- At most 3 skills are loaded, so a skill with a poor record can be left out

**Guard against lock-in:** in 10% of the cases the record is ignored and only the match counts, so other skills still get a chance.

The success rates of skill combinations are only shown, by `rnix synergy list`. They do not change the selection.

### 2. Memory Acceleration

A repeated intent gets the same skills again without matching.

- The first time, the skills are matched by keyword and the mapping from intent to skills is stored in DiffMemory
- If the agent loads more skills while running, they are added to the mapping, as long as there are no more than 6
- The next time the same words are used in the same project, the stored skills are loaded directly

**Storage:** each mapping is appended to `~/.local/share/rnix/diffmemory/diffmemory.json` (one JSON object per line) and read again when the daemon starts. Damaged lines are skipped with a warning.

**Staleness:** if the number of available skills has changed since the mapping was stored, it is ignored and the intent is matched again.

**Capacity:** 256 mappings. When it is full, the one with the fewest uses is dropped, the oldest first.

### 3. Neuroplasticity

When a supervised agent keeps failing, another agent can take over its task.

- A [supervisor](/guide/monitoring) restarts the failed agent until its restart limit is reached
- It then looks for a similar agent: similarity is 70% shared skills and 30% cooperation in the past, and must be at least 0.3
- Candidates are ranked by similarity (60%) and [reputation](/guide/token-economy) (40%)
- The best one is started with the same intent. If it succeeds, the supervisor goes on instead of shutting down

Processes without a supervisor are not migrated. `rnix immune similarity <agent>` shows the similar agents.

### 4. Passive Immune Learning

The immune system learns how each agent normally behaves and reports unusual behavior.

- The Immune Daemon is enabled by default and only warns
- After 5 successful runs of an agent in a project it has a profile; before that nothing is reported
- An alert is raised when a process makes one kind of call unusually often: more than the average plus 3 standard deviations, more than 5 times, and more than 1.5 times the highest count seen so far
- The pattern is stored as a threat signature. If it appears again, the alert mentions the known signature
- In enforce mode (`immune.warn_only: false`) the process is suspended

### 5. Collaboration Discovery

`rnix topology` shows which agents work together.

- A connection is counted when an agent starts another one, when two agents are neighboring stages of a pipeline, and when they exchange messages
- Pairs with 5 or more interactions are marked as reinforced paths
- The counts are kept in memory and start again at zero when the daemon restarts

---

## The Complete Feedback Diagram

```mermaid
graph TD
    A[Intent arrives] --> M{In DiffMemory?}
    M -->|Yes| D[Run with the<br/>selected skills]
    M -->|No| B[StemMatcher<br/>keyword match]
    B --> C[Re-rank by the<br/>skills' success rate]
    C --> R[DiffMemory<br/>record intent→skills]
    R --> D
    D --> E{Outcome}
    E --> G[Record reputation<br/>and synergy matrix]
    G --> C
    E -->|Repeated failure<br/>under a supervisor| K[Similarity + reputation<br/>find a substitute]
    K --> D
    G --> K

    D --> L[Immune Daemon<br/>observe behavior]
    L --> N[Build profile,<br/>report anomalies]

    D --> O[Topology<br/>record cooperation]
    O --> K
```

---

## Observability vs. Decision-Making

**Not everything that observes also decides**:

| Component | Observes | Decides |
|-----------|----------|---------|
| Lineage | Which skills a process loaded | No |
| Collaboration Topology | Cooperation between agents | Only in part — counts towards similarity when a substitute is sought |
| DiffMemory | Intent → skills | Yes — skips matching for a known intent |
| Reputation | Results per agent | Yes — choice of a substitute, and of an agent for Compose nodes |
| Synergy Matrix | Results per skill and combination | Yes — the results of single skills influence their order; those of combinations are only shown |
| Immune Daemon | Behavior patterns | Only in enforce mode |

---

## Related Documentation

- [Configuration Guide](/guide/configuration#feature-profiles) — Feature profile configuration and preset matrix
- [Autonomous Agents](/guide/autonomous-agents) — Stem cell differentiation and unified reasoning
- [Token Economy & Reputation](/guide/token-economy) — Budget pools, reputation, and synergy
- [Security & Self-Healing](/guide/security) — Immune system and capability migration
- [Monitoring & Supervisor](/guide/monitoring) — Process monitoring and restart strategies
