# Parallel Tool Approvals

The LLM proposes multiple tool calls in a single turn. Each proposed call needs an approval decision. stud-cli **serializes approval prompts through the single active interactor**, while the tools themselves may still execute in parallel once each approval is in hand.

---

## Setup

- TUI is the active interactor.
- Mode: `ask`.
- No SM attached.
- The model returns three tool calls in one response: `Grep`, `Edit`, `Bash`.

---

## Sequence

```mermaid
sequenceDiagram
    autonumber
    participant Core
    participant TUI
    participant User
    participant Tools as tool executors
    Core->>Core: turn produced 3 tool_calls
    Core->>Core: enqueue approvals in proposal order
    Core->>TUI: InteractionRequest(Grep, args)
    TUI->>User: approve Grep?
    User-->>TUI: approve
    TUI-->>Core: approved
    Core->>Core: "dequeue — enqueue Grep execution"
    Core->>TUI: InteractionRequest(Edit, args)
    TUI->>User: approve Edit?
    User-->>TUI: approve
    TUI-->>Core: approved
    Core->>Core: "dequeue — enqueue Edit execution"
    Core->>TUI: InteractionRequest(Bash, args)
    TUI->>User: approve Bash?
    User-->>TUI: deny
    TUI-->>Core: deny
    par
        Core->>Tools: Grep
        Tools-->>Core: matches
    and
        Core->>Tools: Edit
        Tools-->>Core: edited
    end
    Note over Core: Bash not executed — returns UserDenied to LLM in follow-up
    Core->>Core: all tool results collected
    Core->>Core: follow-up request with 3 tool results (2 ok, 1 denied)
```

---

## Why serialize approvals

The interactor is a shared human surface. Rendering three simultaneous approval prompts:

- Forces the user into a context switch per prompt.
- Makes denial intent ambiguous ("deny all" vs "deny this one").
- Clobbers terminal output.

Serializing matches how a human reviews — one decision at a time, in proposal order — and gives each prompt clear context. Parallelism returns at execution time, where it matters for throughput.

---

## Why parallel execution

Once approved, tool calls have no mutual dependency. Running them serially would double or triple latency for no safety gain. Core schedules approved tools concurrently and joins their results before composing the follow-up request.

**Caveat:** the user is responsible for knowing whether tools have filesystem or process conflicts. Two concurrent `Edit` calls targeting the same file will race. stud-cli does not detect this in v1 — the SM or the user is the guard.

---

## Denial shapes

A denial on any single tool does not cancel the others. The denied tool's call is replied to with a typed error in the follow-up (`UserDenied` or `GuardDenied`). The LLM sees which calls succeeded, which failed, and which the user rejected, and decides how to proceed.

A `denyAll` response short-circuits the queue — remaining pending approvals are auto-denied, no further prompts appear. See [Tool Approvals](../security/Tool-Approvals).

---

## SM precedence

If an SM is attached and the current turn is a [stage execution](../core/Stage-Executions), each proposed tool call is first checked against the stage's `allowedTools` and any matching [`grantStageTool`](../core/Interaction-Protocol#grantstagetool) token:

- In-envelope or token-consuming → **SM-approve**; the security-mode gate is bypassed. Guard hooks still run.
- Out-of-envelope → core auto-issues one `grantStageTool` interaction (not a mode-gate `Approve`). If granted, a single-use token covers exactly this proposal; on deny or in a headless session, a typed denied-tool-call result returns to the LLM and the stage continues.

Approval serialization applies per `TOOL_CALL` as usual — only one `grantStageTool` prompt is in flight at a time. See [State Machines](../contracts/State-Machines) for the canonical precedence rule.

---

## Audit

- One approval record per tool call, each with a correlation ID.
- A turn-level correlation threads all three records to the same turn.
- Denials carry the tool name, decider, and reason.

See [Audit Trail](../operations/Audit-Trail).

---

## Related pages

- [Interaction Protocol](../core/Interaction-Protocol)
- [Tool Approvals](../security/Tool-Approvals)
- [Concurrency and Cancellation](../core/Concurrency-and-Cancellation)
- [Tool-Call-Cycle](Tool-Call-Cycle)
- [Headless-Run](Headless-Run)
