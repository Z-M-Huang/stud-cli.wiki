# Default TUI — Fullscreen rendering mode

A planning page for an alternative rendering path on the bundled [Default TUI](Default-TUI). Reference only — the normative UI surface remains the [UI](UI) contract. This page describes a future feature: it is **not** in v1.

---

## Why this exists

The default rendering mode draws the live frame (composer, status line, dialogs, in-flight tool cards) inside the terminal's normal scrollback. Every redraw repositions the cursor to the top of the live frame using ANSI escape sequences. While the frame is small and updates are infrequent, this is invisible. During a heavy turn (multiple tools in flight, streamed assistant tokens, dialog open) the frame redraws many times per second and each redraw forces the terminal to bring the cursor row into view — so a user who has scrolled up to read prior output is yanked back to the bottom on every redraw.

Two related problems share the same root cause:

- **Scroll-yank.** Reviewing earlier transcript while the model is working is unusable; the viewport jumps every few hundred milliseconds.
- **Flicker.** Some terminal emulators (the VS Code integrated terminal, tmux, iTerm2 under load) cannot keep up with the redraw rate and visibly flash the live frame on each update.

Eliminating both in the default path would require replacing the live-frame redraw strategy across the bundled TUI. Fullscreen mode is the alternative: a parallel rendering path users opt into when they hit the symptoms, leaving the default path intact for users on terminals that handle it well.

---

## Scope

A user-toggleable rendering mode on the bundled Default TUI. **Not** a core protocol feature, **not** a new extension category, **not** a change to any contract.

The mode owns:

- How the frame is drawn (alternate-screen buffer, fixed viewport).
- How scrolling works (in-app, with auto-follow).
- How mouse events are handled (captured, dispatched in-app).
- How searching prior transcript works (transcript-mode overlay).
- How the conversation exits the alternate buffer back to the user's terminal scrollback (explicit dump command).

The mode does **not** change:

- The Interaction Protocol or any dialog flows.
- Event ordering or audit emission.
- Subagent attribution or the [Subagents panel](Default-TUI#subagents-panel) shape.
- Any contract version or extension surface.

---

## What changes for the user

Side-by-side with the default mode:

| Concern | Default mode | Fullscreen mode |
| :--- | :--- | :--- |
| Live frame position | Floats at the bottom of scrollback; moves as new transcript arrives | Pinned to a fixed viewport region |
| Composer position | Moves up the screen as tool cards / messages append | Pinned to the bottom of the viewport |
| Memory growth with conversation length | Linear in transcript size | Flat — only visible messages are rendered |
| Scrolling | Native terminal scrollback | In-app, with auto-follow (pause on scroll-up) |
| Search | Native terminal search (e.g. `Cmd+F`, tmux copy mode) | Transcript-mode overlay with `/` / `n` / `N` |
| Text selection | Native click-and-drag | In-app drag-select with copy-on-release; a bypass modifier yields native behavior |
| URL opening | Native `Cmd`-click | Plain click |
| Tool result expansion | Always expanded inline | Click to expand collapsed cards |
| After exit | Conversation remains in scrollback | Conversation lives only in the alternate buffer; lost on exit unless the user dumped it back |

The transition is bidirectional and preserves session state — switching mid-session does not reset the conversation.

---

## Layout under fullscreen mode

```mermaid
flowchart TD
    Buffer[Terminal alternate-screen buffer] --> Viewport[Fixed viewport]
    Viewport --> Header["header strip:<br/>session, provider/model, mode"]
    Viewport --> Visible["visible transcript window:<br/>only rows in view are rendered"]
    Viewport --> Composer["composer pinned to bottom:<br/>multiline input + slash palette"]
    Viewport --> Status["status line below composer:<br/>elapsed, tokens, tools, MCP"]
    Visible -.-> Buffered["off-screen transcript above:<br/>kept in app-side ring"]
    Visible -.-> Future["off-screen transcript below:<br/>not yet scrolled into view"]
```

The viewport renders only the rows currently in view plus a small overscan band. Off-screen messages are held in an app-side ring, not in the terminal. Memory stays bounded regardless of conversation length.

---

## Behavior

### Entering and exiting

The user enters fullscreen mode through one of three equivalent paths:

- A bundled command run mid-session. The TUI persists the choice in the user's settings and relaunches into fullscreen, preserving the session.
- A launch flag.
- An environment variable read at launch.

The user exits the same way — through the same command, the inverse flag, or by unsetting the variable. Either way, the alternate buffer is released and the terminal is restored to its prior contents.

### Scrolling and auto-follow

The mode handles scroll input itself. Bindings cover keyboard scrolling (`PgUp`, `PgDn`, jump-to-top, jump-to-bottom, optional half-page and full-page) and mouse wheel.

Auto-follow keeps the viewport at the bottom while output streams in. Scrolling up pauses auto-follow until the user scrolls back to the bottom or presses jump-to-bottom. Permission prompts and other interactor dialogs scroll into view regardless of auto-follow state.

A user-level "auto-follow off" setting disables follow entirely so the viewport never moves on its own.

### Mouse handling

When mouse capture is on, the mode interprets these gestures inside the app:

- **Cursor-position click** in the composer.
- **Click on a collapsed tool result** to expand it; click again to collapse. Tool call and result expand together.
- **Click on a URL or file path** to open it. URLs go to the user's browser; file paths open in the default application.
- **Click and drag** to select transcript text. Selection follows iTerm2-style word boundaries on double-click, full line on triple-click.
- **Mouse wheel** to scroll.

Selection is copied to the clipboard on mouse release. Where direct clipboard access is unavailable (e.g. SSH), the mode falls back to OSC 52 escape sequences, with documented terminal-side opt-ins where needed.

A `Shift`-modifier (or the platform's bypass modifier where applicable) hands a single click-and-drag back to the terminal so the user can use native selection without leaving the mode. A user-level setting also disables mouse capture entirely while keeping the flicker-free rendering — keyboard scrolling continues to work, native selection returns.

### Transcript mode

A keyboard shortcut toggles a transcript overlay that gives `less`-style navigation over the conversation:

- `/` opens search; `n`/`N` jump between matches; `Enter` accepts; `Esc` cancels and restores the prior scroll position.
- `j`/`k`/arrows for line navigation; `g`/`G` for top/bottom.
- An "export" shortcut writes the full conversation back into the terminal's native scrollback as ordinary text — turning the user's terminal search and copy tools loose on it without leaving the app.
- A second "export" shortcut writes the conversation to a temporary file and opens it in `$VISUAL` or `$EDITOR`.

A "focus" sub-mode dims tool calls down to one-line summaries with edit diffstats and shows only the user's last prompt and the model's final response. Useful for reviewing long sessions without the noise.

### Render economy

Three behaviors keep the mode cheap:

1. **Visible-only rendering.** Off-screen messages are not in the React tree; they are recreated when the user scrolls into them.
2. **Single-pass redraws.** The mode does not use `log-update` semantics; it owns the alternate buffer outright and writes only the cells that changed since the previous frame.
3. **Throttled streaming.** Token deltas coalesce within a small frame budget so the terminal does not see every token as a separate update.

---

## Tradeoffs accepted

This mode is **not** strictly better than the default — it is differently good. The user picks based on which set of constraints fits their workflow.

| Tradeoff | Default mode | Fullscreen mode |
| :--- | :--- | :--- |
| Scroll-yank during heavy turns | Yes | No |
| Memory growth in long conversations | Linear | Flat |
| Terminal flicker on slow renderers | Possible | None |
| Conversation persists in scrollback after exit | Yes | Only if explicitly exported |
| Native terminal search works | Yes | Only after exporting; otherwise use the transcript overlay |
| Native click-and-drag selection | Yes | Bypass-modifier or capture-off setting required |
| Native `Cmd`-click on URLs | Yes | Replaced by plain click; some terminals defer to native handler |
| New keybindings to learn | None | Scroll, transcript mode, copy |

The default mode stays the default. Fullscreen mode is opt-in.

---

## Compatibility

Fullscreen mode requires:

- A terminal that implements the alternate-screen buffer (ANSI `?1049h` / `?1049l`).
- For mouse support: a terminal that forwards mouse events when an application requests them. Most modern terminals do; some require a per-profile setting.
- For desktop terminal multiplexers: tmux's mouse mode must be enabled; iTerm2's tmux integration mode (`tmux -CC`) is **not** supported because the alternate buffer and mouse tracking interact poorly with iTerm2's pane projection.

The mode degrades gracefully when a capability is missing: no mouse capture means keyboard-only scrolling and native selection; no alternate buffer means the mode refuses to start with an actionable error.

---

## Out-of-scope clarifications

- The term "fullscreen" describes the alternate-buffer takeover (the way `vim` does), not maximizing the terminal window. The mode is independent of window size.
- Fullscreen mode is **not** the headless path. Headless sessions remain governed by [Headless and Interactor](Headless-and-Interactor).
- This mode does not change the [Subagents panel](Default-TUI#subagents-panel), the dialog flows, or any extension surface.
- This mode is **not in v1**. It is documented here so we can plan the transition; v1 ships the default mode only.

---

## Implementation phases (when this is built)

Listed in increasing order of cost. Earlier phases are useful on their own and can ship independently.

1. **Throttled redraws** in default mode. Coalesce live-frame updates inside a small frame budget. Same default rendering strategy, fewer yanks. Low-cost mitigation that buys time before any of the rest lands.
2. **Alternate-buffer rendering** with a fixed viewport, keyboard scroll, and auto-follow. No mouse, no transcript mode, no virtual scrolling — all messages still in the React tree. Solves the scroll-yank symptom on opt-in. Memory still grows.
3. **Virtual scrolling.** Render only visible messages plus overscan; keep off-screen messages in an app-side ring. Flat memory.
4. **Transcript mode** with `less`-style navigation, search, and the export-to-scrollback escape hatch.
5. **Mouse capture.** Click-to-expand, click URL/file, drag-select with clipboard, wheel scrolling, configurable bypass modifier, capture-off setting.
6. **Polish.** Focus sub-mode (one-line tool summaries), shimmer/animation tuning under the new render path, terminal-specific compatibility notes.

Phases 2–5 each carry their own per-terminal compatibility surface; expect a research-preview window before promoting any of them out of opt-in.

---

## Risks

A non-trivial change with several distinct failure modes. Each phase below ships with its own mitigation.

- **Per-terminal divergence.** The alternate buffer, mouse-event encoding, OSC 52 clipboard, and bracketed-paste behaviors all differ across terminals. Mitigation: ship the mode behind an opt-in toggle, gate each capability on a runtime probe, and document the supported matrix per phase.
- **Lost scrollback.** Users who exit the mode mid-session lose access to the conversation in their native terminal. Mitigation: the export-to-scrollback shortcut, the export-to-editor shortcut, and a one-time hint on first entry to the mode.
- **Mouse-capture friction.** Native selection stops working by default. Mitigation: bypass modifier for one-off native selection; a capture-off setting for users who never want capture; clipboard-fallback paths (OSC 52, tmux paste buffer) when direct clipboard is unavailable.
- **Multiplexer interaction.** tmux integration mode under iTerm2 (`tmux -CC`) breaks the assumptions this mode makes. Mitigation: detect and refuse with a clear message; document the unsupported configurations.
- **Implementation scope creep.** Phases 4–6 individually look small but together carry significant per-terminal testing. Mitigation: ship 1–3 first as a complete subset, evaluate adoption, only then commit to 4–6.

---

## Related pages

- [Default TUI](Default-TUI)
- [UI](UI)
- [Interaction Protocol](Interaction-Protocol)
- [Headless and Interactor](Headless-and-Interactor)
- [Platform Integration](Platform-Integration)
