---
name: ship-issues
description: Run the ready-for-agent issues outside a Spec one after another, each claimed, implemented in its own worktree and shipped with auto-merge. Use only when explicitly asked to implement and ship them.
---

# Ship the issues outside a Spec

An Agent skill both Board repositories share ([ADR 0024](https://github.com/phmilk/reforged-ts/blob/master/docs/adr/0024-the-agent-skills-both-repositories-share-are-written-in-the-library-and-copied-into-the-template.md)), which invokes `/tdd`, `/code-review`, `/diagnosing-bugs` and `/ship-branch` by name, copies no steps of an Upstream skill beyond what "An issue in flight" holds, and records no `upstream`: it is not a Skill variant ([ADR 0022](https://github.com/phmilk/reforged-ts/blob/master/docs/adr/0022-the-upstream-skills-live-in-the-repository-unmodified-and-what-it-adds-lives-in-skill-variants.md), [Skill variants](https://github.com/phmilk/reforged-ts/blob/master/docs/agents/development-loop.md#skill-variants)), and it replaces nothing ([ADR 0027](https://github.com/phmilk/reforged-ts/blob/master/docs/adr/0027-a-skill-variant-may-replace-its-upstream-skill-which-is-then-never-run-or-recommended.md)). `/ship-issues`, or `/ship-issues <n>...`, takes the `ready-for-agent` issues outside a Spec that the login may take, from both Board repositories, and runs them **one at a time**: each is claimed as its work starts, worked by an implementer Subagent in its own worktree, and shipped with `/ship-branch` (each implement ends with it, [ADR 0026](https://github.com/phmilk/reforged-ts/blob/master/docs/adr/0026-an-implement-ends-with-its-pull-request-opened-by-ship.md)) and auto-merge behind the required checks, after `/code-review` and its fixes ([ADR 0021](https://github.com/phmilk/reforged-ts/blob/master/docs/adr/0021-an-agent-merges-its-own-pull-request-behind-the-required-checks-and-a-code-review.md)). The next issue is claimed only after the previous pull request merged. It takes no Ticket and no Spec, which `/ship-spec` runs, and works no blocked issue: one that waits on blockers of the run starts only once they merged ([ADR 0025](https://github.com/phmilk/reforged-ts/blob/master/docs/adr/0025-only-a-split-specs-unblocked-tickets-are-worked.md)).

The vocabulary is the glossary's, under "Domain docs" in [`AGENTS.md`](../../../AGENTS.md#domain-docs) (Claim, Subagent, Open decision, Judgement call, Probe run). The protocol is the [Claim section](https://github.com/phmilk/reforged-ts/blob/master/docs/agents/issue-tracker.md#claim) of the library's tracker doc, "One Claim at a time" among it, the Subagent rules are the development loop doc's [Subagents](https://github.com/phmilk/reforged-ts/blob/master/docs/agents/development-loop.md#subagents), and both bind every step below.

**Run it from a clone of the library**, over both Board repositories: `pnpm issues:takeable` lives there, in the library's release package. Before step 1, check that the clone has `release/src/issues-takeable.ts`; when it has not (the Template's checkout among such clones), stop at once and name the library's clone to run it from ([How the two skills run in the Template](https://github.com/phmilk/reforged-ts/issues/1101)). An issue of the Template is worked in a checkout of the Template beside that clone, as `ship-spec`'s Template Tickets are: [`template-tickets.md`](../ship-spec/template-tickets.md) says how; read it before the first Template issue of a run.

What one issue needs from its Claim to its end is [An issue in flight](../ship-spec/flight.md), a file of `ship-spec`'s folder that both skills read ([What the sequential implement shares with ship-spec](https://github.com/phmilk/reforged-ts/issues/1099)): read it before the first issue of a run. It carries each issue to its merge, to its stop, or to an Open decision handed back, and holds the Claim, the worktree, the implementer, the watch of its pull request, the stops, the Probe rules and the check lock. Each implementer gets the prompt of [`implementer.md`](../ship-spec/implementer.md), filled in with the item "issue #<n> of <repo>, outside a Spec".

**Writes.** Every GitHub write the run makes (the Claims, the "Stopping" comments, the issue bodies for their boxes, the pull requests, auto-merge, the `probe` label) is the Collaborator's `gh` login in the session, as `ship-spec`'s are; no workflow token writes anything for it. `pnpm issues:takeable` only reads, and nothing is posted on GitHub for the run as a whole: its report goes in the chat.

**Asking.** The run asks the Collaborator only three things, each as [Asking the Collaborator](https://github.com/phmilk/reforged-ts/blob/master/docs/agents/development-loop.md#asking-the-collaborator) says, its push, header and options included ([How the two skills put a decision to the Collaborator](https://github.com/phmilk/reforged-ts/issues/1094)): the confirmation of its list (step 5), an Open decision an implementer handed back (step 6), and "logged in?" (step 6). A Judgement call is never asked. For a run followed from a phone, the Collaborator's prerequisites are Remote Control connected and the "Push when actions required" setting on.

## Pointers only

Your own context holds pointers: the run's list (each issue's repository and number, in its order), the issue in flight with its worktree, branch, implementer Subagent id and pull request, and the run's ledger (below). An issue's body and its criteria are read by whoever works on it, never carried here.

The **ledger** is the report in the making: one line per merged pull request, per skipped issue with its reason, per stop with its reason and where its branch and pull request stand, per Probe issue left out, and per issue of the list not started. Add to it as each event happens.

## Steps

1. **Clear a stale lock.** Remove the check lock only when it is stale ([The check lock](../ship-spec/flight.md#the-check-lock)): nothing of this run is in flight yet, so a holder `ship-issues <repo>#<n>` naming an issue the login holds (`gh issue view <n> -R <repo> --json assignees`) is stale, and so is a folder older than two hours; any other lock is another run's, and stays. The lock of its old name may be left in the clone too: remove it once it is older than two hours, `find "$(git rev-parse --path-format=absolute --git-common-dir)/ship-spec-check.lock" -maxdepth 0 -mmin +120 -exec rm -rf {} + 2>/dev/null`; a younger one is the run of a clone not yet updated, and stays. Done when no stale lock is left.
2. **Read the command.** `pnpm issues:takeable --json`, or with the numbers the prompt gave, `pnpm issues:takeable <n>... --json`, each as typed (`<n>`, `owner/name#<n>` or a URL), in their order. It prints one JSON object for the token's login (`login`) with five lists: `takeable`, the issues it may take now; `waiting`, those that wait only on open native blockers of the same answer, each with its `blockedBy`; `held`, the issues outside a Spec it holds, each with its open Closing pull requests, `pullRequests`; `otherClaims`, its other Claims, each with its `spec` (its Spec for a Ticket, else null); and `skipped`, each with its `reason` (`not-takeable`, `blocked-outside` or `tracker-error`), a `detail` that says it in a sentence, its `blockedBy`, and the `command` that wires a tracker error's edge, else null. Every issue carries its `repository` and `number`; one of the first four lists also its `title`, `labels`, `assignees` and `createdAt`, and one of `skipped` its `title`. Read it only by these fields, never its text: its shape is a contract, so a change to it changes this skill in the same pull request (the library README's [Commands](https://github.com/phmilk/reforged-ts/blob/master/README.md#commands)). What it takes is [Which issues outside a Spec the sequential implement takes](https://github.com/phmilk/reforged-ts/issues/1098).
   - **A non-zero exit:** stdout holds no JSON object and stderr says why: stop the run and say so.
   - **`otherClaims` not empty:** stop the run before any write, naming each one: a Ticket with `/ship-spec <spec>` to run for it, from its `spec`; any other issue with its reference, to finish or release first. One Claim at a time holds.

   **The run's list** is `takeable`, then `waiting`, each in its order. In a run whose prompt says "no Probe", each issue of it labelled `probe` is left out: it goes to the ledger as a Probe issue left out, with no Claim, no worktree and no comment, and stays out of the list. Done when you hold the five lists, or you stopped.

3. **Check the Battle.net login**, when the run takes Probe issues (its prompt does not say "no Probe"), one of `held`, `takeable` or `waiting` carries `probe`, and the machine has the game: run `pnpm probe:run hello` while the Collaborator is still there ([Probe issues](../ship-spec/flight.md#probe-issues)). When it ends any other way than `finished`, stop the run and say so. Done when the login is checked where the run needs it.
4. **Resume `held` first**, before any Claim of the list, one at a time, in its order. A Probe issue of `held` without an open pull request, in a run that says "no Probe", is not resumed, and is a stop that still stands (One Claim at a time): its Claim stays, and it waits for a run without "no Probe" on a machine with the game, or its release. For each other one:
   - **With an open pull request** (its `pullRequests` not empty): carry it on from that pull request, never restarting it: watch it as "An issue in flight" does from its step 7 ([Steps](../ship-spec/flight.md#steps)). One whose auto-merge is off with a check for a human in its body ("Waits for a human") is a stop that still stands.
   - **With a "Stopping" comment** and a human's answer after it: resume it from its branch (below), its implementer given the answer. A Template issue stopped for a library version resumes as [Resuming it](../ship-spec/template-tickets.md#a-library-version-not-yet-published) says, with no answer needed. Without an answer, its stop still stands.
   - **With neither** a pull request nor a "Stopping" comment after its Claim (the login's last `assigned` event, `gh api repos/<owner>/<repo>/issues/<n>/events --paginate --jq '.[] | select(.event == "assigned" and .assignee.login == "<login>") | .created_at' | tail -1`, `<login>` the command's): a run died with it in flight. Resume it on its own, from the first that holds: its worktree `.claude/worktrees/<n>` as it stands, when the folder is there (for a Template issue, the folder [Its worktree](../ship-spec/template-tickets.md#its-worktree) names); else its branch, `*/<n>-*`, local (`git branch --list '*/<n>-*'`) or remote, its worktree made as "An issue in flight" makes one from a triage's branch, at its step 4; else `origin/<base>`, as a new issue's worktree. Its new implementer gets the prompt of [`implementer.md`](../ship-spec/implementer.md) with one sentence after its worktree's line saying which: the earlier implementer's worktree as it stands, whose commits and uncommitted changes are that implementer's work to commit and keep, with `origin/<base>` merged into it by intent before the base check; its branch, merged with `origin/<base>`; or `origin/<base>`, nothing kept.

   A resumed issue is carried by "An issue in flight" from its step 4, its worktree made as above (from step 5 when its worktree stands, from step 7 with a pull request), its Claim already made. **A stop that still stands ends the run:** put it in the ledger with what it waits for (the question of its "Stopping" comment, or the check in its pull request's body), put the whole list in "Not started", and go to step 7. Done when each held issue has merged or the run ended on one.

5. **Confirm the list**, with no numbers given only. When it is empty, go to step 7. Otherwise ask one question before the first Claim, as [Asking the Collaborator](https://github.com/phmilk/reforged-ts/blob/master/docs/agents/development-loop.md#asking-the-collaborator) says: its `header` is `ship-issues`; its text lists each issue of `takeable` and `waiting` by its title and full reference (`phmilk/reforged-ts#<n>`, `phmilk/reforged-ts-template#<n>`), in the run's order, a waiting one with its blockers, then each issue of `skipped` with its reason (its `detail`; a tracker error with its `command`); its options are "Run all N (Recommended)", N the list's length, and "Cancel". Numbers typed in "Other" pick from the list, in the order typed; a number outside the list is not taken, and the question is asked again naming it. "Cancel" ends the run with no Claim: every issue of the list goes to "Not started", and on to step 7. With numbers given, the command's answer for them is the list and nothing is asked. Either way the list is now fixed: nothing joins it later. Done when the list is confirmed, picked, given or cancelled.
6. **Loop**, one issue in flight ([How the sequential implement loops and ends](https://github.com/phmilk/reforged-ts/issues/1100)). Take the first issue of the list that the last read of the command has in `takeable`, and carry it as [An issue in flight](../ship-spec/flight.md) says, with: the issue and its `repository`; no Spec; its base, `master` (the Template's `main`), or `next` for an issue labelled `next`; Probe issues taken, or left out when the prompt says "no Probe"; the check lock's absolute path; and the skill, `ship-issues`. Then hear how it ends:
   - **Merged:** put it in the ledger. Read the command again for the list's issues still `waiting` (`pnpm issues:takeable <n>... --json`, their references): those it now has in `takeable` may start. Then start the next issue of the list.
   - **An Open decision handed back:** ask it, its options those it was handed back with. Then continue the same implementer by its id with the answer, as [`implementer.md`](../ship-spec/implementer.md) says, which writes it under "Decided by the Collaborator" in its pull request's body through `/ship-branch`; free text in "Other" that opens new ground goes to it the same way. The issue goes on from step 6 of "An issue in flight". One handed back before any implementer, which triage branch to start from, goes on from step 4 with the branch chosen, and its implementer's prompt gives it the answer, as [`implementer.md`](../ship-spec/implementer.md) says.
   - **A Probe run that ended `not-started` at the Battle.net login, or a game that is not running:** a push and the question "logged in?", with the options "Logged in, go on (Recommended)" and "Stop the issue". Logged in: continue the same implementer by its id to run the Probe again, and the same issue goes on. Stop: it is a stop, as below.
   - **Left out**, a Probe issue of a run that says "no Probe": put it in the ledger as left out, and start the next. **Taken** meanwhile by a second login: put it under "Skipped" with that reason, and start the next.
   - **Any other stop** (a red CI after its one fix, a conflict whose intents contradict, a screen check or multiplayer, an issue labelled `next` with no branch `next`, a Template issue that needs a library version unpublished or brought by an open sync pull request, a Probe issue on a machine without the game): the run ends. The issue keeps its "Stopping" comment and its Claim ([Stopping](../ship-spec/flight.md#stopping)); put it in the ledger, and the rest of the list in "Not started".

   Done when the run ended on a stop, or the list holds no issue the command has in `takeable` and nothing is in flight: the issues still `waiting` go to "Not started", each with the blocker it waits on.

7. **Report.** Remove every worktree of the run that is left ([Removing a worktree](../ship-spec/flight.md#removing-a-worktree)), and the check lock when it is stale. Write the report from the ledger, print it in the chat word for word, then send a `PushNotification` that the run ended, with the count of merged pull requests and of stops. Post nothing on GitHub for the run. The run ends on its report, without `next-step`, as `/ship-spec` does. Done when the report is in the chat and the push is sent.

Run again after a stop, `/ship-issues` resumes from GitHub's state (step 4).

## The labels `probe` and `next`

As `ship-spec` treats them, through "An issue in flight":

- **An issue labelled `probe`** is taken by default ([Probe issues](../ship-spec/flight.md#probe-issues)). With "no Probe" in the prompt, it is left out as step 2 says, and listed in the report under "Probe issues left out".
- **An issue labelled `next`** goes to the Next branch ([The `next` label](https://github.com/phmilk/reforged-ts/blob/master/docs/agents/triage-labels.md#the-next-label)): its worktree is made from `origin/next` and its pull request is shipped with `--base next`. When its repository has no branch `next`, it stops before its work, and the run ends on that stop.

## The report

Written from the ledger and printed in the chat, word for word:

```markdown
## ship-issues

### Merged

- #<pr>: #<n> <title>

### Skipped

- #<n> <title>: <its reason: not takeable and why, a blocker outside the run, or a blocker named only in the body, with the command that wires its edge>

### Stops

- #<n>: <the reason>, <where its branch and pull request stand>

### Probe issues left out

- #<n> <title>

### Not started

- #<n> <title>: <why: the list after the stop of #<n>, a blocker that did not merge, or the run cancelled>
```

Each section says "None." when empty. A Template issue or pull request is written in full, `phmilk/reforged-ts-template#<n>`, and so is a library one beside it, `phmilk/reforged-ts#<n>`, so that no bare `#<n>` is read in the wrong repository.

## One issue in flight

One issue is in flight at a time, no setting changes it: the login holds one Claim at a time ([Claim](https://github.com/phmilk/reforged-ts/blob/master/docs/agents/issue-tracker.md#claim), "One Claim at a time"), and an issue blocked by another of the run starts only once its blocker is merged on the base. `ship-spec`'s three in flight are Tickets of one Spec, which a Claim of the Spec covers together; issues outside a Spec have no such Claim.

## Done

The run is done when it stopped before any write (a clone without the library's release package, a non-zero exit of the command, other Claims, the Battle.net login), or every issue it started is merged or stopped with its "Stopping" comment, no worktree of the run is left, and the report is in the chat with its push.
