# Simple Tools

Grouped reference tools that are small enough to document together: `Read`, `Write`, `Glob`, `Grep`, `Diff`, `Http-Request`, `Web-Search`.

Reference only. Contract in [Tools](../../contracts/Tools).

---

## Read

| Field | Meaning |
|---|---|
| Name | `Read` |
| Sensitivity | `read` |
| Inputs | `path`, `offset?`, `limit?` (lines). |
| Output | `{ content, truncated? }`. |

Reads a file with optional range. Returns line-numbered content for parser-friendly display. Binary files fail with `InputInvalid` / `NotText`.

---

## Write

| Field | Meaning |
|---|---|
| Name | `Write` |
| Sensitivity | `mutate` |
| Inputs | `path`, `content`, `overwrite?` (default: require missing or guarded). |
| Output | `{ pathWritten, bytes }`. |

Creates or overwrites a file. Atomic write via temp + rename. A hook may guard overwrites to require explicit confirmation for paths under source control.

---

## Glob

| Field | Meaning |
|---|---|
| Name | `Glob` |
| Sensitivity | `read` |
| Inputs | `pattern`, `path?`, `limit?`. |
| Output | `{ paths[], truncated? }`. |

Pattern file search. Returns modification-time-sorted results by default.

---

## Grep

| Field | Meaning |
|---|---|
| Name | `Grep` |
| Sensitivity | `read` |
| Inputs | `pattern`, `path?`, `glob?`, `type?`, `output?` (modes: `files_with_matches` / `content` / `count`), `caseInsensitive?`. |
| Output | Mode-dependent. |

Content search. Uses a ripgrep-class implementation for performance. Returns paths, counts, or matching lines per `output` mode.

---

## Diff

| Field | Meaning |
|---|---|
| Name | `Diff` |
| Sensitivity | `read` |
| Inputs | `a`, `b` (paths or strings). |
| Output | `{ diff, addedLines, removedLines }`. |

Textual diff between two sources. Unified format.

---

## Http-Request

| Field | Meaning |
|---|---|
| Name | `HttpRequest` |
| Sensitivity | `network` |
| Inputs | `method`, `url`, `headers?`, `body?`, `maxBytes?`. |
| Output | `{ status, headers, body, truncated? }`. |

Generic HTTP. Distinct from [Web-Fetch](Web-Fetch) — this tool does not transform HTML → Markdown and exposes the raw response.

TLS enforced; no opt-out. Headers may carry bearer tokens resolved through [Env Provider](../../core/Env-Provider) references.

---

## Web-Search

| Field | Meaning |
|---|---|
| Name | `WebSearch` |
| Sensitivity | `network` |
| Inputs | `query`, `limit?`. |
| Output | `{ results[] }`. |

Search API wrapper. The specific search backend is configured via provider credentials; the tool does not hard-code one. Results are untrusted content — see [LLM Context Isolation](../../security/LLM-Context-Isolation).

---

## Common concerns

- Flat names, bundled origin; shadowable by global or project.
- All tools declare accurate sensitivity.
- Error translation per [Error Model](../../core/Error-Model).

---

## Related pages

- [Tools (contract)](../../contracts/Tools)
- [Bash](Bash)
- [Edit](Edit)
- [Ask-User](Ask-User)
- [Context-Compaction](Context-Compaction)
- [Web-Fetch](Web-Fetch)
- [Tool Approvals](../../security/Tool-Approvals)
