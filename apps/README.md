# Apps and Go-Language Learning

The first software track will use Go (the programming language) to make
selected Go (weiqi) rules explicit and testable. This repository starts with
the research scaffold; no rules engine is claimed yet.

## Suggested implementation sequence

1. Learn packages, functions, structs, slices, errors, and table-driven tests.
2. Represent an empty board and validate coordinates.
3. Place stones and inspect orthogonal neighbors.
4. Find connected groups and count liberties.
5. Add capture and then other rules only after specifying the chosen ruleset.
6. Add a command-line or visual interface only when the model is well tested.

Keep the domain model independent of presentation. Add a README and tests for
each implementation milestone, and state unsupported rules plainly. The
proposal's open question about the first app format remains intentionally
unresolved until the learning goal and ruleset are selected.
