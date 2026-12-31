# Repository

How a repository records its own design and what it adopts from shared-design.

## Where a repository's design is written

A repository's design is written in its `CLAUDE.md`, so every session has it loaded, and its `README.md` informs a
reader. The session lays them out this way.

`CLAUDE.md` holds, in order:

1. **The repository's name** as its title.
2. **A paragraph saying what the repository is for.**
3. **`## Design`**, the repository's own rules: what is specific to it and the workflows every agent must follow. It is
   the only place those are written.
4. **`## Shared design`**, what the repository has adopted, as *Adopting a section* says.

`README.md` informs a reader about the thing itself: what it is, how to use it, how to run and change it. It links to
`CLAUDE.md` for why it is built the way it is, rather than repeating it.

## Adopting a section

A section is adopted by doing what its *Applying* paragraph says and listing it under `### Adopted`. That paragraph
says what is copied in, which settings or files are put in place, and whether the session or the owner does it. A
section without one is listed only, and read in shared-design when the work touches it.

```markdown
## Shared design

Adopted from `a-horde-o-bees/shared-design` at commit `<sha>`, the last alignment review. Edit there, not here.

### Adopted

- `universal.md`
- `release.md`: *Landing work*

### Universal rules

### Landing work
```

A section is listed by its file and its top heading, never by a subheading: its *Applying* paragraph says what to
do with what is inside it. Text a section says to copy in is copied in full and unchanged, under the heading it
names.

## Alignment review

Changes to shared-design are never pushed into a repository. When the owner asks for a review, or a session works on
a repository's design, it compares shared-design now with the commit named in `## Shared design`. For each listed
section it checks whether the heading still exists, what has changed since that commit, and whether the repository
still does what the *Applying* paragraph says. It decides with the owner which changes to adopt, makes the repository
match, and records the new commit. A listed heading that no longer exists is raised with the owner. Where adopting a
change would be wrong for the repository, that is a refinement for shared-design, raised with the owner.
