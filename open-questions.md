# Open questions

For the owner. Move an answer into its area's file once decided.

1. **Tests for Time Alive and Hourglass Timer.** [`release.md`](release.md) says tests gate every release twice; these
   two have no test suite and deploy with `npx wrangler deploy`. Add tests and gate the Cloudflare build, or record
   that static apps without a build are exempt?
2. **Vector Tracer on Google Play.** It is web only. When should it get Android packaging, a privacy policy and a card
   on the developer site?
3. **mind-meld and imminent-peril.** Their repositories were not read. Should this repository record them in full
   (attach the repositories to a session to do so)? What is imminent-peril's address? Do they have an MIT `LICENSE` (see [`licensing.md`](licensing.md))?
4. **The developer site's tagline check** reads only Time Alive and Hourglass Timer. Add each new app as it gets a
   store listing?
5. **Changing the address of an app with public users.** Keep the old address listed in `routes` so installed
   Android packages keep working (it serves the same files and asset-links file), and for how long, or drop it as
   with any other address (see [`domains.md`](domains.md))?
6. **Package id prefix** for new apps: keep `io.github.ahordeobees.<appname>`, or move to `com.ahordeobees.<appname>`
   now that the domain exists? Existing ids cannot change.
