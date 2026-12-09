# Dean's engineering skills

Portable agent workflows for implementing, reviewing, publishing, and testing code changes.

| Skill | What it does |
| --- | --- |
| [spec-review](skills/spec-review/README.md) | Reviews a spec's merged tickets for judo moves across duplicated code, as a findings file |
| [spec-consolidate](skills/spec-consolidate/README.md) | Applies one or more spec-review findings files as one behaviour-preserving PR |
| [test-plan](skills/test-plan/README.md) | Writes a manual QA plan |
| [execute-test-plan](skills/execute-test-plan/README.md) | Runs a test plan in a browser and fills in its report |
| [quality-control](skills/quality-control/README.md) | Orchestrates a spec-level review, test plan, browser test run, and fix PRs once a spec's tickets merge (T3 Code) |
| [prune-tests](skills/prune-tests/README.md) | Audits or removes low-value tests |
| [blast-it](skills/blast-it/README.md) | Commits, pushes, and opens or updates a PR |
| [babysit-pr](skills/babysit-pr/README.md) | Takes a PR through its checks and reviews until it is ready to merge |
| [implement](skills/implement/README.md) | Implements a spec or list of fixes, then runs one code-review round and verifies; stops before publishing |
| [code-review](skills/code-review/README.md) | Reviews a change since a fixed point on three axes: Standards, Spec and Defects |
| [tackle-issue](skills/tackle-issue/README.md) | Takes an issue through implementation, review, and CI; stops before merging |
| [tackle-spec](skills/tackle-spec/README.md) | Tackles every sub-issue of a spec in subagents, merging each PR, then runs quality-control (T3 Code) |
| [council](skills/council/README.md) | Puts an idea, plan, UI, or piece of work before models from different providers, then revises it from their verdicts |

## How the skills fit together

```mermaid
flowchart TD
    classDef user fill:#fde68a,stroke:#b45309,color:#1f2937
    classDef model fill:#dbeafe,stroke:#1d4ed8,color:#1f2937

    TS["tackle-spec"]:::user
    TI["tackle-issue"]:::model
    IM["implement"]:::model
    CR["code-review<br/>Standards · Spec · Defects"]:::model
    PT["prune-tests"]:::model
    BI["blast-it"]:::model
    BP["babysit-pr"]:::model
    QC["quality-control"]:::user
    SR["spec-review"]:::user
    SC["spec-consolidate"]:::user
    TP["test-plan"]:::model
    ET["execute-test-plan"]:::model
    CO["council"]:::model

    TS -->|"each ticket, in a subagent"| TI
    TS -->|"after the last ticket"| QC
    TI -->|"1 build"| IM
    TI -->|"2 publish"| BI
    TI -->|"3 follow up"| BP
    IM -->|"one round, GPT Sol reviewer"| CR
    IM -.->|"its rubric, when installed"| PT
    QC -->|"step 1, finder"| SR
    SR -->|"findings file"| SC
    SC -->|"publish"| BI
    SC -->|"follow up"| BP
    QC -->|"step 3, planner"| TP
    TP -->|"plan file"| ET
    QC -->|"step 4, tester per lane"| ET
    QC -->|"step 6, fixer"| IM
```

Yellow skills are user-invoked only; an orchestrator's subagent reads them by path. The QC fixer publishes with `blast-it` and follows up with `babysit-pr` once `implement` is done, as `tackle-issue` does. Blue skills can also be started by an agent. `council` stands alone: it judges any plan, design or piece of work.

## Install

Requires Node.js and npm. Choose your skills and agent interactively:

```bash
npx skills@latest add deanvanniekerk/skills
```

Use `-g` for global installation, `--skill <name>` for one skill, and `-a <agent>` to select an agent. For example:

```bash
npx skills@latest add deanvanniekerk/skills --skill test-plan -g -a codex
```

`implement`, `tackle-issue`, `quality-control` and `tackle-spec` need additional skills; see their linked READMEs for setup. Publishing and GitHub review require authenticated `gh`.

## Use

Ask your agent:

> Use test-plan to prepare a QA handoff for PR 42.

> Use execute-test-plan on that plan.

> /quality-control on spec 40

> /code-review since main, against issue 42

> Use tackle-issue on issue 42.

> /tackle-spec 40

> Council this stamina mechanic before I build it.

## Update

```bash
npx skills@latest update -g
```

Maintain changes in this repo; updates can overwrite edits to installed copies.

By [Dean van Niekerk](https://github.com/deanvanniekerk) · [MIT](LICENSE) · [Credits](ATTRIBUTION.md) · [Changelog](CHANGELOG.md) · [Contributing](CONTRIBUTING.md)
