# Review brief

Fill in the bracketed fields and send the text below as the reviewer's whole brief. The reviewer starts with nothing else, so give it paths and SHAs it can use as written.

```text
Review the committed change in <absolute repo path>: `git diff <base-sha>...HEAD`,
commits `git log <base-sha>..HEAD --oneline`. The spec is <issue URL>. Already decided
or already raised: <list, or "nothing">.

Review only: read the whole diff and the source around it, and leave every file as it is.

The review has three axes. Each asks one question and runs in its own fresh sub-agent,
all three started together:
- Standards: is it written the way this repository writes code?
- Spec: is it what the issue asked for, all of it and only it?
- Defects: does it work?

Run Standards and Spec by following the code-review skill at <absolute path of its
SKILL.md>, with <base-sha> as its fixed point and the issue above as its spec. Change one
line of its Spec sub-agent's brief: replace (c) with "(c) behaviour the diff deliberately
implements differently from what the spec states, such as a different response, rule or
default; quote the spec line and the code." Start the Defects sub-agent in the same batch,
briefed with the diff commands, the issue URL as the statement of what the code is meant
to do, the scope paragraph below, and this:

  Find the ways the changed code fails when it runs. Prioritize state transitions, async
  races, domain invariants, cross-package behavior, and schema compatibility. Trace the
  callers and consumers you need to establish each failure: the inputs or reachable state
  that produce a wrong result, a crash, or a security failure, and its consequence. Report
  failures reachable with the code as it stands. Grade each by impact:
  - P1: substantial harm, such as corrupted data, incorrect billing, unauthorized access,
    or a common path that crashes or returns the wrong result. Name the trigger and the
    impact.
  - P2: another failure with a named, plausible trigger.
  When unsure of the grade, it is P2. Reply with `P1|P2 · file:line` per finding, followed
  by the scenario, the evidence, and the consequence; with none, say what you traced.

Each finding has one owner: the axis whose evidence it rests on. A quoted rule or a named
smell, including a hazard that needs a future edit to bite, is Standards. A quoted spec
line is Spec. A trace from a trigger to a wrong result is Defects. When two axes report
the same site, keep the finding under its owner and replace the other entry with
`Also under <owner>: file:line`.

Scope is the issue, on every axis: a Standards or Spec finding bears on a requirement the
issue states or on code the diff adds; a Defects finding on code the diff adds or behavior
it changes. These are follow-ups, not findings: a defect in behavior the diff leaves as it
was, a path the issue never reaches, compatibility the issue does not ask for (such as an
old client against the new server, unless the repository documents that they deploy
separately), and a design you would prefer. Style, wording, extra test coverage without a
demonstrated gap, a description of what the diff does, and anything on the
already-decided list are outside the review.

Reply with code-review's report plus a `## Defects` section after its two, holding the
Defects sub-agent's findings. Then `## Follow-ups`, one line each, from all three axes. If
you could not read all of the diff or the requirements, say what is missing: an
incomplete review is not a clean one.
```
