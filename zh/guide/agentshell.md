# AgentShell 脚本

AgentShell 是 Rnix 编排智能体的脚本语言，支持管道、变量、条件、循环、函数和并行执行。

---

## 快速示例

```bash
# 串联智能体
spawn "Analyze ./src/main.go" --agent=analyst | spawn "Write documentation from the analysis"

# 保存结果并据此处理
check = spawn "Check the code quality of ./src" --agent=analyst
if $check.exitcode == 0
  spawn "Write a report from this: $check"
else
  spawn "Find out why the check failed"
end

# 同时运行多个智能体
parallel
  spawn "Analyze the frontend" --agent=analyst
  spawn "Analyze the backend" --agent=analyst
end
```

单条语句或管道不用写成文件：

```bash
rnix -i 'spawn "Analyze ./src" | spawn "Write documentation"'
```

---

## spawn

`spawn "<意图>"` 启动一个智能体并等它结束。参数用 `=` 连接：

| 参数 | 说明 |
|------|------|
| `--agent=<name>` | 智能体定义 |
| `--model=<name>`、`--provider=<name>` | 模型和 provider |
| `--fallback-model=<name>`、`--fallback-provider=<name>` | 首选不可用时使用 |
| `--effort=<level>` | 推理强度，原样传给 provider |
| `--tools=<A,B>` | 智能体只能使用这些工具，例如 `--tools=Read,Grep`。子智能体会继承限制；CLI provider 不受约束 |
| `--result-last-line` | 只保留回答里最后一个非空行 |

值里有空格时加引号：`--model="my model"`。

### 保存结果

写成 `name = spawn ...` 时，智能体失败脚本也会继续，所以要自己检查退出码：

| 写法 | 内容 |
|------|------|
| `$name`、`${name}`、`$name.result` | 回答 |
| `$name.exitcode` | 成功时为 `0` |

后两种写在字符串里时要加花括号：`${name.exitcode}`。

### 智能体失败时

**没有**赋值给变量的 `spawn` 或管道失败时，脚本结束，在循环、函数和 `source` 的文件里也一样。`on-error` 会改为运行另一个智能体，它成功后脚本继续：

```bash
spawn "Run the migration" on-error spawn "Undo the migration and explain what went wrong"
```

---

## 管道

```bash
spawn "Analyze ./src" | spawn "Write documentation" | spawn "Check the text"
```

前一个智能体的结果会放在后一个的意图前面：

```
[PIPE_INPUT]
<result of the previous agent>
[/PIPE_INPUT]

<intent of this agent>
```

某个智能体失败时，后面的不再运行。

---

## 变量

```bash
export TARGET=./src/main.go
export MODEL="haiku"
spawn "Analyze ${TARGET} for security problems" --model=$MODEL
```

- `export NAME=value` 的 `=` 两边不能有空格。你的 shell 里的环境变量也可以直接用。
- `$NAME` 和 `${NAME}` 可以用在意图和参数值里。要写美元符号本身，用 `\$`。
- `spawn` 里用到没定义的变量会报错。

---

## 控制结构

代码块都以 `end` 结束。条件用 `==` 或 `!=` 比较，左边必须是变量，右边有空格时加引号。没有算术运算，也没有 `break`。

### if / else

```bash
review = spawn "Review ./src. Answer PASS or FAIL in the last line" --result-last-line
if $review == PASS
  spawn "Write the release notes"
else
  spawn "Fix the problems in ./src"
end
```

### for

```bash
files = ["main.go", "server.go", "handler.go"]
for file in $files
  spawn "Analyze ./src/${file}" --agent=analyst
end

for lang in en de fr
  spawn "Translate README.md to ${lang}"
end
```

### while

```bash
export STATUS=PENDING
while $STATUS != DONE
  check = spawn "Is the deployment finished? Answer DONE or PENDING in the last line" --result-last-line
  export STATUS=$check
  sleep 30s
end
```

`while` 循环超过 10,000 轮会报错结束。

---

## 函数

```bash
fn analyze(target, focus)
  report = spawn "Analyze ${target}, focus on ${focus}" --agent=analyst
  return $report
end

security = analyze("./src/main.go", "security")
spawn "Summarize: ${security}"
```

函数要定义在文件的最外层，用 `return` 返回一个值。

---

## 数组和映射

```bash
files = ["main.go", "server.go"]
append($files, "utils.go")
files[0] = "cmd/main.go"
count = len($files)
spawn "Start with ${files[0]}, one of ${count} files"

config = {model: "haiku", focus: "performance"}
config.focus = "security"
names = keys($config)
spawn "Analyze ./src, focus on ${config.focus}" --model=${config.model}
```

| 函数 | 结果 |
|------|------|
| `len($x)` | 元素个数，字符串则为字符数 |
| `append($array, value)` | 添加一个元素 |
| `keys($map)` | 由所有键组成的数组 |

---

## 并行执行

```bash
parallel
  front = spawn "Analyze the frontend"
  back = spawn "Analyze the backend" on-error spawn "Summarize what is known about the backend"
  spawn "Collect the numbers" | spawn "Draw a table from them"
end
spawn "Compare. Frontend: ${front} Backend: ${back}"
```

`parallel` 块里只能写 `spawn` 和管道，全部结束后脚本才继续。没有赋值给变量的任务失败时，脚本后面的部分照常运行，但最后算作失败。

---

## 内置命令

| 命令 | 说明 |
|------|------|
| `wait <pid>` | 等待一个进程 |
| `sleep <时长>` | 暂停，例如 `sleep 5s`、`sleep 2m` |
| `exit <code>` | 结束脚本，非 0 表示失败 |
| `source <file>` | 在这里运行另一个脚本 |

---

## 脚本文件

```bash
#!/usr/bin/env -S rnix run
# review.ash

analysis = spawn "Analyze ${RNIX_ARG_0}" --agent=analyst
if $analysis.exitcode != 0
  exit 1
end
spawn "Write improvements for this analysis: ${analysis}" | spawn "Check the text for mistakes"
```

```bash
rnix run review.ash ./src/main.go

chmod +x review.ash
./review.ash ./src/main.go
```

参数放在 `RNIX_ARG_0`、`RNIX_ARG_1`……里，全部参数在 `RNIX_ARGS` 里。`RNIX_SCRIPT_FILE` 和 `RNIX_SCRIPT_DIR` 是脚本的位置。

按 Ctrl+C 会暂停脚本，Rnix 会打印继续它的命令 `rnix resume <uuid>`。

### 拆分脚本

```bash
# lib/helpers.ash
fn analyze(target)
  report = spawn "Analyze ${target}" --agent=analyst
  return $report
end
```

```bash
# main.ash
source "lib/helpers.ash"
report = analyze("./src/main.go")
spawn "Write a summary of ${report}"
```

相对路径从写有 `source` 的文件所在目录算起。各文件共用变量。

---

## 相关文档

- [Compose 编排](/zh/guide/compose) — 用 YAML 定义工作流
- [意图系统](/zh/guide/intent-system) — 由 LLM 规划子任务
- [智能体与技能](/zh/guide/agents-and-skills) — 智能体配置
- [参考手册](/zh/reference/) — 完整的 CLI 命令参考
