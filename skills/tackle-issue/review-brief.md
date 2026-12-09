# Review brief

Fill in the bracketed fields and send the text below as the reviewer's whole brief. The reviewer starts with nothing else, so give it paths and SHAs it can use as written.

```text
Review the committed change in <absolute repo path>: `git diff <base-sha>...HEAD`,
commits `git log <base-sha>..HEAD --oneline`. The spec is <issue URL>; read it, its
comments and the specifications it links with `gh`. Already decided or already raised:
<list, or "nothing">.

Review only: read the whole diff and the source around it, and leave every file as it is.

The review has three axes. Each asks one question and runs in its own fresh sub-agent,
all three started together. Brief each with the diff commands, the issue URL, the scope
paragraph below, and its own brief:

Standards: is it written the way this repository writes code?
  Gather every file that documents how code is written here: CODING_STANDARDS.md,
  CONTRIBUTING.md, AGENTS.md and CLAUDE.md wherever they exist, and the files they point
  to for code rules. Report each place where code the diff adds breaks one of those
  rules. Quote the rule and its file, and the hunk. A rule binds the code its own
  wording names: a frame-loop rule binds code the frame loop runs, a dependency rule a
  change to dependencies. Leave to tooling what the repository's lint, format and type
  checks enforce. Under 400 words; with none, say which rules you checked.

Spec: is it what the issue asked for, all of it and only it?
  Report (a) requirements the issue states that are missing or partial; (b) behaviour
  the diff adds that the issue did not ask for; (c) behaviour the diff deliberately
  implements differently from what the issue states, such as a different response,
  rule or default. Read a requirement together with the issue's Decisions and
  comments: a deviation they call for is the spec. Quote the issue line and the code
  for each finding. Under 400 words; with none, say what you checked.

Defects: does it work?
  Find the ways the changed code fails when it runs. Prioritize state transitions, async
  races, domain invariants, cross-package behavior, and schema compatibility. Trace the
  callers and consumers you need to establish each failure: the inputs or reachable state
  that produce a wrong result, a crash, or a security failure, and its consequence. Report
  failures reachable with the code as it stands. Grade each by impact:
  - P1: substantial harm, such as corrupted data, incorrect billing, unauthorized access,
    or a common path that crashes or returns the wrong result. Name the trigger and the
    impact.
  - P2: another failure with a named trigger, plausible where the product runs (the
    repository's AGENTS.md says where, when it does).
  When unsure of the grade, it is P2. Reply with `P1|P2 · file:line` per finding, followed
  by the scenario, the evidence, and the consequence; with none, say what you traced.

Each finding has one owner: the axis whose evidence it rests on. A quoted rule is
Standards. A quoted spec line is Spec. A trace from a trigger to a wrong result is
Defects. When two axes report the same site, keep the finding under its owner and replace
the other entry with `Also under <owner>: file:line`.

Scope is the issue, on every axis: a Standards or Spec finding bears on a requirement the
issue states or on code the diff adds; a Defects finding on code the diff adds or behavior
it changes. These are follow-ups, not findings: a defect in behavior the diff leaves as it
was, a path the issue never reaches, compatibility the issue does not ask for (such as an
old client against the new server, unless the repository documents that they deploy
separately), and a design you would prefer. Style, wording, extra test coverage without a
demonstrated gap, a description of what the diff does, and anything on the
already-decided list are outside the review. The PR, its body and the evidence it
records are published after this review, so leave them out of follow-ups too.

Reply with `## Standards`, `## Spec` and `## Defects`, each holding its sub-agent's
findings, then `## Follow-ups`, one line each, from all three axes. End with one line:
the number of findings per axis. If you could not read all of the diff or the
requirements, say what is missing: an incomplete review is not a clean one.
```
