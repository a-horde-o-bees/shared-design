# Open questions

What is unclear, and differences between repositories whose reason is not known yet. Each answer becomes an element
or a path within one.

1. **Is there a shared agent workflow?** One repository runs every change through clarify, plan, instruct, build,
   review and land, with testing rules (each settled answer becomes a test; every bug fix lands with a test that
   failed before it). Which of that is general, and which is specific to that repository?
2. **What protects `main` in a private repository?** GitHub offers rulesets on private repositories only on a paid
   plan, so *GitHub settings* cannot be applied to one as written.
