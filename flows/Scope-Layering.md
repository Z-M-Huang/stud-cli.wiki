# Scope Layering

A walk-through of how **bundled**, **global**, and **project** layers merge into the session's live extension set. Tool discovery is the example. The same rules apply to every extension category.

---

## Setup

- **Bundled**: ships with the runtime. Contents include `Read`, `Write`, `Edit`, `Bash`, `Grep`, `Glob`.
- **Global**: at `~/.stud/`. User has added `NotionFetch` and `DbQuery`.
- **Project**: at `<cwd>/.stud/`. Project trusts granted. Adds `RepoLint` and **overrides** `Bash` with a stricter timeout.

---

## Discovery

```mermaid
flowchart LR
    subgraph Bundled["bundled"]
        B1[Read]
        B2[Write]
        B3[Edit]
        B4[Bash]
        B5[Grep]
        B6[Glob]
    end
    subgraph Global["~/.stud/"]
        G1[NotionFetch]
        G2[DbQuery]
    end
    subgraph Project["{cwd}/.stud/"]
        P1[RepoLint]
        P2[Bash - override]
    end
    Bundled -->|contribute| Merge
    Global -->|contribute| Merge
    Project -->|contribute + override| Merge
    Merge((layer merge))
    Merge -->|resolve| Live[live tool set]
```

---

## Resolution table

| Name | Bundled | Global | Project | Resolved | Origin |
|---|---|---|---|---|---|
| Read | ✓ | — | — | Read (bundled) | `bundled` |
| Write | ✓ | — | — | Write (bundled) | `bundled` |
| Edit | ✓ | — | — | Edit (bundled) | `bundled` |
| Bash | ✓ | — | ✓ (override) | Bash (project — stricter timeout) | `project` |
| Grep | ✓ | — | — | Grep (bundled) | `bundled` |
| Glob | ✓ | — | — | Glob (bundled) | `bundled` |
| NotionFetch | — | ✓ | — | NotionFetch (global) | `global` |
| DbQuery | — | ✓ | — | DbQuery (global) | `global` |
| RepoLint | — | — | ✓ | RepoLint (project) | `project` |

**Total loaded:** 9 tools. **Overrides:** 1 (Bash). Origin layer for each is surfaced via [Extension Discovery](../runtime/Extension-Discovery), `/tools`, and the event stream — it is **not** persisted in the slim [session manifest](../core/Session-Manifest).

See [Configuration Scopes](../runtime/Configuration-Scopes), [Session Manifest](../core/Session-Manifest).

---

## Unordered vs ordered categories

Tools are **unordered**. Name-based override, later-layer-wins. Most extension categories behave this way.

**Ordered categories** — Hooks (within a stage × position), Context Providers that share a target — concatenate across layers. A category folder may carry an **ordering manifest** that rewrites the full order. A project-level ordering manifest that rewrites the order emits a `OrderingRewrite` warning event (visible in audit) because order can be security-relevant (e.g., a guard hook moved after an observer is a control-plane change).

See [Extension Discovery](../runtime/Extension-Discovery).

---

## Disable

Any layer can **disable** a name from a lower layer by declaring it in its disable list. A project can disable `NotionFetch` so the session runs without it even though the user's global config installed it. The disable is surfaced via Extension Discovery and an `ExtensionDisabled` audit event with the origin layer; it is not persisted in the slim manifest.

---

## First-run trust gate

The project layer does **not** load at all until the user has explicitly trusted the project directory. Resolution of the project layer in this page assumes trust was granted on first entry. If not granted, the live set degrades to bundled + global only and the session posts a notice.

Repeated because readers may land cold: **Project trust is required on first entry to a new project. No auto-load of untrusted `.stud/`.** See [Project Trust](../security/Project-Trust), [Project-First-Run-Trust](Project-First-Run-Trust).

---

## Where the resolved set is visible

The resolved set and per-extension origin are surfaced by [Extension Discovery](../runtime/Extension-Discovery), `/tools` / `/providers` / `/health`, and the event stream (`ExtensionsLoaded` at session start, `ExtensionsReloaded` on reload). They are **not** written into the slim [session manifest](../core/Session-Manifest); a reload bumps the session-internal `revisionId` so subsequent events thread to the new configuration. See [Extension Reloading](../runtime/Extension-Reloading).

---

## Audit

- `ExtensionsLoaded` at session start with the resolution table above.
- `ExtensionOverridden` per override, name + winning origin + shadowed origin.
- `ExtensionDisabled` per disable.
- `OrderingRewrite` if a project ordering manifest rewrote order.

See [Audit Trail](../operations/Audit-Trail).

---

## Related pages

- [Configuration Scopes](../runtime/Configuration-Scopes)
- [Extension Discovery](../runtime/Extension-Discovery)
- [Project Root](../runtime/Project-Root)
- [Project Trust](../security/Project-Trust)
- [Session Manifest](../core/Session-Manifest)
