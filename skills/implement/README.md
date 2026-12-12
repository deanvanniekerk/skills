# Implement

Take one spec from code to a committed, reviewed and verified branch. The spec can be an issue, a ticket, a file, or a list of fixes.

## Install

```bash
npx skills@latest add deanvanniekerk/skills --skill implement --skill code-review -g -a codex
```

Requires Git, authenticated GitHub CLI for issue specs, the project's dependencies and verification commands, and a host that can start a Codex GPT Sol sub-agent for the review round: [T3 Code](https://github.com/pingdotgg/t3code) does from either provider, and Codex does natively. Plain Claude Code cannot, and the skill stops before changing code there, unless the change is only comments, formatting or prose, which skips the review round.

This replaces Matt Pocock's `implement`; install one or the other, since both use the name.

## Use

> Use implement on issue 42.

`tackle-issue` uses it as its build step before publishing, and `quality-control`'s fixer uses it on the test run's failures.

## The sequence

```text
spec → implement → simplify → prune → commit → one code-review round (GPT Sol)
     → fix what holds up → merge default branch → full verify
```

Simplification is a behavior-preserving cleanup of the changed code. Pruning removes new tests that detect nothing a regression would break, so the reviewer sees the cleaned diff. The review round runs once: a Codex GPT Sol reviewer follows [`code-review`](../code-review/README.md) over the committed change. A finding is fixed when it is real and within the spec; the rest is declined with a reason and listed as a follow-up. Between steps only the affected tests and the typecheck run. Unchanged steps can reuse passing checks. Only uncovered work goes back for independent review within the same round. Remaining gaps block sign-off. The full verification runs once, on the head with the default branch merged in. It never pushes: publishing is the caller's.

## Expected result

The head SHA, an implementation summary, tests pruned, review findings by axis (fixed and declined, with reasons), and the full verification's results, ending with the Deviations and Follow-ups the caller publishes; or the step where it stopped. Run again on the same branch, it reviews only the new commits.

[Agent instructions](SKILL.md) · [Credits](CREDITS.md) · [Dean's MIT license](LICENSE.txt) · [Matt Pocock's MIT notice](LICENSE-MATT-POCOCK.txt)
