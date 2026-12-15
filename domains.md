# Domains

## An app has one address: `<appname>.ahordeobees.com`

Its name run together with no dashes, matching ahordeobees.com, and easier to say and type. One address means one
place for saved settings, one asset-links file and one link to share. A two-Worker app's test copy is at
`dev.<appname>.ahordeobees.com`.

## How a Worker is reached: a Custom Domain or workers.dev

### An app: a Custom Domain named in `wrangler.toml`

```toml
routes = [{ pattern = "<appname>.ahordeobees.com", custom_domain = true }]
workers_dev = false
preview_urls = true
```

Cloudflare makes the DNS record and certificate on deploy, so nothing is set up by hand in DNS. The Custom Domain
connects to the Worker directly, so the workers.dev address is off. Previews live on workers.dev, and Wrangler turns
them off with `workers_dev` unless `preview_urls = true`. `routes` is the whole list: a deploy removes any Custom
Domain not named there.

### A Worker not offered to people: workers.dev

An experiment or a tool only the developer uses sets `workers_dev = true` and no `routes`, and is reached at
`<worker>.a-horde-o-bees.workers.dev` with nothing to set up. An app never uses it: the address carries the
account's dashes, is not the brand, and cannot change without changing every installed Android package.

## An app reaches people only at its own address

Before an app has its `<appname>.ahordeobees.com` address it has no users, and anything saved at an earlier address
is expendable test data. An address it leaves is dropped, not kept.

## Changing an app's address needs a new Android package in the same push

An installed package is tied to the address it was built for, through its host and its asset links. The new address
must serve the asset-links file before the package reaches phones. An address dropped from `routes` stops answering
on the next deploy, and packages that open it stop loading until updated. Data saved in the browser belongs to one
address and does not follow.
