# Shared code

- **Code one app needs from another is copied in, not shared as a package.** The apps have no build step to import
  one.
- **A copy says where it came from, and a change to the original is made to every copy.** A commit that changes
  copied code names the other copies and changes them too.
