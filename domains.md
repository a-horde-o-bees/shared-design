# Domains

## An app's address

An app has one address: `<appname>.ahordeobees.com`.

Its name run together with no dashes, matching ahordeobees.com, and easier to say and type. One address means one
place for saved settings, one asset-links file and one link to share. A two-Worker app's test copy is at
`dev.<appname>.ahordeobees.com`.

## How a Worker is reached

A Worker is reached at a Custom Domain or at its workers.dev address, never both.

**Applying:** the session writes the one subsection that fits into `wrangler.toml`.

### A Custom Domain

For an app. Its Custom Domain is named in `wrangler.toml`:

```toml
routes = [{ pattern = "<appname>.ahordeobees.com", custom_domain = true }]
workers_dev = false
preview_urls = true
```

Cloudflare makes the DNS record and certificate on deploy, so nothing is set up by hand in DNS. The Custom Domain
connects to the Worker directly, so the workers.dev address is off. Previews live on workers.dev, and Wrangler turns
them off with `workers_dev` unless `preview_urls = true`. `routes` is the whole list: a deploy removes any Custom
Domain not named there.

### workers.dev

For a Worker not offered to people. An experiment or a tool only the developer uses sets `workers_dev = true` and no
`routes`, and is reached at `<worker>.a-horde-o-bees.workers.dev` with nothing to set up. An app never uses it: the
address carries the account's dashes, is not the brand, and cannot change without changing every installed Android
package.

## Dev sites and search engines

Dev sites are kept out of search engines.

**Applying:** the repository takes the one subsection that fits who may open the dev site.

A dev site is an address for testing rather than for people: a two-Worker app's `dev.<appname>.ahordeobees.com`
and its dev Worker's workers.dev address, and a Worker not offered to people. Its pages compete with the app's in
search results and can be found by people who were never meant to use them.

### `X-Robots-Tag: noindex`

For a dev site anyone with the link may open.

**Applying:** the session adds the `_headers` file, or sets the header in the Worker script.

Cloudflare adds the header by itself to workers.dev Preview URLs, so branch Previews need nothing. It adds it nowhere
else: not to a Worker's own workers.dev address and not to a Custom Domain. A `_headers` file in the assets directory
adds it to static files. It is not served itself, and it does not apply to responses from a Worker script, which sets
the header itself.

When every address the Worker answers on is a dev site:

```txt
/*
  X-Robots-Tag: noindex
```

When one build serves both the dev and the prod Worker, the rule names each dev host, so prod stays indexed. A host
added to the dev Worker is added here too:

```txt
https://dev.<appname>.ahordeobees.com/*
  X-Robots-Tag: noindex

https://<app>-dev.a-horde-o-bees.workers.dev/*
  X-Robots-Tag: noindex
```

### Cloudflare Access

For a dev site only the owner may open.

**Applying:** the owner sets it up in the Cloudflare dashboard.

Access keeps both people and crawlers out, and anything that opens the site without
signing in, such as a session checking a deploy, is refused too.

## Earlier addresses

An app reaches people only at its own address.

Before an app has its `<appname>.ahordeobees.com` address it has no users, and anything saved at an earlier address
is expendable test data. An address it leaves is dropped, not kept.

## Changing an address

Changing an app's address needs a new Android package in the same push.

An installed package is tied to the address it was built for, through its host and its asset links. The new address
must serve the asset-links file before the package reaches phones. An address dropped from `routes` stops answering
on the next deploy, and packages that open it stop loading until updated. Data saved in the browser belongs to one
address and does not follow.
