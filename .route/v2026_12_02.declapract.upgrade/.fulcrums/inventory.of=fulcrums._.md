# inventory.of=fulcrums

| case | title | rework | status | confidence |
|---|---|---|---|---|
| F1 | hazard scan diffs `HEAD`, not `origin/main...HEAD` | clean | best-guessed, awaits review | 95% |
| F2 | keep a local `src/.test/**/*.ts` tsconfig include, ahead of the upstream practice fix | clean | best-guessed, awaits review | 75% |
| F3 | route commit uses `feat(practs)`, not the stone's `fix(practs)` | clean | ruled: release level `fix`; pr #11 retitled | 80% |
| F4 | C1 (`"private": true`) is a repo quirk, not a practice bug | clean | best-guessed, awaits review | 85% |
