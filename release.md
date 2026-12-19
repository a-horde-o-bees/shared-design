# Release

## Whatever is on the deploying branch is what people should have

Each part of a repository has its own route out (the site, the Play listing, the Android package), and a push to the
branch that deploys starts whichever routes its files belong to; there is no separate release step. With one version
of the code that branch is `main`; with a dev and a prod version, `dev` deploys the test copy and `main` deploys what
people use (see *One Worker or two*).

## Every code repository has a build step and tests

The build turns the sources into what is deployed, so a repository with no build step of its own still has
`npm run build`, writing its output to `dist/`, and `npm test`. The build is also where values that would otherwise be
kept in step by hand are written in, such as the version shown in the app.

## Tests gate a release twice

CI runs the tests and the build on every push to every branch and on every pull request, as one job whose name is the
required status check. The Cloudflare build command runs them again before deploying, so a failing branch is never
published:

```
npm ci && npm test && npm run build
```

## Work lands by pull request, checked against the latest base

Work happens on a branch. Before opening a pull request, the branch is brought up to the latest base and the checks
run again on the final diff. Pull requests are squash-merged with their title and description as the commit message,
and can merge only once the required check, where there is one, has passed on a branch that is up to date with its
base; one that the base has moved past is updated and checked again. That message stays in the base's history, so the
title and description describe the pull request as it is merged, not as it was opened: a push that changes what the
pull request does rewrites both to match the whole diff, and whoever merges reads them against the final diff first.

Whatever is not yet what people use is an open pull request into `main`, and it reaches them when the owner confirms
that pull request. A session pushes to its own branch freely and opens the pull request without being asked, as soon
as there is something to review; it never merges it itself. Once the pull request can merge, the session says so and
asks the owner to confirm, in words that name `main`, such as "Merge to `main`?". The owner confirms, or asks for more
changes, which are pushed to the same pull request. The kind of repository decides only where that pull request comes
from and what the owner can try before confirming.

| Kind of repository | The pull request into `main` comes from | What the owner can try first |
|---|---|---|
| No code | the session's branch | nothing to run; the diff |
| One version of the code | the session's branch | the branch's Preview, where there is one |
| A dev and a prod version | `dev` | the test copy |

### No code: into `main`, confirmed by the owner

Merging changes only documents: nothing is built or deployed, so there is no check to wait for. The documents are
what people and sessions go by, so a pull request never merges itself.

### One version of the code: into `main`, confirmed by the owner

Merging into `main` is the release to the people using it, so a pull request never merges itself. Where the branch
has a Preview (see *One Worker or two*), the owner tries it before confirming.

### A dev and a prod version: into `dev`, merging itself; `dev` into `main` confirmed by the owner

`dev` deploys only the test copy, so a pull request into `dev` turns on auto-merge as it is opened and merges once
checked. Auto-merge is never turned on for a pull request into `main`.

When a change lands on `dev` and no pull request from `dev` into `main` is open, the session opens one. It holds
everything on `dev` that `main` lacks, one commit per change, and the session says what it has gained each time it
grows. It is merged with a merge commit once the owner confirms, which releases everything in it; a change to hold
back is reverted on `dev` first. A fix merged straight to `main` is merged back into `dev` at once.

### GitHub settings

They exist only in the dashboard, so the repository's README lists them and a check at session start warns when they
differ.

| Where | No code | One version of the code | A dev and a prod version |
|---|---|---|---|
| General → Default branch | `main` | `main` | `dev` |
| General → Pull Requests | squash merging with the pull request title and description as the message; "Automatically delete head branches" on | the same | the same |
| General → Pull Requests, "Allow auto-merge" | off | off | on |
| Rules → Rulesets, on the default branch | restrict deletions, block force pushes, require a pull request with zero approvals | the same, and require the CI check with "Require branches to be up to date before merging" | as one version, without requiring a pull request |
| Rules → Rulesets, on `main` | (the default branch) | (the default branch) | restrict deletions, block force pushes, require a pull request with zero approvals and only merge commits, require the CI check |

Auto-merge needs a required check: with none, GitHub has nothing to wait for and merges at once. Rulesets name their
branch rather than "default branch".

## A change is checked before and after it is merged

Before: in a browser, on the branch preview where there is one, and native Android code in a simulated Android
(Robolectric), with a real phone as the last check. What was checked which way is said. After: the live site shows
the change and the workflows finish green.
