# Working in this repository

## Design

- **A `##` section holds one design element.** Its heading names what it settles, and under it sits everything
  the element needs and nothing else: the reasoning where it is not obvious, the exact configuration where one is
  needed, and the pitfalls. A section stands alone, because repositories copy sections whole into their `DESIGN.md`;
  it refers to another element only by its heading.
- **Alternative paths to the same thing share one section.** Where there is more than one right way, each path is a
  `###` under the common section, saying when it fits, so a reader sees they are choices and a repository adopts the
  one that fits it. A difference between repositories whose reason is not known yet goes in `open-questions.md` until
  it is.
- **Lean and DRY.** Each fact is written once, in the element it belongs to, in as few words as carry it.
- **Never point outward.** No element names a repository, an app or a file that lives only in one, and none lists who
  follows it. What repositories do informs what is written here; it is not recorded here.
- **Current or target state only.** No history and no wording that refers to an earlier state; git keeps that.
  Comparing a rule with its alternatives is fine.
- **Anything unclear goes in `open-questions.md`**, never into an element.
- **This repository has no code.** Changes land as *Work lands by pull request, checked against the latest base*
  says for one: by pull request, merged once the owner confirms.
