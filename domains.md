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
- **The old addresses are dropped, not kept.** The owner decided on 2026-12-15 that an app answers only at its
  `<appname>.ahordeobees.com` address. Time Alive and Hourglass Timer dropped both earlier addresses, the dashed
  custom domains and `<worker>.a-horde-o-bees.workers.dev`: `wrangler.toml` names only the new Custom Domain and sets
  `workers_dev = false`. Packages that open an old address (Time Alive up to 1.6.5, Hourglass Timer up to 1.0.6)
  stop loading until they are updated from Play. Acceptable because no app had a public release yet; after a public
  release, a move would need the old address kept or redirected, which is not decided.
- **Data saved in the browser belongs to one address.** Settings saved at an old address do not appear at the new
  one. That is acceptable only while no one depends on it (both moves happened before any public release).
- **Removing a Custom Domain from `routes` removes it from Cloudflare on the next deploy.** Wrangler replaces the
  Worker's set of Custom Domains with the ones listed, so dropping an address needs no step outside the repository,
  and keeping one means keeping it listed.
