# Open questions

For the owner. Each answer becomes a rule in its area's file.

1. **Does an app with no build step need tests gating its deploy?** [`release.md`](release.md) says tests gate every
   release twice. Add a test suite and run it in the Cloudflare build, or let such apps rely on CI's file checks and
   a browser check before merging?
2. **Does an app with public users keep its old address when it changes address?** Keeping it listed in `routes`
   keeps installed Android packages working (it serves the same files and asset-links file); for how long? Or is it
   dropped like any other address (see [`domains.md`](domains.md))?
3. **Which package id prefix do new apps use?** `io.github.ahordeobees.<appname>`, or `com.ahordeobees.<appname>`
   now that the domain exists? Published ids cannot change.
