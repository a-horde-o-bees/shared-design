# shared-decisions

The architecture A Horde O Bees has chosen for its apps, written once and shared by all of them.

A decision is usually found while working on one app and then matters for the others. This repository is where it
is written down, so every app (and every Claude session working on one) can learn of it.

## The decision areas

| File | What it decides |
|---|---|
| [`platforms.md`](platforms.md) | Where every app is offered: the web and Google Play |
| [`hosting.md`](hosting.md) | Cloudflare Workers, and the one-Worker or two-Worker model |
| [`domains.md`](domains.md) | App addresses on ahordeobees.com, workers.dev or a Custom Domain, changing an address |
| [`release.md`](release.md) | `main` is the release; branches, previews and the test gates |
| [`android.md`](android.md) | The Play package around the web app, signing, versions, Play tracks |
| [`privacy.md`](privacy.md) | No requests to other sites, data stays on the device, fonts hosted with the app |
| [`brand.md`](brand.md) | The brand, the developer site and the store text it copies |
| [`licensing.md`](licensing.md) | MIT for every public repository, and notices for what they bundle |
| [`shared-code.md`](shared-code.md) | Code one app copies from another |
| [`open-questions.md`](open-questions.md) | Things not decided yet, for the owner |

## The apps

| App | Repository | Address | Hosting model | Android |
|---|---|---|---|---|
| Time Alive | `a-horde-o-bees/time-alive` | timealive.ahordeobees.com | One Worker | On Play (testing) |
| Hourglass Timer | `a-horde-o-bees/hourglass-timer` | hourglasstimer.ahordeobees.com | One Worker | Packaged |
| Vector Tracer | `a-horde-o-bees/vector-tracer` | vectortracer.ahordeobees.com | One Worker | Not packaged yet |
| mind-meld | `a-horde-o-bees/mind-meld` | mindmeld.ahordeobees.com | Two Workers (dev, prod) | Packaged (TWA) |
| imminent-peril | `a-horde-o-bees/imminent-peril` | not recorded here | Two Workers (dev, prod) | not recorded here |
| Developer site | `a-horde-o-bees/ahordeobees.com` | ahordeobees.com | One Worker | Not an app |

mind-meld's and imminent-peril's rows come from what Cloudflare shows; their repositories have not been read for
this repository.

## How each decision is written

Every decision has the same four parts:

- **Choice:** what was decided.
- **Why:** the reason.
- **Would change if:** the conditions that would reopen it.
- **Apps:** which apps follow it, and any that do not yet.

## How to use it

- **Before an architectural choice in any app**, read the file for that area. If the app is about to do something
  different, either follow the decision or change the decision here first.
- **When a decision changes or a new consideration appears**, edit the file here in the same piece of work, update
  its **Apps** line, and list in the commit message which apps now need a change. An app that has not caught up yet
  is listed as such under **Apps**, not left out.
- **Write the current or target state only.** These files are a guide for the apps to shape themselves to, not a
  log: no history, no dates of when something changed, no wording such as "was moved", "no longer" or "until".
  Comparing a choice with the alternatives considered is welcome; how things used to be is in git history.
- **Record only what was decided or what the repositories show.** Anything unsettled goes in
  [`open-questions.md`](open-questions.md).
- The app repositories keep the detail (how a workflow runs, which file does what). This repository keeps the
  decision and points to the detail.
