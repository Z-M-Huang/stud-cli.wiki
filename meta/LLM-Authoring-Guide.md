# LLM Authoring Guide

Guidance for an LLM editor working on this wiki. Complements [CLAUDE.md](../CLAUDE) (which applies to humans and LLMs equally) with LLM-specific habits that help this project stay coherent.

Read this before you make changes. Read it again before you make a page-spanning change.

---

## What this wiki is, in one paragraph

The architecture source of truth for **stud-cli** — a minimalist coding-assistant CLI built on Vercel's `ai-sdk`. Core is a small plugin-host runtime; every capability is an extension in one of **nine** categories. The wiki documents **what** and **why**, not **how to code it**. If you find yourself writing a function signature, a file path under `src/`, or a code block from the implementation, stop — that is not the job here.

---

## The absolute rules (abbreviated)

The canonical list is in [CLAUDE.md](../CLAUDE). The short form:

1. **Architecture only.** No source code, no implementation paths, no function signatures.
2. **No duplication** — link across pages. Exception: safety-critical invariants may be restated verbatim. See rule 2 of CLAUDE.md for the list.
3. **Label every diagram node and arrow.**
4. **Glossary is authoritative.** Introduce terms there first.
5. **`_Sidebar.md` is the navigation contract.** Update it when the tree changes.
6. **Normative lives in `contracts/` and `core/`.** Examples live in `reference-extensions/` and `providers/`.
7. **Every contract has a `contractVersion` line and a changelog.**
8. **Wiki is the spec; code is the bug.**
9. **Extensibility rule of thumb.** Replaceable → extension category. Must be interoperated with → `core/`.
10. **Do not cross the Extensibility Boundary** without the change process.

---

## Safety-critical invariants to repeat verbatim when relevant

These are the few places duplication is allowed because a cold reader must not miss them:

- **SM precedence** (SM runs first on gated tool calls; SM-approve via `allowedTools` or matching `grantStageTool` token → run in any mode, mode gate bypassed, guard hooks still run; SM-deny via out-of-envelope with `grantStageTool` returning `deny`/`defer` or headless auto-denied → block in any mode; no SM attached → mode gate applies).
- **LLM context isolation.** Env and `settings.json` do not enter the LLM request except via (a) user input, or (b) a Context Provider with declared capability and user confirmation. No bulk-read-env API.
- **Mode is session-fixed.** No runtime security-mode switch.
- **Single active Session Store per session.** Resume uses the same store that wrote the session.
- **Project trust required.** No auto-load of untrusted `<cwd>/.stud/`.
- **Session manifest never stores resolved secrets.** Only references.
- **v1 extension isolation.** In-process, no sandbox.

If you cite one of these, cite it in full. Partial citations drift.

---

## Vocabulary discipline

Load-bearing words, listed alphabetically:

- **active** — the currently-selected instance(s) of a category, governed by `activeCardinality`. For cardinality-one categories there is exactly one (one active Session Store; one attached SM). For unlimited categories, every loaded extension whose role is enabled is active (multiple active interactors fan out concurrently per the UI contract).
- **attached** — the SM that is currently governing the session (same idea as "active" but the verb the SM contract uses).
- **bundled** — ships immutable inside the package.
- **built-in** — avoid on normative pages. Prefer `bundled` or `core`.
- **core** — the plugin-host runtime; surfaces that extensions cannot replace.
- **default** — the bundled or globally-configured choice when the user has not set one.
- **first-party** — ships with the project (bundled or under the project's GitHub org). Trust posture is higher than third-party but still loaded via the normal pipeline.
- **immutable** — cannot be modified at runtime by extensions or by configuration (bundled items are immutable; they can be **overridden** by name at a later layer).
- **loaded** — discovered and registered by the runtime; may or may not be active.
- **reference** — non-normative example implementation under `reference-extensions/`.

If a term is not here and you are about to introduce it, add it to [Glossary](../overview/Glossary) **first**, then use it.

---

## Where a page goes

```
overview/      — mental model, glossary, boundary
core/          — runtime surfaces (kernel)
context/       — context assembly and compaction
security/      — trust, approvals, secrets, isolation, modes
operations/    — observability, audit, diagnostics
runtime/       — scopes, discovery, reload, determinism
contracts/     — normative extension category contracts (nine + meta)
providers/     — provider-facing concerns and adapters
integrations/  — MCP and future external integrations
reference-extensions/ — non-normative examples
case-studies/  — business stories
flows/         — end-to-end sequences
meta/          — wiki maintenance, reading paths, this guide
```

If you are unsure, [Extensibility Boundary](../overview/Extensibility-Boundary) and [Reading Paths](Reading-Paths) disambiguate.

---

## Page shape defaults

- **Concept pages** (core, context, runtime, security, operations): open with the decision or concept in one sentence; then rationale; then consequences; then diagrams where they help.
- **Contract pages**: use the 13-section template — contract identity, shape, lifecycle, config schema, cardinality, discovery, validation severity, ordering, reload behavior, state slot, audit, related, changelog. See [Contract Pattern](../contracts/Contract-Pattern).
- **Flow pages**: setup, sequence diagram, what each stage did, audit, related. See any page under `flows/`.
- **Reference pages**: explicitly note non-normative at top; link to the governing contract; no redefinition of contract fields.
- **Case studies**: business story, not a reference. Illustrate why a category exists.

---

## Diagram habits

- **Pick the kind by purpose.** `flowchart` for control flow, `sequenceDiagram` for actor interactions, `stateDiagram-v2` for lifecycles, `classDiagram` for data shapes.
- **Label every arrow.** Unlabeled arrows are bugs per CLAUDE.md rule 3.
- **Prefer many small over one big.** If you hit ~15 nodes or ~20 arrows, split.
- **Node IDs are short, labels are human.** `s1["SM state: PLAN"]` not `SM_state_PLAN_node`.
- **Quote labels with commas, colons, or parentheses.** Mermaid parses strictly.
- **Do not add decorative diagrams.** If prose is clearer, use prose.

---

## Cross-linking

Relative markdown links, no `.md` extension — GitHub wiki resolves without it:

- Same folder: `[Glossary](Glossary)`.
- Other folder: `[Session Manifest](../core/Session-Manifest)`.
- Sidebar entries use the same form.

When you add a page: update `_Sidebar.md`, add it to a [Reading Path](Reading-Paths) if it belongs in one, and update any page that should now link to it.

---

## Update protocol for LLMs

When a user hands you a change:

1. **Read the page(s) the change affects.** Read the canonical contract or core page the change refers to.
2. **Trace inbound references** via grep or sidebar traversal. Any page that references the changed decision must update too.
3. **If the change affects a safety-critical invariant**, update the canonical page first, then let other pages recite the invariant verbatim from it.
4. **If the change introduces a term**, add it to the [Glossary](../overview/Glossary) first.
5. **If the change alters the extension boundary**, update [Extensibility Boundary](../overview/Extensibility-Boundary) **first**. Then update affected contract pages. Then update flows and case studies.
6. **Bump `contractVersion`** on any contract change; append a changelog entry.
7. **Update `_Sidebar.md`** if the tree changed.
8. **Surface ambiguity as a question.** If the architecture is silent on a case, say "out of scope for v1" rather than inventing a rule.

---

## Authoring stage definitions

Stage definitions are **authored artifacts**, not wiki pages, but the wiki documents their shape (see [Stage Definitions](../contracts/Stage-Definitions)). When writing an example stage definition inside a case study or reference page:

- **Always use the markdown + YAML-frontmatter format.** Never invent a JSON-only or code-only representation.
- **Frontmatter fields** — see [Stage Definitions — required frontmatter fields](../contracts/Stage-Definitions#required-frontmatter-fields). Do not restate the list in the meta guide; it will drift.
- **The body is the system-prompt template** for the stage's fresh LLM transcript. Placeholder semantics are in [Stage Definitions — Body](../contracts/Stage-Definitions#body).
- **Do not write stage bodies that mutate session state directly.** Bodies prompt the LLM; state mutations happen through tool calls the LLM makes, which pass through `allowedTools`.
- **Do not treat the completion schema as truth.** The schema is a parse gate — Assert receives the parsed payload *plus* the raw transcript and any parse error, and decides whether to accept. See [SM Stage Lifecycle — Assert](../contracts/SM-Stage-Lifecycle#assert).
- **Don't describe stages as "child sessions."** They are fresh LLM transcripts inside the orchestrator session. The orchestrator-session invariant is canonical on [Stage Executions](../core/Stage-Executions).
- **`allowedTools` is narrowing, not re-resolving.** It names tools already resolved at session start; it cannot introduce a tool the session didn't load.
- **Prefer tight `allowedTools` over `grantStageTool`.** Per-call grants are a user-in-the-loop escape hatch — they auto-deny in headless sessions. If a stage routinely needs a tool, list it in `allowedTools`.

If you are demonstrating an SM, show one or two stages inline, then link to [Ralph](../case-studies/Ralph) for a complete worked example rather than re-specifying the full contract.

---

## Common pitfalls (observed from prior LLM drafts)

- **Drifting into code.** Any time you type backticks around a word, ask: is this a concept, a field name in a contract, or implementation detail? Only the first two belong.
- **Silent terminology drift.** Using `built-in` on a normative page; using `plugin` instead of `extension`; using `handler` where the contract says `hook`.
- **Restating contracts in reference pages.** The reference page should link and rely; if it restates, it drifts.
- **Authority leakage.** Writing a flow where hooks run before SM on a gated tool call. The SM runs first on gated calls — always.
- **Mode switching.** Writing a page that implies `/mode` or a runtime mode switch exists. It does not. Mode is session-fixed.
- **Walk-up project root.** Writing "core walks up to find `.stud/`." It does not. Project root is `<cwd>/.stud/` only.
- **Sandbox implications.** Writing as if v1 extensions are sandboxed. They are not. See [Extension Isolation](../security/Extension-Isolation).
- **Secrets in manifest.** Writing as if the manifest carries resolved credentials. It never does. Only references.
- **Ordering-manifest implementation leakage.** Naming a specific file like `index.ts` or `order.json`. The wiki is implementation-free; use the abstract term **ordering manifest**.
- **Stages described as sessions.** A stage execution is a fresh LLM transcript *inside* the orchestrator session. It is not a child session, not a sub-session, not a nested session. See [Stage Executions](../core/Stage-Executions).
- **Old SM vocabulary.** The 6-primitive surface (`onTurnStart`, `onComposeRequest`, `onToolCallProposed`, `onToolCallResult`, `onTurnEnd`, `onApprovalRequest`) is gone. Current vocabulary is the Stage pipeline: `Setup → Init → CheckGate → Act → Assert → Exit → Next`.
- **`turn stage` vs `stage` confusion.** A `turn stage` is a phase in the message loop (e.g., `COMPOSE_REQUEST`, `TOOL_CALL`). A `stage` is a unit in an SM pipeline. Use the right term.
- **Overlong pages.** Past ~300 lines, split.

---

## When you are uncertain

Uncertainty is not a bug. Confabulation is. If the architecture is silent on a case:

- Check the [Glossary](../overview/Glossary), [Extensibility Boundary](../overview/Extensibility-Boundary), and the relevant contract page.
- If still silent, **say so**: "this case is not specified in v1" or "out of scope for v1."
- If the user expects a decision, ask them — do not invent one and propagate it across pages.

---

## Output style for wiki commits

- Short commit messages stating the change, not the reason (reason lives in the page).
- Example: `add contracts/Context-Providers changelog entry for v1.1 capability flag`.
- No co-author attribution unless the user asked for it.
- One change per commit when practical. Large reorganizations may bundle, but the commit message should enumerate the structural moves.

---

## Related pages

- [CLAUDE.md](../CLAUDE)
- [Glossary](../overview/Glossary)
- [Extensibility Boundary](../overview/Extensibility-Boundary)
- [Reading Paths](Reading-Paths)
- [Contract Pattern](../contracts/Contract-Pattern)
