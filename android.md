# Android

Detail for every point here is in `packaging/android-twa/README.md` of Time Alive, the reference app for this
route; its section "Starting another app from this one" lists what is handled by the files and the
steps done once per app.

## A Trusted Web Activity around the live web app

- **Choice:** The Play package is a TWA built with Bubblewrap: Chrome showing the live site full-screen. The
  generated Android project is committed under `packaging/android-twa/`. Native code is added only for what a web
  page cannot do (home-screen widgets, alarms), kept in `widget/` and copied in by `widget/apply.sh`, because
  `bubblewrap update` deletes `app/`. Minimum Android 7 (`minSdkVersion` 24).
- **Why:** Web changes reach the installed app without a Play upload or review.
- **Would change if:** an app's Android version needs more than native additions to a web app.
- **Apps:** Time Alive, Hourglass Timer, mind-meld. Vector Tracer: not packaged.

Worth knowing before designing anything:

- The installed app shares its storage with Chrome for that address.
- A web change reaches the installed app on its second launch after a deploy (the first shows the saved copy).
- A widget cannot read anything the web app saved.

## Package ids: `io.github.ahordeobees.<appname>`

- **Choice:** Reversed-domain ids on the `a-horde-o-bees.github.io` address GitHub reserves for the account, with the
  dashes removed (`io.github.ahordeobees.timealive`, `io.github.ahordeobees.hourglasstimer`).
- **Why:** Package ids allow no hyphens, and an id is permanent once published.
- **Would change if:** nothing; published ids cannot change. New apps could use another prefix (see
  [`open-questions.md`](open-questions.md)).
- **Apps:** Time Alive, Hourglass Timer.

## Signing and asset links

- **Choice:** Play App Signing; one upload key (`android.keystore`, never committed) shared by the apps. The Worker
  publishes `/.well-known/assetlinks.json` from `ANDROID_PACKAGE` and `ANDROID_FINGERPRINTS` in `wrangler.toml`:
  Play's app-signing fingerprint first, then the upload key's. Play's fingerprint is taken from Play itself (the
  listing workflow run by hand with **certs** ticked), not copied from Play Console.
- **Why:** Without the right fingerprint the installed app shows an address bar. Play Console shows more than one
  certificate and the one that looks right need not be the signing one, and Google's link checker only confirms that
  a fingerprint is listed, not that it is the right one.
- **Would change if:** not recorded.
- **Apps:** Time Alive, Hourglass Timer.

## Versions and Play tracks

- **Choice:** The version shown in the app's About section is the Android package's; `checks.yml` fails on any
  branch where they differ. A push to `main` that touches the package must raise `appVersionCode`; the release
  workflow asks Play and fails if the code is not new. The workflow uploads to Play's **internal testing** track
  only. Promotion to closed testing and production is done by hand in Play Console, moving the same bundle (never
  rebuilt).
- **Why:** Each build is tried on a phone before anyone else gets it, and `main` always matches what phones should
  have.
- **Would change if:** not recorded.
- **Apps:** Time Alive, Hourglass Timer.

The Play account is personal and opened after November 2023, so each app needs a closed test with 12 testers opted
in for 14 days in a row before production access can be applied for, once per app. Each app has a Google Group for
its Android testers, linked from the developer site.

## Store listing from the repository

- **Choice:** The listing's text and images live in `packaging/store/` and `play-listing.yml` sends them to Play on
  push. Settings the API cannot set are listed in `packaging/store/listing.md`. Common values: no ads; no in-app
  purchases; target audience 13 and over (not under 13, which would bring Play's Families Policy); contact
  support@ahordeobees.com; privacy policy at `<app address>/privacy`; Data safety: nothing collected or shared.
- **Why:** The listing is reviewed and versioned like code, and the developer site copies its tagline from it (see
  [`brand.md`](brand.md)).
- **Would change if:** an app takes payment (In-app purchases becomes Yes) or collects data.
- **Apps:** Time Alive, Hourglass Timer.

## GitHub secrets are set per repository

A personal GitHub account cannot share secrets between repositories, so the three Play secrets are pasted into each
app's repository. The workflows do nothing, and name what is missing, until they are set.

## Money: a tip jar through Play, planned

- **Choice:** A "Support the developer" option paid through Google Play's billing, in fixed amounts, that unlocks
  nothing. No paid extras, and no links to donation pages outside Play.
- **Why:** Every feature stays free. Play has made apps remove outside donation links.
- **Would change if:** not recorded. It waits until an app has production access, because it changes what the
  listing declares and needs a payments profile.
- **Apps:** planned for Time Alive and Hourglass Timer; not built.
