# Domains

## Apps live at `<appname>.ahordeobees.com`, with no dashes

- **Choice:** An app's address is its name run together, as a subdomain of ahordeobees.com:
  `timealive.ahordeobees.com`, `hourglasstimer.ahordeobees.com`, `vectortracer.ahordeobees.com`,
  `mindmeld.ahordeobees.com`. For two-Worker apps the test copy is `dev.<appname>.ahordeobees.com`. An app has
  this one address and no other.
- **Why:** It matches the developer site, ahordeobees.com, and an address without dashes is easier to say and type.
  One address means one place for saved settings, one asset-links file and one link to share.
- **Would change if:** not recorded.
- **Apps:** all.

## How a Worker is reached

A Worker can be reached in two ways. Every app uses the second.

### Directly, at workers.dev

- **Address:** `<worker>.a-horde-o-bees.workers.dev`, the account's subdomain on Cloudflare.
- **Configuration:** `workers_dev = true` in `wrangler.toml`, and no `routes`. Nothing to set up in DNS.
- **When:** a Worker that is not offered to people: an experiment, or a tool only the developer uses. Not for an
  app: the address carries the account's dashes, is not the brand, and cannot be moved without moving every
  installed Android package with it.

### Through a Custom Domain on ahordeobees.com

- **Address:** `<appname>.ahordeobees.com`.
- **Configuration** in `wrangler.toml`:

  ```toml
  routes = [{ pattern = "<appname>.ahordeobees.com", custom_domain = true }]
  workers_dev = false
  preview_urls = true
  ```

  - Cloudflare makes the DNS record and certificate when the Worker is deployed; nothing is set up by hand in DNS.
  - The Custom Domain connects to the Worker directly. It does not go through the workers.dev address, so that
    address is turned off.
  - Branch previews live on workers.dev (see [`hosting.md`](hosting.md)). Wrangler turns them off along with
    `workers_dev` unless `preview_urls = true` says otherwise.
  - `routes` is the whole list: a deploy removes any Custom Domain on the Worker that is not named there. An address
    is kept by keeping it listed, and dropped by removing it.
- **When:** every app, and the developer site (`ahordeobees.com`).
- **Why:** The address lives in the repository with the rest of the configuration and cannot drift from it.
- **Would change if:** an app needs a route on a hostname Cloudflare does not manage.
- **Apps:** Time Alive, Hourglass Timer. Vector Tracer, mind-meld, imminent-peril and the developer site: the
  `workers_dev` and `preview_urls` settings not checked against this.

## Changing an app's address

What a change of address involves (detail in each app's `packaging/android-twa/README.md`):

- **An installed Android package is tied to the address it was built for**, through its host and its asset links.
  A new address needs a new Android package version, in the same push to `main` that serves the new address, and
  the new address must serve the asset-links file before that package reaches phones.
- **An address dropped from `routes` stops answering on the next deploy.** Installed packages that open it stop
  loading until they are updated from Play.
- **Data saved in the browser belongs to one address.** Settings saved at the old address do not appear at the new
  one.
- Whether an app with public users keeps its old address listed, so installed packages keep working, is in
  [`open-questions.md`](open-questions.md).
