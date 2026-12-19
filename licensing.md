# Licensing

## The licence

Every public repository is MIT, under A Horde O Bees.

**Applying:** the session adds `LICENSE`, and lists it in `.assetsignore` where the root is served.

A `LICENSE` at the root, from the first commit:

```
MIT License

Copyright (c) <year> A Horde O Bees
```

followed by the standard MIT text. The code is public so people can read and reuse it, and MIT says plainly that they
may. A repository that serves its root as a site lists `LICENSE` in `.assetsignore`, with every other file that is
not part of the site.

## Bundled code

Bundled code keeps its notices.

**Applying:** the session keeps `THIRD-PARTY.md` and has the build write the notices into the app.

Third-party code is listed with its version and licence in `THIRD-PARTY.md`, and its notice is written into the built
app. Fonts keep their SIL Open Font License beside them (`fonts/OFL.txt`).
