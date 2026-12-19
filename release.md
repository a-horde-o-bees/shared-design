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

## Work lands by pull request, checked against the latest base

Work happens on a branch. Before opening a pull request, the branch is brought up to the latest base and the checks
run again on the final diff. Pull requests are squash-merged with their title and description as the commit message,
and can merge only once the required check has passed on a branch that is up to date with its base; one that the base
has moved past is updated and checked again. That message stays in the base's history, so the title and description
describe the pull request as it is merged, not as it was opened: a push that changes what the pull request does
rewrites both to match the whole diff, and whoever merges reads them against the final diff first.

### One Worker: into `main`, merged by the owner after trying the Preview

Merging into `main` deploys to the people using the app, so a pull request never merges itself. The owner tries the
branch's Preview (see *One Worker or two*) and merges, or says to.

### Two Workers: into `dev`, merging itself; `dev` into `main` at the owner's word

`dev` deploys only the test copy, so a pull request into it turns on auto-merge as it is opened and merges once
checked. `dev` is merged into `main` with a merge commit only at the owner's word; a fix merged straight to `main` is
merged back into `dev` at once.

### GitHub settings

They exist only in the dashboard, so the repository's README lists them and a check at session start warns when they
differ.

| Where | One Worker | Two Workers |
|---|---|---|
| General → Default branch | `main` | `dev` |
| General → Pull Requests | squash merging with the pull request title and description as the message; "Automatically delete head branches" on | the same |
| General → Pull Requests, "Allow auto-merge" | off | on |
| Rules → Rulesets, on the default branch | restrict deletions, block force pushes, require a pull request with zero approvals, require the CI check with "Require branches to be up to date before merging" | the same, without requiring a pull request |
| Rules → Rulesets, on `main` | (the default branch) | restrict deletions, block force pushes, require a pull request with zero approvals and only merge commits, require the CI check |

Auto-merge needs a required check: with none, GitHub has nothing to wait for and merges at once. Rulesets name their
branch rather than "default branch".

## A change is checked before and after it is merged

Before: in a browser, on the branch preview where there is one, and native Android code in a simulated Android
(Robolectric), with a real phone as the last check. What was checked which way is said. After: the live site shows
the change and the workflows finish green.
