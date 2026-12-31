# shared-design

This repository is how A Horde O Bees builds things, written as elements that anything can adopt: rules, settings and
configuration, patterns, workflows, libraries and tools to use, and recipes of steps. An adopter, such as a repository,
the rules on a Claude account or a document collection, takes the elements that fit it and records them where its own
instructions live.

## Design

### Files

- **An element file covers one domain**, such as hosting or privacy. It is named for its domain in lowercase, with
  hyphens between words (`shared-code.md`), and opens with `# <Domain>` and a sentence saying what the file covers.
- **`open-questions.md` holds what is unclear.** Anything not yet decided goes there rather than into an element, and
  so does a difference between repositories whose reason is not known yet. An answered question becomes an element or
  part of one.

### Sections

- **A section covers one subject** within its file's domain. Its heading names that subject in a few words. It opens
  with a sentence saying what the section covers.
- **It holds what is adopted and how to adopt it**, with why it is chosen where that is not obvious and its pitfalls.
  A file or a parent section can say once how all of its subsections are adopted.
- **It can be split into subsections, and those into further subsections**, wherever its contents could be adopted in
  different ways.
- **Each way to adopt something is complete on its own.** Where there is more than one way, each is a subsection beside
  its siblings that says when it fits and holds all of its own content, even what its siblings repeat, so a repository
  takes that one subsection whole.
- **It names what else it uses.** A file kept in this repository, such as a script to copy, is named by its path.
  Another section, such as one it needs adopted first, is named by its heading, in italics.

### Skills

- **Processes are skills in `.claude/skills/`.** A process that acts on shared-design or on an adopter, such as a gap
  analysis, is a skill there, not an element.

### General

- **Files and sections are merged or split freely.** What covers a different domain or subject is split out, and
  what must be adopted together is merged.
- **Nothing names the adopters of shared-design.**
- **Current or target state only.** Nothing records history or refers to an earlier version; git keeps that.
  Comparing one way with another is fine.

## Shared design

Adopted from `a-horde-o-bees/shared-design` at commit `19e220a314ce15ee7f8e53ff17f954ecfd8d54b6`, the last gap
analysis. Edit there, not here.

### Adopted

- `agent-collaboration.md`
- `release.md`: *Landing work*

### Agent collaboration

#### Uncertainty

How an agent handles what it is not sure of. Uncertainty is asked about, never built on. What can be checked is
checked. What only the owner can decide is asked, before anything is built on it. An assumption that must be made
because it is not possible to pause and ask the owner is identified for the owner's review.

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
