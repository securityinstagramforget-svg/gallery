# Feature protection policy

Preserve existing user-facing behavior and stored data by default. Explicit user requests authorize changes within their stated scope. Protect unrelated behavior, including undocumented and background flows. Record intentional changes and verify adjacent entry points.

Before changing architecture, inventory the current source, manifest, resources and tests. Save a checkpoint of the current source state without signing files or credentials. Make reversible moves in related groups. Retain package names of persisted Android components, worker names, database identities, migrations, preference keys, encryption aliases and asset paths unless a change is explicitly authorized and independently verified.

A passing build does not establish that every feature works. Report the tests that actually ran, their outcomes, any skipped checks and the devices tested. Fix introduced regressions before advancing an affected migration.
