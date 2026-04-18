# Bundled Tools Catalog

The set of tools that ship bundled with stud-cli. These are **reference implementations** — they are illustrative of the [Tools](../../contracts/Tools) contract, not normative definitions. Contract behavior lives in the contract page; this is the at-a-glance list.

---

## Summary

| Tool | Sensitivity | Notes |
|---|---|---|
| [Bash](Bash) | `shell` | Timeouts, signal escalation. |
| [Edit](Edit) | `mutate` | Fuzzy match, uniqueness check. |
| [Read](Simple-Tools#read) | `read` | File read with range. |
| [Write](Simple-Tools#write) | `mutate` | Overwrite guards. |
| [Glob](Simple-Tools#glob) | `read` | Pattern file search. |
| [Grep](Simple-Tools#grep) | `read` | Content search. |
| [Diff](Simple-Tools#diff) | `read` | Textual diff. |
| [Ask-User](Ask-User) | `read` | Through Interaction Protocol. |
| [Context-Compaction](Context-Compaction) | `read` | Explicit compaction trigger. |
| [Web-Fetch](Web-Fetch) | `network` | HTML→Markdown, truncation. |
| [Http-Request](Simple-Tools#http-request) | `network` | Generic HTTP. |
| [Web-Search](Simple-Tools#web-search) | `network` | Search API. |

The set may expand; the wiki does not hard-code a count. Check the session's `/tools` output for the live set.

---

## Identity

- Flat names (no origin prefix) — consistent with [Tools](../../contracts/Tools).
- Origin `bundled` in the session manifest.
- Can be overridden or disabled by global or project layers — see [Configuration Scopes](../../runtime/Configuration-Scopes).
- `/tools` reveals origin and shadowing.

---

## Security considerations

- All bundled tools declare sensitivity accurately.
- Tools that may output sensitive content (e.g., Bash running `env`) declare `mayOutputSensitive: true` so users see the risk in trust prompts.
- Default redaction by loggers applies to bundled tool outputs per [Secrets Hygiene](../../security/Secrets-Hygiene).

---

## Relationship to the contract

The normative definition of tool shape lives in [Tools](../../contracts/Tools). This catalog is non-normative. If a tool page here implies a behavior not written into the contract, the contract wins — and the tool page is a bug to fix.

Per [CLAUDE.md](../../CLAUDE) rule 6: examples must not become normative.

---

## Related pages

- [Tools (contract)](../../contracts/Tools)
- [Security Modes](../../security/Security-Modes)
- [Tool Approvals](../../security/Tool-Approvals)
- [Configuration Scopes](../../runtime/Configuration-Scopes)
- [Secrets Hygiene](../../security/Secrets-Hygiene)
