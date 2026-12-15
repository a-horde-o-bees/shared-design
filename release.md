# Release

- **Whatever is on `main` is what people should have.** Work happens on a branch, and a push to `main` is the whole
  release: each part of a repository has its own route out (the site, the Play listing, the Android package), and the
  push starts whichever routes its files belong to. There is no separate release step.
- **Nothing is pushed to an app's `main` without the owner's go-ahead.** It deploys.
- **Tests gate a release twice.** GitHub Actions runs the tests on every push to every branch, so a failure shows on
  the working branch. The Cloudflare build command runs them again before building (for example
  `npm ci && npm test && npm run build`), so a failing `main` is never published.
- **A change is checked before it is merged and after.** Before: in a browser, on the branch preview, and for native
  Android code in a simulated Android, with a real phone as the last check; what was checked which way is said.
  After: the live site shows the change and the workflows finish green.
