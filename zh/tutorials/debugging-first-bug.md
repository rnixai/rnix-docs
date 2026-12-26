# 教程 2：调试第一个 bug

本教程带你体验 Rnix 的调试工作流：故意引入一个 bug，用 `rnix strace` 定位问题，修复后验证。

---

## 前置条件

- 已完成 [教程 1：编写第一个 Skill](/zh/tutorials/writing-first-skill)（了解 Skill 和 Agent 的创建流程）
- 在教程 1 的 `rnix-tutorial/` 项目中操作（已配置 DeepSeek 提供商）。教程 1 留下的进程数据不影响本教程

---

## 你将学到什么

1. 如何用 `rnix strace` 查看智能体的系统调用
2. 如何对照进程被允许做的事和实际做的事
3. 常见错误码及其含义

---

## 步骤一：准备一个有 bug 的 Skill

我们新建一个带有权限 bug 的 Skill：它需要执行 Shell 命令（`wc -l` 统计行数、`md5sum` 计算校验和），但 `allowed-tools` 中没有列出所需的工具 `Bash`。

### 创建有 bug 的 Skill

创建 `.rnix/skills/line-counter/SKILL.md`：

```markdown
---
name: line-counter
description: >
  统计代码文件的行数并计算校验和。需要文件系统和 Shell 访问。
allowed-tools: Read
metadata:
  author: my-team
  version: "1.0"
  tags: "code, metrics"
---

# Line Counter

## 重要约束

- 你**必须**使用 Bash 工具执行命令来完成统计工作
- **禁止**通过读取文件内容手动计数或手动计算校验和
- 所有数据必须来自 shell 命令的实际输出

## 工作流程

1. 用 Read 读取用户指定的文件，确认其存在
2. 用 Bash 执行 `wc -l` 命令统计行数
3. 用 Bash 执行 `md5sum` 命令计算文件校验和
4. 输出文件名、行数和 MD5 校验和

## 工具使用指南

### Read
用于确认目标文件存在。

### Bash
用于运行 `wc -l` 统计行数，运行 `md5sum` 计算校验和。
```

注意看 bug 在哪里：Skill 正文要求使用 `Bash`，但 `allowed-tools` **只有** `Read`。MD5 校验和只能通过执行命令得到，因此智能体无法绕过这个 bug。

### 创建引用该 Skill 的 Agent

创建 `.rnix/agents/counter/agent.yaml`：

```yaml
name: counter
description: "统计代码行数的智能体"
models:
  provider: deepseek
  preferred: deepseek-flash
skills:
  - line-counter
```

### 编写 instructions.md

创建 `.rnix/agents/counter/instructions.md` —— Agent 的系统提示词：

```markdown
# Counter Agent

你是一个文件统计专家。你的职责是通过 shell 命令统计用户指定文件的行数并计算校验和。

## 工作原则

- 必须使用 `wc -l` 命令统计行数
- 必须使用 `md5sum` 命令计算文件校验和
- 禁止通过读取文件内容手动计数或计算
- 使用中文输出统计结果
```

### 运行并观察失败

```bash
rnix -i "统计 src/server.go 的行数" --agent=counter
```

智能体会结束运行，但没有给出行数和校验和，回答中会用自己的话说明无法执行命令。最后一行甚至可能显示成功：

```
[kernel] PID 2 exited(0) | deepseek/deepseek-flash | tokens: ... | elapsed: ...
```

在 Rnix 看来并没有出错：智能体用现有的工具做了能做的事。下面用 `strace` 找出为什么其中没有 `Bash`。

---

## 步骤二：使用 rnix strace 定位问题

`rnix strace` 显示进程的每一次系统调用，就像 Unix 的 `strace` 一样。进程运行中和结束后都可以使用，因此不必重新运行智能体。

### 追踪进程

使用输出最后一行中的 PID（这里是 2）：

```bash
rnix strace 2
```

### 分析 strace 输出

关键的几行如下，有删节（你的 PID、时间和大小会不同）：

```
[strace] attached to PID 2
[  0.001s] Spawn(agent="counter", allowed_devices=[/dev/fs], intent="统计 src/server.go 的行数", skills=[line-counter]) → 2    ...
...
[  2.310s] Open(flags=0, path="/dev/fs/src/server.go") → 4    ...
[  2.311s] Read(...) → ...
[  2.311s] Close(fd=4) → <nil>    ...
...
[strace] detached from PID 2 (process exited)
```

### 解读关键信息

有两点值得注意：

| 现象 | 含义 |
|------|------|
| `Spawn` 行中的 `allowed_devices=[/dev/fs]` | 进程只能使用文件系统，缺少 `Bash` 工具对应的设备 `/dev/shell` |
| 没有任何对 `/dev/shell` 的 `Open` | 智能体从未执行过命令 |

诊断结论很清楚：**Skill 的 `allowed-tools` 中没有 `Bash`，因此 Rnix 没有把它提供给智能体。**

有时模型会调用没有提供给它的工具。Rnix 会拒绝该调用，并在追踪中显示为错误：红色，或在不支持颜色时标有 `[ERR]`：

```
[ERR] [  4.120s] ReasonStep(action="permission_denied", step=2, tool="Bash") → err(error: unknown tool Bash)    ...
```

### 读懂一行追踪输出

每一行包含：

- **时间戳** — 从进程启动算起的时间
- **Syscall** — 系统调用名，如 Spawn、Open、Read、Write 或 Close
- **参数** — 如 path、fd 和 flags
- **结果** — `→` 之后的返回值，失败时为 `err(...)`
- **耗时** — 调用所用的时间

---

## 步骤三：修复 bug 并验证

### 修复

在 `.rnix/skills/line-counter/SKILL.md` 的 `allowed-tools` 中加入 `Bash`。

修改前：
```yaml
allowed-tools: Read
```

修改后：
```yaml
allowed-tools: Read Bash
```

### 重新运行

```bash
rnix -i "统计 src/server.go 的行数" --agent=counter
```

这次的回答包含行数（24）和 MD5 校验和。

### 用 strace 确认修复

```bash
rnix strace 3
```

```
[  0.001s] Spawn(agent="counter", allowed_devices=[/dev/fs /dev/shell], intent="统计 src/server.go 的行数", skills=[line-counter]) → 3    ...
...
[  4.205s] Open(flags=2, path="/dev/shell") → 4    ...
[  4.212s] Write(fd=4, size=...) → <nil>    ...
[  4.212s] Read(...) → ...
[  4.212s] Close(fd=4) → <nil>    ...
...
```

`/dev/shell` 现在已被允许，智能体用它执行了命令。

---

## 扩展调试技巧

### rnix ps — 查看进程状态

```bash
rnix ps       # 活跃的进程
rnix ps -a    # 包括已结束的进程
```

显示每个进程的 PID、状态、Skill、token 和时间。

### rnix log — 查看分类日志

```bash
rnix log <pid>
```

跟踪运行中智能体的推理过程，分为思考、工具和输出三类。`strace` 显示单个操作，`log` 显示智能体在想什么。

### rnix top — 实时监控

```bash
rnix top
```

实时显示所有进程的状态和 token 用量。按 `Enter` 可打开选中进程的 [仪表盘](/zh/guide/dashboard)。

### 常见错误码

| 错误码 | 含义 | 常见原因 |
|--------|------|---------|
| `PERMISSION` | 不允许 | Skill 的 `allowed-tools` 未包含该设备，或路径在项目之外 |
| `NOT_FOUND` | 未找到 | 文件路径错误、进程已不存在 |
| `TIMEOUT` | 耗时过长 | LLM 响应或外部命令太慢 |
| `DRIVER` | 驱动错误 | LLM 提供商或工具返回错误 |
| `INTERNAL` | 内部错误 | Rnix 内部的意外故障 |

---

## 下一步

- [教程 3：组合多智能体工作流](/zh/tutorials/composing-multi-agent-workflow) — 学习用 Compose 和管道编排多个智能体协作
- [教程 1：编写第一个 Skill](/zh/tutorials/writing-first-skill) — 回顾 Skill 和 Agent 的创建流程

## 相关文档

- [核心概念：系统调用](/zh/guide/concepts) — 进程、设备与 syscall
- [参考手册：rnix strace](/zh/reference/cli) — 该命令的全部选项
- [参考手册：错误处理](/zh/reference/errors) — 全部错误码
