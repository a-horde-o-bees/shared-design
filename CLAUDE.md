# Working in this repository

This repository records the architecture decisions shared by every A Horde O Bees app. Read `README.md` first.

- Write only the current or target state, as a guide for the apps to shape themselves to. No history and no wording
  that refers to an earlier state ("was moved", "no longer", "until 2026-12-15", "already had"); this is not a log.
  Comparing a choice with the alternatives considered is fine. Git history keeps how things used to be.
- Each decision states its **Choice**, **Why**, **Would change if** and **Apps**. Keep that shape.
- Record only what was decided or what an app's repository shows. Anything unsettled goes in `open-questions.md`.
- When a decision changes, update its **Apps** line and name, in the commit message, every app that now needs a
  change. An app that has not caught up is listed as not yet following it.
- Keep detail (how a workflow runs, which file does what) in the app repositories and link to it from here.
