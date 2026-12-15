# shared-decisions

How A Horde O Bees builds its apps, written once as general rules that every app follows.

A rule is usually found while working on one app and then holds for all of them. It is written here so every app,
and every Claude session working on one, learns of it. The rules describe what an app should be; an app that falls
short of one is brought up to it in its own repository.

| File | What its rules cover |
|---|---|
| [`platforms.md`](platforms.md) | Where an app is offered |
| [`hosting.md`](hosting.md) | Cloudflare Workers, and one Worker or two |
| [`domains.md`](domains.md) | An app's address and how a Worker is reached |
| [`release.md`](release.md) | Branches, `main` as the release, tests |
| [`android.md`](android.md) | The Play package around the web app |
| [`privacy.md`](privacy.md) | What an app may send and store |
| [`brand.md`](brand.md) | The brand, the developer site, personal details |
| [`licensing.md`](licensing.md) | Licences and notices |
| [`shared-code.md`](shared-code.md) | Code copied between apps |
| [`open-questions.md`](open-questions.md) | What is not settled yet |

## How to use it

- **Before an architectural choice in any app**, read the file for that area and build toward its rules. A choice
  that would break a rule is raised with the owner first.
- **When work on an app shows a rule is wrong or missing**, change it here in the same piece of work, once the owner
  has confirmed it, and name in the commit message the apps that now need a change.
- **Anything not settled** goes in [`open-questions.md`](open-questions.md).
