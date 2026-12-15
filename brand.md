# Brand and the developer site

- **Every app is published under A Horde O Bees: "useful apps. no junk."**
- **The developer site, ahordeobees.com, has a card for every app offered to people.** The card holds the app's
  tagline, a link to the web app and a link to its Android testing group, and the site links each app's privacy
  policy. The site is one static page from the repository `a-horde-o-bees/ahordeobees.com`.
- **An app's tagline is written once, in its store text.** The card copies `packaging/store/text/short-description.txt`
  from the app's repository, and the site's `check-store-text.sh` compares the two for every app with a store
  listing, so the Play listing and the site never disagree.
- **Public files, pages and store listings name A Horde O Bees, not the owner.** The contact is
  support@ahordeobees.com. The owner's name appears on their GitHub profile, which ties the person to the brand,
  and nowhere it is easy to scrape; their personal email is published nowhere. Commits use GitHub's no-reply address.
