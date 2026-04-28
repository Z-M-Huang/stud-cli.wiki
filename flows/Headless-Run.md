# Headless Run

stud-cli invoked without an interactive TUI — typical for scripts, CI, and SM-driven batch runs. The headless posture interacts with the security mode and the presence (or absence) of an SM in specific, documented ways.

---

## The four combinations

The SM × mode × interactor decision table is canonical in [Headless and Interactor](Headless-and-Interactor). The three runnable headless shapes are:

- **SM attached with a complete tool envelope (any mode).** In-envelope tool calls run without prompts. Out-of-envelope proposals still emit-and-halt unless `--yolo` is used.
- **No SM, `yolo`.** Tool calls proceed without prompts. Headless-safe.
- **No SM, `ask` / `allowlist`.** Fails at the first approval need. Misconfig.

Core emits a `MissingInteractor` diagnostic at session start when no SM and no interactor are present; it becomes a hard error on the first approval need.

---

## Flow A: SM + headless (recommended)

```mermaid
sequenceDiagram
    autonumber
    participant Script as script/CI
    participant Core
    participant StageExec as Stage execution
    participant LLM
    participant Tools
    Script->>Core: start with SM attached, no interactor
    Core->>StageExec: run first stage
    StageExec->>LLM: prompt with stage body + allowedTools
    LLM-->>StageExec: tool_call proposed
    StageExec->>StageExec: tool in stage allowedTools
    StageExec->>Tools: execute
    Tools-->>StageExec: result
    StageExec->>LLM: continue
    LLM-->>StageExec: completionTool call
    StageExec->>StageExec: Assert validates result
    StageExec-->>Core: Exit with stage result
    Core->>Core: SM Next(ctx) -> done
    Core-->>Script: session complete
```

The SM's stage-level `allowedTools` decides every in-envelope tool call. No interactor is needed when the workflow predeclares the full tool envelope. This is the **recommended headless posture for deterministic workflows**. See [State Machine Workflow](State-Machine-Workflow) for the full pipeline walkthrough and [Stage Executions](Stage-Executions) for what happens when the LLM proposes a tool outside `allowedTools` in a headless session.

---

## Flow B: no SM + `yolo` + headless

```mermaid
sequenceDiagram
    autonumber
    participant Script as script/CI
    participant Core
    participant LLM
    participant Tools
    Script->>Core: start, mode=yolo, no interactor, no SM
    Core->>LLM: request
    LLM-->>Core: tool_call proposed
    Core->>Core: "no SM — mode=yolo -> auto-approve"
    Core->>Tools: execute
    Tools-->>Core: result
    Core->>LLM: follow-up
    LLM-->>Core: final text
    Core-->>Script: session complete
```

Fast and unsafe. `yolo` is recommended only inside a container or sandbox where the blast radius of a runaway tool call is bounded. Repeated here because readers may land cold: **`yolo` disables the work-plane approval gate, not the extension host sandbox — the extension host is unsandboxed in v1.** See [Security Modes](Security-Modes), [Sandboxing](Sandboxing), [Extension Isolation](Extension-Isolation).

---

## Flow C: no SM + `ask`/`allowlist` + headless (fails)

```mermaid
sequenceDiagram
    autonumber
    participant Script as script/CI
    participant Core
    participant LLM
    Script->>Core: start, mode=ask, no interactor, no SM
    Core->>LLM: request
    LLM-->>Core: tool_call proposed
    Core->>Core: "mode=ask -> need interactor"
    Core-->>Script: "fail — MissingInteractor"
```

In `allowlist`, allowlisted tools run freely and non-allowlisted trigger the same failure on first attempt. See [Tool Approvals](Tool-Approvals).

---

## Audit

- `SessionStart` includes the headless posture (`sm: <id|null>`, `mode`, `interactor: <id|null>`).
- `MissingInteractor` is a terminal audit event when the diagnostic escalates to a hard error on the first gated tool call.

See [Audit Trail](Audit-Trail).

---

## When to choose each posture

- **Deterministic batch / CI / unattended workflows** — SM + headless (Flow A). Attach the SM that models the workflow. Mode can be anything; stage `allowedTools` is what actually decides.
- **Ad-hoc local scripts inside a container** — no SM + `yolo` (Flow B). Accept the tradeoff.
- **Agentic runs that legitimately need human approval** — do not run headless. Start with at least one active UI that has the `interactor` role (TUI, web UI, Slack bot, etc.).

---

## Related pages

- [Headless and Interactor](Headless-and-Interactor)
- [Security Modes](Security-Modes)
- [Tool Approvals](Tool-Approvals)
- [State Machines](State-Machines)
- [State Machine Workflow](State-Machine-Workflow)
- [Stage Executions](Stage-Executions)
- [Sandboxing](Sandboxing)
