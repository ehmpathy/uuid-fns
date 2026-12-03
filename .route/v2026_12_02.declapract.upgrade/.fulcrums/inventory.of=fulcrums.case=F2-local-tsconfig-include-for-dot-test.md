# F2 — keep a local `src/.test/**/*.ts` tsconfig include, ahead of the upstream practice fix

## .the fork

`src/.test/**` has no type gate (defect D1, stone 3.1). the cause is the practice's tsconfig template.

- A: revert the local include; fix only upstream (dream). the repo matches the practice byte for byte, and ~790 lines stay unchecked until the practice ships
- B: keep the local include; fix upstream too. the gate covers the scaffolds now; the repo diverges from the practice by one `include` entry

## .taken

B. the fix is safe (the scaffolds pass with it; `dist/` unchanged) and clean (one line, one file). scout's honor prefers a safe, clean fix now over a deferral.

## .rework

clean. revert the one line. if the next `declapract.upgrade` rewrites `include`, the worst case is a return to option A, not a failure.

## .confidence

75%. the doubt is whether a `declapract` check in CI treats the extra `include` entry as drift and fails. no such check ran in this route's tests; the first CI run settles it.

## .where

`tsconfig.json` → `include`; `3.1.repair.test.defects.yield.md` → `D1`

## .verdict

awaits review.
