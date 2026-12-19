# Working in this repository

## Design

- **A design element is a section.** Its heading is a label naming the subject in a few words, never the rule
  itself. The first sentence under it states the rule; the reasoning where it is not obvious, the exact configuration
  where one is needed, and the pitfalls follow.
- **Nest by what fits the information.** Group related sections under a parent at whatever depth reads best; no
  heading level is reserved for a kind of content.
- **A section stands alone.** It holds everything it needs and nothing else, and refers to another section only by
  its heading. A repository copies it whole into its `DESIGN.md`, keeping only the `Option:` it adopts.
- **Alternatives are headed `Option: <name>`.** Where there is more than one right way, the parent holds what every
  option shares and says what is being chosen. Each option holds only what differs and says when it fits, in terms
  that make sense without its siblings, since they are left out of the copy. A difference between repositories whose
  reason is not known yet goes in `open-questions.md` until it is.
- **Lean and DRY.** Each fact is written once, in the element it belongs to, in as few words as carry it.
- **Never point outward.** No element names a repository, an app or a file that lives only in one, and none lists who
  follows it. What repositories do informs what is written here; it is not recorded here.
- **Current or target state only.** No history and no wording that refers to an earlier state; git keeps that.
  Comparing a rule with its alternatives is fine.
- **Anything unclear goes in `open-questions.md`**, never into an element.
- **This repository has no code.** Changes land as *Work lands by pull request, checked against the latest base*
  says for one: by pull request, merged once the owner confirms.
