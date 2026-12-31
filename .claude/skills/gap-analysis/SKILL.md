---
name: gap-analysis
description: Compare an adopter of shared-design (a repository, the rules on a Claude account, a document collection) with shared-design and list what is off in either direction. Use when the owner asks for a gap analysis, an alignment check, or how an adopter differs from shared-design.
---

# Gap analysis

A gap analysis compares an adopter with shared-design and lists what is off, in either direction. Changes to
shared-design are never pushed into an adopter; this is where the two meet.

1. Find the adopter's record of what it adopted and the shared-design commit it names (see *Adopting a section* in
   `adopting.md`). If the adopter cannot be reached from this session, ask the owner for its record.
2. Look for four kinds of gap:
   - **Changed:** an adopted section that has changed since the recorded commit. A heading that has moved to another
     file is followed there; one that no longer exists is raised with the owner.
   - **Drifted:** an adopted section whose instructions the adopter no longer follows.
   - **Missing:** a section the adopter does not list but that seems to fit it.
   - **Ahead:** something the adopter does better than shared-design describes, or that shared-design lacks.
3. For each gap, say which side should change, the adopter or shared-design, and why.
4. Decide with the owner which gaps to close. A change to shared-design lands here as *Landing work* says; a change to
   the adopter is made there. Once the adopter matches, its record names the new commit.
