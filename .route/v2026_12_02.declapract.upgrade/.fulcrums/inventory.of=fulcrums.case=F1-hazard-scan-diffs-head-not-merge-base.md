# F1 — hazard scan diffs `HEAD`, not `origin/main...HEAD`

## .the fork

stone 2 says to read `git diff origin/main...HEAD`. the upgrade sits staged on top of HEAD, and HEAD equals the last release commit, so that diff is empty.

- A: follow the instruction literally → an empty scan, zero hazards
- B: commit first, then diff `origin/main...HEAD` → a commit no stone asked for (`rule.forbid.commits-the-route-did-not-ask-for`)
- C: diff the worktree against HEAD → the same change set the instruction targets, uncommitted

## .taken

C. the instruction's intent is "changes this branch introduced, not missed additions from main". `git diff HEAD` on a branch whose HEAD has no commits ahead of main reads exactly that set.

## .rework

clean. if a reviewer wants the literal form, the scan reruns once the route's commit lands; the hazard list does not depend on which diff command produced it.

## .confidence

95%. the residual 5%: `origin/main` could have moved past HEAD, and then `HEAD` would also show main's newer files as absent. `git log -1` shows HEAD at `4a65168 chore(release): v1.1.3`, the latest release, so the gap is small.

## .where

`2.detect.hazards.yield.md` → `## scope`

## .verdict

awaits review.
