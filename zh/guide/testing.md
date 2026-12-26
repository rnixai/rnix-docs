# 回归测试（agtest）

`rnix agtest` 按 YAML 编写的测试用例运行智能体，检查它们回答了什么、做了什么。

---

## 概览

LLM 每次的输出都不同，因此测试比较的是特征，而不是逐字比对。一个用例可以检查三个方面：

| 断言 | 检查内容 |
|------|---------|
| `output` | 回答是否包含或不包含某些文本 |
| `syscalls` | 进程是否执行或避免了某些 syscall |
| `quality` | 另一个 LLM 是否认为回答足够好 |

---

## 测试用例定义

一个文件包含一个测试套件，用例数量不限：

```yaml
version: "1.0"
name: code-review
tests:
  - name: finds-hardcoded-secret
    intent: "Review ./src/auth.go for security problems"
    agent:
      name: code-analyst
    timeout: 120000
    assert:
      output:
        contains: ["auth.go"]
        not_contains: ["No issues found"]
      syscalls:
        includes: ["Open", "Read"]
        excludes: ["Kill"]

  - name: gives-actionable-advice
    intent: "Review ./src/server.go and list concrete improvements"
    agent:
      name: code-analyst
    assert:
      quality:
        criteria: "Lists at least three specific, actionable recommendations"

  - name: not-ready-yet
    intent: "Review the whole project"
    agent:
      provider: deepseek
      model: deepseek-flash
    skip: true
```

| 字段 | 说明 |
|------|------|
| `version` | 必须为 `"1.0"` |
| `name` | 用例名称 |
| `intent` | 交给智能体的任务（必填） |
| `agent` | `name` 和 `provider` 至少填一个；还可设置 `model`、`skills`、`context_budget` |
| `timeout` | 时间限制，单位毫秒（默认 60000），到时停止进程 |
| `skip` | 为 `true` 时跳过该用例 |
| `assert` | 检查内容 |

未知字段会报错，因此拼写错误不会被忽略。没有 `assert` 的用例，在进程以 0 退出时通过。

---

## 断言类型

### Output 断言

`contains` 和 `not_contains` 是文本列表。前者的每一条都必须出现在回答中，后者的任何一条都不能出现。

### Syscall 断言

`includes` 和 `excludes` 是 syscall 名称列表，名称与 [`rnix strace`](/zh/guide/debugging) 显示的一致。不检查顺序。

### Quality 断言

`criteria` 用自然语言描述好的回答是什么样。默认提供商上的一个独立进程会评判回答的前 4000 个字符。这会消耗 token，结果也取决于评判所用的模型，因此只在文本检查不够用时使用。

---

## 运行测试

```bash
# 运行一个文件或目录中的所有测试
rnix agtest tests/code-review.yaml
rnix agtest tests/

# 只检查文件，不运行
rnix agtest tests/ --dry-run

# 更长的默认时间限制（毫秒）
rnix agtest tests/ --timeout 120000

# JSON 输出，用于 CI
rnix agtest tests/ --json
```

除 `--dry-run` 外，需要 daemon 正在运行。用例依次执行。指定目录时，使用其中直接包含的所有 `.yaml` 和 `.yml` 文件。

```
[agtest] running 3 test case(s)...

  ✗ finds-hardcoded-secret (8.1s)
    output: output does not contain "auth.go"
      expected: auth.go
      actual: ...
  ✓ gives-actionable-advice (12.3s)
  - not-ready-yet (skipped)

[agtest] 3 total, 1 passed, 1 failed, 1 skipped, 0 errors (20.4s)
```

只要有用例失败或无法运行，退出码就是 1。

### JSON 报告

节选，只显示一个用例：

```json
{
  "ok": false,
  "data": {
    "total": 3,
    "passed": 1,
    "failed": 1,
    "skipped": 1,
    "errors": 0,
    "duration_ms": 20400,
    "cases": [
      {
        "name": "finds-hardcoded-secret",
        "status": "failed",
        "duration_ms": 8100,
        "assertions": [
          {
            "type": "output",
            "passed": false,
            "message": "output does not contain \"auth.go\"",
            "expected": "auth.go",
            "actual": "..."
          }
        ]
      }
    ]
  }
}
```

---

## 智能体行为回归（agtest） {#agent-behavior-regression-agtest}

在临时用例集之外，Rnix 还内置了一套两层回归框架，其目标是闭合反馈回路：**每次 agent 出丑，测试集就增长**。两层之间在确定性与保真度上各有取舍。

### Tier1——离线回放门禁（`make agtest`）

Tier1 用例（`tests/agtest/tier1/`）是**确定性、离线、快速（< 5 分钟）**的 PR 级门禁。它们绝不碰真实 provider 或 API key：LLM 响应由**回放驱动（replay driver）**脚本化，因此相同输入总能得到相同的运行。每个用例是一份 `NN-slug.yaml`，配一份 `scripts/NN-slug.responses.yaml` 响应脚本。

```bash
make agtest        # Tier1，隔离 daemon，几秒到几十秒
```

`make agtest` 在**完全隔离的 daemon** 上运行套件：它临时开辟 `XDG_RUNTIME_DIR` / `RNIX_DATA_DIR` / `XDG_CONFIG_HOME` 三个目录，把 `replay` provider 声明写入这份隔离配置，启动一个用完即弃的 daemon，跑 `rnix agtest tests/agtest/tier1/ --tier1`，并在退出时（无论成败）全部清理——因此绝不会撞上你常驻的 daemon。它**不属于 `make all`**：它跑的是真实的 spawn/daemon/VFS 全链路，与 `go test` 是不同的失败面，在 CI 中作为独立 job 运行。`--tier1` 标志会强制执行 Tier1 纪律（断言非空、只允许 `output` / `syscalls` 断言——禁止 `quality`——且使用 `replay` provider）。

### Tier2——advisory 活体套件（`make agtest-live`）

Tier2 用例（`tests/agtest/tier2/`）打**真实 LLM**，属于 **advisory**——不阻塞任何 CI 门禁。由于它们依赖真正非确定性的模型行为，因此可以使用 `quality`（LLM 裁判）断言；它们失败可能只是模型漂移、限流或网络抖动，而非代码回归。

```bash
make agtest-live   # Tier2，你的常驻 daemon + 真实 providers.yaml / API key
```

**经验法则**：能用脚本化响应复现的行为，就归 Tier1。Tier2 只留给"真实模型在这个 prompt 下大概率会做对某件事"这类本质上非确定性的问题。

### 失败 → 用例工作流

回归回路闭环的核心：用 `rnix agtest import` 把一次生产失败转成永久回归用例。

```
1. rnix ps -a --uuid          找到出问题进程的 UUID（或短 ID …xxxxxx）
2. rnix agtest import <uuid>  生成用例骨架 + 响应脚本到 tests/agtest/imported/
3. 人工 review               填入真实 assert:，核对 warning 注释
4. 移入 tests/agtest/tier1/    重命名为下一个 NN-slug（用例 + scripts/）
5. make agtest               验证新用例通过、且不破坏任何既有用例
```

`rnix agtest import` **直接从磁盘读取**进程的 `steps.jsonl` / `proc-info.json` / `events.jsonl`（无需 daemon），生成一份用例文件加一份回放响应脚本骨架。骨架**故意不可直接运行**：它只带注释形式的断言建议，因此 `agtest.ValidateTier1` 会一直拒绝它，直到人工读懂这次运行并写入真实断言。每一处"尽力重建"（无法解析的工具输入、猜测的工具名、legacy 字段回退）都会在文件顶部的 warning 注释里标出。输出落在 `tests/agtest/imported/`（已被 git 忽略），因此不会被误提交。

完整的标志/子命令参考见 [CLI 参考 › rnix agtest](/zh/reference/cli#rnix-agtest)。

---

## 相关文档

- [调试](/zh/guide/debugging) — 使用 gdb 进行交互式调试
- [智能体与 Skill](/zh/guide/agents-and-skills) — 智能体配置
- [配置](/zh/guide/configuration) — 提供商与全局设置
