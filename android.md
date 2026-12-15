# Android

- **The Play package is a Trusted Web Activity built with Bubblewrap around the live site.** The generated Android
  project is committed under `packaging/android-twa/`. Minimum Android 7 (`minSdkVersion` 24), the lowest the
  library supports.
- **Native code lives outside the generated project and is copied in.** `bubblewrap update` deletes `app/`, so
  widgets and other native code live in `widget/` and `widget/apply.sh` copies them in; CI fails if the copies differ
  or `twa-manifest.json` was edited without regenerating the project.
- **Design for what a TWA shares and what it does not.** The installed app shares its storage with Chrome for that
  address. A web change reaches it on its second launch after a deploy, since the first shows the saved copy. A
  widget cannot read anything the web app saved.
- **Package ids are `io.github.ahordeobees.<appname>`.** Reversed-domain on the address GitHub reserves for the
  account, with no dashes because ids allow none. An id is permanent once published.
- **Play App Signing, with one upload key shared by every app.** The upload key is never committed.
- **The Worker publishes `/.well-known/assetlinks.json` from `ANDROID_PACKAGE` and `ANDROID_FINGERPRINTS`.** Play's
  app-signing fingerprint comes first, then the upload key's. Play's fingerprint is read from Play itself (the listing
  workflow run with **certs**), never copied from Play Console, which shows more than one certificate; Google's link
  checker only confirms a fingerprint is listed, not that it is the right one, and the wrong one leaves an address bar
  in the app.
- **The version in the app's About section is the Android package's.** CI fails on any branch where they differ.
- **A push to `main` that changes the package raises its version code.** The release workflow asks Play and fails if
  the code is not new, so `main` always matches what phones should have.
- **The pipeline stops at Play's internal testing track.** Closed testing and production are promoted by hand in Play
  Console, moving the same bundle without rebuilding, so each build is tried on a phone first.
- **Every app has a closed test and a Google Group for its testers.** The account is personal and opened after
  November 2023, so production access needs 12 testers opted in for 14 days in a row, once per app.
- **The store listing lives in the repository.** Text and images in `packaging/store/`, sent to Play on push; what
  the API cannot set is written in `packaging/store/listing.md`. No ads, no in-app purchases, target audience 13 and
  over (under 13 brings Play's Families Policy), contact support@ahordeobees.com, privacy policy at
  `<app address>/privacy`, and Data safety: nothing collected or shared.
- **Play secrets are set in each repository.** A personal GitHub account cannot share secrets between repositories.
  Workflows do nothing, and name what is missing, until they are set.
- **Money comes only from a tip jar through Play's billing.** Fixed amounts that unlock nothing: no paid extras, and
  no links to donation pages outside Play, which Play has made apps remove. It needs production access and a payments
  profile, and makes the listing declare in-app purchases.
