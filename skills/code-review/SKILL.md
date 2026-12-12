---
name: code-review
description: Review a committed change since a fixed point on three axes, Standards, Spec and Defects, each in its own fresh sub-agent. Use when asked to review a branch, a PR or the work since a commit, and for `implement`'s review round.
license: MIT
---

# Code Review

Leave every file as it is. Each active axis reads the whole diff and the surrounding source. The lead checks coverage and reconciles findings.

## Inputs

Take these from your brief or the user's request:
- **Repository:** an absolute path; default the current checkout.
- **Fixed point:** a commit, branch or tag. Ask for it when none is given.
- **Head:** optional expected commit, default `HEAD`.
- **Spec:** an issue URL, a file, or text, such as a list of fixes. Read an issue's comments and the specifications it links, such as a parent spec, with `gh`: together they are the spec. With no spec, skip the Spec axis and say so.
- **Already decided or already raised:** a list, or nothing.

## 1. Pin the change

Resolve the fixed point and HEAD to commit SHAs. If the supplied head differs from HEAD, stop and report both. Use the pinned SHAs throughout. Check `git diff --name-status <fixed>...<head>` and `git log <fixed>..<head> --oneline`. A bad ref or an empty diff stops the review here. Resolve an issue spec into a list of references to its body, comments and linked specifications, including the parent. Fetch each source once per context. Pass the diff command instead of pasting the patch.

## 2. Run the three axes

Each axis asks one question and runs in its own fresh sub-agent, all three started together on your own model and reasoning effort. If you cannot start sub-agents, read the complete change yourself once, run each applicable brief separately over it and disclose the fallback. When none of CODING_STANDARDS.md, CONTRIBUTING.md, AGENTS.md or CLAUDE.md exists, skip Standards and say so. Brief each axis with the repository path, both SHAs, the resolved spec references or inline requirements, the already-decided list, **Scope**, its own brief and these shared instructions:

> Check HEAD against the pinned head. Read the complete `git diff <fixed>...<head>` and surrounding source, in ranges if truncated. Read every supplied spec source, including issue comments and linked specs. Run focused checks as needed and leave full verification to the implementer. Return a coverage line with the range and either confirmation of full coverage or the missing files, hunks and inputs.

**Standards: is it written the way this repository writes code?**
> Gather every file in the repository that documents how code is written: CODING_STANDARDS.md and CONTRIBUTING.md, the code rules in AGENTS.md and CLAUDE.md wherever they exist, and the docs those point to for code rules, such as ADRs. Report each place where what the diff adds, changes or leaves out breaks one of those rules. Quote the rule and its file, and the hunk. A rule that names a scope binds only that scope: a frame-loop rule binds code the frame loop runs, a dependency rule a change to dependencies. A rule that names no scope binds all the code the diff adds. Leave to tooling what the repository's lint, format and type checks enforce. Under 400 words; when findings outrun that, report the most serious and the count left out. With none, say which rules you checked.

**Spec: is it what the spec asked for, all of it and only it?**
> Report (a) requirements the spec states that are missing or partial; (b) behaviour the diff adds that the spec did not ask for; (c) behaviour the diff deliberately implements differently from what the spec states, such as a different response, rule or default. A deviation the spec's Decisions or comments call for is part of the spec. Quote the spec line and the code for each finding. Under 400 words; when findings outrun that, report the most serious and the count left out. With none, say what you checked.

**Defects: does it work?**
> Find the ways the changed code fails when it runs. Prioritize state transitions, async races, domain invariants, cross-package behavior, and schema compatibility. Trace the callers and consumers you need to establish each failure: the inputs or reachable state that produce a wrong result, a crash, or a security failure, and its consequence. Report failures reachable with the code as it stands, by a trigger plausible where the product runs, as the repository's AGENTS.md describes it; a failure whose only triggers fall outside that is a follow-up. Grade each by impact:
> - P1: substantial harm, such as corrupted data, incorrect billing, unauthorized access, or a common path that crashes or returns the wrong result. Name the trigger and the impact.
> - P2: another failure with a named trigger.
>
> When unsure of the grade, it is P2. Reply with `P1|P2 · file:line` per finding, followed by the scenario, the evidence, and the consequence; with none, say what you traced.

## Scope

Scope is the spec, on every axis: a Standards or Spec finding bears on a requirement the spec states or on code the diff adds; a Defects finding on code the diff adds or behavior it changes. These are follow-ups, not findings: a defect in behavior the diff leaves as it was, a path the spec never reaches, compatibility the spec does not ask for (such as an old client against the new server, unless the repository documents that they deploy separately), and a design you would prefer. Style, wording, extra test coverage without a demonstrated gap, a description of what the diff does, and anything on the already-decided list are outside the review. A PR, its body and the evidence it records are published after the review, so leave them out of follow-ups too.

## 3. Report

Match each axis report to the pinned range and changed files. Read the source, requirements and callers needed to verify findings, resolve conflicts and fill gaps. Skip a fourth full pass when coverage is complete. As the independent lead, complete any missing axis or unread portion before handing back, or report exactly what remains uncovered. A changed HEAD, missing evidence or truncated input that you cannot resolve must be reported as incomplete.

Each finding has one owner: the axis whose evidence it rests on. A quoted rule is Standards. A quoted spec line is Spec. A trace from a trigger to a wrong result is Defects. When two axes report the same site, keep the finding under its owner and replace the other entry with `Also under <owner>: file:line`.

Reply with `## Standards`, `## Spec` and `## Defects`, each holding its sub-agent's findings and any count it left out, then `## Follow-ups`, one line each, from all three axes. End with the pinned range, finding count and coverage per axis (complete, skipped with reason, or incomplete with gaps). Any required coverage still missing makes the review incomplete.
