# 教程 4：观察智能涌现

本教程带你观察 Rnix 的反馈闭环如何工作：默认智能体怎样挑选 Skill、怎样记住选择，以及运行任务时会积累哪些记录。

---

## 前置条件

- 完成 [教程 1：编写第一个 Skill](/zh/tutorials/writing-first-skill)（熟悉 Skill 和 Agent 创建）
- Rnix 已安装且配置了可用的 LLM 提供商（参见 [LLM 提供商](/zh/guide/llm-providers)）
- 了解 Rnix 进程基础概念（参见 [核心概念](/zh/guide/concepts)）

---

## 你将学到

1. 默认智能体如何为意图挑选 Skill
2. 如何用 `rnix lineage` 观察这一过程
3. DiffMemory 如何记住重复的意图
4. 声誉和协同数据如何积累
5. 免疫系统如何学习智能体的正常行为
6. 拓扑如何记录智能体之间的协作

---

## 步骤 0：从空数据开始

本教程使用教程 1 的 `rnix-tutorial/` 项目。如果尚未创建，请先从 [教程 1 步骤零](/zh/tutorials/writing-first-skill#步骤零-搭建示例项目) 做到其步骤二结束。

要观察的记录存放在所有项目共用的数据目录里，默认是 `~/.local/share/rnix/`。为了从零开始又不影响已有记录，本教程使用单独的目录。Daemon 在启动时读取该设置，所以先停止它：

```bash
cd rnix-tutorial
rnix daemon stop
export RNIX_DATA_DIR="$PWD/.rnix/tutorial-data"
```

整个教程都在这个终端中进行。下一条 `rnix` 命令会用空目录启动新的 daemon。停止 daemon 时正在运行的进程会暂停，[清理](#清理)之后继续。

再创建一个示例文件：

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

这些文件包含故意的安全问题（命令注入、XSS、弱哈希、SQL 注入），让智能体有东西可找。

### 创建 Security Scan 技能

Rnix 自带 `code-analysis` Skill。再添加一个 `security-scan` Skill，让某些任务能匹配到两个 Skill：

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

两个 Skill 都加载时，`synergy` 中的指令会加入系统提示词。

---

## 步骤 1：观察干细胞分化

### 发生了什么

不带 `--agent` 启动进程时，Rnix 使用智能体 `stem`，它自身没有 Skill。它把意图中的词与每个已安装 Skill 的名称和描述比较，加载最匹配的。

### 试试看

```bash
rnix -i "Analyze the code quality of src/server.go"
```

`[stem]` 开头的行显示匹配结果：

```
[kernel] spawning PID 1 (uuid: …5b2c9e, deepseek/deepseek-flash)...
[stem]   intent match: code-analysis (0.50)
[stem]   selected: [code-analysis]
[agent/1] step 1: /dev/fs → package main  import (     "fmt"     "net/http"     "os/exec...
...
[kernel] PID 1 exited(0) | deepseek/deepseek-flash | tokens: 2140 | elapsed: 4.2s
```

分数是意图的词在该 Skill 中出现的比例，从 0 到 1，至少要达到 0.34。如果你还装了其他 Skill，分数可能不同。

> **注意：** 没有匹配的 Skill 时不显示 `[stem]` 行，智能体不带 Skill 工作。匹配比较的是词本身，而这里的 Skill 描述是英文，所以本教程使用英文意图。

### 查看分化谱系

使用输出中的 PID。谱系在进程结束后只在内存中保留约一分钟，请马上运行：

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

谱系只记录发生了什么，不影响之后的决策。

---

## 步骤 2：观察 DiffMemory 召回重复意图

再运行同样的意图：

```bash
rnix -i "Analyze the code quality of src/server.go"
```

这次 Skill 来自记忆，不再匹配：

```
[stem]   memory recall: [code-analysis]
```

只要用词相同（顺序和大小写不限）且在同一项目中，意图就会被认出。记忆保存在磁盘上：

```bash
cat "$RNIX_DATA_DIR/diffmemory/diffmemory.json"
```

```json
{"intent":"Analyze the code quality of src/server.go","project":"rnix-tutorial-1a2b3c4d","skills":["code-analysis"],"timestamp":"2026-12-26T10:30:00Z","hit_count":0,"available_count":5}
```

`available_count` 是当时已安装的 Skill 数量。数量变化后该条目会被忽略，重新匹配意图。文件中的 `hit_count` 不会随每次召回增加，召回次数由 daemon 在内存中统计。

---

## 步骤 3：通过多次执行积累声誉

### 运行多个任务

```bash
rnix -i "Review code quality of src/utils.go"
rnix -i "Analyze code quality of src/server.go and src/utils.go"
```

智能体的进程结束时，结果会记入该智能体的记录。

### 查看声誉分数

```bash
rnix reputation
```

```
AGENT                SCORE  SUCCESS  AVG TOKENS  AVG DURATION  RECORDS  TREND
stem                  0.95  100.0%       2,150        4200ms        4  stable
```

到目前为止的四次运行都用默认智能体，所以只有一行。分数的 70% 是成功率，30% 是 token 用量的稳定程度（平均值与最贵的一次相比）。

### 查看特定智能体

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

当 Compose 节点列出多个[候选智能体](/zh/guide/token-economy#选择智能体)时，声誉决定由哪个运行；它也帮助 Supervisor 寻找替代者。它不影响默认智能体挑选哪些 Skill。

---

## 步骤 4：观察协同效应

### 触发多技能任务

```bash
rnix -i "Review the source code in src/server.go for security vulnerabilities"
```

这个意图同时匹配两个 Skill：

```
[stem]   intent match: code-analysis (0.62), security-scan (0.50)
[stem]   selected: [code-analysis, security-scan]
```

### 查看协同矩阵

```bash
rnix synergy list
```

```
SKILLS                    SUCCESS  AVG TOKENS  EXECUTIONS   VS SOLO  TOKEN GAIN  STATUS
code-analysis             100.0%       2,150           4         -           -  -
code-analysis,security-scan 100.0%       3,200           1     +0.0%      -48.8%  -
```

每一组加载过的 Skill 占一行。`VS SOLO` 和 `TOKEN GAIN` 把组合与其中的 Skill 单独使用时比较；这里它比单独使用 `code-analysis` 花了更多 token。组合的成功率高出 10 个百分点以上时，`STATUS` 显示 `recommended`。

这些数据对默认智能体有一个作用：匹配到多个 Skill 时，**单独使用**时成功率高的排名靠前。组合的数字只供你查看。

---

## 步骤 5：检查免疫系统

免疫系统**默认启用，只发出警告**。它统计每个进程的调用，学习每个智能体在每个项目中的正常行为。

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

建立画像需要 5 次成功的运行，步骤 4 的任务正好达到。如果显示 `No behavior profiles established.`，说明有一次运行失败了；再运行一个任务后重新查看。

每个智能体在每个项目中各有一份画像。在 `rnix immune status --json` 的输出中，名称是 `<项目>/<智能体>`。

从现在起，该智能体的进程如果某一类调用远多于以往就会告警：次数超过平均值加 3 倍标准差、超过 5 次，并且超过以往最高次数的 1.5 倍。告警在进程运行期间显示在此输出中。

---

## 步骤 6：查看协作拓扑

### 运行多智能体任务

用管道连接两个智能体。第一阶段使用教程 1 中的 `summarizer`，第二阶段使用默认智能体：

```bash
rnix -i 'spawn "Summarize src/server.go" --agent=summarizer | spawn "List three improvements for this code"'
```

### 查看拓扑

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

管道的相邻阶段、子进程和智能体之间的消息都算协作。一条边的两个名称按字母顺序排列，不表示先后。互动达到 5 次后，`REINFORCED` 列会标上 `*`。

拓扑保存在内存中，daemon 重启后从空开始。

---

## 汇总

以下是[智能涌现](/zh/guide/emergence)中描述的效应：

| 效应 | 你观察到的 | CLI 命令 |
|------|-----------|----------|
| **自然选择** | 每个 Skill 的成功率不断积累，并影响匹配结果的顺序 | `rnix synergy list` |
| **记忆加速** | 第二次运行召回了 Skill | `[stem]` 行、`diffmemory.json` |
| **被动免疫学习** | 5 次运行后建立行为画像 | `rnix immune status` |
| **协作发现** | 两个智能体之间的一条边 | `rnix topology` |
| **神经可塑性** | 本教程未演示：需要 [Supervisor](/zh/guide/monitoring) 下的智能体反复失败 | `rnix immune similarity <agent>` |

### 实践中的反馈闭环

```
你运行任务 → 按 Skill 记录成功与否和 token 数
                          ↓
下一次匹配用这些记录给 Skill 排序
                          ↓
该次运行的结果又被记录……
```

只有多个 Skill 竞争同类任务、且成功率不同时，效果才看得出来。

---

## 清理

停止 daemon，并换回平时的数据目录。下一条 `rnix` 命令会用它启动 daemon：

```bash
rnix daemon stop
unset RNIX_DATA_DIR
rm -rf .rnix/tutorial-data
```

不再需要示例项目时，删除 `rnix-tutorial` 目录即可。

---

## 下一步

- [智能涌现](/zh/guide/emergence) — 这些机制如何配合
- [自主智能体](/zh/guide/autonomous-agents) — 干细胞分化与统一推理
- [Token 经济与声誉](/zh/guide/token-economy) — 预算池、SLA 与协同详情
- [安全与自愈](/zh/guide/security) — 免疫系统配置与能力迁移
