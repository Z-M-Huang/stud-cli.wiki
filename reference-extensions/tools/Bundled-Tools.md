# Bundled Tools

The default tool set that ships with stud-cli. These tools are sourced from the [agentool](https://github.com/Z-M-Huang/agentool) package — stud-cli does not implement them in-tree. agentool owns the canonical definitions, per-tool argument schemas, and reference behavior; the wiki names what is bundled and how it integrates.

---

## What is bundled

stud-cli registers a startup-safe descriptor for every non-`task-*` tool from agentool at boot:

`ask-user`, `bash`, `diff`, `edit`, `glob`, `grep`, `http-request`, `lsp`, `memory`, `multi-edit`, `read`, `sleep`, `tool-search`, `web-fetch`, `web-search`, `write`.

agentool also ships `task-create`, `task-get`, `task-list`, and `task-update`. stud-cli does **not** bundle these by default; a global or project scope may register them.

Descriptor registration is intentionally lighter than executor materialization. Startup only needs the metadata the model and UI consume: tool name, description, approval posture, and argument schema. The executor implementation may load later, when interactive session work first needs the bundled tool set.

[Context-Compaction](Context-Compaction) is bundled too, but is implemented in-tree as a thin wrapper that delegates summarization to agentool's `compactMessages` function. It stays in stud-cli because it must persist its result into session state — see its page.

[Delegate](Delegate-Tool) is also bundled in-tree, for the same reason: it integrates with core's child-session machinery and the [`approveSubagentEnvelope`](Interaction-Protocol#approvesubagentenvelope) interaction kind. Sourcing it from agentool is not viable because the subagent surface is core. See [Subagent Sessions](Subagent-Sessions) for the architecture.

---

## Identity

- Names are **flat** — no origin prefix. See [Tools contract § Naming](Tools).
- Origin in the session manifest is `bundled`.
- `/tools` reveals origin and shadowing.
- Per-tool sensitivity, argument schema, and config are owned by agentool.

---

## Overriding the bundled set

Bundled tools live in the **bundled scope**, the innermost of the three [configuration scopes](Configuration-Scopes). Global (`~/.stud/`) or project (`<cwd>/.stud/`) scopes can:

- **Override** a tool by declaring one with the same name in a later scope. Later layers win — see [Configuration Scopes § Shadowing consequences](Configuration-Scopes#shadowing-consequences).
- **Disable** a tool by marking the name disabled in a later scope. The slot stays empty.
- **Add new tools** under any name not already in use.

A user who wants a different `bash` — for example, a sandboxed variant — installs their version in `~/.stud/` or `.stud/`; the agentool-sourced `bash` is shadowed for that session.

Flat-name shadowing is a real risk vector. See [Tools contract § Security notes](Tools), [Tool Approvals](Tool-Approvals), and [Project Trust](Project-Trust). The first-run trust prompt is the primary guard.

---

## Why agentool

agentool is a sibling package by the stud-cli authors that ships these tools as standalone Vercel AI SDK modules. Sourcing the tool set from a separate package keeps stud-cli's core focused on host concerns — message loop, registries, lifecycle, security modes — and lets the tool set evolve, version, and be reused outside stud-cli.

---

## Related pages

- [Tools (contract)](Tools)
- [Configuration Scopes](Configuration-Scopes)
- [Tool Approvals](Tool-Approvals)
- [Project Trust](Project-Trust)
- [Context-Compaction](Context-Compaction)
- [agentool repo](https://github.com/Z-M-Huang/agentool)
