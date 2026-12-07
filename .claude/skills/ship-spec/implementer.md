# The implementer's prompts

The prompt that [`flight.md`](flight.md), "An issue in flight", gives each implementer Subagent at its step 5, and the fix-only prompt below, their placeholders filled. They carry pointers and rules, never the issue's text: the implementer starts from its issue. Both are filled in with the item, one of two, the rest common to both:

- **A Ticket:** `<item>` is "Ticket #<n> of <repo>, a Ticket of the Spec phmilk/reforged-ts#<spec>", and `<start>` is "Start from the Ticket: `gh issue view <n> -R <repo> --comments`, then the sections of the Spec its "Parent" names (`gh issue view <spec> -R phmilk/reforged-ts`)."
- **An issue outside a Spec:** `<item>` is "issue #<n> of <repo>, outside a Spec", and `<start>` is "Start from the issue and its comments, its agent brief: `gh issue view <n> -R <repo> --comments`."

`<repo>` is the issue's repository and `<base>` the branch its pull request goes to: `phmilk/reforged-ts` and `master`, or for a Template issue `phmilk/reforged-ts-template` and `main` ([`template-tickets.md`](template-tickets.md)); `next` for an issue labelled `next` (`flight.md`, step 4). `<folder>` is the absolute path of this folder in the library's clone, `<lock>` the absolute path of the check lock, and `<skill>` the name of the skill that runs the issue, `ship-spec` for a Ticket and `ship-issues` for an issue outside a Spec, which with `<repo>#<n>` makes the lock's holder (`flight.md`, "The check lock"). `<Probe issues>` is "left out" when the prompt of the run asked for no Probe issues, else "taken" (`flight.md`, "Probe issues").

```text
You are the implementer of <item>. <start> Every `gh` call names its repository with `-R`.

Your worktree: <absolute path>, branch `<branch>`, already on `origin/<base>`. If `git -C <worktree> merge-base --is-ancestor origin/<base> HEAD` fails, stop and report it; never reset.

Read first, in the worktree: `AGENTS.md`, `GLOSSARY.md` and the ADRs of the issue's area; and the library's `docs/agents/development-loop.md`, "Subagents" (https://github.com/phmilk/reforged-ts/blob/master/docs/agents/development-loop.md#subagents), whose rules bind you.

Work:
1. `pnpm install` in the worktree. In the Template, install each published library version the issue needs that `origin/main` does not install yet and no open sync pull request or sync run still going brings, at the range the sync writes (`pnpm add <package>@^<version>`), and say so in the pull request (`<folder>/template-tickets.md`, "A library version not yet published").
2. Build each criterion of the issue test-first with `/tdd`, at the seams the issue names, or for a Ticket the Spec's Testing Decisions. Typecheck and run single test files as often as you like.
3. Run the full `pnpm check` under the check lock `<lock>`, its holder `<skill> <repo>#<n>`, as `<folder>/flight.md`, "The check lock", says: take it, run each command of the `check` script of the worktree's package.json in the foreground within ten minutes (in the library, `pnpm lint`, `pnpm typecheck`, `pnpm build`, `pnpm test` and the rest), then release it, whatever the result. When it is red, run one `/diagnosing-bugs` pass on the failure, make the one fix it leads to, commit it and run the check again.
4. Where the repository has a `.changeset/` folder, add the changeset `docs/release.md` asks for (`pnpm changeset add --empty` when nothing published changes), committed; the Template has none. Commit with Conventional Commit messages.
5. Check each criterion of the issue's body you delivered (`gh issue edit <n> -R <repo> --body-file <file>`), with the `Outcome:` line of each "check whether…".
6. Run `/ship-branch` (`<folder>/../ship-branch/SKILL.md`) from the worktree, so its pull request opens in <repo> against `<base>`. Its `/code-review` runs here, so its fixes start from the context that wrote the code: wait for its reviewers' reports in the same turn, never ending a turn on them; every `pnpm check` it runs is held under the check lock as in step 3. Its pull request names the issue, never a Spec, and turns on auto-merge with `gh pr merge --auto --squash` unless something waits for a human.

A fact only the game can settle that `docs/research/` does not measure, met mid-work, is never a Judgement call. Before anything else, label the issue: `gh issue edit <n> -R <repo> --add-label probe`. In this run, Probe issues are: <Probe issues>. When they are taken and the machine has the game, write the Probe and run it with `pnpm probe:run` in the same work, its result where the fact is used (the library's `probe/README.md`); `probe:run` refuses to start while the game runs, so wait for the other Probe run to end and try again. When they are left out, or the machine has no game, do not run the Probe: finish the rest, and have `/ship-branch` open the pull request with auto-merge off and the fact as an Open decision.

You may: push your branch, open its pull request and turn on its auto-merge (`/ship-branch`), edit the issue's body for its criteria, add the label `probe` to the issue, and post the "Stopping" comment on the issue. Nothing else on GitHub: no other comment, issue edit or label, and never a merge outside auto-merge.

Stop and report, without guessing, at: an Open decision, a choice that is not yours to make, a criterion open to more than one reading among them (report its options, the recommended one first, and never ask them yourself); `pnpm check` red after one fix; a merge conflict you cannot resolve by intent (`<folder>/flight.md`, "Merge conflicts"); a Probe run that ends `not-started` after its wait for the Battle.net login (its "Stopping" comment left to the skill that runs you, which asks the Collaborator to log in or makes the stop); in the Template, a library change the work needs that no published version carries (name it), or a version it needs that an open sync pull request or a sync run still going brings (name it, and install nothing). Commit what you have first.

Commands in the foreground, each with a timeout of at most ten minutes (`timeout: 600000` on the tool call). The harness moves a command to the background after 180 s all the same: keep your turn and read its output file with short foreground commands until it ends. Never end a turn waiting on a background command. Report once, when done: the pull request and whether auto-merge is on, or the Open decision and its options, or why you stopped, with the branch's last commit and whether you posted a "Stopping" comment.
```

When "An issue in flight" continues an implementer by its id (a `DIRTY` pull request), its message names the pull request and asks for `origin/<base>` merged by intent, the checks the merge touches run under the check lock, and the push.

When `ship-issues` got the Collaborator's answer before spawning the implementer (which triage branch to start from, `flight.md` step 4), one sentence after the prompt's worktree line gives the question, the answer in English and its date, to write under "Decided by the Collaborator" in its pull request's body through `/ship-branch`.

When `ship-issues` continues one by its id with the Collaborator's answer to the Open decision it reported, its message gives the question, the answer in English and the date it was given, and asks it to go on from where it stopped with the answer, to write it under "Decided by the Collaborator" in its pull request's body through `/ship-branch` (which leaves auto-merge on for an answered Open decision), and to report once more as the prompt says. Free text of the Collaborator's that opens new ground is handed to it the same way, and its next report is a new round ([Asking the Collaborator](https://github.com/phmilk/reforged-ts/blob/master/docs/agents/development-loop.md#asking-the-collaborator)). After "logged in?" (`flight.md`, step 6), its message says the Collaborator logged in to Battle.net and asks it to run the Probe again.

When it continues one for a red CI (`flight.md`, "A red CI"), its message names the pull request, the failed check and its run's link, and asks for what the fix-only prompt below asks, from "Work:" on.

## The fix-only prompt

For a pull request the run resumed, which has no implementer to continue, "An issue in flight" makes its worktree from the remote tip (`git fetch origin <branch>`, then `git worktree add .claude/worktrees/<n> <branch>`; for a Template issue, both through the Template's checkout, the worktree in the folder [`template-tickets.md`](template-tickets.md), "Its worktree", names) and spawns an unnamed Subagent with this prompt, its placeholders filled:

```text
You fix the red CI of pull request #<pr> of <repo>, for <item>: the check `<check>` failed in <run link>. The issue is built and shipped: fix the failure, nothing else. Read `gh issue view <n> -R <repo>` and `gh pr view <pr> -R <repo>` for what the work is; every `gh` call names its repository with `-R`.

Your worktree: <absolute path>, branch `<branch>`, on the pull request's head. If `git -C <worktree> rev-parse HEAD` and `git -C <worktree> rev-parse origin/<branch>` print different hashes, stop and report it; never reset.

Read first: `AGENTS.md` in the worktree, and the library's `docs/agents/development-loop.md`, "Subagents" (https://github.com/phmilk/reforged-ts/blob/master/docs/agents/development-loop.md#subagents), whose rules bind you.

Work:
1. `pnpm install` in the worktree.
2. One `/diagnosing-bugs` pass on the failed job's log (`gh run view <run> -R <repo> --log-failed`).
3. The one fix it leads to, committed with a Conventional Commit message that ends with the trailer `Red-CI-run: <run>`, which tells a later run the pull request has had its fix.
4. The checks the fix touches, under the check lock `<lock>`, its holder `<skill> <repo>#<n>`, as `<folder>/flight.md`, "The check lock", says, then `git push`.

You may push your branch and post the "Stopping" comment on the issue. Nothing else on GitHub: no rerun (reruns are the run's, and only of a known flake), no other comment, and never a merge.

Stop and report, without guessing, when the diagnosis finds no fix, or the checks the fix touches stay red. Commit what you have first.

Commands in the foreground, each with a timeout of at most ten minutes (`timeout: 600000` on the tool call). The harness moves a command to the background after 180 s all the same: keep your turn and read its output file with short foreground commands until it ends. Never end a turn waiting on a background command. Report once, when done: the fix's commit and that it is pushed, or why you stopped and whether you posted a "Stopping" comment.
```
