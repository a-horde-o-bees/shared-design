# Brand and the developer site

## A Horde O Bees: "useful apps. no junk."

- **Choice:** Every app is published under A Horde O Bees. The developer site is https://ahordeobees.com, from the
  repository `a-horde-o-bees/ahordeobees.com`: one static page with one card per app (tagline, link to the web app,
  link to its Android testing group), the privacy policy links and the contact address support@ahordeobees.com.
  Brand artwork (bee, honeycomb) is in its `brand/` folder.
- **Why:** not recorded beyond the brand itself.
- **Apps:** all.

## Each app's tagline is written once, in the app's store text

- **Choice:** The tagline on an app's card is a copy of `packaging/store/text/short-description.txt` in the app's
  repository, marked with `<!-- store-text ... -->` comments; `check-store-text.sh` on the developer site compares
  them.
- **Why:** The Play listing and the site never disagree.
- **Apps:** Time Alive, Hourglass Timer. A new app gets a card and is added to the script's list.

## A new app

When an app is ready for people, the developer site gets a card for it and a privacy policy link. Vector Tracer has
no card yet.

## Personal details stay off the public pages

- **Choice:** Public files, pages and store listings name A Horde O Bees, not the owner, and give
  support@ahordeobees.com as the contact. Commits use GitHub's no-reply address. The owner's name is public on their
  GitHub profile, which links the person to the brand; their personal email is not published anywhere.
- **Why:** The owner wants their name associated with A Horde O Bees without making it or their email easy to scrape
  and spam.
- **Would change if:** not recorded.
- **Apps:** all. One early commit in time-alive's history names the owner; history is not rewritten for it.
