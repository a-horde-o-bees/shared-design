# shared-design

How A Horde O Bees builds things, written once as design elements that any repository can adopt.

Work in a repository shows what belongs here. Nothing here names a repository or reaches into one. A repository
decides with the owner what it is meant to do, adopts the elements that fit, and records them in its own `CLAUDE.md`
(see *Where a repository's design is written* in [`repository.md`](repository.md)). A change here is never pushed
out: each repository reviews its alignment when the owner asks or the next time it works on its design, and either
adopts the change or shows why the element needs refining.

| File | Elements |
|---|---|
| [`universal.md`](universal.md) | What every repository copies in: uncertainty |
| [`repository.md`](repository.md) | Where a repository's design is written, adopting a section, alignment review |
| [`platforms.md`](platforms.md) | Where an app is offered |
| [`hosting.md`](hosting.md) | The Worker, Workers Builds, one Worker or two, preview variables, offline |
| [`domains.md`](domains.md) | An app's address, how a Worker is reached, dev sites and search engines, earlier addresses, changing an address |
| [`release.md`](release.md) | The deploying branch, build and tests, tests before a release, landing work, several sessions at once, checks around a merge |
| [`android.md`](android.md) | The Play package around the web app |
| [`ui.md`](ui.md) | Light and dark, the settings menu, number entry, screen readers |
| [`privacy.md`](privacy.md) | What an app sends and stores |
| [`brand.md`](brand.md) | The brand, the developer site, taglines, who is named |
| [`licensing.md`](licensing.md) | The licence, bundled code |
| [`shared-code.md`](shared-code.md) | Code copied between repositories |
| [`open-questions.md`](open-questions.md) | What is unclear, and differences between repositories not yet explained |
