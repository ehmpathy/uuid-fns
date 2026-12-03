# F3 — route commit uses `feat(practs)`, not the stone's `fix(practs)`

## the fork

- stone 3.3 dictates `fix(practs): bump to latest best`
- `rhx git.commit.set` refuses it: the branch `beav/feat-declapract-upgrade` binds the level to `feat` (inferred from the name), and the skill says to use `feat` even for a fix

## taken, and why

`feat(practs): bump to latest best`. the commit tool is the gate; it accepts only `feat` on this branch. `feat` is in the commitlint `type-enum` (hazard H11), so `test:commits` stays green.

## rework

clean while unpushed: change the header. after push, a squash merge title can still be set to `fix` on the pr.

## confidence: 80%, why not higher

the prefix sets the release level: `feat` cuts a minor (1.2.0), `fix` a patch (1.1.4). the public api of uuid-fns did not change, so `fix` reads truer. a human may prefer to rename the branch or set the pr title to `fix`.

## where

stone 3.3, first commit attempt.

## verdict

ruled 2026-12-03: release level `fix` — an upgrade adds no feature for consumers. the commits keep `feat` / `cont` (the branch binds them); the pr title, which the squash merge takes, is now `fix(practs): bump to latest best` (`rhx git.pull.title set --which 11 --mode apply`, read back and matched).
