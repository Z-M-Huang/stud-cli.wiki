# Launch Arguments

> `contractVersion`: **1.0.0**

The canonical list of CLI flags stud-cli accepts at session start. Launch arguments resolve **once** at startup and feed into the session manifest; there is no mid-session flag change.

Flags listed below are referenced across the wiki. Anything not listed here does not exist as a launch argument.

> **Launch arguments are runtime-mode toggles only.** Nothing about extension, provider, model, or project identity is settable on the command line — that all lives in [`settings.json`](../contracts/Settings-Shape). The project root is always `<cwd>/.stud` (see [Project Root](Project-Root)); to target a different project, change directory before launching.

---

## Fixed launch surface

The accepted launch flags are exactly seven:

- `--continue`
- `--headless`
- `--yolo`
- `--mode <ask|yolo|allowlist>`
- `--sm <id>`
- `--help`
- `--version`

Unknown flags fail validation and print usage. No other startup flags are accepted in v1.

---

## Flags

### `--continue`

Resumes the latest persisted session.

| | |
|---|---|
| Type | boolean (presence = true). |
| Default | False (no flag means a new session). |
| Example | `stud --continue` |
| Effects | Runs the resume pipeline using the active Session Store. Resume restores message history, attached-SM state, mode, and project root from the persisted session. |

### `--headless`

Starts the session with no interactor attached.

| | |
|---|---|
| Type | boolean (presence = true). |
| Default | False. |
| Example | `stud --headless` |
| Effects | Any [Interaction Protocol](../core/Interaction-Protocol) request emits a structured `permission required` result and halts the turn. Headless requires a pre-configured default provider + model via `settings.json` or env. |

### `--yolo`

Enables prompt-free execution.

| | |
|---|---|
| Type | boolean (presence = true). |
| Default | False. |
| Example | `stud --headless --yolo` |
| Effects | In headless mode, skips all prompts. In interactive mode, skips tool approvals. This flag does not replace `--mode`; it is a launch-time execution behavior toggle. |

### `--mode <ask\|yolo\|allowlist>`

Selects the [security mode](../security/Security-Modes) for a new session.

| | |
|---|---|
| Type | enum |
| Default | `settings.json` resolution, else `ask`. |
| Allowed values | `ask`, `yolo`, `allowlist`. |
| Example | `stud --mode allowlist` |
| Effects | Fixed for the session lifetime. Session-start only; resumed sessions restore the persisted mode rather than re-resolving it from argv. |

### `--sm <id>`

Attaches the named [State Machine](../contracts/State-Machines) at session start.

| | |
|---|---|
| Type | string (SM id). |
| Default | None. |
| Example | `stud --sm code-review` |
| Effects | Runs `attach` after extensions activate on a new session. On resume, attached SM state is restored from persisted manifest state rather than selected anew from argv. |

### `--help`

Prints usage and exits.

| | |
|---|---|
| Example | `stud --help` |

### `--version`

Prints the current package version and exits.

| | |
|---|---|
| Example | `stud --version` |

---

## Flags not accepted

The wiki deliberately rejects the following as out-of-scope for v1:

| Not a flag | Why |
|---|---|
| `--api-key <value>` | Literal secrets on the command line appear in process listings and shell history. Configure providers through `settings.json` `apiKeyRef` or OS env. |
| `--resume <sessionId>` | Replaced by `--continue`. No session-id argv resume surface is accepted. |
| `--provider <id>` | Provider selection belongs in `settings.json`. |
| `--model <name>` | Model selection belongs in `settings.json`. |
| `--session-store <name>` | Session-store selection belongs in `settings.json`. |
| `--debug` | Logging configuration belongs in `settings.json`. |
| `--project-root <path>` | Project root is always `<cwd>/.stud`. To target a different project, change directory before launching. See [Project Root](Project-Root). |
| `--project <path>` | No `--project*` flag exists. To target a different project, change directory before launching. |
| `--scope <bundled\|global\|project>` | No scope-limiting launch flag in v1. |
| `--no-trust-prompt` | No dedicated launch flag in the fixed v1 surface. |
| `--trust-once` | No dedicated launch flag in the fixed v1 surface. |
| `--no-color` / `--color` | Use `NO_COLOR` env var per [Platform Integration § Terminal integration](Platform-Integration#terminal-integration). |
| `--install <package>` | No registry-based install in v1. See [Extension Installation](Extension-Installation). |
| `--offline` | stud-cli is online-only. See [Network Policy](Network-Policy). |

---

## Manifest recording

The launch parser is pure. The shell wrapper acts on the parsed result and, for new sessions, records only the session-fixed fields that belong in the slim manifest: message history, attached-SM state, mode, and project root. Resume restores those fields from persistence.

---

## Related pages

- [Headless and Interactor](Headless-and-Interactor)
- [Security Modes](../security/Security-Modes)
- [Session Manifest](../core/Session-Manifest)
- [Session Lifecycle](../core/Session-Lifecycle)
- [Persistence and Recovery](../core/Persistence-and-Recovery)
- [Session Resume](../flows/Session-Resume)
- [Secrets Hygiene](../security/Secrets-Hygiene)

---

## Changelog

### 1.0.0 — initial

- Fixed seven-flag launch surface: `--continue`, `--headless`, `--yolo`, `--mode <ask|yolo|allowlist>`, `--sm <id>`, `--help`, `--version`. Anything else (including `--project-root`, `--api-key`, `--provider`, `--model`) is rejected with usage.
- `--continue` resumes the latest persisted session.
- `--headless` halts on any Interaction Protocol request (emit-and-halt rule, see [Headless and Interactor](Headless-and-Interactor)).
- `--yolo` is the headless escape valve and the interactive tool-approval skip; never flips the session-fixed mode.
- No API key via argv: credentials come through `apiKeyRef` or env (invariant #2).
- Project root is always `<cwd>/.stud` (see [Project Root](Project-Root)); no `--project-root` override.
