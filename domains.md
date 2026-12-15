# Domains

- **An app's address is `<appname>.ahordeobees.com`, its name run together with no dashes.** It matches the developer
  site, ahordeobees.com, and is easier to say and type. A two-Worker app's test copy is at
  `dev.<appname>.ahordeobees.com`.
- **An app has one address.** One address means one place for saved settings, one asset-links file and one link to
  share.
- **An app is reached through a Custom Domain named in `wrangler.toml`.**

  ```toml
  routes = [{ pattern = "<appname>.ahordeobees.com", custom_domain = true }]
  workers_dev = false
  preview_urls = true
  ```

  Cloudflare makes the DNS record and certificate on deploy, so the address lives in the repository with the rest of
  the configuration and nothing is set up by hand in DNS. The Custom Domain connects to the Worker directly, so the
  workers.dev address is turned off. Branch previews live on workers.dev, and Wrangler turns them off with
  `workers_dev` unless `preview_urls = true`. `routes` is the whole list: a deploy removes any Custom Domain not named
  there.
- **The workers.dev address is only for a Worker not offered to people.** An experiment or a tool only the developer
  uses sets `workers_dev = true` and no `routes`. An app does not: that address carries the account's dashes, is not
  the brand, and cannot change without changing every installed Android package.
- **Changing an app's address needs a new Android package in the same push.** An installed package is tied to the
  address it was built for, through its host and its asset links, and the new address must serve the asset-links file
  before the package reaches phones. An address dropped from `routes` stops answering on the next deploy, so packages
  that open it stop loading until updated. Data saved in the browser belongs to one address and does not follow.
