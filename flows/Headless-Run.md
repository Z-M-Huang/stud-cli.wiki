# Headless Run

stud-cli invoked without an interactive TUI — typical for scripts, CI, and SM-driven batch runs. The headless posture interacts with the security mode and the presence (or absence) of an SM in specific, documented ways.

---

## The four combinations

The SM × mode × interactor decision table is canonical in [Headless and Interactor](../runtime/Headless-and-Interactor). The three runnable headless shapes are:

- **SM attached (any mode).** SM decides; interactor unused. Headless-safe.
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

The SM's stage-level `allowedTools` decides every tool call. No interactor needed. This is the **recommended headless posture for deterministic workflows**. See [State Machine Workflow](State-Machine-Workflow) for the full pipeline walkthrough and [Stage Executions](../core/Stage-Executions) for what happens when the LLM proposes a tool outside `allowedTools` in a headless session.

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

Fast and unsafe. `yolo` is recommended only inside a container or sandbox where the blast radius of a runaway tool call is bounded. Repeated here because readers may land cold: **`yolo` disables the work-plane approval gate, not the extension host sandbox — the extension host is unsandboxed in v1.** See [Security Modes](../security/Security-Modes), [Sandboxing](../security/Sandboxing), [Extension Isolation](../security/Extension-Isolation).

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

In `allowlist`, allowlisted tools run freely and non-allowlisted trigger the same failure on first attempt. See [Tool Approvals](../security/Tool-Approvals).

---

## Audit

- `SessionStart` includes the headless posture (`sm: <id|null>`, `mode`, `interactor: <id|null>`).
- `MissingInteractor` is a terminal audit event when the diagnostic escalates to a hard error on the first gated tool call.

See [Audit Trail](../operations/Audit-Trail).

---

## When to choose each posture

- **Deterministic batch / CI / unattended workflows** — SM + headless (Flow A). Attach the SM that models the workflow. Mode can be anything; stage `allowedTools` is what actually decides.
- **Ad-hoc local scripts inside a container** — no SM + `yolo` (Flow B). Accept the tradeoff.
- **Agentic runs that legitimately need human approval** — do not run headless. Start with an interactor attached (TUI, web UI, Slack bot, etc.).

---

## Related pages

- [Headless and Interactor](../runtime/Headless-and-Interactor)
- [Security Modes](../security/Security-Modes)
- [Tool Approvals](../security/Tool-Approvals)
- [State Machines](../contracts/State-Machines)
- [State Machine Workflow](State-Machine-Workflow)
- [Stage Executions](../core/Stage-Executions)
- [Sandboxing](../security/Sandboxing)
