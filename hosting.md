# Hosting

## An app is a Cloudflare Worker serving static assets

Static files are free and unlimited on the free plan. A Worker script exists only for what must be computed on the
server, such as the asset-links file; an app that needs none has no `main` and no script. Files that exist are served
without running the script.

```toml
name = "<worker>"
main = "src/worker.js"            # only when a script is needed
compatibility_date = "2026-09-01"

[assets]
directory = "./public"            # or the build output, such as "./dist"
binding = "ASSETS"                # only when the script serves files itself
not_found_handling = "404-page"
```

## Workers Builds deploys from the GitHub repository

No one deploys by hand. In the Cloudflare dashboard: Workers & Pages → Create application → GitHub, choose the
repository, give the Worker the `name` in `wrangler.toml`, keep the production branch and the deploy command, then
Save and Deploy. The build command runs the tests before building (see *Tests gate a release twice*).

Cloudflare's GitHub app must be able to see the repository (GitHub → Settings → Applications → Cloudflare Workers
and Pages → Configure → Repository access). A public repository imports and builds once without it but is never told
about later pushes: the sign is a Worker whose only build is the first one.

## One Worker or two: decided by data kept per user on a server

An app moves from one Worker to two when it gains server-side data per user.

### No server-side data per user: one Worker

Named after the app. A push to `main` deploys it, and every other branch gets a Preview at
`<branch>-<worker>.<subdomain>.workers.dev` to try live before merging. A preview cannot spoil anyone's data,
because there is none on a server, so a second Worker would add nothing.

### Server-side data per user: two Workers

`<app>-dev` deployed from a `dev` branch and `<app>-prod` from `main`, each with its own database and its own
address (`dev.<appname>.ahordeobees.com` and `<appname>.ahordeobees.com`), so testing never touches real users'
data. Every wrangler command names `--env dev` or `--env prod`. Preview builds are off, since the preview command
names no environment; branches get CI only. Each build runs typecheck, tests and build, applies
database migrations, then deploys its environment.

## Previews never publish asset links

Previews read `[previews.vars]`, not `[vars]`. It is left empty, so a preview at another address is never tied to
the Play app:

```toml
[previews.vars]
ANDROID_PACKAGE = ""
ANDROID_FINGERPRINTS = ""
```
