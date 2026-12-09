# Attribution and dependencies

Dean van Niekerk maintains the eleven skills in this repository. Publication preparation distinguished local custom skills from Skills CLI-managed upstream installations; the latter are deliberately not vendored into this collection.

## Adapted material

`tackle-issue` originally incorporated the implementation instructions from [Matt Pocock's implement skill](https://github.com/mattpocock/skills/tree/main/skills/engineering/implement). The public version retains the workflow's influence while revising pruning, commit order, dependency checks, review, and completion handling. Matt's copyright and MIT license are preserved in [the installed skill's license notice](skills/tackle-issue/LICENSE-MATT-POCOCK.txt).

The inspected local installation recorded the `implement` folder Git tree hash `f07d230f645fc9ac390cf13a450bbff12ad791a3`. This identifies the audited installation, not a promise of compatibility with every future upstream release.

## External dependencies

| Author/project | Skills used | Relationship |
| --- | --- | --- |
| [Matt Pocock](https://github.com/mattpocock/skills) | `implement` | Installed separately; `quality-control`'s fixer follows it |

The dependency audit on 13 October 2026 used these locally installed folder hashes:

| Skill | Recorded Git tree hash |
| --- | --- |
| `tdd` | `bf1bf5ffcd63aa8abce830f2955a853c121fb463` |
| `code-review` | `d8e341cee7980127dddda05159bedf25dc853615` |
| `codebase-design` | `07ba1cd60efc12d0d3a083005c1d9651cf15e39a` |
| `setup-matt-pocock-skills` | `b1568cde855a189b16e5d7dd8a0fa4c3f156bc2e` |

These are provenance records, not CLI version pins or end-to-end test results. Check upstream changes when updating a composed workflow.

## Related work and tools

- [Theo Browne's tstack](https://github.com/t3dotgg/tstack) is the source of three ideas: `babysit-pr` waits on a watcher and holds a PR to the size its purpose needs, `blast-it` leads a PR body with the problem, and `council` is a generalised version of its council skill. No text is copied, and it is not required.
- [thedotmack's babysit](https://github.com/thedotmack/claude-mem/tree/main/plugin/skills/babysit) and [Matt Pocock's pr](https://github.com/mattpocock/skills/tree/main/skills/engineering/pr) were dependencies until `babysit-pr` and `blast-it`'s own body brief replaced them.
- [Matt Pocock's code-review](https://github.com/mattpocock/skills) ran `tackle-issue`'s Standards and Spec axes, with its smell baseline, until `review-brief.md` briefed all three axes itself. `tdd`, `codebase-design` and `setup-matt-pocock-skills` were dependencies of earlier versions. None is required now.
- [Matt Pocock's implement-spec](https://github.com/mattpocock/skills) inspired `tackle-spec`'s reading of tickets as a task graph worked by readiness. No text is copied, and it is not required.
- [Cursor's thermo-nuclear code quality review](https://github.com/cursor/plugins/tree/main/thermos/skills/thermo-nuclear-code-quality-review) is the source of `spec-review`'s judo move and 1,000-line file bar, which `spec-consolidate` also judges findings by. No text is copied, and it is not required.
- [OpenAI's yeet](https://github.com/openai/skills/tree/main/skills/.curated/yeet) is a related GitHub publishing workflow used in Dean's environment. `blast-it` is maintained separately; `yeet` is neither bundled nor required.
- [Vercel's Skills CLI](https://github.com/vercel-labs/skills) provides installation and discovery.
- [GitHub CLI](https://cli.github.com/) supplies repository, issue, and pull-request operations.

Credits acknowledge sources and dependencies, not endorsement. Third-party projects retain their own licenses. If incorporating their files in a future change, preserve the corresponding notices inside the installable skill folder as well as documenting the source here.
