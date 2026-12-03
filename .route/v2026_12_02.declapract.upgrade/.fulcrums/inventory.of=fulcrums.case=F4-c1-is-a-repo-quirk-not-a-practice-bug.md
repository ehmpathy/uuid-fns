# F4 — C1 (`"private": true`) is a repo quirk, not a practice bug

## the fork

- **repo quirk**: uuid-fns owed the `"private": false` opt-in; the practice's fail-closed default is right
- **practice bug**: the practice flipped a package npm already lists as public, with no warn; it could detect that and refuse or warn

## taken, and why

repo quirk. upstream settled the default in `#887` (*"BY DESIGN … no upstream change owed"*), and whether a package is meant to be public is a fact only its owner knows.

## rework

clean: a reclassification in `3.4.reflect.cicd.defects.yield.md`, plus a reseed dream for a warn. no code changes either way.

## confidence: 85%, why not higher

the default is sound, but the silent flip of an already-public package is a real hazard: a repo that misses it ships a private repo on the next provision apply, and the plan's diff line is easy to skim past. a warn when `npm view <name>` finds a published public package would cost the practice little. a reviewer may judge that worth a reseed despite `#887`.

## where

stone 3.4, C1.

## verdict

awaits review.
