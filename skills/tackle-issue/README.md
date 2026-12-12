# Tackle Issue

Turn one GitHub issue into a reviewed, verified PR, and work through CI and reviewer findings until the PR is ready to merge or needs human action.

## Install the complete workflow

```bash
npx skills@latest add deanvanniekerk/skills --skill tackle-issue --skill implement --skill code-review --skill blast-it --skill babysit-pr -g -a codex
```

Install all five with the same agent and global/project scope: installing `tackle-issue` alone does not bring the others with it.

Requires Git, authenticated GitHub CLI with push/review access, the project's dependencies, and verification commands. The review round runs in subagents, so the host must support them. The reviewer is a Codex GPT Sol subagent, so the host must be able to start one: [T3 Code](https://github.com/pingdotgg/t3code) does from either provider, and Codex does natively. Plain Claude Code cannot, and `implement` stops there before changing code. Missing required dependencies are identified before implementation.

## Use

> Use tackle-issue on issue 42. Implement the acceptance criteria, publish the PR, and address review/CI findings. Do not merge.

The issue number resolves against the current repository; use a full issue URL to disambiguate. The issue needs enough acceptance criteria to distinguish correct implementation from a plausible guess.

In delegated mode the implementer hands back one combined report with the PR link, head, checks, review outcomes, and any impact on later tickets. The PR holds the full Deviations and Follow-ups.

## The sequence

```text
issue → implement → simplify → prune → commit → one review round
      → merge default branch → full verify → publish ready PR → follow reviews and CI
```

Simplification is a behavior-preserving cleanup of the changed code, and pruning removes the new tests that detect nothing a regression would break, so reviewers see the cleaned diff. Both are steps of `implement`; `prune-tests` remains available for a full audit.

Everything up to publication is [`implement`](../implement/README.md), with the issue as its spec. Its review round runs once, before publication, after the changes are committed: one Codex GPT Sol reviewer follows [`code-review`](../code-review/README.md), which runs Standards, Spec and Defects in three fresh sub-agents. The PR body carries `implement`'s Deviations and Follow-ups, so declined findings stay visible. Findings are fixed before the PR opens, so the full verification and the PR's own reviewers see the reviewed code. The full verification runs once, on the head being published after the default branch is merged into it, because that merged result is what lands. `blast-it` then reuses those commits. The flow chooses routine details autonomously and records them; it stops for material ambiguity, missing access, verification that fails for a cause outside the change, or an action beyond scope.

It creates commits, pushes, and fixes verified review issues. It never merges as part of this workflow. Briefed by an orchestrator that watches the PR (`tackle-spec`), it makes one follow-up pass and hands the PR back with checks still running. Follow-up ends when the PR meets the criteria, closes/merges externally, requires human action, or remains blocked after two attempted remedies. Continuing later requires a supported monitor and authorization.

Only an entirely mechanical diff skips the review round: comments, formatting, or prose that changes no procedure. A finding is fixed when it is real and within the issue; the rest is declined with a reason and listed as a follow-up, so review does not grow the PR.

## Expected result

Issue and PR URLs, head SHA, implementation summary, checks, tests pruned, review findings by axis, fixed and declined, the reviewer's follow-ups, and either readiness or the exact blocked phase. A partial or failed phase is not silently skipped.

See [the example](examples.md) and [agent instructions](SKILL.md). [Credits](CREDITS.md) and [Dean's MIT license](LICENSE.txt).
