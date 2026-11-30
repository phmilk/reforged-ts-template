# Template Tickets

A Ticket of the Spec in `phmilk/reforged-ts-template`, whose `repository` is `phmilk/reforged-ts-template` in `pnpm spec:frontier <spec> --json`, is worked the way [An issue in flight](flight.md) works a library Ticket, with the differences below. A Template issue outside a Spec takes them too, its stops included, but for its Claim ([Its Claim](#its-claim)): what this file says of a Template Ticket holds for it. Every `gh issue` and `gh pr` call on it carries `-R phmilk/reforged-ts-template`, and every `git` call on its checkout or worktree carries `-C <path>`. Its default branch is `main`.

## The checkout beside the library's

The Template's checkout sits beside the library's clone, in the same parent folder, and is the one this run uses for every Template Ticket. `<clone>` is the library's main clone (not one of its worktrees):

```sh
clone="$(dirname "$(git rev-parse --path-format=absolute --git-common-dir)")"
template="$(dirname "$clone")/reforged-ts-template"
[ -d "$template/.git" ] || gh repo clone phmilk/reforged-ts-template "$template"
git -C "$template" remote get-url origin   # names phmilk/reforged-ts-template
```

The checkout's own branch and files are the Collaborator's: the run never switches, resets or commits in it, and works each Ticket in a worktree of it.

## Its worktree

A Template Ticket's worktree is made from `origin/main`, in a folder beside the checkout, outside both repositories, since the Template's `.gitignore` and lint configuration do not ignore `.claude/worktrees/`:

```sh
git -C "$template" fetch origin main
git -C "$template" worktree add --no-track "$template-worktrees/<ticket>" -b <type>/<ticket>-<slug> origin/main
git -C "$template-worktrees/<ticket>" merge-base --is-ancestor origin/main HEAD
```

`--no-track`, as for a library worktree, keeps the branch from tracking `origin/main`.

When a triage left one branch for the issue in the Template ([An issue in flight](flight.md#steps), step 4, its lookup run in the Template's checkout), the worktree takes that branch instead, merged with `origin/main`:

```sh
git -C "$template" fetch origin main <branch>
git -C "$template" worktree add --no-track "$template-worktrees/<ticket>" -b <branch> origin/<branch>
git -C "$template-worktrees/<ticket>" merge --no-edit origin/main
git -C "$template-worktrees/<ticket>" merge-base --is-ancestor origin/main HEAD
```

A branch `*/<ticket>-*` the Template's checkout already has is taken as "An issue in flight" says for the library's, its commands with `-C "$template"` and the worktree's folder `$template-worktrees/<ticket>`.

It is removed as a library worktree is ([Removing a worktree](flight.md#removing-a-worktree)), through the Template's checkout: every `git` command there takes `-C "$template"`.

## Its Claim

The Spec is claimed only for a Ticket. `gh issue edit` takes the issues of one repository only, so the Ticket and its Spec are claimed by their URLs, in two commands on one line, as the [Claim section](https://github.com/phmilk/reforged-ts/blob/master/docs/agents/issue-tracker.md#claim) says ("A Spec's assignees"):

```sh
gh issue edit https://github.com/phmilk/reforged-ts-template/issues/<ticket> --add-assignee @me && gh issue edit https://github.com/phmilk/reforged-ts/issues/<spec> --add-assignee @me
```

A withdrawal takes the same two commands with `--remove-assignee @me`. A Template issue outside a Spec is claimed alone, `gh issue edit <n> -R phmilk/reforged-ts-template --add-assignee @me`, and withdrawn with `--remove-assignee @me`.

## A library version not yet published

The library releases before the Template consumes a new version: the release publishes to npm, then its dispatch opens the Template's sync pull request ([`docs/release.md`](https://github.com/phmilk/reforged-ts/blob/master/docs/release.md#the-template-dispatch), "The Template dispatch"). A Template Ticket that builds on a library change is blocked by the library Ticket that makes it (native blocked-by edges work across the two repositories). Once that Ticket merges, the Template Ticket is on the Frontier, yet the change may sit on `master` unpublished. Find out, after the Claim and before any worktree, for each library blocker of the Template Ticket:

1. **Its blockers in the library**, closed ones (an open one keeps it off the Frontier):

   ```sh
   gh api repos/phmilk/reforged-ts-template/issues/<ticket>/dependencies/blocked_by \
     --jq '.[] | select(.repository_url | endswith("/phmilk/reforged-ts")) | .number'
   ```

2. **The merged Closing pull requests of each one** (into `master`, or into the Next branch, where GitHub links none), and their merge commits, from the library's clone:

   ```sh
   pnpm closing-pull-requests phmilk/reforged-ts#<blocker> --json
   ```

   It prints one JSON object, `{ issue, pullRequests: [{ repository, number, base, state, draft, mergeCommit }] }`. Keep the pull requests whose `state` is `merged`, with their `mergeCommit`. On a non-zero exit stdout holds no JSON object and stderr says why: stop the run and say so. A blocker closed with none needs no version.

3. **The packages each merge changes**, from the changesets it added, after `git fetch origin master --tags`: `git diff-tree --no-commit-id --name-only --diff-filter=A -r <oid> -- .changeset/` lists them (not those under `.changeset/pre/`), and `git show <oid>:<file>` gives each one's frontmatter, one `"<package>": <bump>` line per package. Keep the packages the Template's `package.json` on `origin/main` depends on, and those the Ticket names (a package the Template takes up for the first time). An empty changeset needs no version.
4. **The first version of each package that carries the merge**, `<package>@<version>`, from the first branch that holds:
   - **Released:** `git tag --contains <oid> --list '<package>@*' | sort -V | head -1` prints a tag; the release workflow tags a package when it publishes it. The version is the tag's.
   - **Not on `master`:** `git merge-base --is-ancestor <oid> origin/master` fails (merged into another branch): unpublished, and the version is the next release of the package after its last tag, named so.
   - **Versioned:** the changeset is gone from `origin/master`'s `.changeset/` (`git cat-file -e origin/master:<file>` fails), consumed by a Version Packages pull request. The version is the package's in the commit that consumed it: `git log origin/master --diff-filter=A --format=%H -1 -- .changeset/pre/<id>.md` (outside pre mode, `--diff-filter=D -- <file>`), then `git show <that commit>:packages/<package>/package.json`.
   - **Pending:** the changeset is still on `origin/master`. The version is the one Changesets plans, read in a throwaway detached worktree of `origin/master` with the clone's own Changesets (installed by `pnpm install` in the clone), which needs no install there:

     ```sh
     status="$(mktemp -d)/master"
     git worktree add --detach "$status" origin/master
     (cd "$status" && node "$clone/node_modules/@changesets/cli/bin.js" status --output status.json)
     ```

     The version is the `newVersion` of the package's entry under `releases` in `$status/status.json`. Remove the worktree afterwards (`git worktree remove --force "$status"`).

5. **Published or not:** `npm view <package>@<version> version` prints the version when npm holds it; an error (`E404`) means it does not.
6. **Brought by an open sync pull request or not**, for each published version the Template's `origin/main` does not install yet: the range its `package.json` gives the package is neither `^<version>` nor `^` of a later version, or names no range at all (a package the Template takes up for the first time). The sync opens one pull request per release, on the branch `sync/<tag>` against `main`, and the maintainer merges it ([`docs/release.md`](https://github.com/phmilk/reforged-ts/blob/master/docs/release.md#the-template-dispatch), "The Template dispatch"). List the open ones:

   ```sh
   gh pr list -R phmilk/reforged-ts-template --state open --base main --json number,headRefName \
     --jq '.[] | select(.headRefName | startswith("sync/")) | "\(.number) \(.headRefName)"'
   ```

   and read the range each one's head gives the package, `<branch>` its `headRefName`:

   ```sh
   gh api "repos/phmilk/reforged-ts-template/contents/package.json?ref=<branch>" -H "Accept: application/vnd.github.raw"
   ```

   One brings the version when that range is `^<version>` or `^` of a later version; `npm view <package> versions --json` lists the package's versions oldest first. The sync of the shared skills (`sync/shared-skills`, [The weekly update](https://github.com/phmilk/reforged-ts/blob/master/docs/agents/development-loop.md#the-weekly-update)) changes no range, so brings none.

   The sync opens its pull request only when its run ends, its install, build and check done, so a release just published may have its run still going and no pull request yet. A run of `sync.yml` on `main` not yet completed counts as a sync pull request that brings every published version, named by its run's link:

   ```sh
   gh run list -R phmilk/reforged-ts-template --workflow sync.yml --branch main --json status,url \
     --jq '.[] | select(.status != "completed") | .url'
   ```

When npm holds every version and no open sync pull request brings one, work the Ticket. A version the Template's `origin/main` does not install yet (a package it takes up for the first time, or a sync that never opened or was closed unmerged) is installed by the implementer as part of the Ticket's work, at the range the sync writes (`pnpm add <package>@^<version>`), and its pull request says so.

Otherwise the Ticket stops before its work, like a Probe Ticket on a machine without the game ([Stopping](flight.md#stopping)), with no worktree and no branch:

- **Unpublished:** when any version is unpublished, its "Stopping" comment names each unpublished `<package>@<version>`, the library pull request it carries in full form (`phmilk/reforged-ts#<pr>`, since a bare `#<pr>` on a Template issue links into the Template), and that it resumes once the maintainer's release publishes it.
- **Brought by an open sync pull request:** when a version is published but brought by an open sync pull request, the Ticket waits for that pull request rather than install the version itself: both would change `package.json` and `pnpm-lock.yaml`, and whichever merges second conflicts (in the run of Spec phmilk/reforged-ts#970, phmilk/reforged-ts-template#167 merged first and left the sync pull request #165 `DIRTY`). Its "Stopping" comment names each sync pull request (`#<pr>`, in the Template, or the link of a sync run still going), the `<package>@<version>` it brings, and that the Ticket resumes once the maintainer merges it (for a run, the pull request it opens).

The versions and the sync pull requests are recomputed at each run, never read back from that comment, since more changesets may land and more releases sync meanwhile.

**Resuming it.** Held by the login with no pull request, a Ticket stopped for a library version needs no human answer: when the run resumes it (step 4 of [`SKILL.md`](SKILL.md) for a Ticket, of [`ship-issues`](../ship-issues/SKILL.md) for an issue outside a Spec), it runs the check above again, and carries it on through [An issue in flight](flight.md) from its step 4, its Claim already made, once npm holds every version and no open sync pull request brings one: the sync pull request it waited for has merged into `main`, or was closed unmerged and the implementer installs the version; otherwise its stop stands, in the ledger with the versions still unpublished and the sync pull requests still open.

An implementer that finds, in its work, that it needs a library change no blocker names stops and reports the change, and the Ticket stops with it as its question: which library Ticket delivers it is a human's call.

## Its implementer and pull request

Its implementer gets the prompt of [`implementer.md`](implementer.md) with the Template's values in its placeholders: its repository, `main`, its worktree's path, the skill's name for the lock's holder, and the absolute paths of the library's skill folder and check lock, since the Template's copy of the shared skills may lag behind the library's. It runs `/ship-branch` from its worktree, so its pull request opens in the Template, against `main`, and merges by auto-merge (squash), as the Template's repository settings allow (phmilk/reforged-ts-template#137). The Template has no `.changeset/` folder, so it carries no changeset.

Its required checks are the Template's own, and a red one is settled as [A red CI](flight.md#a-red-ci) says.
