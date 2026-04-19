# Ralph — A State-Machine-Driven Workflow

A business-story retelling of a deterministic-process SM. Ralph is an imaginary code-review SM the team keeps in their global config. Ralph is not a feature of stud-cli — it is an illustration of what an SM extension **can** look like, and why the SM category exists.

---

## The problem Ralph solves

A team uses coding agents for code review. Every time they ask an agent to "review this PR":

- Sometimes it reads the whole repo. Sometimes it reads three files.
- Sometimes it writes a concise summary. Sometimes it rewrites half the code.
- Sometimes it stops at a plan. Sometimes it tries to ship.
- Different reviewers see different review styles because the LLM drifted.

The team wants **determinism of process**, not determinism of output. The review should always:

1. Read the diff and relevant files.
2. Produce a structured review with a fixed schema — summary, issues, recommendation.
3. Stop. No edits. No commits.

Without an SM, the LLM decides when to move between these phases. With Ralph attached as an SM, **the stage definition decides**.

---

## Ralph as a one-stage self-looping SM

The simplest possible Ralph is a single stage. The stage's `Act` phase self-loops across many LLM turns until the model calls `submit_review` with a schema-valid payload. `Assert` verifies the structure; if the review fails semantic checks, Assert returns `retry` and `Act` re-enters for another attempt within the same stage execution. `Next()` returns an empty successor list — the workflow is one stage, done when Assert is `ok`.

```mermaid
flowchart LR
    Start((session start)) --> Setup[Setup]
    Setup --> Init[Init]
    Init --> Gate[CheckGate]
    Gate -->|proceed| Act["Act: bounded LLM loop"]
    Act -->|submit_review called<br/>or turnCap| Assert[Assert]
    Assert -->|retry| Act
    Assert -->|ok or fail| Exit[Exit]
    Exit --> Next[Next returns empty]
    Next --> Done((workflow complete))
```

The stage definition:

```markdown
---
id: review
name: Code review
allowedTools: ["Read", "Grep", "Glob", "Diff"]
completionTool: submit_review
completionSchema:
  type: object
  required: [summary, issues, recommendation]
  properties:
    summary: { type: string, minLength: 20 }
    issues:
      type: array
      items:
        type: object
        required: [severity, text]
        properties:
          severity: { enum: ["blocker", "major", "minor", "nit"] }
          text: { type: string }
    recommendation: { enum: ["approve", "request-changes", "comment"] }
retryPolicy:
  maxAttempts: 3
  backoff: none
turnCap: 60
resolutionPolicy: retry-later
---

You are reviewing pull request {{ctx.pr}} on behalf of the user.

Use the read tools to load the diff and any files you need. When you have a
complete picture, call `submit_review` with a structured review.

Do not propose edits. Do not run shell commands. This stage is read-only.
```

Mutating tools (`Edit`, `Write`, shelling out to `git commit`) are not in `allowedTools`, so Ralph blocks them by construction — even in `yolo` mode. See the safety-critical [precedence invariant](../contracts/State-Machines#precedence-invariants).

---

## A Ralph session

```mermaid
sequenceDiagram
    autonumber
    actor Reviewer
    participant Orchestrator as orchestrator session
    participant Stage as review stage execution
    participant LLM

    Reviewer->>Orchestrator: "/sm attach Ralph"
    Reviewer->>Orchestrator: "review PR 481"
    Orchestrator->>Stage: Setup with ctx.pr
    Stage->>LLM: Init with review prompt
    LLM-->>Stage: Glob plus Read plus Diff plus Grep calls
    Stage->>Stage: each call gated by allowedTools, all allowed
    LLM-->>Stage: call submit_review with payload
    Stage->>Stage: parse completionSchema
    Stage->>Stage: Assert reviews the structure and returns ok
    Stage->>Orchestrator: Exit with the review
    Orchestrator-->>Reviewer: render the review, workflow done
```

What the reviewer sees: the same shape every time — structured summary, issues, recommendation. What Ralph guarantees: no mutating tool can fire (authoring is missing from `allowedTools`), no free-form drift (the completion schema is enforced), no runaway loops (turnCap caps at 60 LLM turns per attempt, maxAttempts=3).

---

## Why SM, not prompt engineering

A sufficiently detailed system prompt can tell the LLM to follow this phase. In practice, over a long transcript, the LLM drifts:

- It starts editing files because it thought the user implied it.
- It skips the structured summary and writes prose.
- It silently expands scope mid-response.

Ralph makes those drifts **structurally impossible** in two ways:

1. **`allowedTools` is the tool authority.** The LLM cannot `Edit` because there is no `Edit` for it to call in this stage's transcript.
2. **`completionSchema` is the output authority.** A free-form prose review never reaches the user — the stage only exits through a schema-valid `submit_review` call, or with a cap-hit/retry verdict that the SM author handles in `Assert`.

See [LLM vs SM Orchestration](LLM-vs-SM-Orchestration).

---

## Growing Ralph into a pipeline

The one-stage Ralph above is sufficient for most review workflows. Teams that want richer control can grow the pipeline:

- **Two stages.** `plan → review`. `plan` writes a reviewer-facing intent (what will be reviewed, what criteria); `review` executes against that plan.
- **Parallel stages.** `plan → (test-impact | security | style) → consolidate`. Each sibling reviews one angle; a `join` stage consolidates.
- **Human-in-the-loop.** A stage that uses `grantStageTool` to request a one-shot `AskUser` call for reviewer confirmation before moving on.

The one-stage template is a good starting point; additional stages are additive. See [State Machine Workflow](../flows/State-Machine-Workflow) for the multi-stage template.

---

## What Ralph is not

- **Not a workflow engine across sessions.** One attached SM per session. Resuming re-attaches Ralph (manifest records it).
- **Not a replacement for commands.** Commands (`/save`, `/reload`, `/model`, `/tools`) are orthogonal and still work while Ralph runs.
- **Not a filter on the LLM's text.** Ralph's `Assert` reads the parsed `completionSchema` payload, not the prose. The workflow author writes deterministic Assert code.

See [State Machines contract](../contracts/State-Machines).

---

## What Ralph costs

- The workflow author wrote Ralph. SM is code and a stage definition; the team now owns them.
- The LLM is less "creative" in this stage. That is the point.
- Determinism is not absolute — the LLM still produces non-deterministic prose inside the schema, compaction may still fire, tools may read a changing filesystem. Ralph's determinism is **of process**, not of output.

See [Determinism and Ordering](../runtime/Determinism-and-Ordering).

---

## The business case

Teams that adopt an SM like Ralph report:

- Fewer review-cycle surprises — every reviewer sees the same review structure.
- Less moderation work — the stage's `allowedTools` enforces the "no edits, no commits" rule by contract.
- Reproducible audits — every stage entry, gate outcome, grant request, and exit is recorded; why Ralph accepted or retried a review is a deterministic function of the structured payload, not LLM vibes.

Ralph is one SM. A team may ship many — onboarding walkthrough, release-note drafter, incident-review post-mortem. Each is a small program in the SM category, a handful of stage definitions, attached at session start.

---

## Related pages

- [State Machines contract](../contracts/State-Machines)
- [SM Stage Lifecycle](../contracts/SM-Stage-Lifecycle)
- [Stage Definitions](../contracts/Stage-Definitions)
- [State Machine Workflow flow](../flows/State-Machine-Workflow)
- [LLM vs SM Orchestration](LLM-vs-SM-Orchestration)
- [Determinism and Ordering](../runtime/Determinism-and-Ordering)
- [Tool Approvals](../security/Tool-Approvals)
