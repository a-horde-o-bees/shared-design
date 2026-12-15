# Open questions

What is unclear, and differences between repositories whose reason is not known yet. Each answer becomes an element
or a variant of one.

1. **Does an app with no build step need tests gating its deploy?** *Tests gate a release twice* assumes a test suite
   and a build command; a static app may have neither. Add one, or give such apps a variant that relies on CI's file
   checks and a check in the browser before merging?
2. **Does an app with public users keep its old address when it changes address?** Keeping it in `routes` keeps
   installed packages working; for how long? Or is it dropped like any other address?
3. **Which package id prefix do new apps use?** `io.github.ahordeobees.<appname>`, or `com.ahordeobees.<appname>`
   now that the domain exists? Published ids cannot change.
4. **How does work land on `main`?** Some repositories push to `main` with the owner's go-ahead; one lands pull
   requests on a `dev` branch by squash and auto-merge, and merges `dev` into `main` only at the owner's word. Is that
   a variant of *One Worker or two* (it follows from having a `dev` Worker), or should every repository use pull
   requests?
5. **Is there a shared agent workflow?** One repository runs every change through clarify, plan, instruct, build,
   review and land, with testing rules (each settled answer becomes a test; every bug fix lands with a test that
   failed before it). Which of that is general, and which is specific to that repository?
