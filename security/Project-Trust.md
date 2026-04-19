# Project Trust

Entering a project directory may load code (extensions, MCP servers). That is a security event. Core gates project-scope loading behind a first-run trust prompt.

---

## The invariant

**No `<cwd>/.stud/` content is loaded until the user has granted trust for that path.**

On first discovery of a new `.stud/` directory, core halts before loading project-scope extensions and presents a trust prompt. Until the user responds, only bundled and global tiers are active.

---

## The flow

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Core
    participant TrustList as user-global<br/>trust list
    participant Load as loader
    User->>Core: start session in project/
    Core->>Core: resolve project root (cwd/.stud)
    Core->>TrustList: "is 'project/' trusted?"
    TrustList-->>Core: not listed
    Core->>User: trust prompt with<br/>path + what loads
    User->>Core: trust / decline
    alt trust granted
        Core->>TrustList: record decision
        Core->>Load: include project layer
    else declined
        Core->>Load: skip project layer
    end
```

On subsequent entries to the same path, the trust list answers the question without prompting.

---

## What the prompt shows

The prompt surfaces enough for a person to make an informed call:

- The absolute path (`/home/…/project/.stud`).
- Categories discovered (N Providers, N Tools, N Hooks, N MCP servers, …).
- Names of extensions and MCP servers that would load.
- A reminder that trust grants in-process runtime access.

The prompt **does not** execute discovered code to summarize it. File-name and declared-shape information only.

---

## The trust list

A user-global file under `~/.stud/` records the decision for each path. It is **user-global only** — no bundled or project scope, no merge semantics across layers.

### Shape

```mermaid
classDiagram
    class TrustList {
        entries : TrustEntry[]
    }
    class TrustEntry {
        path : string
        decision : "trusted" | "declined"
        grantedAt : string
        schemaVersion : int
        note : string
    }
    TrustList --> TrustEntry
```

### Top-level

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `entries` | `TrustEntry[]` | Yes | `[]` | Append-only; newest entry for a given `path` wins. |

### `TrustEntry`

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `path` | string | Yes | — | Absolute, canonicalized (symlinks resolved). See [Project Root § canonicalization](../runtime/Project-Root). |
| `decision` | `"trusted" \| "declined"` | Yes | — | Trust-once decisions are **not** recorded. |
| `grantedAt` | ISO 8601 timestamp string | Yes | — | Time of the decision. |
| `schemaVersion` | int | Yes | `1` | Allows a future core version to invalidate older entries; see [Re-prompt triggers](#re-prompt-triggers). |
| `note` | string | No | `""` | Optional free-text user comment. |

### Resolution

For a given launch path, core canonicalizes the cwd, looks for entries with the matching `path`, and takes the one with the newest `grantedAt`. If the newest entry's `decision` is `trusted` and `schemaVersion` is current, project scope loads silently. Otherwise the prompt fires.

Editing the list to remove or flip a decision takes effect on the next session start in that directory. Core never modifies existing entries — it appends a new entry when the user re-decides.

---

## Decision options

| Choice | Effect |
|---|---|
| Trust | Project layer loads now and on future entries. Covers `.stud/` and its `mcp.json`. |
| Trust once | Project layer loads for this session only. Next entry re-prompts. |
| Decline | Project layer skipped. Session runs with only bundled + global. |
| Abort | Session does not start. |

"Trust once" is useful for reviewing a repository you may later trust permanently.

---

## What trust covers

Granting trust for a project path covers:

- Every extension discovered under `<cwd>/.stud/`.
- MCP servers declared in `<cwd>/.stud/mcp.json` (see [MCP Trust](MCP-Trust)).
- The project's ordering-manifest rewrites for ordered extension categories.
- Override of bundled or global extensions by name (tool shadowing; see [Configuration Scopes](../runtime/Configuration-Scopes)).

Trust **does not** cover:

- Automatic re-trust when `.stud/` contents change materially. See Re-prompt triggers.
- Network operations — those remain gated by [Security Modes](Security-Modes) for tool calls.
- Secrets read access — that stays name-scoped per extension via the [Env Provider](../core/Env-Provider).

---

## Re-prompt triggers

Core re-prompts only in the following cases:

- The user cleared the trust list.
- The project path has changed (moved, symlinked, renamed) so the canonical absolute path no longer matches a stored entry.
- A new **executable-launching** MCP server was added after the initial trust decision. See [MCP Trust](MCP-Trust).
- A future core version declares a trust-schema breaking change and invalidates older entries.

Adding ordinary extensions, observer hooks, log sinks, or new remote (URL-based) MCP servers inside an already-trusted project does **not** force a re-prompt — the trust decision covered the project's `.stud/` surface as a whole.

Re-prompt shows the reason for the re-prompt and a diff of the relevant change; the user can trust, decline, or trust once for the new surface.

---

## Project root is `<cwd>/.stud/` only

There is **no walk-up**. Starting a session in `project/subdir/` does **not** discover `project/.stud/`. This is load-bearing for trust: a developer working in one repo cannot inadvertently load code from a parent that happens to contain `.stud/`. See [Project Root](../runtime/Project-Root).

---

## Shadowing and trust

Flat tool names allow a project-scope tool to shadow a bundled or global one. That is a deliberate tradeoff documented in [Tools](../contracts/Tools). The primary guard is **this page**: trusting the project is consent to that shadowing. `/tools` reveals origin so the user can audit.

---

## Trust vs the v1 "unsandboxed" invariant

Trust is the main consent surface because v1 does not sandbox extensions. See [Extension Isolation](Extension-Isolation). The trust prompt therefore carries real weight — it is not a safety net, it is the decision.

---

## Related pages

- [Trust Model](Trust-Model)
- [Extension Isolation](Extension-Isolation)
- [MCP Trust](MCP-Trust)
- [Configuration Scopes](../runtime/Configuration-Scopes)
- [Project Root](../runtime/Project-Root)
- [Tools (contract)](../contracts/Tools)
- [Audit Trail](../operations/Audit-Trail)
