# Repository

## A repository's design is documented in three places

`CLAUDE.md`, `DESIGN.md` and `README.md` each have one job.

- **`CLAUDE.md` holds a `## Design` section**: the rules specific to this repository and the workflows every agent
  must follow without skipping. It is the only place those are written.
- **`DESIGN.md` is composed, never written.** It is the repository's own `## Design` section followed by the
  shared-design elements the repository has adopted, each copied whole under its own heading; where a section offers
  alternative paths, only the path chosen is copied. It says nothing of its own. A reader sees everything that shapes the
  repository in one place without piecing it together from elsewhere. Its first lines name what it was composed
  from:

  ```markdown
  # Design

  Composed from this repository's `CLAUDE.md` (## Design) and `a-horde-o-bees/shared-design` at commit `<sha>`.
  Edit those, not this file.
  ```

  It is recomposed in the same change as any edit to `## Design` or any adoption, and whenever the repository is
  reviewed against a newer shared-design.
- **`README.md` informs a reader** about the thing itself: what it is, how to use it, how to run and change it. It
  links to `DESIGN.md` for why it is built the way it is, rather than repeating it.

## A repository reviews its own alignment with shared-design

Changes to shared-design are never pushed into a repository. When a session works on a repository's design, it
compares shared-design now with the commit named at the top of `DESIGN.md`, decides with the owner which changes to
adopt, makes the repository match, and recomposes `DESIGN.md`. Where adopting a change would be wrong for the
repository, that is a refinement for shared-design, raised with the owner.
