# Default TUI

Bundled reference UI — the terminal-user-interface that ships with stud-cli. It is a **subscriber + interactor** per [UI (contract)](UI): renders events from the bus and handles Interaction Protocol requests.

Reference only. Normative UI contract in [UI](UI).

---

## Role

- Subscribes to event kinds relevant for user display (turns, tool calls, provider streams, approvals, diagnostics).
- Declares `roles: ['subscriber', 'interactor']` and participates in the multi-interactor race described by [Interaction Protocol](Interaction-Protocol#multiple-interactors).
- Dispatches keyboard shortcuts to bundled Commands.
- Hosts default-TUI-specific UI region plugins for users who want to customize one section without replacing the whole UI.

## Bundling and replacement

`default-tui` ships bundled and enabled for interactive sessions. Users who want a completely different UI install another `UI` extension and either:

- Leave both UIs enabled, in which case both can subscribe/render and any interactor-capable UI participates in Interaction Protocol fan-out.
- Disable `default-tui` in UI config and rely on the replacement UI.

Partial customization should target the region system below. Full replacement should implement the [UI contract](UI) directly; it may expose its own renderer-local regions, but it is not required to use the `default-tui` region ABI.

The bundled UI has a two-step startup model:

- **Descriptor / startup surface** — enough to report startup errors and declare that an interactive renderer exists.
- **Renderer materialization** — the Ink / React renderer loads only when an interactive session actually starts.

---

## Visual direction

When materialized, the bundled TUI uses an Ink / React terminal renderer. The default visual target is a single-column, color-rich "Concept C" layout:

![Default TUI Concept C reference mockup](../../assets/ui/default-tui-concept-c.png)

The image above is a reference mockup for the intended feel, not a pixel-perfect implementation contract.

- Deep navy / near-black background.
- Warm off-white transcript text.
- Green, coral, and cyan accents.
- No permanent right-side panel.
- Tool progress, MCP/resource context, thinking, approvals, and diagnostics render inline in the transcript or through dialogs.
- The below-input status line is a compact CLI stats surface, not an IDE status bar.

Color is enabled by default in interactive terminals. `NO_COLOR` remains an explicit opt-out per [Platform Integration](Platform-Integration#terminal-integration); it is not the default look.

---

## Layout

```mermaid
flowchart TD
    Root[TUI window] --> Header["header:<br/>stud-cli, session, provider/model, mode"]
    Root --> Transcript["transcript:<br/>history, streaming assistant output, thinking, tool cards, interactions"]
    Root --> Composer["composer:<br/>bordered multiline input + slash palette overlays"]
    Root --> Status["statusLine:<br/>branch, context %, input/output tokens, tool/MCP counts, elapsed"]
```

The default layout stays single-column on desktop and narrow terminals. It does not reserve a side panel for tools, progress, context, or MCP servers. Those details appear only when relevant:

- Inline expandable transcript cards for tool calls and tool results.
- Slash commands such as `/tools`, `/diagnostics`, `/mcp`, and `/context`.
- Focused dialogs for approval/auth/select flows.
- Status-line widgets for session-level CLI stats.

The default composer is keyboard-first. It does not render a send button, attachment button, or context dropdown by default; sending, paste handling, file references, and context changes route through keyboard bindings or commands.

### Composer sizing and pasted content

The composer starts as a single-row input. It grows vertically as the draft needs more room, up to the default TUI's viewport-aware maximum; after that, the composer scrolls internally so the transcript and status line remain stable.

Large pasted blocks are collapsed in the composer display to stable placeholders such as `[pasted content #1]`. This is a rendering affordance only:

- The full pasted text remains part of the draft buffer.
- The placeholder preserves the pasted block's insertion point relative to surrounding typed text.
- Pressing Enter submits the resolved draft with each placeholder expanded back to the original pasted content.
- The submitted user message, audit surface, token accounting, and context assembly see the full resolved input, not the placeholder label.
- The user can expand, remove, or replace a pasted block before submit.

The collapse threshold is a default-TUI setting, not a core protocol feature. Region plugins that decorate or replace the composer must preserve the same resolved-input semantics.

---

## UI regions

The default TUI exposes renderer-local **regions** so UI authors can customize specific sections while keeping the default shell, focus model, command dispatch, and Interaction Protocol behavior.

Region plugins are UI extensions with `roles: ['region']` that target `default-tui`. They run in-process under the normal extension trust model. They are not a new core extension category, and they do not receive authority beyond the UI Host API surface.

| Region | Purpose |
|---|---|
| `startup` | First loading / diagnostic screen before the main session view settles. |
| `transcript` | Above-input session history: user messages, assistant output, thinking, tools, approvals, system notices. |
| `composer` | Input-box chrome and slash-palette presentation. The default TUI still owns submission and focus routing. |
| `statusLine` | Below-input status rows and widgets. |
| `dialogs` | Approval, select, confirm, auth, password, and ask-user overlays. |

Each region contribution declares:

| Field | Meaning |
|---|---|
| `roles` | Includes `region`. |
| `targetUI` | Must be `default-tui` for this reference surface. |
| `region` | One of the region names above. |
| `mode` | `replace`, `append`, or `decorate`. |
| `priority` | Higher priority wins for ordering; ties break by extension id. |
| `component` | Ink / React component exported by the region plugin. |

Composition rules:

- `replace` swaps the default region. Highest priority replacement wins.
- `append` renders after the default or replaced region.
- `decorate` wraps the default or replaced region.
- Region components receive a safe view model and controller callbacks. They do not receive raw provider credentials, raw env, another extension's state slot, or direct tool-call authority.
- The default TUI keeps global keyboard routing, paste handling, command dispatch, and Interaction Protocol response submission centralized.

---

## Status line

The `statusLine` region is below the composer. It is designed for ccstatusline-style session telemetry without adding a permanent side panel or IDE-style editor metadata.

Bundled widgets:

- Git branch.
- Context-window usage percentage.
- Input token count.
- Output token count.
- Active / available tool count.
- MCP server count.
- Elapsed session time.
- Diagnostics count when non-zero.

The status line should not show editor/runtime details such as language mode, TypeScript or Node versions, cursor line/column, indentation, file encoding, or line endings. Provider/model and security mode belong in the compact header, not the stats line.

Status widgets can draw from two source types:

| Source | Use case |
|---|---|
| `session` | Data already known to core or the TUI view model, such as context percentage, input/output token counts, tool/MCP counts, diagnostics, or elapsed time. |
| `process` | Async subprocess-backed data such as `git branch`, custom scripts, or local repo health. |

Process-backed widgets:

- Run asynchronously and never block token rendering or Interaction Protocol prompts.
- Default to no shell; `shell: true` must be explicit.
- Run with cwd set to the project root unless configured otherwise.
- Have a timeout, refresh interval, max stdout bytes, and stale-value fallback.
- Treat stdout as render-only UI data. It is never inserted into LLM context.
- Truncate and redact stderr before diagnostics.
- Are cancelled on TUI deactivate/dispose.

---

## Event handling

| Event kind | UI behavior |
|---|---|
| `SessionTurnStart` | Mark new turn; scroll to bottom. (When the event payload carries `subagentId`, route to the subagent's card instead of the main transcript.) |
| `ProviderTokensStreamed` | Append to current assistant message. (Subagent-attributed streams render inline on the subagent's card; see [Subagents panel](#subagents-panel).) |
| `ToolInvocationProposed` | Render an inline pending tool card in the transcript (or on the subagent's card if `subagentId` is set). |
| `ToolInvocationStarted` | Update the inline card to running. |
| `ToolInvocationSucceeded` | Render an inline result preview; large results collapse by default. |
| `ToolInvocationFailed` | Render typed error inline with retry hint. |
| `HookFired` | Logged at verbose levels; not shown by default. |
| `CapabilityNegotiated` | Status bar; full diagnostic on expand. |
| `ManifestRevised` | Status notice; `/health` shortcut. |
| `DeprecationWarning` | Footer toast. |
| `SubscriberOverflow` | Footer warning. |
| `SubagentSpawned` | Add a card to the [Subagents panel](#subagents-panel); render a one-line transcript notice with the subagent label and depth. |
| `SubagentEnvelopeApproved` / `SubagentEnvelopeDenied` | Update the subagent card; on deny, render a transcript notice citing the user's `note`. |
| `SubagentEscalated` | Bump the card's escalation counter; the actual approval prompt fires through the Interaction Protocol with attribution. |
| `SubagentCompleted` | Mark the card complete; fade after the grace window. The orchestrator's `delegate` tool result renders in the main transcript. |
| `SubagentHalted` | Mark the card halted; render a transcript notice with the `requestKind` and a `--yolo` hint. |
| `SubagentAborted` | Mark the card aborted; render a transcript notice with the abort reason. |

---

## Interaction Protocol

The TUI handles typed requests from core:

- `Ask` → input field with the prompt.
- `Approve` → yes/no dialog with context (tool, args, sensitivity).
- `Select` → list selector.
- `Auth.DeviceCode` → OAuth device flow instructions rendered inline.
- `Auth.Password` → secure input dialog; value is not echoed or logged.
- `Confirm` → focused yes/no dialog.
- `grantStageTool` → one-shot stage-tool grant dialog with redacted args summary.
- `approveSubagentEnvelope` → subagent envelope approval dialog. Renders the requested tool list, the redacted prompt summary, the inherited `(providerId, modelId)`, and the depth. Approve grants envelope-bypass for the child session's lifetime; deny aborts the spawn. See [Interaction Protocol § approveSubagentEnvelope](Interaction-Protocol#approvesubagentenvelope).

Responses go back through the Interaction Protocol synchronously.

### Subagent attribution on dialogs

The bundled TUI displays a `subagentId` chip and the subagent's `label` (or a truncation of the subagent's task prompt) on every dialog raised on behalf of a [child session](Subagent-Sessions). This applies uniformly across every kind — `Ask`, `Approve`, `Select`, `Confirm`, `Auth.*`, `approveSubagentEnvelope`. The user always sees which agent is asking. The normative requirement that interactors surface subagent attribution lives at [Subagent Sessions § Attribution in dialogs](Subagent-Sessions#attribution-in-dialogs); this section describes how the bundled TUI satisfies that requirement.

The chip is also the visual link between a dialog and the corresponding card in the Subagents panel below.

For `Ask` dialogs raised by a subagent, the bundled TUI additionally surfaces a "answer is visible to subagent <label>'s model context" cue under the input field. This makes the [LLM Context Isolation](LLM-Context-Isolation#subagent-sessions) Path-A nature of the answer explicit before the user types.

---

## Subagents panel

The bundled TUI ships a renderer-local **Subagents panel** as a region contributor on the `transcript` region. The panel renders a list of currently-running [subagents](Subagent-Sessions) with their state, label, depth, and short progress summary. It collapses to nothing when no subagents are in flight.

```mermaid
flowchart LR
    Bus[Event Bus<br/>Subagent* + parented turn/tool events] -->|fast path| Panel[Subagents panel state]
    Audit[host.audit.activeSubagents] -->|reconciliation snapshot| Panel
    Panel -->|render| Card1[Subagent card #1<br/>label, depth, state, escalations]
    Panel -->|render| Card2[Subagent card #2]
    Card1 -->|click| Trail[scroll transcript to subagent's<br/>most recent activity]
```

### Data sources

The panel binds two sources to keep state consistent:

- **Event bus (fast path).** Subscribes to `SubagentSpawned`, `SubagentEnvelopeApproved`, `SubagentEnvelopeDenied`, `SubagentEscalated`, `SubagentCompleted`, `SubagentHalted`, `SubagentAborted`, plus the parented `SessionTurnStart` / `ProviderTokensStreamed` / `ToolInvocationProposed` events filtered by `subagentId`. Updates land in real time.
- **Audit-backed snapshot (source of truth).** The panel reconciles every N seconds (default: 2s) against the canonical "which subagents are running" view exposed through the [Host API audit service](Host-API#audit--auditlogger) — every `SubagentSpawned` whose corresponding terminal record has not yet landed. Reconciliation handles event-bus drops ([Event Bus § Delivery model](Event-Bus#delivery-model)), so a panel cannot show phantom subagents or miss real ones.

### Card content

Each subagent card displays:

- **Label** — the orchestrator-supplied `label` from the `delegate` call, truncated.
- **Depth chip** — the subagent's depth in the delegation chain (`d1`, `d2`, …).
- **State** — `running`, `awaiting envelope`, `escalated`, `halted`, `aborted`, or `completed (just now)` for a brief grace period.
- **Envelope** — the approved tool flat-names, comma-joined.
- **Escalation count** — incremented per `SubagentEscalated` event; click drills into the escalation history in the transcript.
- **Last activity** — the most recent `ProviderTokensStreamed` or `ToolInvocationProposed` event emitted under this `subagentId`, summarized.

A child session is removed from the panel after `SubagentCompleted` / `SubagentHalted` / `SubagentAborted` plus a short fade window (default 5s) so the user notices the terminal state.

### Region replacement

The panel is implemented as a UI extension with `roles: ['region']` and `region: 'transcript'`, `mode: 'append'`. Other UIs may replace it with `mode: 'replace'` per the [region rules](#ui-regions) above; replacements remain bound by the same data-source contract (event bus + audit-backed reconciliation).

Typing `/` opens the slash palette. The palette is a UI projection over the command catalog; executing an entry still dispatches through [Commands](Commands).

Palette sources:

- Bundled and extension commands.
- Prompt-backed commands exposed by the prompt-command bridge.
- MCP prompts exposed as namespaced entries.
- Contextual command completions from command metadata.

`/model` with no arguments opens a model picker scoped to the **current provider's** `models[]`. For example, while `bailian` is the active provider with `models: ["qwen3.6-plus", "glm-5"]`, the picker lists those two and nothing else. Choosing one dispatches `/model <name>`, runs [Capability Negotiation](Capability-Negotiation), audits success or failure, and leaves the current model unchanged on mismatch.

`/provider` with no arguments opens a provider picker over every entry in `settings.json.providers`. Each row shows the provider id (the map key, e.g., `bailian`, `openai-prod`) and the entry's `protocol`. Choosing one dispatches `/provider <id>`; the new provider's `active.model` (or its first `models[]` entry by default) becomes the current model. Cross-provider model selection is therefore `/provider` followed by `/model`.

---

## Keyboard shortcuts (illustrative)

| Key | Action |
|---|---|
| `Enter` | Send input. |
| `Ctrl+C` | Cancel current turn. |
| `Ctrl+R` | Reload extensions (`/reload`). |
| `/` | Command prompt. |
| `Tab` | Complete tool / command name. |
| `Esc` | Close dialog / dismiss toast. |
| `Ctrl+L` | Clear screen; history preserved. |

Shortcuts dispatch to Commands so they are auditable the same as typed commands.

---

## Shell-integration optional

The TUI may adopt a host-terminal integration (e.g., adding an indicator to the terminal title) when the terminal supports it. This is cosmetic and does not change behavior.

---

## Headless

The TUI **is not** the headless path. Headless sessions either attach an SM or run in `yolo`. See [Headless and Interactor](Headless-and-Interactor).

---

## Rendering modes

The Default TUI ships with a single rendering mode in v1: the live frame draws inline in the terminal's normal scrollback and is repositioned with cursor-move escapes on each redraw. This is the same approach Ink-based CLIs use by default, and it works for the typical interactive case.

Two known symptoms surface on heavy turns:

- The viewport jumps back to the live frame on every redraw, making it impossible to read earlier transcript while the model is working.
- Some terminals (the VS Code integrated terminal, tmux, iTerm2 under load) flicker as the redraw rate climbs.

A planned alternative — alternate-screen buffer, fixed viewport, in-app scrolling, mouse capture, transcript-mode search — addresses both. See [Default TUI — Fullscreen rendering mode](Default-TUI-Fullscreen-Mode) for the full design and phased plan. **Not in v1.**

---

## Related pages

- [UI (contract)](UI)
- [Default TUI — Fullscreen rendering mode](Default-TUI-Fullscreen-Mode)
- [Interaction Protocol](Interaction-Protocol)
- [Event Bus](Event-Bus)
- [Headless and Interactor](Headless-and-Interactor)
- [Commands (contract)](Commands)
- [Prompt Registry](Prompt-Registry)
