# 0020. Carry unchanged results, fix defects under their outcome

Status: active
Date: 2026-11-27

## Intent

A spec that converges after verify finishes in one more short pass: what the fix did not reach is not
checked again, and a defect the outcomes already describe is fixed without rewriting them.

## Decision

- **A result recorded earlier stands** (a person's observation at a checkpoint, or a Pass, Fail or Partial
  row an earlier verify wrote) when its code checked is a commit, no file `git diff --name-only <that
  commit>` lists is within its check's reach, and neither its outcome nor its check has changed since. Its
  evidence adds `carried from <commit>`; in doubt it does not stand, and the check runs again. One rule now
  covers checkpoint observations (commit 02ad123, review checkpoints) and earlier rows, and `verified` counts
  a result that stands as a check on the final code. This extends 0015's use of a build's own run of a long
  check and follows 0019's rejection of rerunning slow checks per fix.
- **A defect against what an outcome already says is fixed under it as it stands;** its check may still be
  tightened. Only behaviour no outcome states becomes a new or changed outcome (amends 0016's route from a
  Fail or Partial through "change the target if needed").
- **Verify writes rows under `## Results` only,** because Outcomes rows start the same way, and confirms with
  `git diff -- <spec>` that nothing above Results changed but `status`, Evidence and Target changes. This
  works for both sizes; the target hash guards only `normal` specs.

## Rejected

- Re-run every check after any fix: a three-line convergence fix then repeats the slow checks (end-to-end
  runs, packaged builds) of outcomes it never reached, and confirms nothing the first run had not.
- Name "the files it exercised" from memory: a shared helper, a fixture or a dependency bump is easy to leave
  out. Reading the changed files from `git diff --name-only` and asking whether each is within reach is
  judgeable, and a doubt re-runs the check.
- Carry a row from uncommitted code: there is no snapshot to diff against.
- Re-check the target hash after writing Results: small specs, the default, have no hash.
- Reword the outcome for every defect an independent check finds: the defect was already against the
  outcome's intent, and a Target changes line and a new hash would record a change of wording, not of what
  was agreed.

## Evidence

- measured (a geospatial server project, 2026-11-27): a Results update replaced three rows of the Outcomes
  table instead of Results; only the target-hash check caught it. The same had happened on an earlier spec.
- measured (same project, same day): a defect already against "the catalogue records no position" was fixed
  only after the outcome was reworded, a Target changes line written and the hash re-recorded; the behaviour
  agreed had not changed.
- measured (same project, same day): two convergences of two to six small fixes each were followed by full
  re-checks of every outcome, including browser suites of 100 to 180 checks, where only one or two outcomes'
  code had changed.

## Revisit when

- A result that stood is later found wrong on that commit range: a changed file was judged out of its check's
  reach, wrongly.
