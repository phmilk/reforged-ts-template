# An issue in flight

What one issue needs from its Claim to its end: a Ticket with its Spec, or an issue outside a Spec, carried to its merge, to its stop, or to an Open decision handed back. [`SKILL.md`](SKILL.md) reads it for each Ticket of a Spec, and [`ship-issues`](../ship-issues/SKILL.md) for each issue outside a Spec. It lives in `ship-spec`'s folder because a folder of `.claude/skills/` needs a `SKILL.md`. The vocabulary, the [Claim section](https://github.com/phmilk/reforged-ts/blob/master/docs/agents/issue-tracker.md#claim) and the development loop doc's [Subagents](https://github.com/phmilk/reforged-ts/blob/master/docs/agents/development-loop.md#subagents) bind every step below, as they bind the skill that reads it. An issue in flight is one from its Claim to its merge or its stop. An issue of the Template takes the differences of [`template-tickets.md`](template-tickets.md) at each step.

## Its interface

It takes:

- **The issue**, `<repo>#<n>`: its repository, `phmilk/reforged-ts` or `phmilk/reforged-ts-template`, and its number.
- **Its Spec**, `<spec>`, a Spec of the library when the issue is one of its Tickets, or none.
- **The base**, `<base>`: the branch its pull request goes to, its repository's default branch (`master`, the Template's `main`), or `next` for an issue labelled `next` (step 4).
- **Probe issues**, taken or left out: left out only when the prompt of the run asked for it ([Probe issues](#probe-issues)).
- **The check lock**, `<lock>`, its absolute path, read once from the library's clone ([The check lock](#the-check-lock)).
- **The skill**, `<skill>`, the name of the skill that runs it (`ship-spec` or `ship-issues`), for the lock's holder.

It ends one of three ways, each handed back to the skill that runs it, which puts it in its ledger:

- **Merged:** its pull request merged, its worktree and its branch removed.
- **Stopped:** its "Stopping" comment on the issue ([Stopping](#stopping)), its worktree removed and its branch kept, for the next run.
- **An Open decision**, handed back with its options, the recommended one first, as the implementer reported them: `ship-spec` stops the Ticket on it, with the options as the question of its "Stopping" comment ([Stopping](#stopping)); `ship-issues` asks it of the Collaborator, then continues the same implementer by its id with the answer, and the issue goes on from step 6; one handed back before any implementer (which triage branch to start from, step 4) goes on from step 4 with the branch chosen, its implementer given the answer ([its `SKILL.md`](../ship-issues/SKILL.md)).

Two more are handed back before their work, as none of the three: a Probe issue in a run that leaves them out, with no Claim and no write (step 1), and an issue a second login took meanwhile, its Claim withdrawn with a comment why (step 2).

## Steps

1. **Read it**, `gh issue view <n> -R <repo> --json title,body,labels`, for its labels and the stops [Where a human is needed](#where-a-human-is-needed) names. A Probe issue of a run asked for no Probe issues ends here: no Claim, no worktree and no "Stopping" comment. Hand it back as left out.
2. **Claim it**, as its work starts and never ahead: a Ticket with its Spec, in one command, `gh issue edit <n> <spec> --add-assignee @me`; an issue outside a Spec alone, `gh issue edit <n> -R <repo> --add-assignee @me`. Read it back: a second login on the issue means it was taken meanwhile: withdraw (`gh issue edit <n> <spec> --remove-assignee @me` for a Ticket, the Spec only when you hold no other Ticket of it; `gh issue edit <n> -R <repo> --remove-assignee @me` for an issue outside a Spec), comment why, and hand it back as taken.
3. **A stop before the work:** a Probe issue on a machine without the game, an issue labelled `next` whose repository has no branch `next` (`git ls-remote --exit-code origin refs/heads/next` fails: the Next branch is not started, [Starting a major](https://github.com/phmilk/reforged-ts/blob/master/docs/release.md#starting-a-major)), or a Template issue that needs a library version either unpublished or brought by an open sync pull request of the Template ([A library version not yet published](template-tickets.md#a-library-version-not-yet-published)), gets its "Stopping" comment now ([Stopping](#stopping)) and no worktree.
4. **Make its worktree**, from the branch a triage left for the issue when there is one, else from `origin/<base>` (a Template issue's through the Template's checkout: [Its worktree](template-tickets.md#its-worktree)), then check its base. A triage may have pushed a branch for the issue, a Probe run's among them ([#1096](https://github.com/phmilk/reforged-ts/issues/1096)): a remote branch `*/<n>-*` of the issue's repository with no open pull request. List them with `git ls-remote --heads origin 'refs/heads/*/<n>-*'` (in the Template's checkout for a Template issue), and keep each `<branch>` for which `gh pr list -R <repo> --head <branch> --state open --json number --jq length` prints `0`. A Template issue's triage Probe branch, `probe/template-<n>-<slug>` in the library, is not of its repository and never matches. When more than one is kept, which one to start from is an Open decision: hand it back with them, before any worktree.

   A branch the clone already has, `*/<n>-*` in `git branch --list '*/<n>-*'` (pushed or not: a triage ran here, or an earlier run worked the issue), comes first, and its commits are kept. When another worktree has it checked out (`git worktree list` names it), or a remote branch kept is another, or the clone has more than one, which one to start from is an Open decision, handed back as above. Otherwise the worktree takes it, and the remote branch when there is one, then `origin/<base>`, are merged into it before the base check:

   ```sh
   git fetch origin <base>
   git worktree add .claude/worktrees/<n> <branch>
   git -C .claude/worktrees/<n> merge --no-edit origin/<branch>   # only when the remote has <branch>
   git -C .claude/worktrees/<n> merge --no-edit origin/<base>
   git -C .claude/worktrees/<n> merge-base --is-ancestor origin/<base> HEAD
   ```

   With no local branch and no remote one kept, the worktree starts from `origin/<base>`:

   ```sh
   git fetch origin <base>
   git worktree add --no-track .claude/worktrees/<n> -b <type>/<n>-<slug> origin/<base>
   git -C .claude/worktrees/<n> merge-base --is-ancestor origin/<base> HEAD
   ```

   `<type>` is the Conventional Commits type of the work, `<slug>` a few kebab-case words of the issue's title. `--no-track` keeps the branch from tracking the remote branch it starts from, which a bare `git pull` in the worktree would pull; `/ship-branch` sets its upstream when it pushes (`git push -u origin HEAD`).

   With no local branch and one remote branch kept, `<branch>`, the worktree takes that branch, and `origin/<base>` is merged into it, a conflict resolved by intent or the issue stopped ([Merge conflicts](#merge-conflicts)); `/ship-branch` then pushes the work to the triage's branch:

   ```sh
   git fetch origin <base> <branch>
   git worktree add --no-track .claude/worktrees/<n> -b <branch> origin/<branch>
   git -C .claude/worktrees/<n> merge --no-edit origin/<base>
   git -C .claude/worktrees/<n> merge-base --is-ancestor origin/<base> HEAD
   ```

   **An issue labelled `next`** goes to the Next branch ([The `next` label](https://github.com/phmilk/reforged-ts/blob/master/docs/agents/triage-labels.md#the-next-label)): its `<base>` is `next` in every command of this file and of its implementer's prompt, so its worktree is made from `origin/next`. For a Template issue labelled `next`, `next` also stands wherever [`template-tickets.md`](template-tickets.md) says `main`.

5. **Spawn its implementer**, an unnamed Subagent with the prompt of [`implementer.md`](implementer.md), its placeholders filled. Keep its id.
6. **Hear its report.** It ends one of three ways:
   - **Shipped:** its pull request is open, with auto-merge on. Watch it (step 7).
   - **An Open decision:** it names the choice that is not its to make (an ambiguous criterion among them) and its options. Hand it back with them; its worktree stays while the skill that runs it decides.
   - **Stopped:** it names why (a red `pnpm check` after one fix, a conflict it could not resolve by intent, a Probe run that ended `not-started` at the Battle.net login, something only a human can check). Make the stop ([Stopping](#stopping)). Under `ship-issues`, a Probe run that ended `not-started` at the login, or a game that is not running, is handed back before any stop: the skill asks the Collaborator "logged in?" and continues the same implementer, and the issue goes on from this step ([its `SKILL.md`](../ship-issues/SKILL.md)).

   Before relaying anything, check the real state: the worktree's commits, `gh pr view <pr> -R <repo> --json state,isDraft,autoMergeRequest`. Done when the report is matched to the state it claims.

7. **Watch its pull request** until it merges or stops, with a Monitor (or a background command with a bounded runtime) on `gh pr view <pr> -R <repo> --json state,mergeStateStatus,statusCheckRollup`, never a turn ended on a wait with nothing to wake you:
   - **Merged:** remove its worktree and its branch ([Removing a worktree](#removing-a-worktree)), and hand it back merged.
   - **`DIRTY`:** another merge conflicts with it. Continue its implementer by its id: merge `origin/<base>` into the branch, resolved by intent ([Merge conflicts](#merge-conflicts)), run the checks the merge touches, push.
   - **A required check red:** settle it as [A red CI](#a-red-ci) says: one rerun of a known flake, or one fix, then a stop.
   - **Auto-merge off,** its body naming what waits for a human: stop the issue.

   Done when the pull request is merged or its issue stopped.

A pull request the skill resumes, open before the run, is watched from step 7.

## Where a human is needed

The repository's rules name where a human is needed; there, the issue stops ([Stopping](#stopping)):

- **A Probe run** ([`probe/README.md`](https://github.com/phmilk/reforged-ts/blob/master/probe/README.md#what-stays-for-a-human)): a Probe issue needs native Windows with the game installed, and a human within reach for the Battle.net login ([Probe issues](#probe-issues)). Without the game, the issue stops before its work (step 3). With it, a Probe issue runs one at a time: no other Probe issue is in flight while one is, since the game runs one Probe run at once.
- **A screen check or multiplayer:** the implementer works the issue to its pull request, and `/ship-branch` leaves auto-merge off with the check that waits for a human in its body; then the issue stops.
- **An ambiguous criterion:** a criterion the issue, the Spec, the docs and the ADRs leave open to more than one reading that is not a Judgement call, an Open decision. The implementer stops and reports the options, and nothing is guessed: the issue is handed back with them ([Its interface](#its-interface)).

## Probe issues

A Probe issue is an issue labelled `probe`, a Probe Ticket when it is a Ticket: its work includes a Probe run, so a human may have to log in to Battle.net while it is worked ([The `probe` label](https://github.com/phmilk/reforged-ts/blob/master/docs/agents/triage-labels.md#the-probe-label)). Tell one by its label, never by its body: an issue that speaks of the game without the label is not one.

- **The default is to take them.** They are left out only when the prompt of the run asks for it (for `ship-spec`, "no Probe Tickets"; for `ship-issues`, "no Probe").
- **Asked for no Probe issues:** the run takes no Claim on one, creates no worktree and writes no "Stopping" comment (step 1), and carries on with the others. The skill that runs it lists them in its end, as its `SKILL.md` says.
- **Otherwise, the login is checked first.** At the run's start, when the run has an open Probe issue (for `ship-spec`, when the Spec has an open Probe Ticket; for `ship-issues`, when one of `held`, `takeable` or `waiting` carries `probe`) and the machine has the game, the skill runs `pnpm probe:run hello` ([Running a Probe run](https://github.com/phmilk/reforged-ts/blob/master/probe/README.md#running-a-probe-run)) while the Collaborator is still there: an expired Battle.net login shows at the start, and not hours in with nobody to log in. When it ends any other way than `finished`, the run stops and says so. On a machine without the game there is nothing to check: each Probe issue stops before its work (step 3).
- **A fact met mid-work.** An implementer that finds, in an issue without the label, a fact only the game can settle adds `probe` to the issue before anything else: it is a Probe issue from then on. Then it runs the Probe, by default. In a run asked for no Probe issues, or on a machine without the game, it does not: its pull request ships with auto-merge off and the fact as an Open decision, and the issue stops (step 7). Such a fact is never a Judgement call. [`implementer.md`](implementer.md) carries the rule to each implementer, and `/ship-branch` holds it at the pull request.

## Stopping

A stop is per issue. It leaves the Claim protocol's "Stopping" comment on the issue, unless the implementer's report says it posted one (`/ship-branch` does on a red `pnpm check`), with `gh issue comment <n> -R <repo> --body-file <file>`: what is pending (the question, the check, the red job), where the branch stands (its name, its last commit, pushed or not) and where the pull request stands (its number, auto-merge on or off, or none). Then remove its worktree ([Removing a worktree](#removing-a-worktree); its branch stays, for the next run), and hand it back stopped. Run again, the skill resumes it from GitHub's state.

## Removing a worktree

Every removal of a worktree of the run, at a merge, a stop or the run's end, goes through its repository's checkout (the Template's for a Template issue):

1. Remove the worktree by the development loop doc's recipe ([Removing a worktree](https://github.com/phmilk/reforged-ts/blob/master/docs/agents/development-loop.md#removing-a-worktree)), which says what to run, what to do when the remove fails and why it fails on Windows.
2. When the recipe leaves the worktree in place, its folder and its branch stay: put the path and the error in the run's ledger, and end this removal here.
3. After a merge only, `git branch -D <branch>`. Then remove the check lock when its holder names this issue ([The check lock](#the-check-lock)).

## A red CI

Only the run's pull requests are its business: those its implementers opened and those it resumed. A red check on any other pull request, the release pull request (`changeset-release/master`) and the Template's sync pull request among them, is left alone, catalogued flake or not. The catalogue lists library jobs only, so a red check of a Template pull request goes to branch 2. On one of its own, read the red run (`gh pr checks <pr> -R <repo>` for its link) and take the first branch that holds:

1. **A known flake:** the failure matches the [known-flake catalogue](known-flakes.md), and the run is at its first attempt (`gh run view <run> -R <repo> --json attempt`). Rerun its failed jobs once, `gh run rerun <run> -R <repo> --failed`, and keep watching. A run past its first attempt has had its rerun: never a second.
2. **Caused by the code:** any other failure, a catalogued flake back after its rerun included, on a pull request with no fix for a red CI yet: among the branch's own commits, none carries the trailer (after `git fetch origin <base> <branch>`, `git log origin/<base>..origin/<branch> --grep "^Red-CI-run:"` prints nothing; for a Template issue, through the Template's checkout). The squash commits on the base carry the messages of every pull request merged before, so the whole history would read as fixed. Continue its implementer by its id, or, when the run resumed the pull request, spawn a fix-only implementer as [`implementer.md`](implementer.md), "The fix-only prompt", says. Either way give it the failed check's name and its run's link: one `/diagnosing-bugs` pass, one fix pushed. Keep watching: the fix's run is read again from branch 1, so a catalogued flake on it still gets its one rerun.
3. **Still red after the fix:** any other red, on a pull request that has its fix: stop the issue ([Stopping](#stopping)), with the failed check's name and its run's link.

A red required check is never merged past: auto-merge waits for it.

## Merge conflicts

A conflict is resolved by intent, never by picking lines: read what each side meant, this branch's from its issue and its commits, the other side's from the merged pull request that brought it (`git log origin/<base>` on the conflicted files, then `gh pr view <pr> -R <repo>`), and write the resolution that keeps both intents. Then run the checks the merged files touch. When the two intents contradict, or you cannot tell what one side meant, abort (`git merge --abort`) and stop the issue with the conflicted files and the two pull requests in its "Stopping" comment.

## The check lock

The full `pnpm check` of every worktree, the Template's included, runs one at a time, under a lock the worktrees share: the folder `pnpm-check.lock` in the library clone's common git folder, which `mkdir` creates atomically on every platform and no worktree tracks. Read its absolute path once, from the library's clone, and give it to each implementer: from a Template worktree, `git rev-parse` would name the Template's folder, a second lock. The implementer takes it before the first step of the check and releases it after the last, whatever the result; `/ship-branch`'s check is held the same way. Its holder is `<skill> <repo>#<n>`, the skill of the run and the issue the check is for: `ship-spec <repo>#<ticket>` for a Ticket, `ship-issues <repo>#<n>` for an issue outside a Spec, `<repo>` its repository:

```sh
lock="$(git rev-parse --path-format=absolute --git-common-dir)/pnpm-check.lock"               # in the library's clone
timeout 100 sh -c 'until mkdir "$1" 2>/dev/null; do sleep 10; done' _ "$lock"                 # one try to take it
echo "<skill> <repo>#<n>" > "$lock/holder"                                                    # once a try took it
rm -rf "$lock"                                                                                # release it
```

The wait is a series of short tries, each its own foreground command within the Bash tool's default timeout of 120 s: a try that ends on its timeout (exit 124) took nothing, and is run again. Another worktree's check holds the lock for many minutes, and a single wait that long does not stay in the foreground: the harness moves a Subagent's foreground command to the background after 120 s without a `timeout` on the tool call and after 180 s with `timeout: 600000`, as measured on 2026-11-26 with Claude Code 2.1.332 ([When the harness moves a foreground command to the background](https://github.com/phmilk/reforged-ts/blob/master/docs/agents/development-loop.md#when-the-harness-moves-a-foreground-command-to-the-background)). A try of 100 s fits under both. In the [first run](https://github.com/phmilk/reforged-ts/issues/814), one long wait was moved so, and its implementer ended its turn waiting on it, idle until a message resumed it. Every run in the same clone, of `ship-spec` on another Spec or of `ship-issues`, shares the lock, so that two full checks never run at once in one clone, and a lock is **stale** only when one of these holds, and only then removed (`rm -rf "$lock"`):

- its holder names an issue of this run (for `ship-spec`, a Ticket of its Spec; for `ship-issues`, an issue outside a Spec the login holds) not in flight now (when the run clears a stale lock at its start, none is): remove it when you remove that issue's worktree, or at the run's start;
- its folder is older than the longest check: the `check` script's commands at ten minutes each, with a margin, two hours: `find "$lock" -maxdepth 0 -mmin +120` prints it. A lock with no holder file yet, between its `mkdir` and its `echo`, is judged by the folder's age alone.
