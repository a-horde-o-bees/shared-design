# Release

## Whatever is on the deploying branch is what people should have

Each part of a repository has its own route out (the site, the Play listing, the Android package), and a push to the
branch that deploys starts whichever routes its files belong to; there is no separate release step. With one Worker
that branch is `main`; with two, `dev` deploys the test copy and `main` deploys what people use (see *One Worker or
two*).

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

## Work lands by pull request, merged automatically once checked against the latest base

Work happens on a branch. Before opening a pull request, the branch is brought up to the latest base and the checks
run again on the final diff. The pull request is squash-merged with auto-merge turned on as it is opened: GitHub
merges it once the required check passes on a branch that is up to date with its base. One that the base has moved
past waits until it is updated and checked again.

A one-Worker repository's pull requests go into `main`. A two-Worker repository's go into `dev`, and `dev` is merged
into `main` with a merge commit only at the owner's word; a fix merged straight to `main` is merged back into `dev`
at once.

These GitHub settings exist only in the dashboard, so the repository's README lists them and a check at session
start warns when they differ:

| Where | Setting |
|---|---|
| General → Default branch | the branch pull requests go into |
| General → Pull Requests | squash merging allowed, with the pull request title and description as the commit message |
| General → Pull Requests | "Allow auto-merge" on; "Automatically delete head branches" on |
| Rules → Rulesets, on that branch | restrict deletions, block force pushes, require the CI check with "Require branches to be up to date before merging" on |
| Rules → Rulesets, on `main` (two Workers) | the same, plus a required pull request with zero approvals and only merge commits allowed |

Auto-merge needs a required check: with none, GitHub has nothing to wait for and merges at once. Rulesets name their
branch rather than "default branch".

## A change is checked before and after it is merged

Before: in a browser, on the branch preview where there is one, and native Android code in a simulated Android
(Robolectric), with a real phone as the last check. What was checked which way is said. After: the live site shows
the change and the workflows finish green.
