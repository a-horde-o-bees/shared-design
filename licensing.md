# Licensing

## Every public repository is MIT

- **Choice:** Every public A Horde O Bees repository carries the MIT licence in a `LICENSE` file at its root: the
  apps, the developer site and this repository. A new public repository gets one in its first commit.
- **Why:** The owner's decision of 2026-12-15. The code is public so people can read and reuse it; MIT says plainly
  that they may, and it is the licence Time Alive and Hourglass Timer already had.
- **Would change if:** a repository bundles code whose licence does not allow MIT for the whole, or a repository is
  made private.
- **Apps:** Time Alive, Hourglass Timer, shared-decisions. Vector Tracer and the developer site: a `LICENSE` is on
  the branch `claude/shared-decisions` in each, waiting to be merged. mind-meld and imminent-peril: not checked
  (their repositories were not in the session).

Where a repository's files are served as a website, keep `LICENSE` out of what is published (the developer site
lists it in `.assetsignore`; Time Alive, Hourglass Timer and Vector Tracer serve only `public/` or `dist/`).

## Bundled libraries keep their notices

- **Choice:** Third-party code bundled into an app is listed with its licence (Vector Tracer's `THIRD-PARTY.md`) and
  its licence notice is written into the built page. Fonts carry the SIL Open Font License (`fonts/OFL.txt`).
- **Why:** Their licences require the notice to travel with the code.
- **Would change if:** not recorded.
- **Apps:** Vector Tracer (libraries); Time Alive, Hourglass Timer, the developer site (fonts).
