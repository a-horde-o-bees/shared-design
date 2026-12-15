# Working in this repository

## Design

- **Each design element is one `##` section.** Its heading names the element; its first sentence states the rule.
  Under it sits everything the element needs and nothing else: the reasoning where it is not obvious, the exact
  configuration where one is needed, and the pitfalls. A section stands alone, because repositories copy sections
  whole into their `DESIGN.md`; it refers to another element only by its heading.
- **Lean and DRY.** Each fact is written once, in the element it belongs to, in as few words as carry it.
- **Never point outward.** No element names a repository, an app or a file that lives only in one, and none lists who
  follows it. What repositories do informs what is written here; it is not recorded here.
- **Where repositories legitimately differ, the element explains each variant and when it fits**, so a repository can
  choose. A difference whose reason is not known yet goes in `open-questions.md` until it is.
- **Current or target state only.** No history and no wording that refers to an earlier state; git keeps that.
  Comparing a rule with its alternatives is fine.
- **The owner confirms every change to an element** before it is committed. Anything unclear goes in
  `open-questions.md`, never into an element.
