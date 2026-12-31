---
name: gap-analysis
description: Compare an adopter of shared-design (a repository, the rules on a Claude account, a document collection) with shared-design and list what is off in either direction. Use when the owner asks for a gap analysis, an alignment check, or how an adopter differs from shared-design.
---

# Gap analysis

A gap analysis compares an adopter with shared-design and lists what is off, in either direction. Changes to
shared-design are never pushed into an adopter; this is where the two meet.

1. Find the adopter's record of what it adopted and the shared-design commit it names (see *Adopting a section* in
   `adopting.md`). If the adopter cannot be reached from this session, ask the owner for its record.
2. List candidate gaps of four kinds. Each is a possibility to raise, not a finding:
   - **Changed:** an adopted section that has changed since the recorded commit. A heading that has moved to another
     file is followed there; one that no longer exists is listed too.
   - **Drifted:** an adopted section whose instructions the adopter does not seem to follow.
   - **Missing:** a section the adopter does not list but that might fit what it is for.
   - **Ahead:** something the adopter does that shared-design lacks or describes differently.
3. Go through the candidates with the owner, one at a time. For each, say what was found and what it might mean, and
   settle together whether it is a gap at all and, if so, which side changes: the adopter, shared-design, or neither.
4. Make the changes agreed. A change to shared-design lands here as *Landing work* says; a change to the adopter is
   made there. Once the adopter matches, its record names the new commit.
