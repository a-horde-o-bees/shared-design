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
