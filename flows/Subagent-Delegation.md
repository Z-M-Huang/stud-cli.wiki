# Subagent Delegation

End-to-end flow showing the orchestrator's LLM delegating a sub-task to a [subagent session](Subagent-Sessions) via the bundled [`delegate` tool](Delegate-Tool). Traces three scenarios: a normal delegated run, an escalation for an out-of-envelope tool, and a headless halt.

This is a reference walkthrough. Normative behavior lives in [Subagent Sessions](Subagent-Sessions), [Interaction Protocol](Interaction-Protocol), [Tool Approvals](Tool-Approvals), [Headless and Interactor](Headless-and-Interactor), and [Audit Trail](Audit-Trail).

---

## Scenario 1 — Successful delegation, interactive

The user asks the orchestrator to "find the open Linear issues tagged `auth` and summarize them." The orchestrator decides to delegate the Linear-API portion to a subagent so its own context stays clean.

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant Orch as Orchestrator session
    participant Core
    participant TUI as Default TUI (interactor)
    participant Child as Child session (subagent)

    U->>Orch: "find open Linear issues tagged 'auth' and summarize"
    Orch->>Core: tool call delegate(prompt: "Find ... summarize", requestedEnvelope: ["http-request"])
    Core->>Core: validate envelope is subset of parent's manifest (passes)
    Core->>Core: validate depth (orchestrator depth=0, child would be depth=1, cap=1) (passes)
    Core->>TUI: Approve(delegate, approvalKey="delegate:depth=0:envelope=http-request")
    TUI->>U: prompt approve delegate
    U-->>TUI: approve
    TUI-->>Core: approved
    Core->>TUI: approveSubagentEnvelope(subagentId, envelope=["http-request"], promptSummary, model)
    TUI->>U: prompt approve envelope (shows envelope, prompt summary, depth chip)
    U-->>TUI: approve
    TUI-->>Core: approved (with optional note)
    Core->>Child: open child session<br/>inherit mode, provider, interactors, trust, --yolo<br/>seed envelope
    Note over Child: SubagentSpawned audit + event emitted
    Child->>Core: ProviderRequestStarted(subagentId, ...)
    Child->>Child: LLM response: tool call http-request(...)
    Child->>Core: tool call http-request (in envelope, mode-gate bypassed, guard hooks run)
    Core-->>Child: result rows
    Child->>Child: LLM response: tool call http-request(...) (next page)
    Child->>Core: tool call http-request (in envelope)
    Core-->>Child: result rows
    Child->>Child: LLM response: text only — "Found 4 issues..."
    Note over Child: SubagentCompleted audit + event emitted
    Core-->>Orch: tool result { result: "Found 4 issues...", subagentId, transcriptRef }
    Orch->>U: assistant text: "Here are the open auth issues: ..."
```

**What the user saw in order:**

1. The `delegate` tool call prompt — "Allow `delegate` (envelope: http-request)?" Approved once.
2. The `approveSubagentEnvelope` prompt — "Subagent X requests envelope `[http-request]`. Task: 'Find open Linear issues...' Approve?" Approved once.
3. The Subagents panel showed a card for the subagent with state `running` and the live tool-invocation count.
4. The subagent's card faded after `SubagentCompleted` and the orchestrator continued in the main transcript.

**No further prompts** — every Linear-API tool call inside the subagent ran in-envelope and bypassed the mode gate (guard hooks still ran).

**Audit trail produced (orchestrator session):**

- `ToolCallApproved` for `delegate` invocation (correlationId T1).
- `SubagentEnvelopeApproved` (subagentId S1, with verbatim requested + approved envelopes).
- `SubagentSpawned` (subagentId S1, parentSessionId O1, depth 1).

**Audit trail produced (child session):**

- `SessionStarted`, `SessionTurnStart` (with `parentSessionId: O1`, `subagentId: S1`).
- Two `ToolCallApproved` records (each with `decider: subagent-envelope` per [Tool Approvals § Subagent envelope and child-session approvals](Tool-Approvals#subagent-envelope-and-child-session-approvals); the decider is **not** `sm` — subagents are orthogonal to SM authority).
- Two `ToolCallSucceeded` records.
- `ProviderResponse` and `SessionTurnEnd`.
- `SubagentCompleted` (in the orchestrator session's audit, with `parentSessionId: O1`, `subagentId: S1`, result digest).

---

## Scenario 2 — Out-of-envelope escalation inside the subagent

Same starting point, but the orchestrator asks the subagent to "find the issues, then write a summary file to disk":

```
delegate(
  prompt: "Find open Linear 'auth' issues and write a summary to docs/auth-issues.md",
  requestedEnvelope: ["http-request"]
)
```

The user approves the envelope (only `http-request` was pre-authorized). The subagent makes its `http-request` calls in-envelope, then proposes a `write` tool call — out of envelope.

```mermaid
sequenceDiagram
    autonumber
    participant Child as Child session
    participant Core
    participant TUI as Default TUI
    participant U as User

    Child->>Child: LLM response: tool call write(path: "docs/auth-issues.md", ...)
    Child->>Core: tool call write (out of envelope)
    Core->>Core: evaluate inherited mode gate (parent's mode = ask)
    Core->>TUI: Approve(write, approvalKey="write:docs/*", subagentId)
    Note over TUI: dialog displays subagentId chip<br/>and subagent label
    TUI->>U: prompt approve write — by subagent X
    Note over Core: SubagentEscalated audit + event emitted
    U-->>TUI: approve
    TUI-->>Core: approved (cached for the session under the child's approval cache)
    Core->>Child: write tool call runs
    Child->>Child: LLM response: text only — "Wrote summary to docs/auth-issues.md"
```

**What changed compared to scenario 1:**

- The user saw an additional `Approve` prompt mid-run — for the out-of-envelope `write` call. The dialog made it clear the prompt was from the subagent (chip + label).
- A `SubagentEscalated` audit + event was emitted; the subagent's card showed `escalations: 1`.
- The `write` approval cached on the **child session's** approval cache, not the orchestrator's. A second `write` call to the same approval-key inside this subagent would not re-prompt; a `write` call from the orchestrator session itself would still prompt under the orchestrator's own cache.

**Why not widen the envelope post-spawn?** v1 limitation — there is no `grantSubagentTool` interaction kind. Mid-run envelope amendment is out of scope. The inherited mode gate is the v1 escalation path.

---

## Scenario 3 — Headless halt at envelope approval

Same `delegate` call, but the parent session was launched as `stud --headless` (no `--yolo`).

```mermaid
sequenceDiagram
    autonumber
    participant Orch as Orchestrator session
    participant Core
    participant Headless as headless emit-and-halt

    Orch->>Core: tool call delegate(prompt: "...", requestedEnvelope: ["http-request"])
    Core->>Core: validate envelope (passes), depth (passes)
    Core->>Core: SM precedence on delegate proposal (no SM attached)
    Core->>Core: mode gate for delegate (mode = ask, no interactor)
    Core->>Headless: HeadlessInteractionRequired(Approve, delegate)
    Note over Core: parent's turn halts on the delegate Approve request<br/>per uniform Q-7 rule
    Core-->>Orch: turn halted; never reaches approveSubagentEnvelope
```

The orchestrator's turn halts at the `delegate` invocation's approval gate before the envelope-approval IP request even fires. `--yolo` is the only escape: re-launch with `stud --headless --yolo` and:

- The `delegate` invocation auto-approves (no prompt).
- The `approveSubagentEnvelope` request also auto-approves.
- The child session opens; every IP request inside the child also auto-approves under the inherited `--yolo`.
- The subagent runs to completion or fails on a non-IP error (provider failure, etc.).

If only the envelope approval is what halts (e.g., the `delegate` invocation itself ran in `mode: yolo` but the spawn-time envelope still needs approval), the same emit-and-halt rule applies to the `approveSubagentEnvelope` request. The orchestrator's `delegate` tool call observes the halt as a `haltStatus` return value with `requestKind: "approveSubagentEnvelope"` and `decision: "halt"`.

---

## Scenario 4 — Cancellation cascade

The user runs `/cancel` while the orchestrator is mid-turn with a subagent in flight.

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant Orch as Orchestrator session
    participant Core
    participant Child as Child session

    U->>Orch: /cancel
    Orch->>Core: cancel parent turn
    Core->>Child: strict cancel (parent session cancel cascades to child)
    Note over Child: in-flight tool calls receive Cancelled error<br/>child transcript discarded<br/>SubagentAborted audit emitted
    Core-->>Orch: delegate tool returns { aborted: { reason: "parentCancel", subagentId } }
    Orch->>Core: parent turn ends (cancelled)
```

The cascade is `Session → Child Session → Turn → Stage → Tool` per [Concurrency and Cancellation § Cancellation scopes](Concurrency-and-Cancellation#cancellation-scopes). The orchestrator's `delegate` tool call observes the abort and the parent turn ends cleanly. The child session's transcript is discarded; only the audit trail records that the subagent existed.

---

## Related pages

- [Subagent Sessions](Subagent-Sessions) — normative architecture
- [Delegate Tool](Delegate-Tool) — bundled tool spec
- [Tool Approvals](Tool-Approvals) — subagent envelope and child-session approvals
- [Interaction Protocol](Interaction-Protocol) — `approveSubagentEnvelope` kind
- [Headless and Interactor](Headless-and-Interactor) — emit-and-halt for subagent IP requests
- [Audit Trail](Audit-Trail) — `SubagentExecution` audit class
- [Default TUI](Default-TUI) — Subagents panel and dialog attribution
- [Concurrency and Cancellation](Concurrency-and-Cancellation) — cascade and caps
- [Headless Run](Headless-Run) — the broader headless flow context
