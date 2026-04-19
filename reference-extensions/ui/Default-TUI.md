# Default TUI

Bundled reference UI — the terminal-user-interface that ships with stud-cli. It is a **subscriber + interactor** per [UI (contract)](../../contracts/UI): renders events from the bus and handles Interaction Protocol requests.

Reference only. Normative UI contract in [UI](../../contracts/UI).

---

## Role

- Subscribes to event kinds relevant for user display (turns, tool calls, provider streams, approvals, diagnostics).
- Registers as the session's **active interactor** when no other interactor is configured.
- Dispatches keyboard shortcuts to bundled Commands.

---

## Layout (illustrative)

```mermaid
flowchart TD
    Root[TUI window] --> Header["header:<br/>session id, model, mode"]
    Root --> Main["main pane:<br/>conversation history"]
    Root --> Side["side pane:<br/>tool call summary"]
    Root --> Bottom["bottom:<br/>input + status"]
```

Panes adapt to terminal size; narrow terminals collapse the side pane into a toggle.

---

## Event handling

| Event kind | UI behavior |
|---|---|
| `SessionTurnStart` | Mark new turn; scroll to bottom. |
| `ProviderTokensStreamed` | Append to current assistant message. |
| `ToolInvocationProposed` | Show pending tool call card. |
| `ToolInvocationStarted` | Show "running" indicator. |
| `ToolInvocationSucceeded` | Render result (preview if large). |
| `ToolInvocationFailed` | Render typed error with retry hint. |
| `HookFired` | Logged at verbose levels; not shown by default. |
| `CapabilityNegotiated` | Status bar; full diagnostic on expand. |
| `ManifestRevised` | Status notice; `/health` shortcut. |
| `DeprecationWarning` | Footer toast. |
| `SubscriberOverflow` | Footer warning. |

---

## Interaction Protocol

The TUI handles typed requests from core:

- `Ask` → input field with the prompt.
- `Approve` → yes/no dialog with context (tool, args, sensitivity).
- `Pick` → list selector.
- `Auth.DeviceCode` → OAuth device flow instructions rendered inline.

Responses go back through the Interaction Protocol synchronously.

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

The TUI **is not** the headless path. Headless sessions either attach an SM or run in `yolo`. See [Headless and Interactor](../../runtime/Headless-and-Interactor).

---

## Related pages

- [UI (contract)](../../contracts/UI)
- [Interaction Protocol](../../core/Interaction-Protocol)
- [Event Bus](../../core/Event-Bus)
- [Headless and Interactor](../../runtime/Headless-and-Interactor)
- [Commands (contract)](../../contracts/Commands)
