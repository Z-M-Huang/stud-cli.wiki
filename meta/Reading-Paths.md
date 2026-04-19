# Reading Paths

Audience-based tours through the wiki. Each path is short on purpose — pick the one that matches why you are reading, walk it in order, and you end the walk with a complete mental model for your role.

If you are editing the wiki and add a page that belongs in one of these tours, update this file.

---

## Path 1 — Newcomer

*You have heard of stud-cli and want to know what it is.*

1. [First Run flow](../flows/First-Run) — what the very first invocation looks like (provider setup + project-trust prompt). Grounds the rest of the path in a concrete experience.
2. [Vision](../overview/Vision) — problem, philosophy, non-goals.
3. [Glossary](../overview/Glossary) — the vocabulary used everywhere else. Skim; come back as needed.
4. [High-Level Architecture](../overview/High-Level-Architecture) — one diagram of the whole system.
5. [Extensibility Boundary](../overview/Extensibility-Boundary) — what is extensible vs. core.
6. [Default Chat flow](../flows/Default-Chat) — an end-to-end turn with no SM attached. Concretizes the diagram.

After this you should be able to answer: *What does stud-cli do that existing tools do not? What is core vs. extension? How does one turn actually flow?*

---

## Path 2 — Extension author

*You want to write a provider, tool, hook, UI, logger, command, Session Store, or Context Provider.*

1. [Vision](../overview/Vision) and [Extensibility Boundary](../overview/Extensibility-Boundary) — make sure your idea is an extension and not a core change.
2. [Glossary](../overview/Glossary) — especially `attached`, `loaded`, `active`, `bundled`, `default`, `immutable`.
3. [Contract Pattern](../contracts/Contract-Pattern) — the meta-shape every extension implements.
4. [Extension Lifecycle](../core/Extension-Lifecycle) — init / activate / deactivate / dispose and reload safety.
5. [Host API](../core/Host-API) — what your extension can request from core.
6. [Validation Pipeline](../contracts/Validation-Pipeline) — load-time checks and severity.
7. [Configuration Scopes](../runtime/Configuration-Scopes) — which layer your extension ships in and how overrides work.
8. **The contract for your category:**
   - [Providers](../contracts/Providers)
   - [Tools](../contracts/Tools)
   - [Hooks](../contracts/Hooks)
   - [UI](../contracts/UI)
   - [Loggers](../contracts/Loggers)
   - [State Machines](../contracts/State-Machines)
   - [Commands](../contracts/Commands)
   - [Session Stores](../contracts/Session-Store)
   - [Context Providers](../contracts/Context-Providers)
9. [Versioning and Compatibility](../contracts/Versioning-and-Compatibility) — how your contract version interacts with core versions.
10. [Conformance and Testing](../contracts/Conformance-and-Testing) — what contract tests you should run.
11. A matching **reference extension**, when available, under [reference-extensions/](../reference-extensions/tools/Catalog).

Before shipping, also read anything under `security/` that applies to your category — especially [Secrets Hygiene](../security/Secrets-Hygiene) if you touch env or config, and [LLM Context Isolation](../security/LLM-Context-Isolation) if you contribute to context.

---

## Path 3 — State machine designer

*You want to drive a deterministic workflow where the LLM is an executor, not the orchestrator.*

1. [Vision](../overview/Vision) — the deterministic-workflow philosophy.
2. [Glossary](../overview/Glossary) — especially `stage`, `stage definition`, `stage execution`, `orchestrator session`, `turn stage`, `attached`, `completionTool`, `turnCap`.
3. [State Machines contract](../contracts/State-Machines) — the Stage pipeline; SM authority; cardinality (one attached).
4. [SM Stage Lifecycle](../contracts/SM-Stage-Lifecycle) — the six steps per stage (Setup → Init → CheckGate → Act → Assert → Exit).
5. [Stage Definitions](../contracts/Stage-Definitions) — the markdown + frontmatter format you write.
6. [Stage Executions](../core/Stage-Executions) — how a stage runs inside the orchestrator session; `grantStageTool`; fan-out and joins; strict cancel.
7. [Execution Model](../core/Execution-Model) and [Message Loop](../core/Message-Loop) — the turn stages that compose inside each stage execution.
8. [Hook Taxonomy](../core/Hook-Taxonomy) — per-call guard hooks are orthogonal to your SM; the SM owns workflow, guards own argument-sensitive policy.
9. [Command Model](../core/Command-Model) — commands are orthogonal to SM; the user can always run `/save`, `/resume`, etc.
10. [Extension State](../contracts/Extension-State) — how your SM's state rides the session.
11. [Security Modes](../security/Security-Modes) and [Tool Approvals](../security/Tool-Approvals) — stage-level precedence over mode.
12. [Determinism and Ordering](../runtime/Determinism-and-Ordering) — what is deterministic and what is not (compaction, sampling, retries, user approvals, clock).
13. [Context Providers contract](../contracts/Context-Providers) — sanctioned way to feed facts into the LLM's view.
14. [Concurrency and Cancellation](../core/Concurrency-and-Cancellation) — stage cancellation scope and the strict-cancel rule for parallel fan-out.
15. [State Machine Workflow flow](../flows/State-Machine-Workflow) and [Ralph case study](../case-studies/Ralph) — concrete walkthroughs.
16. [LLM vs SM Orchestration](../case-studies/LLM-vs-SM-Orchestration) — side-by-side comparison.

After this you should be able to answer: *What does my SM own? What does a stage look like on disk? What does `Act` see? What happens when a stage fails or a sibling is cancelled? How does state survive a resume?*

---

## Path 4 — Reviewer (security / trust / compliance)

*You are reviewing stud-cli for deployment, audit, or threat-model purposes.*

1. [Vision](../overview/Vision) and [Extensibility Boundary](../overview/Extensibility-Boundary) — know the attack surface.
2. [Trust Model](../security/Trust-Model) — the overall posture.
3. [Project Trust](../security/Project-Trust) — the first-run prompt; trust list.
4. [Extension Isolation](../security/Extension-Isolation) — **v1 is in-process, no sandbox.** Read this explicitly.
5. [Extension Integrity](../security/Extension-Integrity) — signing, checksums, pinning — what is and is not available in v1.
6. [LLM Context Isolation](../security/LLM-Context-Isolation) — env / settings never enter the LLM by default.
7. [Secrets Hygiene](../security/Secrets-Hygiene) — env provider; settings.json permissions; project-env commit footgun; session-manifest secret ban.
8. [Security Modes](../security/Security-Modes) — mode is session-fixed.
9. [Tool Approvals](../security/Tool-Approvals) — SM precedence + mode gate + interactor.
10. [MCP Trust](../security/MCP-Trust) — server startup inherits project trust.
11. [Sandboxing](../security/Sandboxing) — container guidance for `yolo`; what core does not enforce in v1.
12. [Audit Trail](../operations/Audit-Trail) — durable record of authoritative actions.
13. [Project First-Run Trust flow](../flows/Project-First-Run-Trust) — trust prompt in context.
14. [Headless Run flow](../flows/Headless-Run) — headless + SM / headless + yolo / headless + ask (error).

After this you should be able to answer: *What is trusted by default? What is the blast radius of a malicious extension in v1? Where can secrets leak? What is audited?*

---

## Path 5 — Operator / deployer

*You run stud-cli somewhere, possibly headless, and you want the mental model to operate it.*

1. [Vision](../overview/Vision) — non-goals especially.
2. [Project Root](../runtime/Project-Root) — cwd only, no walk-up.
3. [Configuration Scopes](../runtime/Configuration-Scopes) — bundled / global / project.
4. [Extension Discovery](../runtime/Extension-Discovery) — how layers combine at startup.
5. [Extension Reloading](../runtime/Extension-Reloading) — what can and cannot hot reload.
6. [Headless and Interactor](../runtime/Headless-and-Interactor) — SM-attached vs. interactor-required cases.
7. [Session Lifecycle](../core/Session-Lifecycle), [Session Manifest](../core/Session-Manifest), [Persistence and Recovery](../core/Persistence-and-Recovery).
8. [Determinism and Ordering](../runtime/Determinism-and-Ordering) — what is reproducible and what is not.
9. [Observability](../operations/Observability) and [Audit Trail](../operations/Audit-Trail) — where signal comes from.
10. [Health and Diagnostics](../operations/Health-and-Diagnostics) — startup diagnostics, extension health.
11. [Session Resume flow](../flows/Session-Resume) — crash → resume with manifest validation; drift.
12. [Scope Layering flow](../flows/Scope-Layering) — override and extend across bundled, global, project.

---

## Path 6 — Deeply curious

*You want to understand the whole thing, in order.*

Read in directory order, depth-first, following the [plan's writing sequence](../../../plans/i-am-here-to-snoopy-scone):

1. `overview/` — Vision, Glossary, High-Level Architecture, Extensibility Boundary.
2. `core/` — the kernel.
3. `contracts/` — the normative surfaces.
4. `context/`, `security/`, `operations/`, `runtime/` — cross-cutting.
5. `providers/`, `integrations/` — backends.
6. `reference-extensions/` — examples.
7. `flows/`, `case-studies/` — end-to-end stories that tie everything together.

---

## Updating this page

When you add a new page:

- If it belongs in Path 1–5, **add it** at the right step.
- If it belongs only to Path 6, **add it** to its directory group there.
- If it does not belong to any path, ask whether the page should exist at all.
