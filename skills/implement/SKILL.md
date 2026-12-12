---
name: implement
description: Implement a spec on a topic branch and take it through one `code-review` round and the full verification, stopping before anything is pushed. Use when asked to implement a spec, a ticket or a list of fixes without publishing, and as the build step of `tackle-issue` and `quality-control`.
license: MIT
---

# Implement

Take one spec from code to a committed, reviewed and verified branch: implementation → simplification → pruning → review → verification. Publishing is the caller's.

## Inputs

- **Spec:** an issue or ticket URL, a file, or a list of fixes, each with its scenario. Read the issue, its comments and linked specifications with `gh`. Reuse those inputs across phases in this context and refresh them on changes. The spec's Decisions bind.
- **Branch:** a topic branch holding only this work. On the default branch or a detached HEAD, create one following the repository's naming conventions before changing code. The review's **fixed point** is the branch's merge-base with the default branch, recorded before you change code.
- **Already decided:** a list from your brief, or nothing.

**Again on the same branch.** When the branch already holds work this skill reviewed, as when later decisions reach the same fixer and PR, implement the new part and review only it: the fixed point is the branch's head when this run starts (`git rev-parse HEAD` before changing code). The report repeats the earlier runs' Deviations and Follow-ups beside the new ones, since the caller rewrites the PR body from it.

**Reviewer.** Before changing code, confirm you can start the reviewer: a Codex GPT Sol sub-agent at reasoning effort `high`, the newest model of that name the host lists, unless your brief, the user or the project's `AGENTS.md` names another model or effort (the first of those three to name one wins). In T3 Code, `orchestrator_capabilities` lists it as a `delegate_task` target; in Codex, it is a sub-agent you spawn on that model. A CLI run from a shell is not a sub-agent. Locate the installed `code-review` skill too. Either missing stops the work with what is missing, unless the spec asks only for comments, formatting, or prose that changes no procedure, which skips the review round.

## Autonomy

Make routine implementation choices from the spec and the repository's guidance, and record them. Where the code shows the spec's plan wrong, depart from it and record why as a Deviation. Stop when the spec is materially ambiguous, credentials or tools are unavailable, or verification fails for a cause outside the change; a test the change breaks is yours to fix.

Wait for your own long-running commands: run one that outlasts a single tool call in the background and wait on it with your harness's own way of waiting for background work.

**Verification.** Between steps, run only what the change touches: the affected tests and the typecheck. After simplifying, pruning or fixing, rerun the affected checks when code, tests, dependencies or environment changed, or a result is uncertain. Reuse a passing result for an unchanged step. Keep successful logs to counts and status, retain full failures for diagnosis and preserve the command's exit status. Always run full verification at the end on the branch with the default branch merged in.

## 1. Implement, simplify, and prune

Implement the spec, testing at the public boundaries the change crosses. Run the affected tests and the typecheck as you go.

Simplify the changed code: reuse the existing helpers it duplicates, collapse indirection, remove speculative generality, and keep logic at the altitude of its neighbors. Every cleanup is behavior-preserving and stays within the spec's files; record a cleanup that wants to reach further as a follow-up.

Prune the tests you added or changed; when `prune-tests` is installed, judge them by the **Rubric** in its `SKILL.md`, keeping to the tests this change added or changed. Delete a test whose only signal is churn or a failure another test already catches at the boundary that matters: a render that checks no contract, an assertion on a mock's own return value, a prop echoed back. Keep every test of behavior, a past bug, a contract, or logic with an independently known result.

## 2. Review

Commit the work first: the reviewer compares committed `HEAD` with the fixed point. Then run one review round with one reviewer, briefed to follow the `code-review` skill at the absolute path of its installed `SKILL.md`, with the repository path, fixed point, committed head SHA, spec reference and already-decided list. Send only requirements unavailable at the reference. The reviewer returns findings privately. If coverage is incomplete, request only the missing independent review on the same pinned range as part of this round. Use a fresh reviewer where the host requires it. Never fill the gap yourself. If the range changed or a gap remains, report the blocker and stop.

A diff that is only comments, formatting, or prose that changes no procedure skips the round; say so in the report.

## 3. Fix and verify

Verify each finding against the code. Fix one that is real and within the spec: a defect, a requirement missing or wrongly built, or a breach of a rule the repository documents in the code the change adds. Every P1 that holds up and falls within the spec is fixed. Make the smallest change that removes it; a fix that deletes or narrows code beats one that adds a guard. Decline the rest with its reason, as a follow-up: a rare path outside the spec, a test that pins nothing, extra compatibility, a small cost. Rerun affected checks on the fixes and commit. The round runs once: read your own fixes rather than sending them back for review.

Then merge the default branch and run the full verification.

Done when the spec is covered, the full verification passes on the merged head, the work is committed, and the review has no unresolved actionable findings.

## Report

The head SHA, an implementation summary, tests pruned, the review's findings by axis, fixed and declined with reasons, a skipped round with its reason, and the full verification's commands and results. End with two lists the caller publishes: **Deviations**, each with its reason, and **Follow-ups**, from the review and your own work, one line each. State the step and reason if blocked.
