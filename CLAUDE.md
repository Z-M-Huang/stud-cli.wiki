# CLAUDE.md — stud-cli Wiki Maintenance

Rules for maintaining this wiki. Read before editing. Applies to humans and to LLM editors equally.

---

## What this wiki is

The architecture source of truth for stud-cli. Documents **what** and **why**, not **how to code it**. No source code, no implementation file paths, no function signatures.

When text and code disagree, the wiki is the spec and the code is the bug. Update the wiki first; open an issue for the code.

---

## Absolute rules

1. **Architecture and business stories only.** No source code, no implementation file paths, no function signatures.
2. **No duplicate content.** Link across pages rather than restating. **Exception:** safety-critical invariants may be restated verbatim where a reader is likely to land without the canonical page in context. The invariants that may repeat are:
   - SM precedence (SM runs first on gated tool calls; SM-approve via `allowedTools` or matching `grantStageTool` token → run in any mode, mode gate bypassed, guard hooks still run; SM-deny via out-of-envelope with `grantStageTool` returning `deny`/`defer` → block in any mode; no SM attached → mode gate applies. In headless mode every Interaction Protocol request — including `grantStageTool` — emits-and-halts; `--yolo` is the only escape.).
   - LLM context isolation (env / `settings.json` / credentials / secrets do not enter the LLM request — hard ban; the only sanctioned path is user-typed input. No capability flag, no Context Provider escape, no consent-gated session opt-in. No bulk-read-env API.).
   - Mode is session-fixed (no runtime security-mode switch).
   - Single active Session Store per session; resume uses the same store that wrote the session.
   - Project trust required on first entry to a new project; no auto-load of untrusted `.stud/`.
   - Session manifest never stores resolved secrets — only references.
   - Extension isolation: v1 is in-process, no sandbox.
3. **Mermaid diagrams are encouraged where they help, not mandatory.** Do not force diagrams onto pages that do not need them. When you include a diagram, **label every node and every arrow**. Unlabeled diagrams are bugs.
4. **The Glossary is authoritative.** Introduce new terms in [overview/Glossary](Glossary) **first**, then use them. Pay special attention to the load-bearing vocabulary: `bundled`, `built-in`, `first-party`, `reference`, `default`, `immutable`, `attached`, `loaded`, `active`. Never use `built-in` on normative pages — prefer `bundled` or `core`.
5. **`_Sidebar.md` is the navigation contract.** Update it whenever the tree changes. Every file that exists should be reachable from the sidebar.
6. **Normative content lives in `contracts/` and `core/`.** Examples live in `reference-extensions/` and `providers/`. Do not let examples become normative. If a contract field's meaning drifts into a reference page, the contract page is the bug to fix first.
7. **Every contract page carries a `contractVersion` line and a changelog section.** Breaking changes append a new entry. See [contracts/Versioning-and-Compatibility](Versioning-and-Compatibility).
8. **When text and code disagree, the wiki is the spec and the code is the bug.** Update the wiki first; open an issue for code.
9. **Rule of thumb for extensibility:** If an extension could replace it, declare it as an extension category. If an extension must interoperate with it, document it in `core/` and expose it only through the extension's contract.
10. **Do not imply a surface is extensible when [Extensibility Boundary](Extensibility-Boundary) lists it as core-only, and vice versa.** That page is the boundary's source of truth.

---

## Audience

Humans (onboarding, extension authors, reviewers, maintainers) and LLMs (future editing sessions, or sessions generating the project from these docs).

Write so both can load a page cold and come away with a correct mental model. If a page needs prior context, link to the prerequisite page — do not inline it.

---

## Folder conventions

```
overview/      context/       operations/    providers/
core/          security/      runtime/       integrations/
contracts/     meta/          flows/         reference-extensions/
                              case-studies/
```

Page names: `Title-Case-With-Hyphens.md`. Hyphens, not underscores, not spaces.

Root files: `Home.md`, `_Sidebar.md`, `CLAUDE.md`.

Cross-links use markdown link style with the **bare page basename**, no folder prefix and no `.md` extension. GitHub Wiki uses a flat URL namespace — every page is served at `/wiki/<basename>` regardless of which folder the source file lives in. Folder paths in link targets do not resolve and produce 404s.

- Correct: `[Glossary](Glossary)`, `[Session Manifest](Session-Manifest)`, `[Context Providers contract](Context-Providers)`.
- Wrong: `[Glossary](overview/Glossary)`, `[Session Manifest](../core/Session-Manifest)`, `[Context Providers](Context-Providers.md)`.
- Anchors are appended directly to the basename: `[§ Section](Page-Name#section-id)`.

Because the namespace is flat, **page basenames must be globally unique across the entire wiki**, even across folders. Adding `core/Foo.md` while `contracts/Foo.md` already exists would cause one of the two to become unreachable. If two pages legitimately need similar names, disambiguate the basename (for example, `Context-Providers-Overview` vs. `Context-Providers`).

---

## Diagram conventions

- `flowchart` for data and control flow.
- `sequenceDiagram` for cross-actor interactions.
- `stateDiagram-v2` for lifecycles and state machines.
- `classDiagram` for data shapes.

**Rules:**

- Label every arrow and every node.
- Prefer many small diagrams over one large one. If a diagram exceeds ~15 nodes or ~20 arrows, split it.
- No decorative diagrams. If prose would be clearer, use prose.
- Quote labels that contain commas or special characters.
- Keep node IDs short; put the human-readable text in the label.

---

## When to split a page

Any of:

- Approaching ~300 lines.
- Two distinct concepts sitting together.
- A section that could stand on its own and be linked from multiple places.
- A page that needs more than two diagrams of the same kind.

Prefer more files over long files. Reading Paths and the sidebar exist to help navigation.

---

## Update protocol

1. **Read affected pages before editing.** Follow inbound links to see where the page is referenced.
2. **Update every page that references a changed decision.** Contradictions between pages are bugs.
3. **Update the Glossary before using new terms.**
4. **Update `_Sidebar.md` when the tree changes.**
5. **Update [Reading Paths](Reading-Paths) when adding a page that belongs in an audience tour.**
6. **Surface ambiguity as a question — do not invent detail.** If the architecture is silent on a case, say "out of scope for v1" rather than inventing a rule.
7. **Bump `contractVersion` on any contract change.** Breaking changes append a changelog entry.

---

## Writing style

- Short sentences. Concrete verbs.
- State the decision first. Then the rationale. Then the consequences.
- Use tables when comparing cases. Use ordered lists when the sequence matters.
- Reference other pages by link rather than by restatement.
- When a rule has exceptions, enumerate the exceptions exhaustively or call the set "open" explicitly.
- Do not use emoji.

---

## Never

- Invent a feature that has not been confirmed in the [plan](../../) or an accepted pull request.
- Restate content unnecessarily. (Safety-critical invariants may repeat; see rule 2.)
- Leave a diagram unlabeled.
- Change terminology silently — update the [Glossary](Glossary) first.
- Let a reference or provider page redefine a contract field.
- Imply runtime mode switching exists. Mode is session-fixed.
- Imply the v1 extension host is sandboxed. It is not.
- Store or document resolved secrets in the session manifest.
- Introduce a new extension category without moving through the [Extensibility Boundary change process](Extensibility-Boundary#changing-the-boundary).
- Write `built-in` on a normative page — use `bundled` or `core`.
- Add a page without updating `_Sidebar.md`.
- Name an on-disk file for the ordering manifest — the wiki is implementation-free.
- Imply walk-up project root resolution — project is always `<cwd>/.stud/`.

---

## When you hit a case the wiki does not cover

1. Check the [Glossary](Glossary) for vocabulary that might already apply.
2. Check [Extensibility Boundary](Extensibility-Boundary) to see whether the surface is core or extensible.
3. Check the relevant `contracts/` page for precedent.
4. If still unclear, open an issue rather than adding speculation to a page.
