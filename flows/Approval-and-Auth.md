# Approval and Auth

Two concrete uses of the Interaction Protocol: a tool-call approval and a device-code auth flow. Both ride the same typed request/response channel between core and the active interactor.

---

## Setup

- Default TUI is the active interactor.
- Security mode: `ask`.
- Model just proposed `Edit` on `src/foo.ts`.
- Separately, a provider extension needs to authenticate using device-code flow.

---

## Flow A: tool-call approval

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant TUI
    participant Core
    participant Mode as mode gate
    User->>Core: turn producing tool_calls
    Core->>Mode: check mode (ask)
    Mode-->>Core: interactor required
    Core->>TUI: "InteractionRequest { kind: 'Approve', tool: 'Edit', args: {...} }"
    TUI->>User: render prompt
    User-->>TUI: approve
    TUI-->>Core: "InteractionResponse { ok: true, decision: 'approve' }"
    Core->>Core: proceed with tool call
```

The **request** carries enough context for the interactor to render a meaningful prompt (tool name, argument preview, origin of the tool, current working directory summary). The **response** is a typed decision: `approve`, `approveOnce`, `deny`, or `denyAll`.

See [Tool Approvals](../security/Tool-Approvals), [Interaction Protocol](../core/Interaction-Protocol).

---

## Flow B: provider device-code auth

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant TUI
    participant Core
    participant Provider
    participant Auth as provider auth endpoint
    User->>TUI: "/provider use {provider-id}"
    TUI->>Core: command
    Core->>Provider: activate
    Provider->>Auth: start device-code
    Auth-->>Provider: "{ code, verification_url, expires_in }"
    Provider->>Core: "request interaction { kind: 'deviceCode', code, url }"
    Core->>TUI: InteractionRequest
    TUI->>User: "display: visit {url} — enter {code}"
    par user action
        User->>Auth: browser flow (out of band)
        Auth-->>User: approve
    and provider polling
        Provider->>Auth: poll
        Auth-->>Provider: "{ access_token } (when approved)"
    end
    Provider-->>Core: "activated — credential stored by ref"
    Core-->>TUI: "InteractionResponse { ok: true }"
    Core-->>TUI: provider ready
```

The out-of-band browser step is the user's responsibility. Core and the provider wait via polling; the interactor displays the code and URL and may optionally offer to open the browser. On success, the provider stores the credential **by reference** (see [Env Provider](../core/Env-Provider), [Secrets Hygiene](../security/Secrets-Hygiene)) — the resolved token never enters the session manifest.

---

## Contract guarantees

- **Request shape is typed.** Every `kind` has a schema; an interactor that does not recognize a kind replies `{ ok: false, code: "UnsupportedInteraction" }` and core handles it uniformly.
- **Response is bounded in time.** A request may carry a timeout; if the interactor does not respond, core treats the request as `Timeout` and the caller decides what to do (a tool-approval timeout denies the call; a device-code timeout fails auth).
- **Multiple interactors may be active concurrently.** A request fans out to every active interactor; the first to respond wins (`InteractionAnswered` is broadcast; late responses receive `Session/InteractionAlreadyAnswered`). Per-interactor FIFO is preserved; cross-interactor resolution is race-to-answer. Parallel tool approvals are serialized inside core, not at the interactor. See [Parallel-Tool-Approvals](Parallel-Tool-Approvals).

See [UI (contract)](../contracts/UI).

---

## SM precedence

If an SM is attached, the stage's `allowedTools` plus any active `grantStageTool` grant tokens decide each proposal:

- **in envelope** (in `allowedTools` or matching token) → SM-approve; mode gate bypassed; guard hooks still run.
- **out of envelope** → core auto-issues a `grantStageTool` interaction; the interactor's response decides. Approve mints a single-use token for exactly that proposal; deny / defer / no interactor → tool blocked.

This is the same SM-precedence rule repeated because a reader may land here cold: **SM runs first; SM-approve → run in any mode; SM-deny → block in any mode; no SM attached → mode gate applies.** See [Security Modes](../security/Security-Modes).

---

## Audit

- `ToolCallApproved` / `ToolCallDenied` — the `decider` field and the full denier→error-code mapping are defined in [Tool Approvals — Denial shapes](../security/Tool-Approvals#denial-shapes) and [Tool Approvals — Approval audit records](../security/Tool-Approvals#approval-audit-records). This page does not restate the mapping.
- `AuthCompleted` with provider ID and credential reference (never the resolved token).
- Correlation ID threads request → response → resulting action.

See [Audit Trail](../operations/Audit-Trail).

---

## Related pages

- [Interaction Protocol](../core/Interaction-Protocol)
- [UI (contract)](../contracts/UI)
- [Tool Approvals](../security/Tool-Approvals)
- [Env Provider](../core/Env-Provider)
- [Secrets Hygiene](../security/Secrets-Hygiene)
- [Parallel-Tool-Approvals](Parallel-Tool-Approvals)
