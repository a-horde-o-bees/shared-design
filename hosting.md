# Hosting

## Cloudflare Workers with static assets, deployed by Workers Builds

- **Choice:** Each app is a Cloudflare Worker serving static assets. Workers Builds is connected to the app's GitHub
  repository and deploys it; nobody deploys by hand in the normal course. A Worker script exists only where
  something must be computed (Time Alive and Hourglass Timer use one only to serve
  `/.well-known/assetlinks.json`); Vector Tracer and the developer site have no script at all. Configuration is in
  `wrangler.toml` (`compatibility_date = "2026-09-01"` in all of them).
- **Why:** Static files are free and unlimited on the free plan, the Worker script runs only when needed, and a
  push deploys without anything installed locally.
- **Would change if:** Cloudflare's free terms for static assets change, or an app needs something Workers cannot
  host.
- **Apps:** all.

**Once per app:** Cloudflare's GitHub app must be able to see the repository, or pushes do not deploy. The sign is a
Worker whose only build is the first one (GitHub → Settings → Applications → Cloudflare Workers and Pages →
Configure → Repository access). Time Alive's README has the full first-deploy steps.

## One Worker or two: decided by server-side data per user

The question is: **does the app keep data per user on a server?**

### No server-side per-user data: one Worker

- **Choice:** One Worker, named after the app (`time-alive`, `hourglass-timer`, `vector-tracer`). A push to `main`
  deploys it. Every other branch gets a Preview at `<branch>-<worker>.<subdomain>.workers.dev` to try live before
  merging.
- **Why:** There is nothing on a server for a preview to share with or spoil for the live site, so a preview of a
  branch is a safe and complete test environment and a second Worker would add nothing.
- **Would change if:** the app gains server-side per-user state; it then moves to two Workers (below).
- **Apps:** Time Alive, Hourglass Timer, Vector Tracer, the developer site.

**Previews stay on with `workers_dev = false`.** An app that answers only at its Custom Domain sets
`workers_dev = false` and `preview_urls = true` in `wrangler.toml`; without the second, Wrangler follows
`workers_dev` and turns the previews off. Time Alive and Hourglass Timer do this.

**Previews never publish asset links.** A Worker's `[vars]` are not given to previews; they read
`[previews.vars]`, which Time Alive and Hourglass Timer leave empty on purpose, so a preview at another address is
never tied to the Play app.

### Server-side per-user data: two Workers

- **Choice:** Two Workers: `<app>-dev`, deployed from a `dev` branch, and `<app>-prod`, deployed from `main`. Each
  has its own database and its own custom domain: `dev.<app>.ahordeobees.com` and `<app>.ahordeobees.com`.
  mind-meld's build triggers run typecheck, tests and build, then `wrangler d1 migrations apply` and
  `wrangler deploy --env dev|prod`.
- **Why:** Testing never touches real users' data. A branch preview would share the production database.
- **Would change if:** not recorded.
- **Apps:** mind-meld (D1 with migrations), imminent-peril (has `-dev` and `-prod` Workers; details not recorded).
