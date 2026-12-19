# Release

## The deploying branch

Whatever is on the deploying branch is what people should have.

Each part of a repository has its own route out (the site, the Play listing, the Android package), and a push to the
branch that deploys starts whichever routes its files belong to; there is no separate release step. With one version
of the code that branch is `main`; with a dev and a prod version, `dev` deploys the test copy and `main` deploys what
people use (see *One Worker or two*).

## Build and tests

Every code repository has one command that runs all its checks, and a build step only where something is generated.

**Applying:** the session adds the command, and the build where there is one. In a web app they are `npm test` and
`npm run build`.

The build turns the sources into what is deployed, writing its output to `dist/`. It is also where values that would
otherwise be kept in step by hand are written in, such as the version shown in the app; a repository with no build
keeps such values in step with a check instead.

## Tests before a release

Tests gate a release twice.

**Applying:** the session adds the CI workflow; the owner enters the build command in Workers Builds and requires the
CI job in the ruleset (see *GitHub settings*).

CI runs the checks, and the build where there is one, on every push to every branch and on every pull request. Its
last job passes only when every other job has, and its name is the one required status check, so adding a job never
changes the ruleset. In a web app the Cloudflare build command runs the same steps as CI again before deploying, so
a failing branch is never published:

```
npm ci && npm test && npm run build
```

A typecheck runs before the tests where the code has types, and the build is left out where there is none.

## Landing work

Whatever is not yet what people use is an open pull request into `main`, and it reaches them when the owner confirms
that pull request. A session opens it without being asked and never merges it itself, so the owner always reviews the
same thing and confirms the same way; the kind of repository decides only where the pull request comes from and what
the owner can try first.

**Applying:** the session copies the one subsection of *No code*, *One version of the code* and *A dev and a prod
version* that fits the repository, in full, into the repository's `CLAUDE.md` under `### Landing work` in
`## Shared design`, and says which kind the repository is in `## Design`. *GitHub settings* says how it is applied.

| Kind of repository | The pull request into `main` comes from | What the owner can try first |
|---|---|---|
| No code | the session's branch | nothing to run; the diff |
| One version of the code | the session's branch | the branch's Preview, where there is one |
| A dev and a prod version | `dev` | the test copy |

Pull requests are squash-merged with their title and description as the commit message. That message stays in the
base's history, so the two describe the pull request as it is merged, not as it was opened.

### No code

For a repository whose merges change only documents. Nothing is built or deployed, so there is no check to wait for.

1. Work happens on a branch, which the session pushes freely.
2. As soon as there is something to review, the session brings the branch up to `main` and opens a pull request into
   `main`, without being asked. Its title and description say what the whole diff does, and a push that changes that
   rewrites both.
3. The session never merges the pull request itself and never turns on auto-merge. It says the pull request can merge
   and asks the owner: "Merge to `main`?"
4. The owner confirms, or asks for more changes, which are pushed to the same pull request.
5. Once the owner confirms, the session brings the branch up to `main` if `main` has moved, reads the title and
   description against the final diff and squash-merges.

### One version of the code

For a repository where merging into `main` is the release to the people using it.

1. Work happens on a branch, which the session pushes freely.
2. As soon as there is something to review, the session brings the branch up to `main`, runs the checks on the final
   diff and opens a pull request into `main`, without being asked. Its title and description say what the whole diff
   does, and a push that changes that rewrites both.
3. A failing check is fixed, never skipped. A branch that `main` has moved past is updated and checked again.
4. The session never merges the pull request itself and never turns on auto-merge. Once the required check has passed
   on a branch that is up to date with `main`, it says the pull request can merge and asks the owner: "Merge to
   `main`?"
5. The owner tries the branch's Preview, where there is one, then confirms or asks for more changes, which are pushed
   to the same pull request.
6. Once the owner confirms, the session reads the title and description against the final diff and squash-merges.

### A dev and a prod version

For a repository where `dev` deploys a test copy and `main` deploys what people use.

1. Work happens on a branch, which the session pushes freely.
2. The session brings the branch up to `dev`, runs the checks on the final diff, opens a pull request into `dev` and
   turns on auto-merge for it as it is opened. It squash-merges itself once the required check has passed. A failing
   check is fixed, never skipped.
3. When a change lands on `dev` and no pull request from `dev` into `main` is open, the session opens one, without
   being asked. It holds everything on `dev` that `main` lacks, one commit per change.
4. The session never merges that pull request itself, and auto-merge is never turned on for a pull request into
   `main`. Each time it grows, the session says what it has gained and asks the owner: "Merge to `main`?"
5. The owner tries the test copy, then confirms or asks for more changes, which land on `dev` the same way. A change
   to hold back is reverted on `dev` first.
6. Once the owner confirms, the session merges it with a merge commit, which releases everything in it. A fix merged
   straight to `main` is merged back into `dev` at once.

### GitHub settings

A repository's GitHub settings match its kind.

**Applying:** the owner sets them in the dashboard, the only place they can be changed. The session reads them through
the GitHub API at session start and says where they differ.

| Where | No code | One version of the code | A dev and a prod version |
|---|---|---|---|
| General → Default branch | `main` | `main` | `dev` |
| General → Pull Requests | squash merging only, with the pull request title and description as the message; "Automatically delete head branches" on | the same | the same, with merge commits also allowed |
| General → Pull Requests, "Allow auto-merge" | off | off | on |
| Rules → Rulesets, on the default branch | restrict deletions, block force pushes, require a pull request with zero approvals | the same, and require the CI check with "Require branches to be up to date before merging" | as one version, without requiring a pull request |
| Rules → Rulesets, on `main` | (the default branch) | (the default branch) | restrict deletions, block force pushes, require a pull request with zero approvals and only merge commits, require the CI check |

Auto-merge needs a required check: with none, GitHub has nothing to wait for and merges at once. Rulesets name their
branch rather than "default branch".

A private repository is the exception: GitHub offers rulesets there only on a paid plan, so it has none and the steps
above are all that protect `main`. If that stops being enough, GitHub Pro adds rulesets to private repositories.

## Several sessions at once

Several sessions work in one repository at once, each on its own branch and pull request.

**Applying:** the session copies this section in full into the repository's `CLAUDE.md`, under
`### Several sessions at once` in `## Shared design`.

That is safe because a pull request merges only once it is up to date with its base. A session whose base has moved
brings its branch up to it, rectifies whatever the other change broke or contradicts, and checks again. What it
cannot rectify itself it raises with the owner.

## Checks around a merge

A change is checked before it is merged and again after.

**Applying:** in a repository with code, the session copies this section in full into the repository's `CLAUDE.md`,
under `### Checks around a merge` in `## Shared design`.

Before: in a browser, on the branch preview where there is one, and native Android code in a simulated Android
(Robolectric), with a real phone as the last check. What was checked which way is said. After: the live site shows
the change and the workflows finish green.
