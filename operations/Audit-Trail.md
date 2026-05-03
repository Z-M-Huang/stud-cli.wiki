# Audit Trail

> `contractVersion`: **1.2.0**

The durable record of security-relevant, lifecycle, and workflow decisions made during a session. **Audit records never drop.** They are the authoritative operator-facing view of what happened.

---

## Intent

The [Event Bus](Event-Bus) is the **projection** side of observability — lossy, fan-out, real-time. The audit trail is the **durable** side — append-only, persisted through the active [Session Store](Session-Store), queryable after the fact.

Audit answers questions like: who approved this tool call? When was this MCP server first trusted? Which reload introduced the extension that later misbehaved?

---

## Shape

```mermaid
classDiagram
    class AuditRecord {
        recordId : UUID
        sessionId : UUID
        parentSessionId : UUID?
        subagentId : string?
        depth : int
        revisionId : int
        correlationId : UUID
        emittedAt : Instant
        class : AuditClass
        kind : string
        actor : Actor
        subject : Subject
        outcome : Outcome
        data : References
    }
    class Actor {
        type : user | sm | mode | interactor | guardHook | core | subagent
        id : string?
    }
    class Subject {
        type : tool | extension | server | path | prompt | resource | session | subagent
        id : string
    }
```

| Field | Meaning |
|---|---|
| `recordId` | Globally unique per record. |
| `correlationId` | Threads related records (same turn, same tool call, same trust exchange). |
| `class` | High-level category. |
| `kind` | Typed discriminator. |
| `actor` | Who decided or caused the event (user / SM / mode / guard / core / subagent). |
| `subject` | What was decided about (tool, server, extension, path, subagent, ...). |
| `outcome` | `approved`, `denied`, `executed`, `failed`, `registered`, `revoked`, `spawned`, `halted`, `aborted`, etc. |
| `data` | **References**, never resolved secrets. Argument references, env name references, prompt IDs. |
| `revisionId` | Session-internal monotonic counter — bumped on reload to thread audit records to the configuration in force. **Not persisted in the [session manifest](Session-Manifest)** (the slim manifest does not carry per-revision history); preserved only on emitted records and event-stream reconstructions. |
| `parentSessionId` | Present on every record emitted from a [child session](Subagent-Sessions). Equals the orchestrator session's `sessionId`. Absent on records from the orchestrator itself. |
| `subagentId` | Present on every record emitted from a child session. Session-unique identifier minted at the child's `Requested` lifecycle state. Threads every record produced by one subagent. |
| `depth` | The session's depth in the delegation chain. Orchestrator is depth 0; first-level subagents are depth 1; nested subagents (when `maxDepth > 1` is configured) are depth 2+. |

---

## Audit classes

| Class | What lands here |
|---|---|
| `Approval` | Tool-call approvals and denials (every path: SM, mode, allowlist, interactor, guard). |
| `Compaction` | Context compaction events (threshold hit, summary generated, reassembly). Includes `CompactionReasoningDowngraded`, `CompactionDoubleRan`, and `DoubleCompactionConfigured` per [Compaction and Memory § Compaction and audit](Compaction-and-Memory#compaction-and-audit). |
| `StageExecution` | SM stage lifecycle — `StageEntered`, `StageInitFailed` (authoring diagnostic), `StageCheckGateResult`, `StageAssertOutcome`, `StageExited`, `StageCancelled` (strict cancel), `StageGranted` (one-shot tool grant resolved), `WorkflowExit`. |
| `ModelSwitch` / `ProviderSwitch` | `/model`, `/provider` commands succeeded or failed with capability mismatch. |
| `Params` | `/params` and `--param` mutations. Records carry **redacted deltas** — `{ paramPath[], sourceLayer, redactedValue }` — never raw values. Includes `RuntimeParamsNotResumed` records emitted on resume when prior records show non-persisted overrides. See [Provider Params](Provider-Params) and [Audit-records-as-redacted-deltas](#audit-records-as-redacted-deltas) below. |
| `ExtensionsReloaded` | Reload added / removed / replaced extensions; session-internal `revisionId` bumped. |
| `TrustDecision` | Project trust granted / declined / revoked; MCP server trust changes. |
| `SMTransition` | State machine transitions, attachments, detachments. |
| `Integrity` | Integrity check results (checksum, signature, pin). |
| `SessionLifecycle` | `SessionStarted`, `SessionPersisted`, `SessionResumed`, `SessionClosed`. |
| `Turn` | Turn-shape lifecycle — `TurnStarted` (user input observed, turn correlation opened), `TurnEnded` (turn finished cleanly with finish reason and tool-call count), `TurnError` (turn aborted with class / code / cause chain / accumulator state). |
| `ProviderExchange` | Provider request-shape lifecycle — `ProviderRequest` (composed messages + tools), `ProviderResponse` (assistant text + tool calls + finish reason + token counts). |
| `ToolInvocation` | Tool-call lifecycle — `ToolCallStarted`, `ToolCallSucceeded`, `ToolCallFailed`. The args / result are full payloads per [content vs references](#content-vs-references). |
| `SubagentExecution` | [Subagent](Subagent-Sessions) child-session lifecycle — `SubagentSpawned` (child session opened with envelope and inherited posture), `SubagentEnvelopeApproved` / `SubagentEnvelopeDenied` (the [`approveSubagentEnvelope`](Interaction-Protocol#approvesubagentenvelope) round trip outcome with the user's `note`), `SubagentEscalated` (an out-of-envelope tool call inside the child session triggered an inherited mode-gate prompt; carries the originating `(toolName, approvalKey)` for cross-link), `SubagentCompleted` (child session ended naturally with first text-only assistant response; records the result digest), `SubagentHalted` (child IP request hit headless emit-and-halt; carries the `requestKind` and `correlationId`), `SubagentAborted` (cascade cancel or crash). |
| `SuppressedError` | An extension explicitly suppressed an error with a reason. |

Each class has a stable set of `kind` values listed on the relevant pages.

---

## Durability

- Audit records are written through the active [Session Store](Session-Store).
- The store owns retention. The filesystem bundled store retains for the life of the session file on disk.
- Audit records **must** be written before the logical effect propagates where possible. E.g., a `ToolCallApproved` record is written before the tool begins executing. If the store fails to persist, the approval fails per the store's error policy.

This is "audit before act" discipline. It is why core gives the store authority over audit durability.

---

## Audit vs event bus

```mermaid
flowchart LR
    Core[core emits event] --> Bus[Event Bus<br/>lossy]
    Core --> Audit[Audit classifier]
    Audit -->|if class maps to audit| Store[Session Store]
    Bus --> Loggers[Loggers]
    Bus --> UI[UI]
```

Many events map to audit records; not all. `ToolInvocationProposed` (an informational event) has no audit counterpart; `ToolCallApproved` (a decision) does.

A logger that wants **durability** subscribes as a Logger that marks its class `audit` (see [Loggers](Loggers)). Core's own audit path uses the Session Store, which ships bundled.

---

## Content vs references

stud-cli is a **local-only operator tool**. The audit trail is read by the operator who is debugging their own session — not exported, not aggregated, not shared. Two rules govern what the audit trail records:

**Resolved secrets are recorded as references — never values.** This is a hard invariant of the [Secrets Hygiene](Secrets-Hygiene) and [Session Manifest](Session-Manifest) pages and applies to the audit trail unchanged:

- Env reads → `envName` (never `envValue`).
- Keyring lookups → `secretRef` (never the resolved string).
- Credential headers in provider requests → redacted by the per-logger redaction pipeline before the record is appended.

**Transcript content is recorded verbatim.** For local-debugging utility, the audit trail records full content for transcript-shape data:

- User input messages → full text.
- Provider request bodies and response bodies (assistant text + tool calls) → full text and structured payloads.
- Tool call arguments and results → full payloads.
- Stage payloads handed across the message loop → full payloads.

A single record is capped at a per-logger truncation budget (default 64 KiB per field) to bound the worst-case file growth on a runaway response. Truncated payloads carry a `…[truncated NN bytes of MM]` sentinel so the original size is recoverable from the record.

Per-record content is subject to the [Loggers § Debug-level redaction](Loggers#debug-level-redaction) pipeline, which strips token-shaped strings (`sk-…`, `sk-ant-…`, `ghp_…`, `AIza…`, etc.) regardless of where they appear. This catches the case where an operator's API key or PII pattern slips into a tool result or model output.

This rule replaces the earlier "references, never content" posture, which was written for a model where audit aggregation across operators was anticipated. The local-only model makes verbatim transcripts strictly more useful and cannot leak across users by design.

### Audit records as redacted deltas {#audit-records-as-redacted-deltas}

The `Params` audit class records [provider params](Provider-Params) mutations issued via `/params` (slash command) or `--param` (launch flag) as **redacted deltas**, not raw payloads:

- **Path** — the `paramPath` array identifying which leaf in the params tree was mutated (e.g., `["effort"]` or `["thinkingConfig", "thinkingLevel"]`).
- **Source layer** — one of `defaultParams`, `launch`, or `/params`, identifying where the value came from.
- **Redacted value** — a shape-marker (`<redacted:string>`, `<redacted:integer>`, `<redacted:object>`) for the mutated value, plus the value verbatim only when it passes the same redaction pipeline that produces audit-safe content (token-shape, secret-shape, and credential-key-name patterns are stripped).

This is **stricter than the verbatim transcript rule** above: params surfaces are deliberately tighter because (a) `/params` is a control surface where misuse is plausible (a user pasting a credential), and (b) [Provider Params](Provider-Params) declares forbidden key names and forbidden value shapes at validation time, so any value that ends up in the audit pipeline has already passed validation but the audit pipeline still applies a defense-in-depth redaction.

### Subagent attribution chain

Every record emitted from a [child session](Subagent-Sessions) carries `parentSessionId`, `subagentId`, and `depth`. This lets operator queries thread the full delegation tree:

- "What did orchestrator session X delegate?" → filter by `parentSessionId == X`, group by `subagentId`.
- "What did subagent Y do?" → filter by `subagentId == Y`.
- "What is the call chain that produced this tool call?" → walk back through `parentSessionId` from depth N to depth 0.

`Approval` records emitted from a child session under the inherited mode gate carry the same fields, so a `ToolCallApproved` on a subagent's tool call links cleanly back to the orchestrator's `delegate` invocation. The orchestrator's own `delegate` tool call audits as a normal `ToolInvocation` record (no `parentSessionId`); the subagent it spawned audits with `parentSessionId` pointing at the orchestrator. The two are joined by sharing the same `correlationId` on the `delegate` proposal and the resulting `SubagentSpawned`.

The `SubagentSpawned` record carries the **requested envelope** verbatim, the **approved envelope** verbatim, the user's `note` from the `approveSubagentEnvelope` response, and the resolved **`(providerId, modelId)`** the child runs with — both the parent's `(providerId, modelId)` and (when overridden via the [`delegate` tool](Delegate-Tool)'s `model` arg per [Subagent Sessions § Model selection](Subagent-Sessions#model-selection)) the orchestrator-supplied target. This is the audit anchor a reviewer reads to answer "what was the user trusting this subagent with, on which model?"

The `SubagentEscalated` records produce a one-row-per-out-of-envelope-call trail. A subagent that the user trusted narrowly (envelope of one tool) and then prompted twenty times for additional tools in `mode: ask` produces a long `SubagentEscalated` chain — that signal indicates the orchestrator-supplied envelope was a poor fit for the task, and reviewers can use it to retune the orchestrator prompt.

---

### Reasoning content as sensitive derived data

When [Anthropic's `sendReasoning: true`](Provider-Params#reasoning-persistence-policy-sendreasoning) is in effect (the v1 default), assistant messages contain thinking blocks alongside text and tool-call structure. Reasoning content is treated as **sensitive derived data**:

- For **persistence** (manifest, durable conversation history): treated like assistant text — durable, full-fidelity by default.
- For **logs, audit-trail records of provider exchanges, exports, and compaction summaries**: reasoning text is subject to the same redaction patterns as assistant text. A reasoning block that quoted a tool result containing secret-shaped material is redacted in audit even though the tool result itself was already redacted at its own boundary.

This separation matters because reasoning blocks can repeat user secrets or tool output verbatim while reasoning about them. Defense-in-depth redaction applies at every audit boundary the reasoning crosses.

---

## Retention and query

Audit shape is stable within a contract version. Queries (via the `/audit` command or direct store access) filter by:

- `class` / `kind`.
- `correlationId` (threading).
- `actor.type`.
- Time range.

The Session Store decides retention. Filesystem sessions keep everything for as long as the file exists. Cross-session audit aggregation is the operator's problem — out of scope for v1.

---

## Audit during reload

A reload emits a dedicated correlation ID. All records from the reload (validation diagnostics, capability negotiations, extension registrations, ordering-manifest rewrites, trust re-prompts) share it. See [Extension Reloading](Extension-Reloading).

---

## Audit at resume

Resume appends to the existing audit history; it does not overwrite. A `SessionResumed` record marks the join, including validation results against the persisted manifest.

Audit records from the pre-crash portion of the session are already persisted. Resume does not re-emit them.

---

## Audit does not replace the event bus

Audit is for the operator question "what happened, why, and who decided it." The event bus is for real-time observation, UI rendering, and debugger tooling. Subscribers that need every transform, every token, every hook invocation use the bus. Audit is the security / lifecycle cut.

---

## Related pages

- [Observability](Observability)
- [Event Bus](Event-Bus)
- [Session Store (contract)](Session-Store)
- [Session Manifest](Session-Manifest)
- [State Machines](State-Machines)
- [Security Modes](Security-Modes)
- [Tool Approvals](Tool-Approvals)
- [LLM Context Isolation](LLM-Context-Isolation)
- [Secrets Hygiene](Secrets-Hygiene)
- [Extension Reloading](Extension-Reloading)
- [Provider Params](Provider-Params) — the `Params` audit class records redacted deltas, not raw values.

---

## Changelog

### 1.0.0 — initial

- Audit class taxonomy: `Approval`, `Compaction`, `StageExecution`, `ModelSwitch`/`ProviderSwitch`, `ExtensionsReloaded`, `TrustDecision`, `SMTransition`, `Integrity`, `SessionLifecycle`, `Turn`, `ProviderExchange`, `ToolInvocation`, `SuppressedError`.
- Durability discipline: "audit before act" — records written via the active Session Store before logical effects propagate where possible.
- Content vs references: resolved secrets recorded as references (env names, secret refs); transcript content recorded verbatim with per-field truncation budget; per-record redaction strips token-shaped strings.
- Retention is store-owned; queries via `/audit` filter by class/kind/correlationId/actor.

### 1.1.0 — `Params` audit class; reasoning content as sensitive derived data

- New `Params` audit class records `/params` and `--param` mutations as **redacted deltas** (`{ paramPath[], sourceLayer, redactedDelta }`). Includes `RuntimeParamsNotResumed` records emitted on resume when prior records show non-persisted overrides.
- New "Audit records as redacted deltas" subsection documents the redaction pipeline applied to params surfaces: shape-marker redaction over and above value-shape detection, defense in depth against credential paste-misuse.
- New "Reasoning content as sensitive derived data" subsection documents the audit-pipeline treatment of Anthropic reasoning blocks: durable for persistence, redacted for logs/audit/exports/summaries. Patterns extend to reasoning text quoted from prior tool results.
- Compaction class extended with `CompactionReasoningDowngraded`, `CompactionDoubleRan`, `DoubleCompactionConfigured` per [Compaction and Memory](Compaction-and-Memory).
- No removal or shape change for pre-existing audit classes; the additions are additive on top of 1.0.0.

### 1.2.0 — `SubagentExecution` audit class; subagent attribution fields

- New `AuditRecord` fields `parentSessionId`, `subagentId`, `depth` on every record emitted from a [child session](Subagent-Sessions). Threads the full delegation tree for operator query.
- New `SubagentExecution` audit class with kinds `SubagentSpawned`, `SubagentEnvelopeApproved`, `SubagentEnvelopeDenied`, `SubagentEscalated`, `SubagentCompleted`, `SubagentHalted`, `SubagentAborted`. The `SubagentSpawned` record carries requested + approved envelopes verbatim and the user's `note` for full reviewer context.
- `Actor.type` extended with `subagent`. `Subject.type` extended with `subagent` for records that target the subagent itself (e.g., the `delegate` tool's `Subject` is the spawned subagent).
- New "Subagent attribution chain" subsection under Content vs references documents how operators query the delegation tree, how `Approval` records inside a child session link cleanly to the orchestrator's `delegate` proposal via shared `correlationId`, and how a long `SubagentEscalated` chain signals envelope-fit problems.
- No removal or shape change for pre-existing audit classes; additive on top of 1.1.0.
