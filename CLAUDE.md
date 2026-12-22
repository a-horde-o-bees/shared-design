# shared-design

This repository is how A Horde O Bees builds things: design rules, settings and recipes, each written as an element
that any repository can adopt. A repository takes the elements that fit it and records them in its own `CLAUDE.md`.

## Design

### Files

- **A file covers one domain.**
- **Files are merged or split by adoption.** Files that can only be adopted together are merged, and a part that can
  be adopted on its own is split into its own file.

### Sections

- **A section covers one subject, adopted whole.**
- **Sections are merged or split freely.** A part with a different subject is split out, and sections whose adoption
  depends on each other are merged.

### General

- **Nothing names the repositories or apps that use shared-design.**

## Shared design

## Not yet discussed

Everything below is the earlier wording, kept until it is discussed and merged in above or dropped.

### Files

- **A file is named for its domain in lowercase**: `hosting.md`.
- **It opens with `# <Domain>`** and a sentence saying what the file covers.
- **`open-questions.md` holds no elements.** It holds what is unclear (see *General*).

### Sections

- **A section is one design element**: one rule about one subject.
- **Its heading is a label** naming the subject in a few words, never the rule itself.
- **Its first sentence states the rule.** The reasoning, the exact configuration and the pitfalls follow, where there
  are any.
- **It stands alone.** It holds everything needed to follow it, and refers to another section only by its heading, in
  italics.
- **It can have subsections**, for detail or for alternatives. Where there is more than one right way, each is a
  subsection that says when it fits and is complete on its own.

### General

- **Current or target state only.** No history and no wording that refers to an earlier state; git keeps that.
  Comparing a rule with its alternatives is fine.
- **Anything unclear goes in `open-questions.md`**, never into an element. So does a difference between repositories
  whose reason is not known yet.

### Shared design

Adopted from `a-horde-o-bees/shared-design` at commit `19e220a314ce15ee7f8e53ff17f954ecfd8d54b6`, the last alignment
review. Edit there, not here.

#### Adopted

- `universal.md`
- `release.md`: *Landing work*

#### Universal rules

##### Uncertainty

Uncertainty is asked about, never built on. What can be checked is checked. What only the owner can decide is asked,
before anything is built on it. An assumption that must be made because it is not possible to pause and ask the owner
is identified for the owner's review.

#### Landing work

##### No code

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
