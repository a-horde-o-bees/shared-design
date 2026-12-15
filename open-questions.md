# Open questions

For the owner. Move an answer into its area's file once decided.

1. **Copyright holder in `LICENSE`.** Time Alive's names a person; Hourglass Timer's names A Horde O Bees, and the new
   ones (Vector Tracer, the developer site, this repository) follow Hourglass Timer. Should Time Alive's be changed
   to match, or the others to the person?
2. **Old dashed addresses.** The 2026-12-15 plan was to keep `time-alive.ahordeobees.com` and
   `hourglass-timer.ahordeobees.com` working for installed packages. The repositories as merged dropped them and keep
   only the `workers.dev` addresses; packages that open the dashed addresses (Time Alive 1.6.4 and 1.6.5) stop
   loading until updated. Is that intended?
3. **Tests for Time Alive and Hourglass Timer.** [`release.md`](release.md) says tests gate every release twice; these
   two have no test suite and deploy with `npx wrangler deploy`. Add tests and gate the Cloudflare build, or record
   that static apps without a build are exempt?
4. **Vector Tracer on Google Play.** It is web only. When should it get Android packaging, a privacy policy and a card
   on the developer site?
5. **mind-meld and imminent-peril.** Their repositories were not read. Should this repository record them in full
   (attach the repositories to a session to do so)? What is imminent-peril's address? Do they have an MIT `LICENSE` (see [`licensing.md`](licensing.md))?
6. **The developer site's tagline check** reads only Time Alive and Hourglass Timer. Add each new app as it gets a
   store listing?
7. **Package id prefix** for new apps: keep `io.github.ahordeobees.<appname>`, or move to `com.ahordeobees.<appname>`
   now that the domain exists? Existing ids cannot change.
