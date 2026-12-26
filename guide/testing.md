# Regression Testing (agtest)

`rnix agtest` runs agents against test cases written in YAML and checks what they answer and what they do.

---

## Overview

LLM output differs from run to run, so tests compare properties instead of exact text. A case can check three things:

| Assertion | Checks |
|-----------|--------|
| `output` | Whether the answer contains or does not contain certain text |
| `syscalls` | Whether the process made or avoided certain syscalls |
| `quality` | Whether another LLM considers the answer good enough |

---

## Test Case Definition

A file contains one suite with any number of cases:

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

| Field | Description |
|-------|-------------|
| `version` | Must be `"1.0"` |
| `name` | Name of the case |
| `intent` | Task for the agent (required) |
| `agent` | `name` or `provider` is required; also `model`, `skills`, `context_budget` |
| `timeout` | Time limit in milliseconds (default 60000). The process is stopped when it is reached |
| `skip` | `true` leaves the case out |
| `assert` | What to check |

Unknown fields are reported as errors, so typing mistakes do not go unnoticed. A case without `assert` passes when the process exits with 0.

---

## Assertion Types

### Output Assertions

`contains` and `not_contains` are lists of texts. All of the first must appear in the answer, and none of the second.

### Syscall Assertions

`includes` and `excludes` are lists of syscall names as shown by [`rnix strace`](/guide/debugging). The order is not checked.

### Quality Assertions

`criteria` describes in plain words what a good answer looks like. A separate process on the default provider judges the first 4000 characters of the answer. This costs tokens and depends on the judging model, so use it only where text checks are not enough.

---

## Running Tests

```bash
# Run all tests in a file or directory
rnix agtest tests/code-review.yaml
rnix agtest tests/

# Only check the files, run nothing
rnix agtest tests/ --dry-run

# Longer default time limit (milliseconds)
rnix agtest tests/ --timeout 120000

# JSON output for CI
rnix agtest tests/ --json
```

The daemon must be running, except with `--dry-run`. Cases run one after another. For a directory, all `.yaml` and `.yml` files directly in it are used.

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

The exit code is 1 if any case failed or could not be run.

### JSON Report

Shortened to one case:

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

## Agent Behavior Regression (agtest) {#agent-behavior-regression-agtest}

Beyond ad-hoc suites, Rnix ships a two-tier regression framework whose goal is a closed feedback loop: **every time an agent misbehaves, the test suite grows**. The two tiers trade determinism against fidelity.

### Tier1 — offline replay gate (`make agtest`)

Tier1 cases (`tests/agtest/tier1/`) are **deterministic, offline, and fast (< 5 min)** — the PR-level gate. They never touch a real provider or API key: LLM responses are scripted by a **replay driver**, so the same input always produces the same run. Each case is a `NN-slug.yaml` paired with a `scripts/NN-slug.responses.yaml` response script.

```bash
make agtest        # Tier1, isolated daemon, seconds to tens of seconds
```

`make agtest` runs the suite against a **fully isolated daemon**: it provisions temporary `XDG_RUNTIME_DIR` / `RNIX_DATA_DIR` / `XDG_CONFIG_HOME` directories, declares the `replay` provider into that isolated config, starts a throwaway daemon, runs `rnix agtest tests/agtest/tier1/ --tier1`, and tears everything down on exit (success or failure) — so it never collides with your ambient daemon. It is **not part of `make all`**: it exercises the real spawn/daemon/VFS path, a different failure surface from `go test`, and runs as an independent CI job. The `--tier1` flag enforces the Tier1 discipline (non-empty assertions, only `output` / `syscalls` assertions — no `quality` — and the `replay` provider).

### Tier2 — advisory live suite (`make agtest-live`)

Tier2 cases (`tests/agtest/tier2/`) run against a **real LLM** and are **advisory** — they block no CI gate. Because they depend on genuinely non-deterministic model behavior, they may use `quality` (LLM-judge) assertions, and a failure may just mean model drift, rate limiting, or a network hiccup rather than a code regression.

```bash
make agtest-live   # Tier2, your ambient daemon + real providers.yaml / API key
```

**Rule of thumb**: if a behavior can be reproduced with a scripted response, it belongs in Tier1. Reserve Tier2 for the essentially non-deterministic question of "does the real model usually do the right thing under this prompt?"

### Failure → case workflow

The core of the closed loop: turn a production failure into a permanent regression case with `rnix agtest import`.

```
1. rnix ps -a --uuid          Find the UUID (or the short id, …xxxxxx) of the offending process
2. rnix agtest import <uuid>  Generate case skeleton + response script into tests/agtest/imported/
3. Human review              Fill in real assert:, check the warning comments
4. Move into tests/agtest/tier1/   Rename to the next NN-slug (case + scripts/)
5. make agtest               Verify the new case passes and breaks nothing
```

`rnix agtest import` reads the process's persisted `steps.jsonl` / `proc-info.json` / `events.jsonl` **directly from disk** — no daemon required — and writes a case-file plus a replay response-script skeleton. The skeleton is **intentionally not runnable**: it carries only commented-out assertion suggestions, so `agtest.ValidateTier1` rejects it until a human reads the run and writes real assertions. Every "best-effort reconstruction" (unparseable tool input, guessed tool name, legacy-field fallback) is flagged in a warning comment at the top of the file. The output lands in `tests/agtest/imported/` (git-ignored) so nothing is committed by accident.

See [CLI Reference › rnix agtest](/reference/cli#rnix-agtest) for the full flag/subcommand reference.

---

## Related Documentation

- [Debugging](/guide/debugging) — Interactive debugging with gdb
- [Agents & Skills](/guide/agents-and-skills) — Agent configuration
- [Configuration](/guide/configuration) — Providers and global settings
