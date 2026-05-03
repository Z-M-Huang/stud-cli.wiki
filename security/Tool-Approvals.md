# Tool Approvals

> `contractVersion`: **1.1.1**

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

When an SM is attached, the current stage's `allowedTools` is the SM's entire approval posture — there is no stage-author callback that denies or defers individual calls. A proposal in `allowedTools` (or covered by a matching one-shot [`grantStageTool`](Interaction-Protocol#grantstagetool) token bound by `{stageExecutionId, attempt, proposalId, tool, argsDigest}`) is an SM-approve decision: the **mode gate is bypassed**, guard hooks still run. Out-of-envelope proposals cause core to auto-issue a `grantStageTool` interaction; approving it mints a single-use token that is consumed by the same proposal. Per-call argument-sensitive deny lives in **guard hooks**, not the SM. The detailed mechanism lives in [State Machines](State-Machines#sm-authority-vs-hook-authority) and [SM Stage Lifecycle](SM-Stage-Lifecycle); this page does not restate it.

Every decision point audits. See [Audit Trail](Audit-Trail).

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

See [State Machines](State-Machines), [Security Modes](Security-Modes).

---

## Headless and the interactor

A prompt needs an interactor. The SM × mode × interactor decision table and the `MissingInteractor` diagnostic are specified in [Headless and Interactor](Headless-and-Interactor).

---

## Parallel tool-call approvals

A turn may propose multiple tool calls at once (fan-out). Core **serializes** approvals in tool-call order, then fans each approval request out to active interactors:

```mermaid
sequenceDiagram
    participant Core
    participant Interactors as active interactors
    Core->>Interactors: approve A?
    Interactors-->>Core: yes (first response wins)
    Core->>Interactors: approve B?
    Interactors-->>Core: yes (first response wins)
    Core->>Interactors: approve C?
    Interactors-->>Core: no (first response wins)
    Note over Core: tool C blocked —<br/>A and B execute
```

Why serialized: race-prone prompts are a UX bug and an attention trap. Each interactor sees one decision at a time; the user's approval or denial for one tool does not implicitly approve the rest. Prompts are ordered by proposal sequence.

An interactor that wishes to batch-approve implements batching **above** the approval request (e.g., an "approve all" button that automates responses) — core does not batch on its behalf.

See [Parallel Tool Approvals](Parallel-Tool-Approvals).

---

## Guard hooks

Guard sub-kind hooks on the pre-tool stage may deny. A guard decision is **ANDed** with the approval decision — any guard denial blocks the tool even if SM and mode approved.

Use cases:

- A hook that rejects tool calls with sensitive-looking arguments (path traversal, env-var substitution in shell arguments).
- A hook enforcing a per-tool cost budget.
- A hook enforcing a project-wide policy (e.g., "no tool that writes to `node_modules`").

See [Hooks (contract)](Hooks).

---

## Denial shapes

A deny at any layer surfaces to the caller (typically the LLM via the tool-result path) as a typed error:

| Denier | Error class | Error code | Audit decider |
|---|---|---|---|
| `grantStageTool` → interactor returned `deny` or `defer` | `ToolTerminal` | `GrantDenied` | `interactor` (with `grantProposalId`) |
| Mode / interactor (no SM attached) | `ToolTerminal` | `UserDenied` or `ModeDenied` | `mode` or `interactor` |
| Guard hook | `ToolTerminal` | `GuardDenied` (with guard name) | `guardHook` |

With an attached SM, a proposal is either in envelope (runs) or out of envelope (routes through `grantStageTool` — the denial path above). There is no separate "`SMDenied`" code; the stage expresses approval policy through `allowedTools` and the grant-interaction outcome, not through a per-call deny.

All `grantStageTool` denials (interactor `deny` or interactor `defer`) surface to the LLM with the `GrantDenied` error code; the audit record distinguishes them by `decider` and records the `grantProposalId` so the audit trail links back to the originating proposal. **Headless without `--yolo` is a separate path** — the IP request emits-and-halts the turn instead of producing a denial result that reaches the LLM. See [Headless and Interactor § Headless emit-and-halt](Headless-and-Interactor#headless-behavior-emit-and-halt-q-7) for the canonical rule; the audit record for a halted request is the `HeadlessInteractionRequired` decision, not a `GrantDenied`.

The LLM sees a typed error shape — not a stack trace, not a guard implementation detail. See [Error Model](Error-Model).

---

## Approval audit records

Each approval outcome emits one record:

| Record | Fields |
|---|---|
| `ToolCallApproved` | `toolName`, `origin`, `decider` (`sm` / `mode` / `allowlist` / `interactor` / `subagent-envelope`), `argsReferences`; if consumed a grant token, adds `grantProposalId`; if approved via a child session's envelope, adds `subagentId`. |
| `ToolCallDenied` | `toolName`, `origin`, `decider` (`mode` / `interactor` / `headless` / `guardHook`), `errorCode`, `argsReferences`; if originated from a `grantStageTool` proposal, adds `grantProposalId`; if from a child session, adds `subagentId`. |
| `ToolCallModeInvoked` | `modeAtDecision` (`ask` / `yolo` / `allowlist`). Only emitted when the mode gate ran — omitted when an SM was attached and the proposal resolved via `allowedTools` or `grantStageTool`, or when a subagent envelope bypassed the mode gate. |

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
| `delegate` | `{ prompt: "...", requestedEnvelope: ["read"], model: { modelId: "haiku" } }` from a parent on `(anthropic, sonnet)` at depth 0 | `delegate:provider=anthropic:model=haiku:depth=0:envelope=read` |

The exact pattern shape is per-tool — tools with destructive variants will derive distinct keys for the destructive form. Tools with simple read shapes may derive a single key over the entire tool surface. The wiki does not prescribe the pattern; the contract requires only the four properties above.

When a tool's approval-key includes operational identity beyond the user-visible args (e.g., the resolved `(providerId, modelId)` for `delegate`), differing identities produce differing keys — the user's trust decision is bound to that identity. The function still satisfies "pure over args" because the canonical identity is populated into the args before `deriveApprovalKey` is invoked. See [Delegate Tool § Approval-key derivation](Delegate-Tool#approval-key-derivation) for the canonical-args pattern that lets `delegate` include the resolved model in its key without breaking purity.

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

## Subagent envelope and child-session approvals

Tool approvals inside a [subagent session](Subagent-Sessions) follow the same precedence stack as the parent session, with one addition: a **user-approved envelope** at child-session spawn that bypasses the inherited mode gate for the listed tools.

```mermaid
sequenceDiagram
    autonumber
    participant Orch as Orchestrator LLM
    participant Core
    participant Interactor
    participant Child as Child session loop
    participant Tool

    Orch->>Core: delegate(prompt, requestedEnvelope)
    Core->>Core: validate envelope is subset of parent's active tool manifest
    Core->>Interactor: approveSubagentEnvelope (subagentId, envelope, promptSummary)
    Interactor-->>Core: approve | deny
    alt approved
        Core->>Child: open child session<br/>seed envelope<br/>inherit mode + interactors + provider
        loop child session turn loop
            alt in-envelope tool
                Child->>Tool: call (mode gate bypassed; guard hooks still run)
            else out-of-envelope tool
                Child->>Core: tool call
                Core->>Core: evaluate inherited mode gate per Tool Approvals
                alt approve
                    Core->>Tool: call
                else deny
                    Core-->>Child: denied (typed error)
                end
            end
        end
    else denied
        Core-->>Orch: Subagent/EnvelopeDenied
    end
```

### Envelope mechanics

- The orchestrator LLM proposes a `requestedEnvelope` — a list of tool flat-names. Each name is validated as a strict subset of the parent session's currently-active tool manifest. Unknown names fail the `delegate` call with `Subagent/EnvelopeInvalid` before any prompt fires.
- Core auto-issues an [`approveSubagentEnvelope`](Interaction-Protocol#approvesubagentenvelope) request. The user sees the proposed envelope, the redacted prompt summary, and the inherited `(providerId, modelId)`. Approval is binary: `approve` or `deny`. There is no `defer`.
- An approved envelope grants **mode-gate-bypass** for the named tools for the **lifetime of the child session**. This is broader than the SM `grantStageTool` shape — `grantStageTool` is single-use per proposal; the subagent envelope covers an unbounded number of in-envelope calls until the child session terminates.
- Guard hooks still run on every executed call. A guard-deny still wins (per the SM-precedence safety-critical invariant, applied to subagents by analogy).

### Out-of-envelope inside a subagent

An out-of-envelope tool call inside a child session runs through the **inherited mode gate** as if there were no SM and no envelope. Concretely:

| Inherited mode | Out-of-envelope behavior |
|---|---|
| `ask` | Interactor prompts (`Approve`), attributed to the subagent. The cache scope is still session-scoped — the cache is on the child session, not the parent. |
| `yolo` | Runs without prompt. |
| `allowlist` | Approval-key matching as in the parent; matched runs, unmatched prompts. |

There is **no `grantSubagentTool` interaction**. The subagent envelope is a one-shot bundle approved at spawn; widening it mid-run is not a v1 capability. If the subagent needs a tool the user did not pre-authorize, that tool flows through the inherited mode gate normally — which means in `mode: ask` the user is prompted per call, attributed to the subagent.

### Why the user, not the LLM, owns the envelope

Letting the orchestrator's LLM unilaterally pick a mode-bypassing envelope would be a prompt-injection laundering channel. The envelope-approval IP kind closes the channel: the **user** decides whether to trust the subagent with the listed tools for this task. `--yolo` is the documented escape: when set on the parent, the envelope auto-approves for every spawn (matching `--yolo`'s general "skip all Interaction Protocol prompts" semantics in [Headless and Interactor § yolo escape](Headless-and-Interactor#yolo-escape)).

### Attribution

Every dialog raised on behalf of a child session — `approveSubagentEnvelope` at spawn, per-call `Approve` for out-of-envelope calls under `ask` mode, `Ask` and `Confirm` and `Auth.*` raised by the subagent — MUST display the `subagentId` and a short label of the subagent's task. The bundled UI's surface for this is described at [Default TUI § Subagents panel](Default-TUI#subagents-panel).

### Audit

Subagent-related approval audits land under the same `Approval` audit class as parent approvals, with the additional `parentSessionId`, `subagentId`, and `depth` fields described in [Audit Trail](Audit-Trail). The envelope-approval round-trip emits its own `SubagentEnvelopeApproved` / `SubagentEnvelopeDenied` records.

See [Subagent Sessions](Subagent-Sessions) for the full child-session spec.

---

## What approval does not cover

- Tool **outputs**. Approving a tool call does not approve its output; hooks on the post-tool stage may transform or redact.
- Provider requests. Mode gates tool calls, not LLM calls.
- Context assembly. There is no Context-Provider capability surface for env values — Q-6 removed it entirely. See [LLM Context Isolation](LLM-Context-Isolation).

---

## Related pages

- [Security Modes](Security-Modes)
- [State Machines](State-Machines)
- [Hooks (contract)](Hooks)
- [Headless and Interactor](Headless-and-Interactor)
- [Interaction Protocol](Interaction-Protocol)
- [Tools (contract)](Tools)
- [Error Model](Error-Model)
- [Audit Trail](Audit-Trail)
- [Parallel Tool Approvals](Parallel-Tool-Approvals)

---

## Changelog

### 1.0.0 — initial

- Approval sequence: SM → mode gate → guard hooks → execute. Serialized parallel approvals in core with per-prompt interactor fan-out; `ToolCallApproved` / `ToolCallDenied` / `ToolCallModeInvoked` audit records.
- Approval gate is per `(toolName, approvalKey)` where `approvalKey` comes from `tool.deriveApprovalKey(args)` (deterministic, no per-call noise, no side effects, pure over args).
- Cache scope: session-default, project-optional; `/trust --clear-approvals` clears the project-scope cache.
- Mode matrix operates on approval-keys; allowlist entries are approval-key string patterns, not tool IDs.
- SM precedence (invariant #1): SM-approve runs in any mode, SM-deny blocks in any mode; the mode gate uses `deriveApprovalKey(args)` output to match allowlist patterns.

### 1.1.0 — Subagent envelope and child-session approvals

- New "Subagent envelope and child-session approvals" section documents how tool approvals work inside a [child session](Subagent-Sessions). The orchestrator LLM proposes a `requestedEnvelope` (strict subset of the parent's active tool manifest); the user approves the envelope once at spawn via [`approveSubagentEnvelope`](Interaction-Protocol#approvesubagentenvelope). Approved envelope tools bypass the child session's mode gate for that child session's lifetime; out-of-envelope tools follow the inherited mode gate normally.
- No `grantSubagentTool` analog — out-of-envelope inside a subagent runs through the standard mode-gate path attributed to the subagent.
- `--yolo` propagation rule: child sessions inherit the parent's `--yolo`, so the envelope auto-approves under `--yolo`.
- Attribution: every dialog raised on behalf of a child session displays `subagentId`. Audit records carry `parentSessionId`, `subagentId`, `depth` per [Audit Trail](Audit-Trail).
- No removal or shape change to existing approval rules; additive on top of 1.0.0.

### 1.1.1 — Approval-key may include operational identity (clarification for delegate's per-spawn model selection)

- Clarification of the §Approval-key derivation principle: when a tool's approval-key includes operational identity beyond user-visible args (e.g., the resolved `(providerId, modelId)` for [`delegate`](Delegate-Tool)), differing identities produce differing keys. The user's trust decision is bound to that identity. The function still satisfies the "pure over args" property because the canonical identity is populated into the args before `deriveApprovalKey` is invoked.
- New table row showing `delegate`'s approval-key shape with a `model` override.
- Tools-contract `deriveApprovalKey(args)` purity unchanged — the canonical-args pattern is documented in [Delegate Tool § Approval-key derivation](Delegate-Tool#approval-key-derivation).
- Patch-version bump; no removal or shape change to existing rules.
