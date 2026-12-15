# Open questions

What is unclear, and differences between repositories whose reason is not known yet. Each answer becomes an element
or a path within one.

1. **Does a one-Worker repository's pull request merge into `main` by itself?** *Work lands by pull request* turns on
   auto-merge, and `main` is what people use, so a green check deploys with no further word from the owner. Is the
   branch preview enough review, or does the owner approve before auto-merge is turned on?
2. **Is there a shared agent workflow?** One repository runs every change through clarify, plan, instruct, build,
   review and land, with testing rules (each settled answer becomes a test; every bug fix lands with a test that
   failed before it). Which of that is general, and which is specific to that repository?
