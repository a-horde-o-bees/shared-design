# Platforms

- **Every app is a web app, and is also offered on Google Play.** The Play version is the web app inside a Trusted
  Web Activity (see [`android.md`](android.md)), so one code base serves both and a web deploy reaches installed
  phones with no Play upload or review.
- **What a web page cannot do is added to the Android package, not built as a separate app.** Home-screen widgets and
  alarms that ring on a locked phone are native code inside the package; everything else stays in the web app.
