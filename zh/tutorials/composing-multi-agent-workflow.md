# 教程 3：组合多智能体工作流

本教程带你使用 Rnix Compose 编排多个智能体协作完成一个复杂任务，并用 `rnix top` 实时监控执行过程。

---

## 前置条件

- 已完成 [教程 1：编写第一个 Skill](/zh/tutorials/writing-first-skill)（了解 Skill 和 Agent 的创建流程）
- 在教程 1 的 `rnix-tutorial/` 项目中操作（已配置 DeepSeek 提供商）。之前教程留下的进程数据不影响本教程
- 对 Rnix 的进程、VFS 概念有基本了解（参考 [核心概念文档](/zh/guide/concepts)）

---

## 你将学到什么

1. 如何设计多智能体 DAG 工作流
2. 如何编写 `compose.yaml` 定义智能体依赖关系
3. 如何用 `rnix compose up` 启动工作流
4. 如何用 `rnix top` 实时监控执行
5. 如何用管道语法和 AgentShell 脚本实现更灵活的编排

---

## 步骤一：设计多智能体工作流

### 场景

我们要构建一个代码审查工作流，包含三个阶段：

1. **分析器（analyzer）** — 读取代码文件，输出代码质量分析
2. **文档生成器（doc-gen）** — 基于分析结果，写出改进建议
3. **质量检查器（checker）** — 检查这些建议的质量

### DAG 依赖关系

```
analyzer ──→ doc-gen ──→ checker
```

`doc-gen` 依赖 `analyzer` 完成后才启动，`checker` 依赖 `doc-gen` 完成后才启动。这是一个简单的线性 DAG。

Compose 在一个智能体依赖的智能体都完成后立即启动它。互不依赖的智能体同时运行：如果 A 和 B 都依赖 C，C 完成后两者一起启动。

### 准备 Agent

本教程使用内置的 `code-analyst` Agent 以及默认 Agent，无需额外创建。

---

## 步骤二：编写 compose.yaml

在项目的 `.rnix/` 目录下创建 `compose.yaml`（即 `.rnix/compose.yaml`，这是 `rnix compose up` 的默认查找路径）：

```yaml
version: "1.0"
intent: "代码审查工作流"
model: "deepseek-flash"
agents:
  analyzer:
    intent: "分析 src/server.go 的代码质量"
    agent: "code-analyst"
  doc-gen:
    intent: "基于分析结果写出改进建议"
    depends_on:
      analyzer: completed
  checker:
    intent: "检查这些建议的质量与完整性"
    depends_on:
      doc-gen: completed
```

### 字段说明

| 字段 | 说明 |
|------|------|
| `version` | 固定为 `"1.0"` |
| `intent` | 工作流的整体意图描述 |
| `model` | 所有 Agent 的默认模型（各 Agent 可覆盖） |
| `agents` | 节点名到节点的映射 |
| `agents.<name>.intent` | 该 Agent 的执行意图 |
| `agents.<name>.agent` | 使用的 Agent 定义。不写时，若有与节点同名的 Agent 就用它，否则用默认 Agent |
| `agents.<name>.depends_on` | 依赖关系：`<上游节点名>: completed` |

写错的字段会报错。全部字段见 [Compose 编排](/zh/guide/compose#字段说明)。

### DAG 调度引擎工作原理

1. **解析依赖图** — `depends_on` 中有环或引用了不存在的节点会报错
2. **就绪即启动** — 先启动没有依赖的 Agent，之后某个 Agent 的依赖全部完成就启动它
3. **结果传递** — Agent 的系统提示词中包含其**直接**依赖的输出。这里 `checker` 能看到 `doc-gen` 的输出，但看不到 `analyzer` 的；需要时在它的 `depends_on` 中加上 `analyzer: completed`
4. **失败后跳过** — 某个 Agent 失败时，依赖它的 Agent 会被跳过

---

## 步骤三：运行 rnix compose up

```bash
rnix compose up
```

第一行立即显示，其余在所有 Agent 结束后显示：

```
[compose] Starting orchestration: "代码审查工作流"
[compose] [1/3] analyzer: done (0)
[compose] [2/3] doc-gen: done (0)
[compose] [3/3] checker: done (0)
[compose] Orchestration complete

  Agent            Status     Exit   Tokens   Duration
  ──────────────── ────────── ────── ──────── ────────
  analyzer         done       0      1.4k     3.8s
  doc-gen          done       0      1.2k     4.2s
  checker          done       0      890      2.5s

  Total: 3 agents | 3 succeeded | 0 failed | 0 skipped
  Tokens: 3.5k | Duration: 10.5s

[checker]
建议完整且正确。……
```

最后显示的是没有其他 Agent 依赖的那些 Agent 的输出，这里是 `checker`。

---

## 步骤四：使用 rnix top 实时监控

在工作流运行期间，打开另一个终端运行：

```bash
rnix top
```

你会看到运行中的进程列表：

```
rnix top — 1 active | Tokens: 1,200 | Up: 2.3s

  PID   PPID  STATE     AGENT                 TOKENS  ELAPSED
  ──────────────────────────────────────────────────────────────
▸ 5     0     running   code-analysis          1,200     2.3s

  [Enter: dashboard | K: kill | q: quit | ↑↓/jk: navigate]
```

列表每秒刷新两次。阅读时注意：
- `AGENT` 列显示的是进程的 Skill
- 只列出已启动的 Agent。`doc-gen` 和 `checker` 轮到时才出现
- `Up` 是打开 `rnix top` 以来的时间

按 `q` 退出 `rnix top`。

---

## 步骤五：查看结果

### 查看 compose 完成输出

要得到每个 Agent 的输出，使用 JSON 输出。这会重新运行一次工作流：

```bash
rnix compose up --json
```

命令输出为一行，格式化后如下：

```json
{
  "ok": true,
  "data": {
    "agents": [
      {"name": "analyzer", "status": "done", "exit_code": 0, "tokens_used": 1450, "elapsed_ms": 3800, "output": "..."},
      {"name": "doc-gen", "status": "done", "exit_code": 0, "tokens_used": 1180, "elapsed_ms": 4200, "output": "..."},
      {"name": "checker", "status": "done", "exit_code": 0, "tokens_used": 890, "elapsed_ms": 2500, "output": "..."}
    ],
    "summary": {
      "total": 3,
      "succeeded": 3,
      "failed": 0,
      "skipped": 0,
      "total_tokens": 3520,
      "total_elapsed_ms": 10500
    }
  }
}
```

### 查看推理日志

要在 Agent 运行时跟踪它的推理，从 `rnix top` 或 `rnix ps` 取得 PID：

```bash
rnix log 5
```

Agent 结束后改用 `rnix strace 5`，它也能显示记录下来的事件。`rnix ps -a` 会列出已结束的进程。

---

## 步骤六：清理

已结束的 Agent 无需清理。要停止仍在运行的工作流，在它的终端按 Ctrl+C，或在另一个终端运行：

```bash
rnix compose down
```

这会停止从同一个 compose 文件启动的进程，包括已挂起的。

---

## 扩展场景

### 管道语法替代

对于简单的线性工作流，可以用管道语法代替 compose 文件：

```bash
rnix -i 'spawn "分析 src/server.go" --agent=code-analyst | spawn "写出改进建议" | spawn "检查这些建议"'
```

管道符 `|` 把前一个 Agent 的结果以 `[PIPE_INPUT]` 块的形式放在下一个 Agent 的意图前面。只显示最后一个结果。

### 使用变量

脚本可以使用变量，例如只在一处修改目标文件：

```bash
rnix -i '
export TARGET=./src/server.go
spawn "分析 ${TARGET} 的代码质量" --agent=code-analyst | spawn "写出改进建议"
'
```

Compose 文件没有变量，请把值直接写进 `intent`。

### 使用 if/else 条件分支

较长的脚本适合放在文件里。将以下内容保存为 `review.ash`：

```bash
review = spawn "审查 src/server.go，最后一行只回答 PASS 或 FAIL" --agent=code-analyst --result-last-line
if $review == PASS
  spawn "为 src/server.go 写一段简短的通过说明"
else
  spawn "为 src/server.go 中的问题写一份修复方案" on-error spawn "说明为什么没能写出方案"
end
```

运行：

```bash
rnix run review.ash
```

- **`if/else/end`** — 根据结果分支
- **`--result-last-line`** — 只保留回答的最后一行，便于比较
- **变量赋值** — `review = spawn "..."` 保存结果；`$review.exitcode` 是退出码
- **`on-error`** — 该 Agent 失败时运行另一个

循环、函数和并行执行见 [AgentShell](/zh/guide/agentshell)。

---

## 下一步

- [教程 4：观察智能涌现](/zh/tutorials/observing-emergence) — 观察干细胞分化、声誉和协同
- [Compose 编排](/zh/guide/compose) — Token 预算、工具限制、SLA 和恢复失败的节点

## 相关文档

- [核心概念](/zh/guide/concepts) — 进程、VFS、Skill 的心智模型
- [CLI 参考](/zh/reference/cli) — compose、top、log 的全部参数
