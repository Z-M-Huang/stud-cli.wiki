# Sandboxing

## Summary — v1 has no sandbox

Invariant #7 (verbatim): Extension isolation: v1 is in-process, no sandbox.

v1 has **no sandbox**. Extensions run in the same Node process as core. There is no separate runtime boundary between core and a loaded extension, and there is no "safe mode" flag that changes this.

See also [Extension Isolation](Extension-Isolation).

## What this means for extension authors

If an extension is loaded in v1, it runs with the same process-level privileges as core. Authors must not rely on isolation that does not exist.

A loaded extension can therefore:

- use full `node:*` APIs available to the process;
- read and write files that the current user can access;
- make network requests to destinations the current user can reach;
- spawn subprocesses with the current user's privileges;
- allocate memory, block the event loop, and affect the whole session.

Trust gates, approvals, and review are important in v1, but they are not a sandbox. Do not describe your extension as isolated, contained, jailed, permissioned, or otherwise separated from core unless that becomes true in a future architecture revision.

## What this means for reviewers

Reviewers should evaluate an extension as code that will run in the host process, not as code inside a restricted container provided by the CLI.

That means review should assume the extension may:

- access local files;
- reach the network;
- start subprocesses;
- observe or interfere with the session by sharing the same Node process as core.

In v1, the review and trust decision is the control point. Error messages, comments, logs, and docs must not imply there is a sandbox, a "safe mode", or any other isolation boundary that would make extension behavior less privileged than it really is.

## Code-level enforcement

CI runs a no-sandbox-claim assertion (`assertNoSandboxClaim`, defined in `src/core/extension-isolation/asserts.ts`) that scans the codebase for prose, comments, or messages implying v1 provides sandboxing. The assertion fails the build on any hit. It is the enforcement that keeps code text aligned with this page: no source file should claim a sandbox exists in v1.

This page is the wiki statement of the invariant; `assertNoSandboxClaim` is the code-level enforcement for source text.

## Post-v1 Sandbox Proposal

Any future sandbox design belongs here as a proposal only. It is **post-v1**, **not in v1**, and does not back any current behavior.

Possible future directions could include worker isolation, out-of-process execution, or OS-level containment, but none of those models are implemented by v1 and none should be assumed by extension authors, reviewers, or operators.

Until such work ships in a later version, the v1 rule remains unchanged: no sandbox, same Node process, no "safe mode" flag, and no implied isolation in comments, logs, or error messages.
