# LLM vs SM Orchestration

A side-by-side comparison of the same workflow run two ways: with the LLM as the orchestrator (the default in most agent CLIs) and with a State Machine as the orchestrator (stud-cli's thesis).

---

## The workflow

A small refactor: rename a function `getUser` to `loadUser` across a codebase, verify tests pass, commit.

---

## LLM-orchestrated

```mermaid
flowchart LR
    start((user asks for rename))
    start --> step1["LLM: grep for getUser"]
    step1 --> step2["LLM: edit files"]
    step2 --> step3{"LLM decides: tests?"}
    step3 -- "sometimes" --> tests[LLM runs tests]
    step3 -- "sometimes" --> commit[LLM commits]
    tests --> commit
    commit --> done((done))
```

The LLM chooses **whether**, **when**, and **how** to run tests before committing. It also chooses whether to commit at all. Sometimes the run is perfect. Sometimes tests are skipped. Sometimes the commit message is "refactor." Sometimes it is six paragraphs long.

Observed failure modes, from experience across CLI agents:

- Skipped verification steps when the LLM "felt confident."
- Committed broken code when tests errored in an unfamiliar way.
- Moved on to unrelated changes because the LLM inferred them from the rename.
- Asked for approval at different points in different runs — hard for a reviewer to build a routine.

The process is an emergent property of prompts, model moods, and context. It is **not** a contract.

---

## SM-orchestrated

```mermaid
flowchart LR
    start((user asks for rename))
    start --> plan[Plan stage]
    plan --> planAct["Act: Grep and propose plan<br/>allowedTools: Read, Grep, Glob"]
    planAct --> planAssert["Assert: plan schema ok"]
    planAssert --> edit[Edit stage]
    edit --> editAct["Act: Edit files<br/>allowedTools: Read, Grep, Edit, Write"]
    editAct --> editAssert["Assert: diff non-empty"]
    editAssert --> verify[Verify stage]
    verify --> verifyAct["Act: run tests<br/>allowedTools: Bash read-only set"]
    verifyAct --> verifyAssert{tests pass?}
    verifyAssert -- "yes" --> commit[Commit stage]
    verifyAssert -- "no" --> editRetry["Next returns Edit again"]
    commit --> commitAct["Act: commit<br/>allowedTools: Bash commit subset"]
    commitAct --> done((done))
    editRetry --> edit
```

Each box is a stage — a fresh LLM transcript with its own `allowedTools`, `completionTool`, and `completionSchema`. The SM's `Next()` code owns the transitions: after `Verify.Exit`, `Next()` inspects the `StageResult` and either returns `Commit` or loops back to `Edit`. Tests **must** run before commit — `Next()` refuses to schedule `Commit` without a passing `StageResult` from `Verify`. The commit message format is enforced by `Commit`'s `completionSchema`.

What the reviewer sees is the **same shape** every time: plan, edits, tests, commit. That shape is a contract.

---

## Side-by-side

| Dimension | LLM-orchestrated | SM-orchestrated |
|---|---|---|
| **Phase ordering** | Emergent from the LLM's choices | Deterministic transitions in code |
| **Verification step** | May be skipped on a "confident" run | Structurally required; SM refuses to advance without it |
| **Approval surface** | Inconsistent; may ask, may not | Consistent; SM decides where approvals fire |
| **Commit policy** | LLM's choice | SM enforces canonical form |
| **Replay / review** | Hard to compare runs | Every run has the same shape; diffs are readable |
| **Freedom for the LLM** | High — and that's the bug | Bounded to each phase's tool set |
| **Cost to set up** | Prompt engineering | Writing an SM (code) |
| **Cost to maintain** | Re-prompt-engineering on every model/version change | Stable; SM ages with the codebase |
| **Who owns the process** | Whoever wrote the prompt, implicitly | Whoever maintains the SM, explicitly |

---

## When the LLM-orchestrated path is right

- Exploratory work, where the phases are not known in advance.
- One-off tasks, where the cost of writing an SM exceeds the value of repeatability.
- Greenfield prototyping, where process discipline slows you down.

stud-cli supports this path — the [Default-Chat](../flows/Default-Chat) and [Tool-Call-Cycle](../flows/Tool-Call-Cycle) flows are LLM-orchestrated with no SM attached. There is no SM tax for ad-hoc work.

---

## When the SM-orchestrated path is right

- Repeated work, where the phases are known and should be enforced.
- Work with real consequences (commits, releases, deploys, data migrations).
- Team work, where multiple reviewers need the same shape.
- Work with compliance or audit requirements.

For these, spending a day writing the SM buys back weeks of drift. [Ralph](Ralph) is one such SM. Teams will ship many.

---

## The wrong way to combine them

- **Do not** put the SM logic in the LLM's system prompt and hope. The LLM will drift, the drift will correlate with session length and temperature, and you will not notice until an audit.
- **Do not** build "SM-like" logic into hooks. Hooks attach to turn stages and fire per tool call; they are not a workflow engine. Guard hooks own **per-call argument-sensitive deny** (e.g., "reject `bash` with `rm -rf`"); the SM owns **which stage runs next and which tools are allowed in it**. Use the right surface for each. See [State Machines — SM authority vs hook authority](../contracts/State-Machines#sm-authority-vs-hook-authority).
- **Do not** skip the SM because "this is a simple workflow." Simple workflows that are re-run hundreds of times are exactly where SM value compounds.

---

## Related pages

- [Ralph](Ralph)
- [State Machines contract](../contracts/State-Machines)
- [SM Stage Lifecycle](../contracts/SM-Stage-Lifecycle)
- [Stage Definitions](../contracts/Stage-Definitions)
- [State Machine Workflow flow](../flows/State-Machine-Workflow)
- [Default Chat flow](../flows/Default-Chat)
- [Determinism and Ordering](../runtime/Determinism-and-Ordering)
- [Vision](../overview/Vision)
