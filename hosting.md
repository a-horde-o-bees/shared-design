# Hosting

- **An app is a Cloudflare Worker serving static assets.** Static files are free and unlimited on the free plan. A
  Worker script exists only where something must be computed on the server, such as the asset-links file; an app
  that needs none has no script. Configuration lives in `wrangler.toml`.
- **Workers Builds deploys from the GitHub repository.** No one deploys by hand in the normal course. Cloudflare's
  GitHub app must be able to see the repository, or pushes do not deploy; the sign is a Worker whose only build is
  the first one.
- **Whether an app keeps data per user on a server decides whether it has one Worker or two.**
- **An app with no server-side data per user has one Worker, named after the app.** A push to `main` deploys it, and
  every other branch gets a Preview at `<branch>-<worker>.<subdomain>.workers.dev` to try live before merging. A
  preview cannot spoil anyone's data because there is none on a server, so a second Worker would add nothing.
- **An app with server-side data per user has two Workers, `<app>-dev` and `<app>-prod`.** `<app>-dev` deploys from
  a `dev` branch and `<app>-prod` from `main`. Each has its own database and its own address
  (`dev.<appname>.ahordeobees.com` and `<appname>.ahordeobees.com`), so testing never touches real users' data. The
  build runs typecheck, tests and build, applies database migrations, then deploys with `--env dev` or `--env prod`.
- **An app moves from one Worker to two when it gains server-side data per user.**
- **Previews never publish asset links.** Previews read `[previews.vars]`, not `[vars]`; it is left empty so a
  preview at another address is never tied to the Play app.
