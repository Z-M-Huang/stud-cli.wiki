# Bash

Bundled reference tool. Executes a shell command in a working directory with a declared timeout. Sensitivity: `shell`.

Reference only. Contract behavior lives in [Tools](../../contracts/Tools).

---

## Shape

| Field | Meaning |
|---|---|
| Name | `Bash` |
| Sensitivity | `shell` |
| `mayOutputSensitive` | `true` (shell may echo env values, keys, etc.). |
| Inputs | `command`, `cwd?`, `timeoutMs?`, `env?`. |
| Output | `{ stdout, stderr, exitCode, durationMs, signaled? }`. |

---

## Execution

```mermaid
flowchart TD
    Invoke[invoke] --> Prep[resolve cwd + env]
    Prep --> Spawn[spawn shell]
    Spawn --> Stream[stream stdout / stderr]
    Stream --> TO{timeout?}
    TO -->|hit| Kill[SIGTERM then SIGKILL<br/>after grace]
    TO -->|no| Exit[collect exit code]
    Exit --> Result[return result]
    Kill --> Result
```

- Default timeout: conservative per-platform (tens of seconds); caller may override up to a declared cap.
- Timeout escalation: SIGTERM, wait grace (≈ 2s), SIGKILL.
- `signaled` flag in output when the process died to a signal.

---

## Security notes

- **Sensitivity `shell`.** In `ask` mode the prompt clearly labels the call as `shell`. In `allowlist`, `Bash` rarely belongs on the list.
- **`mayOutputSensitive: true`.** Redacts environment-ish tokens in output per [Secrets Hygiene](../../security/Secrets-Hygiene). This is best-effort; a user running `echo $SECRET` gets what they asked for.
- **No sandbox in v1.** Bash runs with the process's own user; there is no chroot, jail, or syscall filter. Containerize for `yolo` or untrusted codebases. See [Sandboxing](../../security/Sandboxing).

---

## Observability

- `ToolInvocationProposed` / `Started` / `Succeeded` / `Failed` as per [Tools](../../contracts/Tools).
- Exit code and timing in the success payload.
- Stdout / stderr inlined in the result up to a declared size cap; oversize content is truncated with a marker. The **untruncated** output is available to loggers subscribing to per-tool streams.

---

## Failure classes

| Outcome | Class / code |
|---|---|
| Non-zero exit | Tool success, non-zero exit code returned. (The LLM decides how to react — core does not classify exit codes as errors.) |
| Timeout | `ToolTransient` / `ExecutionTimeout`. |
| Spawn failure | `ToolTerminal` / `SpawnFailed`. |
| Input validation (missing command) | `ToolTerminal` / `InputInvalid`. |

See [Error Model](../../core/Error-Model).

---

## Interaction with approvals

The approval path runs before spawn. SM / mode / guard hooks all see the proposed command. A guard hook may inspect `command` for dangerous patterns (e.g., `rm -rf /`) and deny. See [Tool Approvals](../../security/Tool-Approvals).

---

## Related pages

- [Tools (contract)](../../contracts/Tools)
- [Security Modes](../../security/Security-Modes)
- [Tool Approvals](../../security/Tool-Approvals)
- [Sandboxing](../../security/Sandboxing)
- [Secrets Hygiene](../../security/Secrets-Hygiene)
