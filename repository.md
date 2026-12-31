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

A repository adopts a section by doing what the section, or the file or section around it, says to do. The session
does it, and asks the owner for anything only the owner can do.

`## Shared design` names the shared-design commit of the last alignment review and lists every adopted section by its
file and heading, adding the heading of the one subsection taken where the section offers several. Text a section says
to copy in goes below the list, in full and unchanged, under the heading the section names. A section with nothing to
copy in is only listed, and read in shared-design when the work touches it.

```markdown
## Shared design

Adopted from `a-horde-o-bees/shared-design` at commit `<sha>`, the last alignment review. Edit there, not here.

### Adopted

- `universal.md`
- `release.md`: *Landing work*, *No code*

### Universal rules

### Landing work
```

## Alignment review

Changes to shared-design are never pushed into a repository. When the owner asks for a review, or a session works on
a repository's design, it compares shared-design now with the commit named in `## Shared design`. For each listed
section it checks whether the heading still exists, what has changed since that commit, and whether the repository
still does what the *Applying* paragraph says. It decides with the owner which changes to adopt, makes the repository
match, and records the new commit. A listed heading that no longer exists is raised with the owner. Where adopting a
change would be wrong for the repository, that is a refinement for shared-design, raised with the owner.
