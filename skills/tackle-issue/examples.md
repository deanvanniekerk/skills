# Example: from acceptance criteria to review

Synthetic issue: prevent confirming an order whose required delivery address is missing. The issue specifies the validation response and expects an existing complete order to remain confirmable.

Expected flow:

1. Verify tools and installed skills, and create the topic branch.
2. Follow `implement` with the issue as its spec: it pins the branch's review base, Exercise the public confirmation boundary with missing and complete addresses, and implements the validation.
3. `implement` simplifies the change: reuse the existing address validator instead of a new one and drop the unused option added for a later issue. Rerun the affected tests.
4. It prunes the new tests. Preserve the public-boundary regression; remove only demonstrated duplicates.
5. It commits the scoped change and runs the review round: a GPT Sol reviewer following `code-review`, running Standards, Spec and Defects in three sub-agents side by side with the fixed base and the issue as its spec. It reports a stale-cache path in the existing order list as a follow-up, outside the issue. It commits any verified fixes, merges the default branch, and runs the full verification once before publication.
6. Use `blast-it`; a clean worktree requires no second implementation commit.
7. Use `babysit-pr` to verify and fix actionable findings and wait for checks on the current head.

If branch protection requires a human approval after every automated check passes, report that approval is pending. Do not describe the PR as merge-ready or loop indefinitely waiting for an action only a person can take.

If verification fails in step 5, stop before publication and report the failed command and phase. If a phase fails after publication, report the existing PR and outstanding work rather than presenting the whole issue as complete.

## Mechanical skip

A spelling-only README correction changes no documented procedure or invariant. After checking the entire diff, skip the review round, say so in the report, then continue with publication and reviewer follow-up. If the fix also changes a setup command, permission setting, test, or agent instruction, run the round. A small code change never qualifies merely because it is inconvenient to review.
