# shared-design

How A Horde O Bees builds things, written once as design elements that any repository can adopt.

Work in a repository shows what belongs here. Nothing here names a repository or reaches into one. A repository
decides with the owner what it is meant to do, adopts the elements that fit, and records them in its own `DESIGN.md`
(see *A repository's design is documented in three places* in [`repository.md`](repository.md)). A change here is
never pushed out: each repository reviews its alignment the next time it works on its design, and either adopts the
change or shows why the element needs refining.

| File | Elements |
|---|---|
| [`universal.md`](universal.md) | What holds in every repository: asking about uncertainty |
| [`repository.md`](repository.md) | How a repository documents its design |
| [`platforms.md`](platforms.md) | Where an app is offered |
| [`hosting.md`](hosting.md) | Cloudflare Workers, one Worker or two, offline |
| [`domains.md`](domains.md) | An app's address, how a Worker is reached, dev sites and search engines, changing an address |
| [`release.md`](release.md) | Build and tests, landing work by pull request and who merges it, checks around a merge |
| [`android.md`](android.md) | The Play package around the web app |
| [`ui.md`](ui.md) | Light and dark, the settings menu, number entry, screen readers |
| [`privacy.md`](privacy.md) | What an app sends and stores |
| [`brand.md`](brand.md) | The brand, the developer site, personal details |
| [`licensing.md`](licensing.md) | Licences and notices |
| [`shared-code.md`](shared-code.md) | Code copied between repositories |
| [`open-questions.md`](open-questions.md) | What is unclear, and differences between repositories not yet explained |
