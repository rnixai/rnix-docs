# Tutorial 4: Observing Intelligence Emergence

In this tutorial you watch the feedback loops of Rnix at work: how the default agent picks skills, how it remembers its choice, and which records build up as you run tasks.

---

## Prerequisites

- Completed [Tutorial 1: Writing Your First Skill](/tutorials/writing-first-skill) (familiar with Skills and Agents)
- Rnix installed with a working LLM provider configured (see [LLM Providers](/guide/llm-providers))
- Basic understanding of Rnix processes (see [Core Concepts](/guide/concepts))

---

## What You Will Learn

1. How the default agent picks skills for an intent
2. How to observe this with `rnix lineage`
3. How DiffMemory remembers repeated intents
4. How reputation and synergy data accumulate
5. How the immune system learns the normal behavior of agents
6. How the topology records cooperation between agents

---

## Step 0: Start with Empty Data

This tutorial uses the `rnix-tutorial/` project from Tutorial 1. If you haven't created it yet, follow [Tutorial 1](/tutorials/writing-first-skill#step-0-set-up-the-example-project) up to the end of its Step 2 first.

The records you are going to watch are kept in one data directory for all projects, `~/.local/share/rnix/` by default. To start from zero without touching your existing records, use a separate directory for this tutorial. The daemon reads the setting when it starts, so stop it first:

```bash
cd rnix-tutorial
rnix daemon stop
export RNIX_DATA_DIR="$PWD/.rnix/tutorial-data"
```

Stay in this terminal for the whole tutorial. The next `rnix` command starts a new daemon with the empty directory. Processes that were running when you stopped the daemon are paused; they go on after the [cleanup](#cleanup).

Create a second sample file:

```bash
cat > src/utils.go << 'EOF'
package main

import (
    "crypto/md5"
    "fmt"
    "strings"
)

func HashPassword(password string) string {
    h := md5.Sum([]byte(password))
    return fmt.Sprintf("%x", h)
}

func SanitizeInput(input string) string {
    return strings.ReplaceAll(input, "'", "")
}

func BuildQuery(table, where string) string {
    return fmt.Sprintf("SELECT * FROM %s WHERE %s", table, where)
}
EOF
```

These files contain deliberate security issues (command injection, XSS, weak hashing, SQL injection), so there is something to find.

### Create a Security Scan Skill

Rnix ships with a `code-analysis` skill. Add a `security-scan` skill, so that some tasks match two skills:

```bash
mkdir -p .rnix/skills/security-scan
cat > .rnix/skills/security-scan/SKILL.md << 'EOF'
---
name: security-scan
description: >
  Scan source code for security vulnerabilities including injection attacks,
  authentication flaws, cryptographic weaknesses, and unsafe data handling.
allowed-tools: Read Glob Grep
metadata:
  author: tutorial
  version: "1.0"
synergy:
  - with: code-analysis
    instruction: |
      With both skills active, point out where a quality problem is also a
      security problem, and list those findings first.
---

# Security Scan

Scan source code for security vulnerabilities.

## Vulnerability categories

- **Injection**: SQL injection, command injection, path traversal
- **Authentication**: Missing auth checks, hardcoded credentials, weak hashing
- **Cryptographic**: MD5/SHA1 for passwords, weak random, hardcoded keys
- **Cross-site scripting**: Unescaped user input in HTML output
- **Input validation**: Missing sanitization, length limits, or type checks

## Workflow

1. Read the target file(s) with Read
2. Check each vulnerability category systematically
3. Classify findings as Critical / High / Medium
4. Report with file location, issue description, and fix suggestion
EOF
```

The `synergy` instruction is added to the system prompt whenever both skills are loaded.

---

## Step 1: Observe Stem Cell Differentiation

### What Happens

When you start a process without `--agent`, Rnix uses the agent `stem`, which has no skills of its own. It compares the words of your intent with the name and description of every installed skill and loads the ones that match best.

### Try It

```bash
rnix -i "Analyze the code quality of src/server.go"
```

The `[stem]` lines show the match:

```
[kernel] spawning PID 1 (uuid: …5b2c9e, deepseek/deepseek-flash)...
[stem]   intent match: code-analysis (0.50)
[stem]   selected: [code-analysis]
[agent/1] step 1: /dev/fs → package main  import (     "fmt"     "net/http"     "os/exec...
...
[kernel] PID 1 exited(0) | deepseek/deepseek-flash | tokens: 2140 | elapsed: 4.2s
```

The score is the share of the intent's words that the skill contains, from 0 to 1. A skill needs at least 0.34. Your scores can differ if you have other skills installed.

> **Note:** If no skill matches, there are no `[stem]` lines and the agent works without skills. Matching compares words, so an intent in another language than the skill descriptions finds nothing.

### View the Differentiation Lineage

Use the PID from the output. The lineage is kept in memory for about a minute after the process has ended, so run this right away:

```bash
rnix lineage 1
```

```
Lineage for PID 1

[1] 2026-12-26 10:30:00  initial differentiation
    Skills: code-analysis
    Trigger: "Analyze the code quality of src/server.go"
    Source: keyword-match
```

The lineage only records what happened. It does not influence later decisions.

---

## Step 2: Watch DiffMemory Recall a Repeated Intent

Run the same intent again:

```bash
rnix -i "Analyze the code quality of src/server.go"
```

This time the skills come from memory, without matching:

```
[stem]   memory recall: [code-analysis]
```

An intent is recognized when it has the same words, in any order and case, and is used in the same project. The memory is stored on disk:

```bash
cat "$RNIX_DATA_DIR/diffmemory/diffmemory.json"
```

```json
{"intent":"Analyze the code quality of src/server.go","project":"rnix-tutorial-1a2b3c4d","skills":["code-analysis"],"timestamp":"2026-12-26T10:30:00Z","hit_count":0,"available_count":5}
```

`available_count` is the number of installed skills at that time. When it changes, the entry is ignored and the intent is matched again. `hit_count` in the file does not go up with each recall; the daemon counts recalls in memory.

---

## Step 3: Build Reputation Through Repeated Execution

### Run Multiple Tasks

```bash
rnix -i "Review code quality of src/utils.go"
rnix -i "Analyze code quality of src/server.go and src/utils.go"
```

When a process of an agent ends, the result is added to the record of that agent.

### View Reputation Scores

```bash
rnix reputation
```

```
AGENT                SCORE  SUCCESS  AVG TOKENS  AVG DURATION  RECORDS  TREND
stem                  0.95  100.0%       2,150        4200ms        4  stable
```

All four runs so far used the default agent, so there is one row. The score is 70% success rate and 30% steady token usage (the average compared with the most expensive run).

### View a Specific Agent

```bash
rnix reputation stem
```

```
Agent: stem
Score: 0.95
Success Rate: 100.0%
Avg Token Usage: 2,150
Avg Duration: 4200ms
Total Records: 4
Trend: stable
```

Reputation decides which agent runs when a Compose node lists several [candidates](/guide/token-economy#choosing-agents), and helps a supervisor to find a substitute. It does not change which skills the default agent picks.

---

## Step 4: Observe Synergy in Action

### Trigger a Multi-Skill Task

```bash
rnix -i "Review the source code in src/server.go for security vulnerabilities"
```

This intent matches both skills:

```
[stem]   intent match: code-analysis (0.62), security-scan (0.50)
[stem]   selected: [code-analysis, security-scan]
```

### View the Synergy Matrix

```bash
rnix synergy list
```

```
SKILLS                    SUCCESS  AVG TOKENS  EXECUTIONS   VS SOLO  TOKEN GAIN  STATUS
code-analysis             100.0%       2,150           4         -           -  -
code-analysis,security-scan 100.0%       3,200           1     +0.0%      -48.8%  -
```

Every set of skills that was loaded has a row. `VS SOLO` and `TOKEN GAIN` compare a combination with its skills on their own; here it used more tokens than `code-analysis` alone. `STATUS` shows `recommended` when the success rate of a combination is more than 10 percentage points higher.

This data has one effect on the default agent: when several skills match, those with a higher success rate **on their own** move up. The numbers for combinations are for you to read.

---

## Step 5: Check the Immune System

The immune system is **enabled by default and only warns**. It counts the calls of every process and learns what is normal for each agent in each project.

```bash
rnix immune status
```

```
Immune Daemon: running (uptime: 5m12s)
Mode: warn-only
Security: OK
Profiles: 1
Active Monitors: 0
Threat Memory: 0 signatures

AGENT TEMPLATE       SAMPLES  TOKEN RATE (avg)  DURATION (avg)  LAST UPDATED  PROJECT
stem                       5       520.4 tok/s            4.5s  2026-12-26    rnix-tutorial-1a2b3c4d
```

A profile needs 5 successful runs, which you have reached with the task in Step 4. If you see `No behavior profiles established.`, one of the runs failed; run another task and look again.

There is one profile per agent and project. In the output of `rnix immune status --json`, its name is `<project>/<agent>`.

From now on, a process of this agent raises an alert if it makes one kind of call far more often than before: more than the average plus 3 standard deviations, more than 5 times, and more than 1.5 times the highest count so far. Alerts appear in this output while the process is running.

---

## Step 6: View Collaboration Topology

### Run a Multi-Agent Task

Connect two agents with a pipe. The first stage uses the `summarizer` agent from Tutorial 1, the second one the default agent:

```bash
rnix -i 'spawn "Summarize src/server.go" --agent=summarizer | spawn "List three improvements for this code"'
```

### View the Topology

```bash
rnix topology
```

```
Collaboration Topology (2 agents, 1 edges)

NODES:
AGENT                REPUTATION  CONNECTIONS
stem                       0.92            1
summarizer                 1.00            1

EDGES:
AGENT                AGENT                SPAWN  MSG  TOTAL  REINFORCED
stem                 summarizer               1    0      1
```

Neighboring stages of a pipeline, child processes, and messages between agents count as cooperation. The two names of an edge are in alphabetical order and do not tell who came first. From 5 interactions on, the edge is marked with `*` under `REINFORCED`.

The topology is kept in memory and starts empty when the daemon restarts.

---

## Putting It All Together

These are the effects described in [Intelligence Emergence](/guide/emergence):

| Effect | What You Observed | CLI Command |
|--------|-------------------|-------------|
| **Natural Selection** | Success rates per skill accumulate and influence the order of matches | `rnix synergy list` |
| **Memory Acceleration** | The second run recalled its skills | `[stem]` lines, `diffmemory.json` |
| **Passive Immune Learning** | A behavior profile after 5 runs | `rnix immune status` |
| **Collaboration Discovery** | An edge between two agents | `rnix topology` |
| **Neuroplasticity** | Not shown here: it needs a [supervisor](/guide/monitoring) whose agent keeps failing | `rnix immune similarity <agent>` |

### The Feedback Loop in Practice

```
You run tasks → success and tokens are recorded per skill
                          ↓
The next match ranks the skills using these records
                          ↓
The result of that run is recorded again ...
```

The effect shows only when several skills compete for the same tasks and differ in how often they succeed.

---

## Cleanup

Stop the daemon and switch back to your usual data directory. The next `rnix` command starts the daemon with it:

```bash
rnix daemon stop
unset RNIX_DATA_DIR
rm -rf .rnix/tutorial-data
```

If you no longer need the demo project, delete the `rnix-tutorial` directory.

---

## Next Steps

- [Intelligence Emergence](/guide/emergence) — how these mechanisms fit together
- [Autonomous Agents](/guide/autonomous-agents) — stem cell differentiation and unified reasoning
- [Token Economy & Reputation](/guide/token-economy) — budget pools, SLA, and synergy details
- [Security & Self-Healing](/guide/security) — immune system configuration and capability migration
