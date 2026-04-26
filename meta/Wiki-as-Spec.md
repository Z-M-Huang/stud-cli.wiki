# Wiki-as-Spec

The wiki is the authoritative specification for stud-cli. Code is the implementation. When the two disagree, the wiki wins. This page describes how that contract is operated and enforced.

---

## The principle

Every architectural decision, every contract shape, every error class, every extension category lives first in the wiki. Code is written against the wiki. When the wiki is silent or unclear, code authors surface the ambiguity as a question — they do not invent detail.

See [CLAUDE.md](../CLAUDE) §1 (rules 1, 6, 7, 8) for the operating rule set.

---

## What this means in practice

| Direction | Rule |
|---|---|
| Wiki → code | A new architectural decision lands in the wiki *first*. The code change follows. A PR that introduces a new behavior without first updating the wiki is incomplete. |
| Code → wiki | Code never silently extends a contract. If implementation discovers a missing field, edge case, or invariant, the wiki page is updated and the change goes through normal review **before** the code lands. |
| Conflict | When the wiki and code disagree, the wiki is the spec and the code is the bug. The fix is to update the code to match the wiki, or — if the wiki was wrong — to update the wiki first and then the code. The contradiction itself is always treated as a defect. |

---

## Contract versioning, in one paragraph

Every per-category contract page carries a `contractVersion` line and a `## Changelog` section. Pre-release, every contract stays at `1.0.0` and iterations live inside the existing changelog entry. After the first public release, breaking changes append a new entry per [Versioning-and-Compatibility](../contracts/Versioning-and-Compatibility); compatible additive changes bump the minor; documentation-only edits do not require a bump.

---

## Drift enforcement

CI runs a drift check on every PR that touches a contract page or a contract implementation. The check compares the contract shape declared in code to the `contractVersion` and `## Changelog` declared on the matching wiki page. A divergence without a matching wiki update is a CI failure; the PR is blocked until either (a) the wiki page is updated to reflect the new shape with an appropriate `contractVersion` bump and changelog entry, or (b) the code is reverted to match the wiki.

The drift check is mechanical: it cannot tell whether a wiki entry is *correct*, only whether the wiki and the code agree on `contractVersion` and breaking-change class. Reviewers are still responsible for the substance.

---

## PR discipline for contract changes

A PR that changes a per-category contract must:

1. Update the matching wiki contract page to reflect the new shape.
2. Update the page's `contractVersion` and append a changelog entry per [Versioning-and-Compatibility](../contracts/Versioning-and-Compatibility) (post-release only — pre-release iterations live inside the existing `1.0.0` entry).
3. State in the PR description which existing extensions, if any, would break, and how migration is expected to work.

Step 3 is a social contract — reviewers enforce it. Steps 1 and 2 are CI-enforced via the drift check.

---

## What is in scope for the drift check

| Scope | In drift check? | Notes |
|---|---|---|
| Per-category contract pages (`contracts/*.md`) | Yes | The contract definition. CI checks `contractVersion` matches the implemented shape. |
| Core surfaces (`core/*.md`) | No per-page version, but the wiki is still authoritative. | Core surfaces evolve through normative wiki edits without a per-file version bump. |
| Reference / example pages (`reference-extensions/*.md`, `providers/*.md`) | No | These are illustrative and may show a snapshot that lags the contract. Contradictions get fixed at review time. |
| The wiki pages themselves | No | Wiki edits are reviewed as ordinary changes; the drift check does not validate wiki content beyond version metadata. |

---

## Related pages

- [Versioning-and-Compatibility](../contracts/Versioning-and-Compatibility) — SemVer rules, breaking-change classes, compat matrix.
- [Contract-Pattern](../contracts/Contract-Pattern) — the meta-shape every category contract specialises.
- [Deprecation-Policy](../contracts/Deprecation-Policy) — the procedure for removing a field or kind.
- [LLM-Authoring-Guide](LLM-Authoring-Guide) — how to edit this wiki without violating its rules.
