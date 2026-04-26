# Tool Approvals

> `contractVersion`: **1.0.0**

The end-to-end sequence that decides whether a proposed tool call runs: **SM → mode gate (which may prompt the interactor) → guard hooks → execute**, or a deny at any layer. Consolidates the precedence rules scattered across SM, mode, and hook pages into one reference sequence. Interactor approval is part of the approval/mode-gate step; guard hooks run **after** approval is obtained and **before** execute.

> **Approval is scoped per `(tool, approval-key)` (Q-8).** The approval key is computed by the tool itself via `tool.deriveApprovalKey(args)`. First use of a new `(tool, approval-key)` pair prompts; approved keys cache for the session by default (project-scope caching is optional). The mode gate, allowlist matching, and the cache lookup all operate on the approval-key string — never on raw arguments.

---

## The approval sequence

```mermaid
sequenceDiagram
    autonumber
    participant LLM
    participant Core
    participant SM as driving SM stage
    participant Interactor
    participant Guard as guard hooks
    participant Tool

    LLM->>Core: propose tool call
    alt SM attached
        Core->>SM: match proposal against allowedTools + grant tokens
        alt in allowedTools OR matching grant token
            Note over SM: SM-approve (mode gate bypassed)
            Core->>Guard: pre-tool guards
            Guard-->>Core: all pass
            Core->>Tool: execute
        else out of allowedTools, no matching token
            Core->>Interactor: grantStageTool (auto-issued by core)
            Interactor-->>Core: approve / deny / defer
            alt approve
                Note over Core: token consumed = SM-approve<br/>(mode gate bypassed)
                Core->>Guard: pre-tool guards
                Guard-->>Core: all pass
                Core->>Tool: execute
            else deny or defer
                Core-->>LLM: denied-tool-call (typed result)
            end
        end
    else no SM
        Core->>Core: evaluate mode gate
        alt mode = yolo OR allowlist match
            Core->>Guard: pre-tool guards
            Guard-->>Core: all pass
            Core->>Tool: execute
        else mode = ask OR allowlist miss
            Core->>Interactor: Approve request
            Interactor-->>Core: approve / deny
            alt approved
                Core->>Guard: pre-tool guards
                Guard-->>Core: all pass
                Core->>Tool: execute
            else denied
                Core-->>LLM: denied (typed error)
            end
        end
    end
```

When an SM is attached, the current stage's `allowedTools` is the SM's entire approval posture — there is no stage-author callback that denies or defers individual calls. A proposal in `allowedTools` (or covered by a matching one-shot [`grantStageTool`](../core/Interaction-Protocol#grantstagetool) token bound by `{stageExecutionId, attempt, proposalId, tool, argsDigest}`) is an SM-approve decision: the **mode gate is bypassed**, guard hooks still run. Out-of-envelope proposals cause core to auto-issue a `grantStageTool` interaction; approving it mints a single-use token that is consumed by the same proposal. Per-call argument-sensitive deny lives in **guard hooks**, not the SM. The detailed mechanism lives in [State Machines](../contracts/State-Machines#sm-authority-vs-hook-authority) and [SM Stage Lifecycle](../contracts/SM-Stage-Lifecycle); this page does not restate it.

Every decision point audits. See [Audit Trail](../operations/Audit-Trail).

---

## The three decision points

| Point | Decides | Authority |
|---|---|---|
| SM | SM-approve (in `allowedTools` or matching grant token) or auto-issued `grantStageTool` to the interactor | Highest. Overrides mode in both directions. |
| Mode gate | Gate by `ask` / `yolo` / `allowlist`; prompts the **interactor** for `ask` and allowlist-miss calls | Session-fixed default when no SM is attached. |
| Guard hook | Pre-tool guard sub-kind | May block independently of SM and mode. Runs after approval, before execute. |

Order matters: SM runs **first**; the interactor is part of either the SM step (for `grantStageTool`) or the mode-gate step (for `ask` / allowlist-miss); guards run **after** the approval decision but **before** execute.

---

## SM precedence (safety-critical invariant)

Repeated across pages because a reader may land here cold:

- **SM runs first on gated tool calls.**
- **SM-approve (in `allowedTools` or matching grant token) → tool runs in any mode. Mode gate bypassed; guard hooks still run.**
- **SM-deny (out of envelope, no matching token, `grantStageTool` returned `deny` / `defer` or no interactor was available) → tool blocked in any mode.**
- **No SM attached → mode gate applies.**

When an SM is attached, out-of-envelope proposals go through `grantStageTool` — **not** the mode gate. The mode gate only fires for sessions without an attached SM.

See [State Machines](../contracts/State-Machines), [Security Modes](Security-Modes).

---

## Headless and the interactor

A prompt needs an interactor. The SM × mode × interactor decision table and the `MissingInteractor` diagnostic are specified in [Headless and Interactor](../runtime/Headless-and-Interactor).

---

## Parallel tool-call approvals

A turn may propose multiple tool calls at once (fan-out). Approvals are **serialized** through the interactor in tool-call order:

```mermaid
sequenceDiagram
    participant Core
    participant Interactor
    Core->>Interactor: approve A?
    Interactor-->>Core: yes
    Core->>Interactor: approve B?
    Interactor-->>Core: yes
    Core->>Interactor: approve C?
    Interactor-->>Core: no
    Note over Core: tool C blocked —<br/>A and B execute
```

Why serialized: race-prone prompts are a UX bug and an attention trap. The interactor sees one decision at a time; the user's approval or denial for one tool does not implicitly approve the rest. Prompts are ordered by proposal sequence.

An interactor that wishes to batch-approve implements batching **above** the approval request (e.g., a "approve all" button that automates responses) — core does not batch on its behalf.

See [Parallel Tool Approvals](../flows/Parallel-Tool-Approvals).

---

## Guard hooks

Guard sub-kind hooks on the pre-tool stage may deny. A guard decision is **ANDed** with the approval decision — any guard denial blocks the tool even if SM and mode approved.

Use cases:

- A hook that rejects tool calls with sensitive-looking arguments (path traversal, env-var substitution in shell arguments).
- A hook enforcing a per-tool cost budget.
- A hook enforcing a project-wide policy (e.g., "no tool that writes to `node_modules`").

See [Hooks (contract)](../contracts/Hooks).

---

## Denial shapes

A deny at any layer surfaces to the caller (typically the LLM via the tool-result path) as a typed error:

| Denier | Error class | Error code | Audit decider |
|---|---|---|---|
| `grantStageTool` → interactor returned `deny` or `defer` | `ToolTerminal` | `GrantDenied` | `interactor` (with `grantProposalId`) |
| `grantStageTool` → auto-denied in a headless session (no interactor attached) | `ToolTerminal` | `GrantDenied` | `headless` (with `grantProposalId`) |
| Mode / interactor (no SM attached) | `ToolTerminal` | `UserDenied` or `ModeDenied` | `mode` or `interactor` |
| Guard hook | `ToolTerminal` | `GuardDenied` (with guard name) | `guardHook` |

With an attached SM, a proposal is either in envelope (runs) or out of envelope (routes through `grantStageTool` — the denial path above). There is no separate "`SMDenied`" code; the stage expresses approval policy through `allowedTools` and the grant-interaction outcome, not through a per-call deny.

All `grantStageTool` denials (interactor `deny`, interactor `defer`, or headless auto-deny) surface to the LLM with the same `GrantDenied` error code; the audit record distinguishes them by `decider` and records the `grantProposalId` so the audit trail links back to the originating proposal. See [Headless and Interactor — grantStageTool auto-deny](../runtime/Headless-and-Interactor#headless-behavior-per-interaction-kind) for the headless rule.

The LLM sees a typed error shape — not a stack trace, not a guard implementation detail. See [Error Model](../core/Error-Model).

---

## Approval audit records

Each approval outcome emits one record:

| Record | Fields |
|---|---|
| `ToolCallApproved` | `toolName`, `origin`, `decider` (`sm` / `mode` / `allowlist` / `interactor`), `argsReferences`; if consumed a grant token, adds `grantProposalId`. |
| `ToolCallDenied` | `toolName`, `origin`, `decider` (`mode` / `interactor` / `headless` / `guardHook`), `errorCode`, `argsReferences`; if originated from a `grantStageTool` proposal, adds `grantProposalId`. |
| `ToolCallModeInvoked` | `modeAtDecision` (`ask` / `yolo` / `allowlist`). Only emitted when the mode gate ran — omitted when an SM was attached and the proposal resolved via `allowedTools` or `grantStageTool`. |

Arguments are **referenced**, not inlined. Redaction is defense in depth — sensitive fields should be redacted or referenced by the tool contract. See [Secrets Hygiene](Secrets-Hygiene).

---

## Approval-key derivation

Each tool implements `deriveApprovalKey(args)`. The function maps the tool's runtime arguments to a stable, human-readable string used as the cache key and the matcher input.

Contract:

- **Deterministic.** Equivalent `args` produce identical keys.
- **No per-call noise.** No timestamps, random IDs, or request counters.
- **No side effects.** Must not resolve secrets, read filesystem, or make network calls.
- **Pure over args.** Depends only on the args passed to it.

The compound approval identity used by the gate, the cache, and the audit trail is `(toolName, deriveApprovalKey(args))`. Examples:

| Tool | Args | Approval-key |
|---|---|---|
| `bash` | `{ cmd: "ls -la" }` | `bash:ls-*` |
| `bash` | `{ cmd: "rm -rf /tmp/cache" }` | `bash:rm-rf-*` |
| `web-fetch` | `{ url: "https://api.github.com/..." }` | `web-fetch:api.github.com` |
| `read` | `{ path: "docs/index.md" }` | `read:docs/*` |

The exact pattern shape is per-tool — tools with destructive variants will derive distinct keys for the destructive form. Tools with simple read shapes may derive a single key over the entire tool surface. The wiki does not prescribe the pattern; the contract requires only the four properties above.

---

## Cache scope

By default the approval cache is **session-scoped**: a key approved once during a session is not re-prompted within that session unless the session manifest is cleared. The cache lives alongside the session manifest's runtime decisions; it is not persisted in the slim manifest itself (the slim manifest carries only `messages`, `smState`, `mode`, `projectRoot`).

Project-scope caching is **optional** and must be explicitly enabled per-tool or per-project. When enabled, an approved key persists across sessions in the project and prompts only once per project lifetime (until cleared via `/trust --clear-approvals`).

| Cache scope | Default? | Lifetime |
|---|---|---|
| `session` | Yes | Until session ends or manifest is cleared. |
| `project` | Opt-in | Persisted with the project's trust state; cleared via `/trust --clear-approvals`. |

A cache hit on `(tool, approval-key)` bypasses the prompt in `ask` mode and the allowlist match in `allowlist` mode. SM precedence is unchanged: an SM-approve still bypasses the mode gate, an SM-deny still blocks, and a guard-deny still wins after approval.

---

## Mode-gate matrix (per approval-key)

When no SM is attached (or for an SM proposal in envelope), the mode gate runs against the approval-key:

| Mode | Behavior on a new `(tool, approval-key)` | Behavior on a cached approval |
|---|---|---|
| `ask` | Prompt the interactor; cache on approve. | No prompt; proceed. |
| `yolo` | Skip the gate entirely. No prompt, no cache lookup. | Same. |
| `allowlist` | Compare the approval-key against allowlist patterns; prompt on miss. | No prompt; proceed. |

Allowlist entries are **approval-key string patterns**, not tool IDs. A pattern like `bash:ls-*` matches any bash invocation whose `deriveApprovalKey` returned a string starting with `bash:ls-`. See [Security Modes](Security-Modes) for pattern syntax and scope-merge rules.

---

## What approval does not cover

- Tool **outputs**. Approving a tool call does not approve its output; hooks on the post-tool stage may transform or redact.
- Provider requests. Mode gates tool calls, not LLM calls.
- Context assembly. There is no Context-Provider capability surface for env values — Q-6 removed it entirely. See [LLM Context Isolation](LLM-Context-Isolation).

---

## Related pages

- [Security Modes](Security-Modes)
- [State Machines](../contracts/State-Machines)
- [Hooks (contract)](../contracts/Hooks)
- [Headless and Interactor](../runtime/Headless-and-Interactor)
- [Interaction Protocol](../core/Interaction-Protocol)
- [Tools (contract)](../contracts/Tools)
- [Error Model](../core/Error-Model)
- [Audit Trail](../operations/Audit-Trail)
- [Parallel Tool Approvals](../flows/Parallel-Tool-Approvals)

---

## Changelog

### 1.0.0 — initial

- Approval sequence: SM → mode gate → guard hooks → execute. Serialized parallel approvals through the interactor; `ToolCallApproved` / `ToolCallDenied` / `ToolCallModeInvoked` audit records.
- Approval gate is per `(toolName, approvalKey)` where `approvalKey` comes from `tool.deriveApprovalKey(args)` (deterministic, no per-call noise, no side effects, pure over args).
- Cache scope: session-default, project-optional; `/trust --clear-approvals` clears the project-scope cache.
- Mode matrix operates on approval-keys; allowlist entries are approval-key string patterns, not tool IDs.
- SM precedence (invariant #1): SM-approve runs in any mode, SM-deny blocks in any mode; the mode gate uses `deriveApprovalKey(args)` output to match allowlist patterns.
