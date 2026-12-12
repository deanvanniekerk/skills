---
name: tackle-spec
description: "Deliver a spec issue end to end, or one big issue with no parent: check each ticket for red flags, tackle it with tackle-issue in a subagent, merging each PR once settled, then run quality-control over the whole of it."
disable-model-invocation: true
license: MIT
---

# Tackle Spec

You take one spec, a parent issue and its sub-issues, from open tickets to a merged, quality-checked whole. An issue with no sub-issues is a spec of one ticket: the same steps run on that issue alone, for a big ticket that earns the full pass. Subagents check and tackle the tickets; your own hands only sequence, brief, ask the user, merge, and finish with quality control.

| Role | Agent |
| --- | --- |
| Auditor, implementer | Claude Opus, effort `high` |

`quality-control` brings its own roles. Start each subagent with `delegate_task`, `isolation: "worktree"`, and the target above: the newest model of that name `orchestrator_capabilities` lists, at the effort above, unless your brief, the user or the project's `AGENTS.md` names another model or effort (the first of those three to name one wins) for the role. Pass the models your brief names on in every brief you write, so the roles beneath, such as `implement`'s reviewer, take them too. If a named model is unavailable, tell the user and stop. A brief names each skill to follow by the absolute path of its installed `SKILL.md`: the project's `.agents/skills/<name>/` or the global `~/.agents/skills/<name>/`. It carries what the skill cannot know (the ticket, its Decisions, what runs beside it, the repository's local setup) and leaves the skill's steps to the skill: a subagent follows a summary of them in place of the skill, and skips what the summary left out.

Settle and merge every PR as `quality-control`'s **Babysit** section says: the subagent that opened it fixes what review and CI raise, you watch it, an unfinished handback resumes the same subagent, and you merge with the repository's own merge method once it is **Settled**.

## The ticket graph

Read the parent and every sub-issue's title (`gh api repos/<owner>/<repo>/issues/<n>/sub_issues`), with the blocking edges each declares: GitHub's blocked-by links (`gh api repos/<owner>/<repo>/issues/<n>/dependencies/blocked_by`), or a "Blocked by #n" line in its body. The rest of each body is its auditor's to read. Closed sub-issues are done. A ticket is **ready** once every ticket blocking it has merged. Done when every open sub-issue sits in the graph; a ticket whose order the issues do not settle is a question for the user. With no sub-issues, the graph is the issue itself.

Run up to two ready tickets at once, or the number the user gives. Two tickets that each generate a numbered file, such as a database migration, run one after the other, since parallel ones collide on the number. Tell each implementer which files the other running ticket edits, so it merges the default branch and reverifies before handing back.

## Questions first

Once the graph is read, brief one auditor to check every open ticket as **Check** below says. A spec with more than about six open tickets gets two, the tickets split between them by the area they touch. Settle each red flag as `quality-control`'s **Deciding** says: decide the clear ones yourself, put every fork to the user in one round as its **Asking the user** says, and send each decision to the auditor. A fork that only surfaces later goes to the user the same way, batched with any other still open. Done when every ticket's red flags have decisions and its body is published.

A ticket whose body is published starts as soon as it is ready; it does not wait on other tickets' forks.

## Each ticket

1. **Check.** The auditor reads each ticket against the current default branch, and the tickets against each other, and returns only the **red flags**, by ticket, each with a proposed fix:
   - a product question the spec cannot answer;
   - a premise the code contradicts, such as deleting something still in use, a layout the page does not have, or a pattern that does not exist;
   - a name, prop or export a later ticket relies on that the ticket gets wrong or leaves open.

   How to build the ticket stays with the implementer: the auditor writes no file plan, prompts or test lists. Once a ticket's red flags are decided, it writes that ticket's body with each one settled in a **Decisions** section and the rest left as written, to a file outside the repository; publish it with `gh issue edit <n> --body-file`. Done when every red flag has a decision. No red flags: the ticket goes as it is.

   Every body is checked before the tickets it builds on merge. When a ticket becomes ready, send it back to the auditor only if a merged PR it builds on lists Deviations that touch it.
2. **Tackle.** Brief an implementer subagent: follow `tackle-issue` on the ticket in its delegated mode, so it makes one follow-up pass and hands the PR back for you to watch. Its **Decisions** bind; the rest of the body is a plan, and where the code shows the plan wrong, the implementer departs from it and lists why under **Deviations** in the PR body. The ticket ships as one PR. Split it only when the user wants to read the PR by hand, and then stack the parts so each starts as soon as the one before is published. The implementer stops any dev server it started and releases any slot it took, leaves the merge to you, and ends with `PR <url>, head <sha>, checks and reviews <state>`.
3. **Merge** the PR once settled. Confirm the merge closed the ticket; if it did not, close it with a comment naming the PR.

Once settled, read the current PR body immediately before merging, even if the head SHA is unchanged. Review replies can edit the body without a push. Keep the ticket's Decisions, PR Deviations and Follow-ups with its issue, PR, head and merge SHA for quality control and reporting. Pass dependent tickets just the entries that affect them. Refresh changed or missing records. After each merge, start whichever tickets became ready.

## After the last ticket

Read `quality-control`'s `SKILL.md` and follow it yourself, with the spec as its scope. The user's request to tackle the spec is the request to run it.

## Report

Tell the user:
- each ticket, with its PR and merge commit, and the Follow-ups its PR body lists;
- the decisions they made along the way, and the ones you made for them, each marked as yours;
- `quality-control`'s report.

Leave the parent issue open: closing the spec is the user's call. A single issue closes with its own PR, as any ticket does.
