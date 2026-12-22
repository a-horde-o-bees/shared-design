# Working in this repository

## Design

This repository is how A Horde O Bees builds things: design rules, settings and recipes, each written as an element
that any repository can adopt. A repository takes the elements that fit it and records them in its own `CLAUDE.md`.

This repository has no code: it holds only documents, so its changes land as *No code* under *Landing work* says.

### Files

- **A file covers one subject**, such as hosting or privacy, and is named for it in lowercase: `hosting.md`.
- **It opens with `# <Subject>`**, followed by its sections.
- **A file can be applied as a whole.** Where every section in it is applied the same way, a sentence saying what the
  file covers and an `**Applying:**` paragraph sit under the title and hold for every section.
- **A repository adopts a whole file or single sections of one.**
- **`README.md` lists every file and its sections.** A change that adds, renames or removes either updates the list.
- **`open-questions.md` holds no elements.** It holds what is unclear (see *General*).

### Sections

- **A section is one design element**: one rule about one subject.
- **Its heading is a label** naming the subject in a few words, never the rule itself.
- **Its first sentence states the rule.** The reasoning where it is not obvious, the exact configuration where one is
  needed, and the pitfalls follow.
- **It says how it is applied.** Where adopting it takes more than listing its heading, a paragraph starting
  `**Applying:**` comes directly after the rule. It says what to do (text to copy into the repository's `CLAUDE.md`
  and under which heading, or a setting or file to put in place) and who does it: the session or the owner. A section
  without one is adopted by listing its heading.
- **It stands alone.** It holds everything needed to follow it, and refers to another section only by its heading, in
  italics.
- **It can have subsections**, nested at whatever depth reads best.
- **Alternatives are subsections.** Where there is more than one right way, each is a subsection and the parent says
  how to choose. Each alternative says when it fits and is complete on its own, since a repository takes only one and
  copies it without its siblings.

### General

- **Nothing names the repositories or apps that use shared-design.**
- **Current or target state only.** No history and no wording that refers to an earlier state; git keeps that.
  Comparing a rule with its alternatives is fine.
- **Anything unclear goes in `open-questions.md`**, never into an element. So does a difference between repositories
  whose reason is not known yet.

## Shared design

Adopted from `a-horde-o-bees/shared-design` at commit `19e220a314ce15ee7f8e53ff17f954ecfd8d54b6`, the last alignment
review. Edit there, not here.

### Adopted

- `universal.md`
- `release.md`: *Landing work*

### Universal rules

#### Uncertainty

Uncertainty is asked about, never built on. What can be checked is checked. What only the owner can decide is asked,
before anything is built on it. An assumption that must be made because it is not possible to pause and ask the owner
is identified for the owner's review.

### Landing work

#### No code

For a repository whose merges change only documents. Nothing is built or deployed, so there is no check to wait for.

1. Work happens on a branch, which the session pushes freely.
2. As soon as there is something to review, the session brings the branch up to `main` and opens a pull request into
   `main`, without being asked. Its title and description say what the whole diff does, and a push that changes that
   rewrites both.
3. The session never merges the pull request itself and never turns on auto-merge. It says the pull request can merge
   and asks the owner: "Merge to `main`?"
4. The owner confirms, or asks for more changes, which are pushed to the same pull request.
5. Once the owner confirms, the session brings the branch up to `main` if `main` has moved, reads the title and
   description against the final diff and squash-merges.
