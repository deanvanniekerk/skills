# Code Review

Review a committed change since a fixed point on three axes, each in its own fresh sub-agent and each asking one question:

- **Standards:** is it written the way this repository writes code? Breaches of a rule the repository documents, quoting the rule.
- **Spec:** is it what the spec asked for, all of it and only it?
- **Defects:** does it work? State, races, invariants, cross-package and schema behavior, with triggers plausible where the product runs, graded P1 or P2.

The lead pins both commits and checks coverage. Each active reviewer reads the full patch. The lead investigates findings and gaps without repeating a complete review. An uncovered requirement or hunk makes the review incomplete.

A finding belongs to the axis whose evidence it rests on (a documented rule, a spec line, or a failure trace), so no two axes report it. The spec bounds every finding; anything outside it comes back as a follow-up. The review changes no files.

Code structure (duplication, smells, hazards a future edit would set off) is out of scope unless a documented rule covers it. In this collection it belongs to `spec-review`, run by `quality-control` across a spec's merged range.

## Install

```bash
npx skills@latest add deanvanniekerk/skills --skill code-review -g -a codex
```

The host must support sub-agents. This replaces Matt Pocock's `code-review`; install one or the other, since both use the name.

## Use

> /code-review since main, against issue 42

> Review this branch since abc1234; the spec is docs/specs/export.md.

Without a spec, the Spec axis is skipped and the report says so. [`implement`](../implement/README.md) runs it once per change, with a Codex GPT Sol reviewer.

## Expected result

`## Standards`, `## Spec`, `## Defects` and `## Follow-ups`, then the pinned range, counts and coverage per axis, including gaps and reasons for skips.

[Agent instructions](SKILL.md) · [Credits](CREDITS.md) · [Dean's MIT license](LICENSE.txt) · [Matt Pocock's MIT notice](LICENSE-MATT-POCOCK.txt)
