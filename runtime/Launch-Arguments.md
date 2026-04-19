# Launch Arguments

The canonical list of CLI flags stud-cli accepts at session start. Launch arguments resolve **once** at startup and feed into the session manifest; there is no mid-session flag change.

Flags listed below are referenced across the wiki. Anything not listed here does not exist as a launch argument — extensions that want configuration go through [`settings.json`](../contracts/Settings-Shape), not custom flags.

---

## Precedence

Within a single session, most fields that can be set by flag can also be set by `settings.json`. Precedence (highest wins):

1. CLI flag at session start.
2. Project `settings.json` (`<cwd>/.stud/`).
3. Global `settings.json` (`~/.stud/`).
4. Bundled default.

See [Configuration Scopes](Configuration-Scopes) for the full scope-merge story.

---

## Flags

### `--mode <ask|yolo|allowlist>`

Selects the [security mode](../security/Security-Modes). Fixed for the session lifetime; the manifest records it.

| | |
|---|---|
| Type | enum |
| Default | `ask` (via [Security Modes](../security/Security-Modes#mode-is-session-fixed) resolution). |
| `settings.json` equivalent | `securityMode.mode`. |
| Overrides | Both `settings.json` layers. |
| Effects | Locks the mode for the session. Mid-session switch is not available. |

### `--sm <name>`

Attaches the named [State Machine](../contracts/State-Machines) at session start.

| | |
|---|---|
| Type | string (SM name). |
| Default | None (no SM attached unless `settings.json` selected one). |
| `settings.json` equivalent | `active.attachedSM`. |
| Overrides | Both `settings.json` layers. |
| Effects | Runs `attach` after extensions activate. See [Cardinality and Activation § Active selection](../contracts/Cardinality-and-Activation#active-selection). |

### `--provider <id>`

Selects the current provider for composition.

| | |
|---|---|
| Type | string (provider id). |
| Default | From `settings.json` `active.provider`, else the single loaded provider if unambiguous, else an error. |
| `settings.json` equivalent | `active.provider`. |
| Overrides | Both `settings.json` layers. |

### `--model <name>`

Selects the model on the current provider.

| | |
|---|---|
| Type | string. |
| Default | Provider's default model. |
| `settings.json` equivalent | Per-provider `model` field. |
| Overrides | `settings.json`'s provider entry for this session only. |

### `--session-store <name>`

Selects the active [Session Store](../contracts/Session-Store).

| | |
|---|---|
| Type | string. |
| Default | From `settings.json` `active.sessionStore`, else the bundled filesystem store. |
| Overrides | Both `settings.json` layers. |
| Effects | Single active store per session. Resume must use the same store. |

### `--resume <sessionId>`

Resumes a prior session by id.

| | |
|---|---|
| Type | UUID. |
| Default | None (new session). |
| Effects | Runs the [resume](../core/Persistence-and-Recovery#resume) pipeline. Must match the store recorded in that session's manifest; cross-store resume is not supported. |

### `--headless`

Starts the session with no interactor attached.

| | |
|---|---|
| Type | boolean (presence = true). |
| Default | False when a TTY is present and `CI` is not set; auto-on when `CI=true` per [Platform Integration § CI detection](Platform-Integration#ci-detection). |
| Effects | Interaction requests that have no non-interactive default fail the session with exit code `4`. See [Headless and Interactor](Headless-and-Interactor). |

### `--debug`

Enables debug-level logging across bundled loggers.

| | |
|---|---|
| Type | boolean (presence = true). |
| Default | False. |
| `settings.json` equivalent | `logging.level: "debug"`. |
| Effects | Loggers emit debug-level records. **Redaction of secrets is mandatory** — a debug logger that writes a resolved secret is a bug. See [Secrets Hygiene](../security/Secrets-Hygiene) and the bundled [File logger](../reference-extensions/loggers/File). |

### `--project <path>`

Overrides the project root. Rarely used; equivalent to `cd <path> && stud-cli`.

| | |
|---|---|
| Type | path. |
| Default | The shell cwd. |
| Effects | `<path>/.stud/` is the project layer. Same canonicalization and no-walk-up rules apply; see [Project Root](Project-Root). |

### `--scope <bundled|global|project>`

Limits active scopes to the specified layer **and below**.

| | |
|---|---|
| Type | enum. |
| Default | `project` (all layers active). |
| Effects | `--scope global` ignores the project layer; useful for reviewing a project's behavior in a bundled-and-global-only baseline. |

### `--no-trust-prompt`

Refuses project trust without prompting.

| | |
|---|---|
| Type | boolean (presence = true). |
| Default | False. |
| Effects | When `<cwd>/.stud/` exists and is not already trusted, the session starts with bundled + global only. No prompt. Useful for CI on untrusted code. |

### `--trust-once`

Trusts the project for this session without writing to the trust list.

| | |
|---|---|
| Type | boolean (presence = true). |
| Default | False. |
| Effects | Equivalent to choosing "Trust once" on the trust prompt. See [Project Trust § Decision options](../security/Project-Trust#decision-options). |

### `--version`

Prints the stud-cli version and exits.

### `--help`

Prints usage and exits.

---

## Flags not accepted

The wiki deliberately rejects the following as out-of-scope for v1:

| Not a flag | Why |
|---|---|
| `--no-color` / `--color` | Use `NO_COLOR` env var per [Platform Integration § Terminal integration](Platform-Integration#terminal-integration). |
| `--api-key <value>` | Literal secrets on the command line appear in process listings and shell history. Configure through `settings.json` `env` references or OS env. |
| `--install <package>` | No registry-based install in v1. See [Extension Installation](Extension-Installation). |
| `--offline` | stud-cli is online-only. See [Network Policy](Network-Policy). |

---

## Manifest recording

Every flag that resolves into the session manifest is recorded with its source — `"flag"` — so audit can distinguish a flag-driven mode from a settings-driven one. See [Session Manifest](../core/Session-Manifest) and [Cardinality and Activation § Active selection](../contracts/Cardinality-and-Activation#active-selection).

---

## Related pages

- [Configuration Scopes](Configuration-Scopes)
- [Platform Integration](Platform-Integration)
- [Headless and Interactor](Headless-and-Interactor)
- [Security Modes](../security/Security-Modes)
- [Session Manifest](../core/Session-Manifest)
- [Project Trust](../security/Project-Trust)
- [Secrets Hygiene](../security/Secrets-Hygiene)
