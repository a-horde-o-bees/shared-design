# Platforms

## Every app is offered on the web and on Google Play

- **Choice:** Each app is a web app served from its own address, and is also offered on Google Play as an Android
  Trusted Web Activity (TWA) around that web app. See [`android.md`](android.md).
- **Why:** One code base reaches both. A change deployed to the web reaches the installed Android app on its own
  next launches, with no Play upload or review.
- **Would change if:** an app needs something a web page cannot do. The Android package already adds native code
  where the web cannot reach (Time Alive's and Hourglass Timer's home-screen widgets, Hourglass Timer's alarm on a
  locked phone); that is added to the package, not a reason to leave the web app.
- **Apps:** Time Alive, Hourglass Timer, mind-meld (packaged). Vector Tracer: web only so far, no Android packaging
  yet. imminent-peril: not recorded.
