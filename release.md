# Release

## Whatever is on `main` is what people should have

- **Choice:** Work happens on a branch. A push to `main` is the release: each part of the repository has its own
  route out (the site, the Play listing, the Android package) and the push starts whichever routes its files belong
  to. There is no separate release step.
- **Why:** One rule, no state outside the repository, and nothing waits on a person remembering a step.
- **Would change if:** not recorded.
- **Apps:** Time Alive, Hourglass Timer, Vector Tracer, the developer site. Two-Worker apps release production from
  `main` the same way and test from `dev` (see [`hosting.md`](hosting.md)).

Consequences for anyone working on an app:

- **Never push to an app's `main` without the owner's go-ahead: it deploys.**
- A change to the Android package goes to `main` with its version already raised, in the same push (see
  [`android.md`](android.md)).

## Tests gate a release twice

- **Choice:** GitHub Actions runs the tests on every push to every branch, so a failure shows on the working branch.
  The Cloudflare build command runs the tests again before building (for example
  `npm ci && npm test && npm run build`), so a failing `main` is never published.
- **Why:** The first gate catches mistakes before merging; the second makes sure nothing broken deploys even if it
  is merged.
- **Would change if:** not recorded.
- **Apps:** Vector Tracer (Actions run the Node tests, the build and the browser tests on every push; Cloudflare
  runs `npm ci && npm test && npm run build`). mind-meld (its build triggers run typecheck, tests and build before
  deploying). **Not yet:** Time Alive and Hourglass Timer have no test suite; their `checks.yml` runs on pushes that
  touch the app or the Android package and checks only that the About version matches the package and that the
  Android project matches its sources, and Cloudflare deploys with `npx wrangler deploy`. The developer site has
  no tests.

## Checking before and after a merge

- **Before a merge:** the app is tried in a browser (and, for one-Worker apps, on its branch preview); Android native
  code is tested in a simulated Android (Robolectric). What was checked which way is said, and a real phone is the
  last check.
- **After a merge:** the live site is checked for the change, and the workflows for a green finish.
- **Apps:** Time Alive, Hourglass Timer (as written in their READMEs); the others follow the same idea.
