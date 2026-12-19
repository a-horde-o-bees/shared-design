# Hosting

## The Worker

An app is a Cloudflare Worker serving static assets.

**Applying:** the session writes `wrangler.toml`.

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

## Workers Builds

Workers Builds deploys from the GitHub repository, and no one deploys by hand.

**Applying:** the owner connects the repository in the Cloudflare dashboard: Workers & Pages → Create application →
GitHub, choose the repository, give the Worker the `name` in `wrangler.toml`, keep the production branch and the
deploy command, then Save and Deploy.

The build command runs the tests before building (see *Tests before a release*).

Cloudflare's GitHub app must be able to see the repository (GitHub → Settings → Applications → Cloudflare Workers
and Pages → Configure → Repository access). A public repository imports and builds once without it but is never told
about later pushes: the sign is a Worker whose only build is the first one.

## One Worker or two

An app has one Worker until it keeps data per user on a server, and two from then on.

**Applying:** the repository takes the one subsection that fits.

With one Worker there is one version of the code; the second Worker is what gives an app a dev and a prod version.

### One Worker

For an app with no server-side data per user.

**Applying:** the session adds `preview_urls` and the `[previews]` block to `wrangler.toml`; the owner turns Previews
on in Workers Builds.

The Worker is named after the app. `main` deploys it, and every other branch gets its own Preview on the same Worker,
at a stable `<branch>-<worker>.<subdomain>.workers.dev` that follows the branch's latest push, which the owner tries
before confirming the merge. A preview cannot spoil anyone's data, because there is none on a server, so a second
Worker would add nothing.

Previews need three things. In `wrangler.toml`, `preview_urls = true` (see *How a Worker is reached*) and a
`[previews]` block, which `npx wrangler preview` refuses to run without, even when it is empty:

```toml
[previews]
```

And in Workers Builds, Previews turned on (Settings → Builds), with the same build command as `main` and the deploy
command `npx wrangler preview`. `preview_urls` takes effect when `main` deploys, so a Preview built before that has no
URL. Cloudflare posts each branch's Preview URL on its pull request. Without Previews, only `main` is ever built.

### Two Workers

For an app with server-side data per user.

**Applying:** the session writes both environments into `wrangler.toml`; the owner connects each Worker to its branch
in Workers Builds, with Preview builds off.

`<app>-dev` is deployed from a `dev` branch and `<app>-prod` from `main`, each with its own database and its own
address (`dev.<appname>.ahordeobees.com` and `<appname>.ahordeobees.com`), so testing never touches real users'
data. Every wrangler command names `--env dev` or `--env prod`. Preview builds are off, since the preview command
names no environment; branches get CI only. Each build runs typecheck, tests and build, applies database migrations,
then deploys its environment.

## Preview variables

Previews never publish asset links.

**Applying:** where an app has both Previews and a Play package, the session adds the block to `wrangler.toml`.

Previews read `[previews.vars]`, not `[vars]`. It is left empty, so a preview at another address is never tied to
the Play app:

```toml
[previews.vars]
ANDROID_PACKAGE = ""
ANDROID_FINGERPRINTS = ""
```

## Offline

An app opens offline and shows a deploy on the next launch.

**Applying:** the session writes the service worker.

A service worker saves the app on install. Opening the app
asks the network first and waits up to three seconds before answering from the saved copy, so a deploy shows on the
very next launch; everything else is answered from the saved copy and refreshed in the background. Answering the app
from the saved copy first would open faster but show a deploy only on the second launch. Only `./` is saved for the
app itself, never `./index.html`, which Cloudflare redirects, and a redirected response cannot answer a page
navigation.
