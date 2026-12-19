# Open questions

What is unclear, and differences between repositories whose reason is not known yet. Each answer becomes an element
or a path within one.

1. **Is there a shared agent workflow?** One repository runs every change through clarify, plan, instruct, build,
   review and land, with testing rules (each settled answer becomes a test; every bug fix lands with a test that
   failed before it). Which of that is general, and which is specific to that repository?
2. **What protects `main` in a private repository?** GitHub offers rulesets on private repositories only on a paid
   plan, so *GitHub settings* cannot be applied to one as written.
3. **Which rules hold for a code repository that is not a web app?** *Build and tests* names `npm run build` and
   `npm test`, and most elements speak of "an app" on a Worker. A tool that people install, or a site with no build,
   is a code repository those do not fit as written.
4. **Does every code repository have a build step?** *Build and tests* says so; *Copied code* says a static app has
   none.
5. **One required check, or several?** *Tests before a release* says CI is one job whose name is the required status
   check. Some repositories require two or three checks, and one requires a check and names none.
6. **How does a session read the GitHub settings at session start?** *GitHub settings* says it does and says where
   they differ, and names no way of doing it.
7. **Which package id does an app's asset links name?** *Package ids* says `com.ahordeobees.<appname>`; the example
   under *Asset links* sets `ANDROID_PACKAGE` to `io.github.ahordeobees.<appname>`.
8. **Does the build command run a typecheck?** *Tests before a release* gives `npm ci && npm test && npm run build`;
   *Two Workers* says each build runs typecheck, tests and build, then applies database migrations.
