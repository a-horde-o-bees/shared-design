# Domains

## Apps live at `<appname>.ahordeobees.com`, with no dashes

- **Choice:** An app's address is its name run together, as a subdomain of ahordeobees.com:
  `timealive.ahordeobees.com`, `hourglasstimer.ahordeobees.com`, `vectortracer.ahordeobees.com`,
  `mindmeld.ahordeobees.com`. For two-Worker apps the test copy is `dev.<appname>.ahordeobees.com`.
- **Why:** It matches how the developer site dropped its dashes (ahordeobees.com, not a-horde-o-bees), and an
  address without dashes is easier to say and type.
- **Would change if:** not recorded.
- **Apps:** all. Time Alive and Hourglass Timer were moved to it on 2026-12-15 (Time Alive 1.6.6, Hourglass Timer
  1.0.7); mind-meld and Vector Tracer had it already.

## Addresses are Custom Domains named in `wrangler.toml`

- **Choice:** `routes = [{ pattern = "<host>", custom_domain = true }]`. Cloudflare makes the DNS record and the
  certificate when the Worker is deployed; nothing is set up by hand in DNS.
- **Why:** The address lives in the repository with the rest of the configuration and cannot drift from it.
- **Would change if:** an app needs a route on a hostname Cloudflare does not manage.
- **Apps:** all.

## Moving an app's address

What the two moves of Time Alive and Hourglass Timer showed (detail in each app's
`packaging/android-twa/README.md`):

- **An installed Android package is tied to the address it was built for.** Moving the web app means a new Android
  package that opens the new address, and old packages keep opening the old one until people update.
- **Keep the old address answering where old packages open it.** Both apps keep their first address,
  `<worker>.a-horde-o-bees.workers.dev`, with `workers_dev = true` in `wrangler.toml` (Wrangler turns it off once
  `routes` are set unless told otherwise), because the oldest packages open it. Both addresses serve the same files
  and the same asset-links file.
- **Data saved in the browser belongs to one address.** Settings saved at an old address do not appear at the new
  one. That is acceptable only while no one depends on it (both moves happened before any public release).
- The intermediate dashed addresses (`time-alive.ahordeobees.com`, `hourglass-timer.ahordeobees.com`) were dropped,
  not kept; the READMEs say packages that open them stop loading until updated from Play. See
  [`open-questions.md`](open-questions.md).
