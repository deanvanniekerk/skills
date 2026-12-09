---
name: implement
description: Implement a spec on the current branch, then simplify, prune, commit, and run one `code-review` round with a Codex GPT Sol reviewer, fixing what holds up. Use when asked to implement an issue, a ticket, a spec or a list of fixes, and as the build step of `tackle-issue` and `quality-control`.
license: MIT
---

# Implement

Take one spec from code to a committed, reviewed and verified branch: implementation → simplification → pruning → review → verification. Publishing is the caller's.

## Inputs

- **Spec:** an issue or ticket URL, a file, or a list of fixes, each with its scenario. Read an issue's comments and the specifications it links with `gh`. Its Decisions bind.
- **Branch:** the current branch, holding only this work. Record its merge-base with the default branch as the fixed **base**.
- **Already decided:** a list from your brief, or nothing.

Check before changing code that you can start a Codex GPT Sol sub-agent and can locate the installed `code-review` skill. Either missing stops the work with what is missing.

## Autonomy

Make routine implementation choices from the spec and the repository's guidance, and record them. Stop when the spec is materially ambiguous, credentials or tools are unavailable, or verification fails. Where the code shows the spec's plan wrong, depart from it and record why as a Deviation.

Wait for your own long-running commands: run one that outlasts a single tool call in the background and wait on it with your harness's own way of waiting for background work.

**Verification.** Between steps, run only what the change touches: the affected tests and the typecheck. The repository's full verification runs once, at the end, on the branch with the default branch merged in: that merged result is what lands.

## 1. Implement, simplify, and prune

Implement the spec, testing at the public boundaries the change crosses. Run the affected tests and the typecheck as you go.

Simplify the changed code: reuse the existing helpers it duplicates, collapse indirection, remove speculative generality, and keep logic at the altitude of its neighbors. Every cleanup is behavior-preserving and stays within the spec's files; record a cleanup that wants to reach further as a follow-up. Rerun the affected tests.

Prune the tests you added or changed. Delete a test that only renders, mirrors a mock's return value, or echoes a prop, and one whose failure another test already catches at the boundary that matters. Keep every test of behavior, a past bug, a contract, or logic with an independently known result. Rerun the affected tests.

## 2. Review

Commit the work first: the reviewer compares committed `HEAD` with the base. Then run one review round with one reviewer: a fresh Codex GPT Sol sub-agent at reasoning effort `high`, the newest model of that name the host lists. Brief it to follow the `code-review` skill at the absolute path of its installed `SKILL.md`, with the repository path, the base as its fixed point, the spec, and the already-decided list. Its findings come back to you; nothing is posted anywhere.

A diff that is only comments, formatting, or prose that changes no procedure skips the round; say so in the report.

## 3. Fix and verify

Verify each finding against the code. Fix one that is real and within the spec: a defect in what it asks for, or a breach of a rule the repository documents, in the code it adds. Make the smallest change that removes it; a fix that deletes or narrows code beats one that adds a guard. Decline the rest with its reason, as a follow-up: a rare path outside the spec, a test that pins nothing, extra compatibility, a small cost. Rerun the affected tests and commit. The round runs once: read your own fixes rather than sending them back for review.

Then merge the default branch and run the full verification.

Done when the spec is covered, the full verification passes on the merged head, the work is committed, and the review has no unresolved actionable findings.

## Report

The head SHA, an implementation summary, Deviations with their reasons, tests pruned, the review's findings by axis, fixed and declined with reasons, its follow-ups, a skipped round with its reason, and the full verification's commands and results. State the step and reason if blocked.
