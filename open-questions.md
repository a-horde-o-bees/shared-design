# Open questions

What is unclear, and differences between repositories whose reason is not known yet. Each answer becomes an element
or a path within one.

1. **Is there a shared agent workflow?** One repository runs every change through clarify, plan, instruct, build,
   review and land, with testing rules (each settled answer becomes a test; every bug fix lands with a test that
   failed before it). Which of that is general, and which is specific to that repository?
2. **What protects `main` in a private repository?** GitHub offers rulesets on private repositories only on a paid
   plan, so *GitHub settings* cannot be applied to one as written.
3. **Which rules hold for a code repository that is not a web app?** *Every code repository has a build step and
   tests* names `npm run build` and `npm test`, and most elements speak of "an app" on a Worker. A tool that people
   install, or a site with no build, is a code repository those do not fit as written.
4. **Does every code repository have a build step?** *Every code repository has a build step and tests* says so;
   *Code one repository needs from another is copied in, and copies stay in step* says a static app has none.
5. **One required check, or several?** *Tests gate a release twice* says CI is one job whose name is the required
   status check. Some repositories require two or three checks, and one requires a check and names none.
6. **Is the check after a merge part of landing work?** *A change is checked before and after it is merged* says the
   live result is checked once merged. The steps under *Landing work* stop at the merge, and only they are copied into
   a repository's `CLAUDE.md`.
7. **How does a session read the GitHub settings at session start?** *GitHub settings* says it does and says where
   they differ, and names no way of doing it.
8. **Which sections need an *Applying* paragraph, and who applies each?** Only `universal.md`, *Landing work* and
   *GitHub settings* have one. Candidates: the `wrangler.toml` and Workers Builds setup, Previews, the address and
   dev-site rules, the Play pipeline, the licence file, the privacy policy, the build and test commands.
9. **When are the remaining files rewritten with label headings?** Only `ui.md`, `universal.md`, `repository.md` and
   *Landing work* follow *A design element is a section*; elsewhere the heading still states the rule, and one
   section has a heading and no text.
