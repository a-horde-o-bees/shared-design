# Shared code

## Copied, not shared as a package

- **Choice:** Code one app needs from another is copied in. Hourglass Timer's drawing code for the sand, the glass,
  the rings and the three shapes is Time Alive's (`public/index.html`). Hourglass Timer's README says: if the
  hourglass changes in Time Alive, it should change in Hourglass Timer. Time Alive's Android widget also keeps a copy
  of the colour table in `public/index.html` (`ClockRenderer.java`).
- **Why:** The apps have no build step to import a shared package.
- **Would change if:** the copies start drifting in ways that matter, or more apps need the same code.
- **Apps:** Time Alive, Hourglass Timer.

When changing copied code, list the other copies in the commit and either change them too or note here that they
differ.
