---
name: ship-spec
description: Run a split Spec from its Frontier to its close, each Ticket claimed, implemented in its own worktree and shipped with auto-merge. Use when explicitly asked to ship a Spec.
---

# Ship a Spec

An Agent skill both Board repositories share, which invokes `/tdd`, `/code-review`, `/diagnosing-bugs` and `/ship-branch` by name, copies no steps of an Upstream skill and records no `upstream`, so it is not a Skill variant ([Skill variants](https://github.com/phmilk/reforged-ts/blob/master/docs/agents/development-loop.md#skill-variants)). `/ship-spec <spec>` takes a split Spec of the library and runs it to its close: it claims each Ticket of the Frontier the login may take as its work starts, has an implementer Subagent work it in its own worktree and ship it, starts what each merge unblocked, and closes the Spec on a green coverage check. Each pull request merges by auto-merge behind the required checks, after `/code-review` and its fixes ([ADR 0021](https://github.com/phmilk/reforged-ts/blob/master/docs/adr/0021-an-agent-merges-its-own-pull-request-behind-the-required-checks-and-a-code-review.md)). `implement`, `implement-spec` and `to-tickets` (which `split-spec` replaces) are human-only, so for what it takes from them it holds steps of its own, below and in "An issue in flight".

The vocabulary is the glossary's, under "Domain docs" in [`AGENTS.md`](../../../AGENTS.md#domain-docs) (Spec, Ticket, Probe Ticket, Frontier, Claim, Coverage table, Subagent). The protocol is the [Claim section](https://github.com/phmilk/reforged-ts/blob/master/docs/agents/issue-tracker.md#claim) of the library's tracker doc, the Subagent rules are the development loop doc's [Subagents](https://github.com/phmilk/reforged-ts/blob/master/docs/agents/development-loop.md#subagents), and both bind every step below. Run it from a clone of the library: `pnpm spec:frontier` and `pnpm spec:check` live there. Both are read through `--json`, by their fields, never their text: that JSON shape is a contract, so a change to it changes this skill in the same pull request (the library README's [Commands](https://github.com/phmilk/reforged-ts/blob/master/README.md#commands)). A Ticket of the Template is worked in a checkout of the Template beside that clone, as [`template-tickets.md`](template-tickets.md) says; read it before the first Template Ticket of a run.

What one Ticket needs from its Claim to its end is [An issue in flight](flight.md), a file of this folder: read it before the first Ticket of a run. It carries each Ticket, with its Spec, to its merge, to its stop, or to an Open decision handed back, and holds the Claim, the worktree, the implementer, the watch of its pull request, the stops, the Probe rules and the check lock.

## Pointers only

Your own context holds pointers: the Spec's number, its Tickets' numbers, each one's worktree, branch, implementer Subagent id and pull request, and the run's ledger (below). The Spec's body and a Ticket's criteria are read by whoever works on them, never carried here. Each implementer starts from its Ticket, with the prompt of [`implementer.md`](implementer.md).

The **ledger** is the end comment in the making: one line per merged pull request, per stop with its reason, per Probe Ticket left out, and the coverage verdict. Add to it as each event happens.

## Steps

1. **Check the Spec.** Read `gh issue view <spec> --json state,labels,body` and its sub-issues, `gh api repos/phmilk/reforged-ts/issues/<spec>/sub_issues --paginate`. The Spec is labelled `spec`, open, has at least one sub-issue, and its body has a `## Coverage table` section. When any of these fails, stop and say so: the issue is not a split Spec, and its split is `/split-spec <spec>`, a human's decision with its quiz. Never split it yourself. Keep the numbers of the open sub-issues labelled `probe`, the Spec's Probe Tickets: when the run takes them, one is open and the machine has the game, check the Battle.net login now ([Probe issues](flight.md#probe-issues)). Done when the four hold and the login is checked where the run needs it, or you stopped naming `/split-spec <spec>`.
2. **Clear a stale lock.** Remove the check lock only when it is stale ([The check lock](flight.md#the-check-lock)): a live one is another run's, and stays. The lock of its old name, `ship-spec-check.lock`, may be left in the clone too: remove it once it is older than two hours, `find "$(git rev-parse --path-format=absolute --git-common-dir)/ship-spec-check.lock" -maxdepth 0 -mmin +120 -exec rm -rf {} + 2>/dev/null`; a younger one is the run of a clone not yet updated, and stays. Done when no stale lock is left.
3. **Read the Frontier.** `pnpm spec:frontier <spec> --json`. It prints one JSON object for the token's login (`login`) with three lists: `takeable`, the Tickets it may take now; `held`, those it holds; and `heldByOthers`, those other logins hold. Each Ticket carries its `repository`, `number`, `title`, `assignees` and `pullRequests`, its open pull requests, each a `repository` and a `number`. Read the Frontier only through it, so that this skill, the skill-target check and `next-step` agree. On a non-zero exit stdout holds no JSON object and stderr says why: stop the run and say so. Done when you hold the three lists.
4. **Resume what the login holds.** For each Ticket of `held`:
   - **With an open pull request** (its `pullRequests` not empty): carry it on from that pull request, never restarting it: watch it as "An issue in flight" does from its step 7 ([Steps](flight.md#steps)). When auto-merge is off and its body says what waits for a human, it is a stop already made: put it in the ledger.
   - **Without one:** read the Ticket's last "Stopping" comment and what came after it. When a human answered what was pending, start it as step 5 does, from its branch when one exists (`git branch --list '*/<ticket>-*'`, in the Template's checkout for a Template Ticket) rather than from the default branch. A Template Ticket stopped for a library version resumes as [Resuming it](template-tickets.md#a-library-version-not-yet-published) says. Otherwise its stop stands: put it in the ledger.

   A Probe Ticket of `held` without an open pull request, in a run asked for no Probe Tickets, is not resumed: its Claim stays as it is, and it goes in the ledger as left out ([Probe issues](flight.md#probe-issues)). One with an open pull request is carried on as any other.

   Done when each held Ticket is in flight or in the ledger.

5. **Start the takeable Tickets**, as many as [Three in flight](#three-in-flight) allows. Take them in the order of `takeable`; a Probe Ticket, told by its label `probe` and never by its body ([Probe issues](flight.md#probe-issues)), waits while another Probe Ticket is in flight. Carry each one as [An issue in flight](flight.md) says, with: the Ticket and its `repository`; its Spec, `<spec>`; its base, `master` (the Template's `main`), or `next` for a Ticket labelled `next`; Probe Tickets taken, or left out when the prompt of the run asked for no Probe Tickets; the check lock's absolute path; and the skill, `ship-spec`. Done when no more may be in flight, or every takeable Ticket is in flight or in the ledger.
6. **Hear how each Ticket ends**, as "An issue in flight" hands it back:
   - **Merged:** put it in the ledger, and go to step 3: the Tickets its merge unblocked start from the new default branch.
   - **Stopped:** put the stop in the ledger, with its reason.
   - **An Open decision:** stop the Ticket with its options as the question of its "Stopping" comment ([Stopping](flight.md#stopping)), and put the stop in the ledger.
   - **Left out**, a Probe Ticket of a run asked for no Probe Tickets: put it in the ledger once, as left out, and carry on with the others. **Taken** meanwhile by a second login: skip it.

   Done when each Ticket in flight has ended and is in the ledger.

7. **Loop.** After a stop, start no new Ticket: every other Ticket in flight runs to its own end (merged or stopped), then go to step 8. Otherwise, after each merge, step 3 again. When the Frontier's `takeable` is empty, nothing is in flight, and Tickets remain open: those of `heldByOthers`, named with their `assignees` in the ledger, are the run's stop. A `takeable` that holds only Probe Tickets left out counts as empty: they are no stop, and the run ends with them in its end comment. Done when nothing is in flight and the Frontier holds nothing this run will start.
8. **Close, or leave the close.** Read the Spec's open sub-issues, with their labels. In a run asked for no Probe Tickets, put in the ledger as left out each open one labelled `probe` that the run did not work and no other login holds, a blocked one that was never takeable included.
   - **No Ticket open:** run `pnpm spec:check <spec> --json`. It prints one JSON object: the `spec`, whether it is `delivered`, the `counts` of `items`, `rows` and `tickets`, and the `gaps`, each with its `kind`, its fields and the `sentence` the text form prints for it. On green (`delivered` true, exit 0), close the Spec with the end comment, as the Claim section's "Closing a Spec" does: `gh issue close <spec> --comment "$(cat <file>)"`. On red (`delivered` false, exit 1), leave the Spec open and post the end comment (`gh issue comment <spec> --body-file <file>`) with each gap's `sentence`, word for word. Each `sentence` ends with its gap's remedy, after `Remedy:`, and is that remedy's one source: relay each remedy as its `sentence` writes it (only a gap of the Coverage table names `/split-spec`), as the work of whoever fills the gap. With no JSON object on stdout, the check could not run or read the state (stderr says why, and `pnpm` exits 1 for it too): leave the Spec open and post the end comment with that reason.
   - **Any Ticket open** (held by another login, stopped, a Probe Ticket left out, or not started after a stop): post the end comment on the Spec and leave it open; whoever merges the last Ticket closes it ([Closing a Spec](https://github.com/phmilk/reforged-ts/blob/master/docs/agents/issue-tracker.md#claim)).

   Then remove every worktree of the run that is left ([Removing a worktree](flight.md#removing-a-worktree)), and the check lock when it is stale. Done when the end comment is on the Spec and printed in the chat, word for word.

Run again after a stop, `/ship-spec <spec>` resumes from GitHub's state (step 4).

## The end comment

Written to a file, posted on the Spec as step 8 says, and printed in the chat, from the ledger:

```markdown
## ship-spec

### Merged

- #<pr>: #<ticket> <title>

### Left open

- #<ticket> <title>: @<assignee>, or no assignee

### Probe Tickets left out

- #<ticket> <title>: blocks #<ticket>, #<ticket>, or nothing

### Stops

- #<ticket>: <the reason>, <where its branch and pull request stand>

### Coverage

<`pnpm spec:check <spec> --json` green, and the Spec closed; or red, with each gap's `sentence`, one per line, its remedy included; or unreadable, with its stderr; or not run, with the Tickets still open>
```

Each section says "None." when empty. A Template Ticket or pull request is written in full, `phmilk/reforged-ts-template#<n>`, since a bare `#<n>` on the Spec links into the library.

"Probe Tickets left out" lists every Probe Ticket the run left out, the never takeable ones among them (step 8), each with the open Tickets it blocks, read from its `dependencies/blocking` and followed through each open Ticket they name: `gh api repos/<owner>/<repo>/issues/<ticket>/dependencies/blocking --jq '.[].number'`.

## Three in flight

At most three Tickets are in flight, no setting changes it. On the machine this skill was measured on (16 threads), `object-sync.test.ts` alone takes 27 s, and more parallel worktrees starve the tests into timeouts. The CI timeouts of #658 were diagnosed as the Windows runner stalling for the whole machine, not as this repository's load, so the limit stays three.

## Done

The run is done when the Spec was refused with `/split-spec <spec>` named, or every Ticket it started is merged or stopped with its "Stopping" comment, no worktree of the run is left, and the end comment is on the Spec and in the chat: with the Spec closed on a green `pnpm spec:check <spec> --json`, or left open with its reason.
