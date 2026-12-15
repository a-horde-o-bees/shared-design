# Privacy

## No requests to other sites

- **Choice:** An app loads everything from its own address and makes no requests to any other site: no analytics, no
  CDNs, no third-party fonts or scripts. Libraries are bundled into the app (Vector Tracer bundles its two with
  esbuild).
- **Why:** Nothing about a user reaches anyone else, and the Data safety form can truthfully say nothing is
  collected or shared.
- **Would change if:** an app needs a service only another site provides; that would also change its privacy
  policy and Play's Data safety answers.
- **Apps:** Time Alive, Hourglass Timer, Vector Tracer, the developer site. mind-meld and imminent-peril: not
  recorded.

## Settings stay in the browser

- **Choice:** One-Worker apps keep settings and user data only in the browser's storage, on the device. Vector
  Tracer works on images entirely in the page; nothing is uploaded.
- **Why:** The same as above, and it is what lets these apps use a single Worker (see [`hosting.md`](hosting.md)).
- **Would change if:** an app needs data on a server, which moves it to two Workers.
- **Apps:** Time Alive, Hourglass Timer, Vector Tracer.

## Fonts are hosted with the app

- **Choice:** Typefaces are served from the app's own address (`public/fonts/`, under the SIL Open Font License).
- **Why:** Loading them from a font service would be a request to another site.
- **Apps:** Time Alive, Hourglass Timer, the developer site. Vector Tracer loads no web fonts.

## A privacy policy at `/privacy`

- **Choice:** Each app on Play serves its privacy policy at `<app address>/privacy`, and the developer site links to
  each one.
- **Apps:** Time Alive, Hourglass Timer. Vector Tracer has none yet (needed before it goes on Play).
