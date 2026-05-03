# Delegate Tool

The bundled tool that opens a [subagent session](Subagent-Sessions) on behalf of the orchestrator's LLM. This page describes the reference implementation that ships with stud-cli; the normative shape lives in [Subagent Sessions](Subagent-Sessions) and the [Tools contract](Tools).

`delegate` is bundled in-tree (not sourced from [agentool](Bundled-Tools)) because it integrates with core's child-session machinery and the [Interaction Protocol](Interaction-Protocol)'s `approveSubagentEnvelope` kind — both of which are core surfaces. The same in-tree-not-agentool rationale applies as to [Context-Compaction](Context-Compaction): a tool that mutates session-shaped state belongs next to the runtime that owns that state.

---

## Identity

| Field | Value |
|---|---|
| Name | `delegate` (flat, no prefix) |
| Origin | `bundled` (in-tree) |
| `kind` | `Tool` |
| `executor` | `local` |
| `gated` | `true` (the tool itself is approval-gated; the spawned envelope is **separately** approved via [`approveSubagentEnvelope`](Interaction-Protocol#approvesubagentenvelope)) |

The tool is registered at boot alongside the agentool-sourced bundled tools listed in [Bundled Tools](Bundled-Tools); name shadowing rules from [Configuration Scopes](Configuration-Scopes#shadowing-consequences) apply.

---

## Purpose

Lets the orchestrator's LLM open a child session that runs a focused sub-task with a constrained, user-approved tool envelope. The orchestrator's tool call returns the subagent's final assistant text once the child session terminates naturally, or returns a typed `haltStatus` if the child halts under headless mode.

`delegate` is the **only** sanctioned channel for subagent spawning in v1. Other extensions opening "additional sessions" remain ungoverned by the wiki; only sessions opened through `delegate` are [subagent sessions](Subagent-Sessions) with audit-chain attribution, IP routing, cancellation cascade, and headless behavior all specified.

---

## Input schema

```
{
  "type": "object",
  "required": ["prompt"],
  "properties": {
    "prompt": {
      "type": "string",
      "description": "The user-facing task description handed to the subagent. Becomes the child session's first user message; no orchestrator transcript is inherited."
    },
    "requestedEnvelope": {
      "type": "array",
      "items": { "type": "string" },
      "default": [],
      "description": "Tool flat-names the subagent should be pre-authorized to call without per-call mode-gate prompting. Must be a strict subset of the parent session's currently-active tool manifest. The user (or --yolo) approves the envelope at spawn via approveSubagentEnvelope; once approved, in-envelope tools bypass the child session's mode gate for the child's lifetime. An empty envelope means every subagent tool call follows the inherited mode gate."
    },
    "label": {
      "type": "string",
      "description": "Optional short human-readable label for the subagent. Surfaces in the TUI subagent panel and on every dialog raised by the subagent. Defaults to a truncation of `prompt`."
    },
    "model": {
      "type": "object",
      "additionalProperties": false,
      "required": ["modelId"],
      "properties": {
        "providerId": {
          "type": "string",
          "description": "Optional. Defaults to the parent session's active providerId. Must refer to a loaded provider id in the layered settings.json `providers` map."
        },
        "modelId": {
          "type": "string",
          "description": "Required when `model` is present. Must appear in the resolved provider's `models[]` list."
        }
      },
      "description": "Optional override of the subagent's (providerId, modelId). Default: same as parent. Validated at spawn against the loaded providers' configuration and the model's required capability set before any approval prompt fires. See Subagent Sessions § Model selection."
    }
  }
}
```

**Validation order:**

1. Depth cap enforced before any other check. A `delegate` call from a session whose `depth` already equals the configured `maxDepth` (default 1) fails immediately with `Subagent/DepthExceeded`. No envelope-approval prompt fires.
2. Model resolution and validation. Resolve `(providerId, modelId)`: if the `model` arg is omitted, both fall back to the parent's `(providerId, modelId)`; if the `model` arg is present, `modelId` is required by JSON schema (a missing leaf field returns `Validation/InputInvalid`) and `providerId` falls back to the parent's when omitted. Reject with `Subagent/ModelInvalid` if the resolved providerId is not a loaded provider or the resolved modelId is not in that provider's `models[]`. Reject with `Subagent/ModelCapabilityMismatch` if the resolved model does not satisfy the subagent's required capability set inherited from the parent (at minimum `toolCalling: hard` whenever the envelope is non-empty, per [Capability Negotiation § Required capabilities](Capability-Negotiation#required-capabilities)). No envelope-approval prompt fires. See [Subagent Sessions § Model selection](Subagent-Sessions#model-selection) for the full design rationale.
3. Strict-subset envelope validation. Each name in `requestedEnvelope` must resolve in the parent's currently-active tool manifest. Unknown or unavailable names fail with `Subagent/EnvelopeInvalid`. No envelope-approval prompt fires.
4. The orchestrator's `delegate` tool call itself is approval-gated like any other tool call ([Tool Approvals](Tool-Approvals)). In `mode: ask` the user is prompted to approve the `delegate` invocation; the `approvalKey` derivation includes the resolved `(providerId, modelId)` and the `requestedEnvelope` so a delegation with a given model and envelope to the same task shape caches as one approval.
5. Once `delegate` is approved, core auto-issues `approveSubagentEnvelope` (see [Subagent Sessions § Envelope](Subagent-Sessions#envelope)). The IP request payload's `model` field carries the resolved `(providerId, modelId)`, which may differ from the parent's when the orchestrator passed an override.

---

## Output schema

```
{
  "type": "object",
  "oneOf": [
    {
      "required": ["result"],
      "properties": {
        "result": {
          "type": "string",
          "description": "The subagent's final assistant text response. Returned when the child session reaches Completed (first text-only assistant response)."
        },
        "subagentId": { "type": "string" },
        "transcriptRef": { "type": "string", "description": "Audit-trail reference threading every record from this subagent." }
      }
    },
    {
      "required": ["haltStatus"],
      "properties": {
        "haltStatus": {
          "type": "object",
          "properties": {
            "requestKind": { "type": "string", "enum": ["approveSubagentEnvelope", "Approve", "Ask", "Select", "Confirm", "Auth.DeviceCode", "Auth.Password"] },
            "correlationId": { "type": "string" },
            "subagentId": { "type": "string" },
            "decision": { "const": "halt" },
            "reason": { "type": "string" }
          }
        }
      }
    },
    {
      "required": ["aborted"],
      "properties": {
        "aborted": {
          "type": "object",
          "properties": {
            "reason": { "type": "string", "enum": ["parentCancel", "depthExceeded", "envelopeDenied", "envelopeInvalid", "crash", "providerFailure"] },
            "subagentId": { "type": "string" }
          }
        }
      }
    }
  ]
}
```

The orchestrator's LLM sees one of three result shapes: a successful `result`, a `haltStatus` (the subagent paused at an Interaction Protocol boundary under headless), or an `aborted` (the subagent never completed). Each shape carries enough context for the orchestrator to decide what to do next.

---

## Approval-key derivation

The `delegate` tool's `deriveApprovalKey(args)` returns a string of the form:

```
delegate:provider=<providerId>:model=<modelId>:depth=<n>:envelope=<sorted tool names joined by '+'>
```

For example, `delegate(prompt: "Look up the Linear issue", requestedEnvelope: ["http-request", "read"])` from a parent on `(anthropic, sonnet)` at depth 0 derives the approval key `delegate:provider=anthropic:model=sonnet:depth=0:envelope=http-request+read`. The same call with `model: { modelId: "haiku" }` derives `delegate:provider=anthropic:model=haiku:depth=0:envelope=http-request+read` — a **different cache key**, because the user's trust decision is bound to model identity, not just the envelope.

The `prompt` is **not** part of the approval key — different prompts with the same `(provider, model, depth, envelope)` cache as one approval. The approval-key contract requires this: the user is consenting to the **shape of delegation**, not the verbatim task text. The full prompt is still surfaced to the user at the gate, just not used to fragment the cache.

`deriveApprovalKey` is pure-of-args per [Tools § `deriveApprovalKey`](Tools). The `(providerId, modelId)` it reads is the **resolved** pair populated by `delegate`'s preflight validator (which fills in parent fallbacks before the resolver invokes the function). There is no resolver sidechannel; the approval key never contains an `<inherit>` placeholder.

The `approveSubagentEnvelope` request that follows uses its own correlation ID and is not cached — every spawn re-prompts unless `--yolo` is set.

---

## Gating

`delegate` is `gated: true`. It runs through [Tool Approvals](Tool-Approvals) like any other tool. With an SM attached on the parent, the `delegate` invocation either matches the stage's `allowedTools` (in-envelope) or routes through `grantStageTool`. With no SM attached, the parent session's mode gate runs.

Once `delegate` is approved, the spawn-time `approveSubagentEnvelope` IP request is **separate** — the user authorizes the subagent envelope independently of authorizing the `delegate` invocation. This two-step approval is intentional: approving "may delegate" should not implicitly approve "may bypass mode gate for these tools."

Guard hooks fire on the `delegate` tool call like any other.

---

## Config

```
{
  "type": "object",
  "properties": {
    "enabled": { "type": "boolean", "default": true },
    "timeoutMs": { "type": "integer", "default": 0, "description": "0 = no timeout. The subagent runs as long as its turn loop runs; cancellation is the operator's lever." },
    "maxDepth": {
      "type": "integer",
      "default": 1,
      "minimum": 0,
      "description": "Maximum subagent depth allowed. Default 1: the orchestrator can spawn subagents, but subagents cannot themselves call delegate. Configurable upward per project; 0 disables delegation entirely (the tool registers but every call fails Subagent/DepthExceeded)."
    }
  }
}
```

Per [Configuration Scopes](Configuration-Scopes), a project that wants nested delegation can override `maxDepth` in its `.stud/` config. A globally-tightened `maxDepth: 0` disables `delegate` for every project unless the project layer overrides it.

---

## Sensitivity and audit

- `delegate`'s `args` are recorded verbatim in audit per the [Audit Trail § Content vs references](Audit-Trail#content-vs-references) rule for tool arguments. The `requestedEnvelope` is verbatim; the resolved `model: { providerId, modelId }` is verbatim; the `prompt` text is verbatim subject to the standard per-record truncation budget and token-shape redaction.
- The subagent the call spawns produces its own audit chain rooted at `SubagentSpawned`, with `parentSessionId` pointing back at the orchestrator session and the resolved `(providerId, modelId)` recorded so reviewers see what model the user authorized. See [Audit Trail § Subagent attribution chain](Audit-Trail#subagent-attribution-chain).
- The orchestrator's own `delegate` tool call audits as a normal `ToolInvocation` record (no `parentSessionId`, since the orchestrator IS the parent).

---

## Examples

### Successful delegation

Orchestrator's LLM calls:

```
delegate(
  prompt: "Find the open Linear issues tagged 'auth' and summarize them.",
  requestedEnvelope: ["http-request"]
)
```

User sees an `approveSubagentEnvelope` dialog: "Subagent requests envelope: [`http-request`]. Task: 'Find the open Linear issues tagged auth and summarize them.' Approve?" User clicks `approve`. Child session opens, makes several `http-request` calls without further prompting, returns text:

```
"Found 4 open issues tagged 'auth':
 - LIN-1234 'Auth token rotation broken on stage'
 - LIN-1289 'Add MFA to admin panel'
 ..."
```

The orchestrator's `delegate` tool call resolves with `{ result: "Found 4 open issues...", subagentId: "...", transcriptRef: "..." }`.

### Envelope denied

Orchestrator's LLM calls:

```
delegate(
  prompt: "Clean up unused files in the repo.",
  requestedEnvelope: ["bash", "write"]
)
```

User sees the envelope dialog and clicks `deny` (the envelope is too broad for an unattended subagent). The orchestrator's `delegate` tool call resolves with `{ aborted: { reason: "envelopeDenied", subagentId: "..." } }`. The orchestrator's LLM sees the abort and decides what to do — possibly retry with a narrower envelope.

### Delegation with model override

Orchestrator's LLM calls:

```
delegate(
  prompt: "Summarize the changes in the last commit.",
  requestedEnvelope: ["read"],
  model: { modelId: "haiku" }
)
```

The parent runs on `(anthropic, sonnet)`; the orchestrator chooses `haiku` for this sub-task because it is cheaper for a routine summarization. Preflight resolves `(anthropic, haiku)` (providerId inherits from parent), checks that `haiku` is in `anthropic.models[]`, and confirms the inherited capability set is satisfied. The user sees an `approveSubagentEnvelope` dialog showing "Subagent requests envelope `[read]` on model `(anthropic, haiku)`. Task: 'Summarize the changes...'." After approval, the child runs on `haiku`. The `SubagentSpawned` audit records `(anthropic, haiku)` for review.

### Delegation with invalid model

Orchestrator's LLM calls:

```
delegate(
  prompt: "...",
  requestedEnvelope: ["read"],
  model: { modelId: "haiku-omega-7" }
)
```

`haiku-omega-7` is not in any loaded provider's `models[]` list. Preflight rejects with `Subagent/ModelInvalid`; **no IP request fires**; no envelope-approval prompt is shown. The orchestrator's `delegate` tool call resolves with `{ aborted: { reason: "modelInvalid", subagentId: "..." } }`. The orchestrator's LLM sees the abort and may retry with a different model identifier or none.

### Headless halt

Parent session is launched headless without `--yolo`. Orchestrator's LLM calls `delegate(prompt: "...", requestedEnvelope: [...])`. The `approveSubagentEnvelope` request fires; in headless without `--yolo`, the [uniform emit-and-halt rule](Headless-and-Interactor#headless-behavior-emit-and-halt-q-7) applies. The `delegate` tool call resolves with `{ haltStatus: { requestKind: "approveSubagentEnvelope", correlationId: "...", subagentId: "...", decision: "halt", reason: "headless: no interactor and no --yolo escape" } }`. The orchestrator can surface the halt or fail the turn.

### Headless under `--yolo`

Same scenario, but parent launched with `--headless --yolo`. The envelope auto-approves. The child session opens. Inside the child, every IP request also auto-approves under the inherited `--yolo`. The subagent runs to completion or fails on a non-IP error.

---

## Limitations (v1)

- **No subagent-of-subagent by default.** `maxDepth` defaults to 1; configurable upward per project.
- **Per-call model override at spawn (new in 1.1.0).** The orchestrator's LLM may pass an optional `model` arg to override the subagent's inherited `(providerId, modelId)`. Validated at spawn before any approval prompt fires. Once spawned, the child cannot change its model during its turn loop.
- **No envelope amendment after spawn.** The user cannot grow or shrink the approved envelope mid-run.
- **No streaming back to the orchestrator.** The orchestrator's `delegate` tool call resolves only when the subagent reaches a terminal state — the orchestrator does not see the subagent's intermediate output. UIs project the subagent's progress through the [Event Bus](Event-Bus#events-from-inside-a-child-session); the orchestrator's LLM does not.
- **No persistent / resumable subagents.** Crash loses in-flight subagents; resume reports them aborted via the [Audit Trail](Audit-Trail#subagent-attribution-chain).

Each is an explicit v1 scoping; future relaxations go through a contract bump on [Subagent Sessions](Subagent-Sessions) and a documented migration.

---

## Related pages

- [Subagent Sessions](Subagent-Sessions) — normative architecture page
- [Subagent Delegation flow](Subagent-Delegation) — end-to-end walkthrough
- [Bundled Tools](Bundled-Tools) — context for why `delegate` is in-tree like Context-Compaction
- [Tools (contract)](Tools) — the shape every tool follows
- [Tool Approvals](Tool-Approvals) — gating for the `delegate` invocation; subagent envelope and child-session approvals
- [Interaction Protocol](Interaction-Protocol) — `approveSubagentEnvelope` kind
- [Headless and Interactor](Headless-and-Interactor) — emit-and-halt for subagent IP requests
- [Audit Trail](Audit-Trail) — `SubagentExecution` audit class
- [Event Bus](Event-Bus) — `Subagent*` event kinds and child-session attribution on existing kinds
