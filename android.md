# Android

The Google Play package of an app.

**Applying:** the session puts in place the files each adopted section names. A section says where the owner acts
instead, in Play Console or in the repository's GitHub settings, which a session cannot reach.

## The Play package

The Play package is a Trusted Web Activity around the live site.

Built with Bubblewrap from `packaging/android-twa/twa-manifest.json`; the generated project is committed there, so a
build is `bubblewrap build` (after `bubblewrap update --skipVersionUpgrade` when the manifest changed). Minimum
Android 7 (`minSdkVersion` 24), the lowest the library supports. A new package is needed only when the wrapper
changes: name, icon, colours, splash screen, native code, or Play's yearly rise in target Android version. Web
changes reach installed apps on their own.

Design for what a TWA shares and what it does not. The installed app shares its storage with Chrome for that address,
and uninstalling it does not clear it. A web change shows on the next launch after a deploy (see *Offline*). A widget
cannot read anything the web app saved, and can redraw on the minute only if the user grants Alarms & reminders. A
home screen moves a widget's pictures by counting, not by the clock, so nothing on a widget should need to stay in
step second by second.

## Native code

Native code lives outside the generated project and is copied in.

`bubblewrap update` deletes `app/`, so widgets and other native code live in `packaging/android-twa/widget/` and
`widget/apply.sh` copies them in. CI fails if the copies differ, if `apply.sh` changes committed files, or if
`twa-manifest.json` was edited without regenerating the project (its SHA-1 is kept in `manifest-checksum.txt`).
Native code is tested in a simulated Android (Robolectric), built from its real layouts.

## Package ids

A package id is `com.ahordeobees.<appname>`.

Reversed-domain on the brand's own domain, with no dashes because ids allow none. An id is permanent once published:
a package under another id keeps it, and moving it means a new app on Play.

## Signing

One upload key signs every app, and Play signs what people install.

**Applying:** the owner keeps the keystore and its password; a session never holds either.

Play App Signing holds the key installed apps are signed with; the upload key (`android.keystore`, alias `android`)
only proves an upload is the developer's. It is never committed, and kept privately with its password; Play support
can replace it if lost. GitHub secrets cannot be read back, so they are not a backup of it.

## Asset links

The Worker publishes the asset links from two variables.

Chrome hides the address bar only if the site publishes `/.well-known/assetlinks.json` naming the app. The Worker
builds it from:

```toml
[vars]
ANDROID_PACKAGE = "com.ahordeobees.<appname>"
ANDROID_FINGERPRINTS = "<Play app-signing SHA-256>,<upload key SHA-256>"
```

It answers 404 while no fingerprint is set. Play's fingerprint is read from Play itself, by running the listing
workflow with **certs**, never copied from Play Console: the console shows more than one certificate, and Google's
link checker only confirms a fingerprint is listed, not that it is the right one. The upload key's comes from
`keytool -list -v -keystore android.keystore -alias android`. After the fingerprint goes live, allow an hour for
Google's link cache; if the address bar stays, clear Chrome's storage for the site. Every release run compares Play's
certificate with the live asset links and warns on a mismatch.

## The version shown

The version in the app's About section is the Android package's.

The build writes the version from `twa-manifest.json` into the About section, so there is one number to raise. Where
there is no build, a check compares the two.

## Package versions

A push to `main` that changes the package carries a new version.

Raise `appVersion` and `appVersionCode` in `twa-manifest.json`, run
`bubblewrap update` and `widget/apply.sh`, build once to check, and commit it all in one push. The release workflow
asks Play which version codes it has: a push without a new code fails loudly instead of leaving phones on the old
package; a run started by hand just stops.

## The release pipeline

The pipeline uploads to internal testing, and promotion is by hand.

**Applying:** the session adds `android-release.yml`; the owner promotes each bundle in Play Console.

On a push to `main` that touches `packaging/android-twa/` (READMEs aside), `android-release.yml` builds the bundle,
signs it with the upload key, uploads it to the internal testing track, and keeps the signed bundle with the run for
30 days. Closed testing and production are promoted by hand in Play Console, moving the same bundle without
rebuilding, so each build is tried on a phone first. Each workflow runs one at a time, a newer waiting run replacing
an older one, and prints what each Play track holds.

The Play calls are one script with no dependencies, so the Play credentials are never handed to third-party code. It
retries a step up to five times when the other Play workflow deletes its edit, and falls back to a draft release, and
says so, while the app has not passed its first review.

## Setting up the Play pipeline

The Play pipeline is set up once per app.

**Applying:** the owner does steps 1 to 4, and the session does step 5.

1. Give Cloudflare's GitHub app access to the repository (see *Workers Builds*).
2. Create the app in Play Console and upload the first bundle by hand to internal testing; the API refuses an app
   that has never had an upload.
3. Invite the service account (Play Console → Users and permissions) with **Release apps to testing tracks** and
   **Manage store presence** for the app, never production. The account-level **Edit and delete draft apps** stays on,
   since every new app starts as a draft and without it every listing change is refused with a bare permission error.
4. Add the three repository secrets (Settings → Secrets and variables → Actions). A personal GitHub account cannot
   share secrets between repositories. Until all three are set, the workflows do nothing and name what is missing.

   | Secret | Value |
   |---|---|
   | `ANDROID_KEYSTORE_BASE64` | `base64 -w 0 android.keystore` |
   | `ANDROID_KEYSTORE_PASSWORD` | The keystore password (the key password is the same) |
   | `PLAY_SERVICE_ACCOUNT_JSON` | The service account's JSON key |

5. Put Play's signing fingerprint in `wrangler.toml` (see *Asset links*).

The service account is a Google Cloud service account with no Cloud roles, in a project with the **Google Play
Android Developer API** enabled, one for every app.

## Testers

Every app has a closed test and a Google Group for its testers.

**Applying:** the owner creates both and applies for production access.

The Play account is personal and opened after November 2023, so production access needs 12 testers opted in to a
closed test for 14 days in a row, applied for once per app. New releases do not restart the count; a tester leaving
does. Closed testing releases are reviewed by Google.

## The store listing

The store listing lives in the repository.

**Applying:** the session keeps the files and adds `play-listing.yml`; the owner enters by hand what the API cannot
set.

Text and images in `packaging/store/`, sent to Play by `play-listing.yml` when they change on `main`; what the API
cannot set is written in `packaging/store/listing.md` and entered by hand. When Play refuses a listing, the workflow's
**probe** saves each part on its own and reports which is accepted.

| Field | Value |
|---|---|
| Ads | No |
| In-app purchases | No, until a tip jar is built |
| Target audience | 13–15, 16–17 and 18+; any group under 13 brings Play's Families Policy |
| Contact email | support@ahordeobees.com |
| Privacy policy | `https://<appname>.ahordeobees.com/privacy` |
| Data safety | Nothing collected or shared |

## Money

Money comes only from a tip jar through Play's billing.

Fixed amounts that unlock nothing: every feature stays free, with no paid extras and no links to donation pages
outside Play, which Play has made apps remove. It waits for production access, needs a payments profile, and makes
the listing declare in-app purchases.

## Building in a cloud session

A Claude cloud session builds the package once it is set up as follows.

- The network must allow `dl.google.com`.
- `apt-get install openjdk-17-jdk-headless`; unpack the SDK command-line tools to `<sdk>/cmdline-tools/latest`, and
  install `platform-tools`, `platforms;android-35` and `build-tools;35.0.0` with `sdkmanager`. Link `<sdk>/bin` to
  `cmdline-tools/latest/bin`, which Bubblewrap also looks for.
- Write `~/.bubblewrap/config.json` (`jdkPath`, `androidSdkPath`) to skip Bubblewrap's first-run questions.
- Bubblewrap's downloads ignore the proxy: pass `--fetchEngine=node-fetch` to `update` and `build`, with
  `NODE_OPTIONS="-r global-agent/bootstrap"` and `GLOBAL_AGENT_HTTPS_PROXY=$HTTPS_PROXY`.
- Pass `--skipPwaValidation` to `build`; the validation calls a Google service the session cannot reach.
- `bubblewrap update` downloads the icons and web manifest from the live addresses, so it fails while the site is not
  reachable there; point them at `npx wrangler dev` for the run and put them back.
- Maven Central rate-limits large downloads; Google's mirror,
  `https://maven-central.storage-download.googleapis.com/maven2/`, serves the same files.
