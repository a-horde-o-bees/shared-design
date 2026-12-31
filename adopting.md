# Adopting

How an adopter takes elements from shared-design and records what it took.

## Adopting a section

An adopter adopts a section by doing what the section, or the file or section around it, says to do. The session does
it, and asks the owner for anything only the owner can do.

The adopter keeps a record of what it adopted, where its own instructions live. The record names the shared-design
commit of the last gap analysis and lists every adopted section by its file and heading, adding the heading of the one
subsection taken where the section offers several. Text a section says to copy in goes below the list, in full and
unchanged, under the heading the section names. A section with nothing to copy in is only listed, and read in
shared-design when the work touches it.

### A repository

For an adopter that is a git repository. Its design is written in its `CLAUDE.md`, so every session has it loaded, and
its `README.md` informs a reader. The session lays them out this way.

`CLAUDE.md` holds, in order:

1. **The repository's name** as its title.
2. **A paragraph saying what the repository is for.**
3. **`## Design`**, the repository's own rules: what is specific to it and the workflows every agent must follow. It is
   the only place those are written.
4. **`## Shared design`**, the record of what the repository has adopted:

   ```markdown
   ## Shared design

   Adopted from `a-horde-o-bees/shared-design` at commit `<sha>`, the last gap analysis. Edit there, not here.

   ### Adopted

   - `agent-collaboration.md`
   - `release.md`: *Landing work*, *No code*

   ### Agent collaboration

   ### Landing work
   ```

`README.md` informs a reader about the thing itself: what it is, how to use it, how to run and change it. It links to
`CLAUDE.md` for why it is built the way it is, rather than repeating it.
