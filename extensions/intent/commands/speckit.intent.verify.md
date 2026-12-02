---
description: Check each outcome of the current spec and record what happened, with evidence.
---

## User Input

```text
$ARGUMENTS
```

The input may name a feature directory or particular outcomes; otherwise verify every outcome of the
feature in `.specify/feature.json`. Step 4's independent check runs once per spec: when no Results row is
yet checked by `builder + independent` or `independent`. The word `independent` in the input asks for it
again. When this command itself runs in a context that did not build the work (a project may run verify
in a sub-agent), that run is the independent check: step 4 is skipped and its rows say `independent`.

## Scripts

Extension scripts below come in two runtimes: the `sh` form when `.specify/init-options.json` has
`"script": "sh"` (or, without that file, on Linux and macOS), the `ps` form when it has `"script": "ps"`.

## Principle

A result is what was observed, not what was intended. Report a failure as plainly as a pass; a partial
result is partial, not "mostly done". Reading the code is not a check. Judge each outcome by its intent:
evidence that shows the outcome holds counts even when its form differs from the check's wording (another
test of the same behaviour, the same path reached through a different call), provided it goes through what
the outcome names. A difference only between the check's text and the evidence's form, with the outcome's
behaviour shown, is wording, not a Partial. Verify changes checks, never the code under test or tasks.md:
anything that fails is a Fail row, and the report sends it on (see Report).

## Asking the user

Ask through the agent's structured question tool when it has one (`AskUserQuestion` in Claude Code, the
equivalent tool in other agents): one decision per question, two to four options, your recommendation
first and marked as such, one line on each option's consequence. Questions whose answers do not depend on
each other may share one call. Without such a tool, ask in plain text: the question, then a short
numbered list with the recommendation first. Never print a table of lettered options for the user to
type a letter back. To settle an order (which tasks or items first), propose one and ask whether to keep
it or change it; do not ask the user to rank a list.

## Changing the target

Once the spec has a `target_hash` (`plan` records it), its Outcomes and Constraints are the agreed target.
Any edit to them, tightening or loosening, adds one line to the spec's Target changes section (date, item, what
changed, tightened or loosened, who confirmed a loosening) and then re-records the hash:

```text
sh: .specify/extensions/intent/scripts/bash/target-hash.sh --record
ps: pwsh -NoProfile -File .specify/extensions/intent/scripts/powershell/target-hash.ps1 -Record
```

Never re-record without the Target changes line. A recorded hash that no longer matches, with no line explaining
the difference, is how a silent change to the target is found. A `small` spec has no hash and no Target
changes section; edit it directly, and a loosening still needs the user's confirmation.

## Steps

These steps are the default route. An agent may reach the result they leave another way (parallel
readers, competing designs, several reviewers), provided it leaves the same record.

1. Read `.specify/feature.json` for the feature directory, then its `spec.md` and `tasks.md`. For a
   `normal` spec, run
   `.specify/extensions/intent/scripts/bash/target-hash.sh --check` (sh) or `pwsh -NoProfile -File .specify/extensions/intent/scripts/powershell/target-hash.ps1 -Check` (ps).
   `changed` with no Target changes line for an edit: note it at the top of Results ("target changed
   after planning without a Target changes line", with what `git log -p -- <spec>` or `git diff -- <spec>`
   shows) and go on. `unrecorded`: note it for the report and go on.

2. For each outcome, run its check, or gather evidence of the same behaviour in another form and say why it
   shows the same thing. A check that is a person's observation is run by asking the user to do it or
   confirm what they saw, recorded with who, when and the artifact (a screenshot, a log), checked by `user`.
   A check too long to repeat here may use this build's own run of it, named with where, when and on which
   code it ran. A slow check (an end-to-end run, a packaged build) runs once per verify run. A check that
   cannot run at all is Not run, with what is needed. A result recorded earlier (a person's observation at
   a tasks.md checkpoint, or a Pass, Fail or Partial row an earlier run of this command wrote) stands when
   its code checked is a commit, no file `git diff --name-only <that commit>` lists is within its check's
   reach, and neither its outcome nor its check has changed since; its evidence then adds `carried from
   <commit>`. In doubt, it does not stand: an observation is asked again for that part only, an automated
   check runs again.

   Then read the changes under test (`git diff $(git merge-base HEAD <default branch>)`, uncommitted work
   included) and check the Constraints and existing behaviour they touch, including edits that reach
   beyond what the tasks name. A regression the work caused is a Fail even when no outcome names it: add
   an `Unchanged:` outcome holding the behaviour (a tightening, see Changing the target) and record it as
   failing. A gap the work did not cause goes under "found, not fixed".

3. Judge each:
   - **Pass**: the check, or named equivalent evidence, met its threshold.
   - **Fail**: it ran and did not; quote the shortest decisive output.
   - **Partial**: met in part, or the evidence leaves a real risk unshown; say which part and which risk.
   - **Not run**: and why.

   If the check itself proved wrong (it tests something other than the outcome), say so. Seen failing: an
   automated check this work adds counts once it has been seen to fail on its own assertion, not on a
   compile error or a failure elsewhere, with the behaviour its outcome names absent or broken: run before
   the change, or run with that behaviour reverted or broken. Breaks for one suite may share one run, since
   each failing assertion names its case; a break that cannot be scripted is applied by hand once and undone
   afterwards. For a `Never:` check, that behaviour is the code that prevents the failure. An `Unchanged:`
   check also passes before and after the change. A check that only shows something exists (a file written,
   a value constructed, a call returning success) does not count. A check that no partial break can isolate
   (it fails only with the feature removed) may stand when it asserts the outcome's value, not mere success,
   with the reason on its task's note; it is reported as not seen failing. A check not worth keeping is
   dropped rather than kept green; dropping one of the spec's checks is a loosening (see Changing the
   target). A check not seen failing (no task note shows it, or this command tightened it) keeps its result
   and is reported. A fix that tightens the check or makes it test the outcome may be made here and run
   again (see Changing the target). A fix that loosens it (lowers a threshold or drops the outcome) is not
   made here: a threshold or outcome is not lowered by verify; ask the user.

   Sort every finding into one of three: **defect** (the work behaves wrongly; fix it), **coverage gap**
   (evidence missing for a risk that is real; name the risk), or **wording** (the check's text and the
   evidence's form differ; record it, change no result for it). An edge case is a finding only when it can
   happen with today's code and inputs, and its wrong handling would be noticed or would miss the intent.
   The lines below Results (step 5) are these sorted findings.

4. **Independent check**, once per spec as the input section says: a check from a context that did not
   build the work. Give it the spec's Outcomes, Constraints and Edge cases, the results from step 3 and the
   changes under test from step 2, and ask it to show the work does not meet them, judged by intent and with
   its findings sorted as in step 3, edge cases by the same test. How many agents and how they are arranged
   is this agent's choice: one sub-agent with a fresh context and read-only tools is the default; reviewers
   with different lenses, whose findings others try to refute, are another. Only a defect or a real coverage
   gap that survives changes an outcome's result, to Fail, or Partial where it holds in part, with the
   finding as evidence; wording findings are recorded. If this agent cannot start a sub-agent, say so, and
   the user decides whether to get a check another way.

5. Before replacing rows, note each outcome whose current row is Fail and that a task in a Convergence
   group of tasks.md serves: it has already had a fix. Then update the spec's Results: one row per
   outcome, with the result, the evidence (test or command, numbers, the task whose note shows it seen
   failing, where it ran and what that cannot prove), the code checked (a commit hash, or `uncommitted on
   <short HEAD>`), the date and checked by (`builder`, `user`, `builder + independent`, or `independent`
   for a run from a context that did not build the work; add `+ user` where the user's observation counts).
   Write rows under `## Results` only (Outcomes rows also start `| O1 |`), then confirm with
   `git diff -- <spec>` that nothing above Results changed but `status`, Evidence and Target changes.
   Replace the rows of outcomes checked in this run; keep
   the others. A row without a checked-by value was not written by this command: replace it if its outcome
   was checked now, otherwise mark it `not verified`. A re-run after an invalid attempt keeps the valid
   run and says why the earlier one does not count. Below the table, one line per noteworthy finding,
   including "found, not fixed" gaps and where they belong.

6. Set the spec's `status` from the whole table: `verified` when every outcome's row is Pass, `failed`
   when none is, `partial` otherwise. A run at a checkpoint that checks only the outcomes its groups
   reach writes their rows and leaves `status` as it is; `verified` comes only from a run that checked
   every outcome on the final code, directly or by a result that stands as step 2 says.

7. Correct the spec's Evidence where a claim's tier changed (an assumption now measured, or one found
   wrong). Measurements taken before the change, which motivated it, stay in Evidence; an outcome's
   measured result lives in Results, and the same number repeated in a task note or decision record is
   noted for the report. If a result contradicts a decision record the plan links, or meets its "Revisit
   when" trigger, note it for the report.

## Report

- The results table and the status.
- Anything noted on the way: an unexplained or unrecorded target, checks found wrong and any tightening
  made, `not verified` rows, regressions, "found, not fixed" gaps, Evidence corrections, results repeated
  outside Results, decision records to revisit.
- How the independent check was arranged, or why there was none; and whether it saw the latest commits.
  If not, `__SPECKIT_COMMAND_INTENT_VERIFY__ independent` asks for another, at extra token cost.
- The next step. For a Fail, Partial or regression, and for new behaviour the user names while reviewing:
  a defect against what an outcome already says is fixed under it as it stands (its check may still be
  tightened, step 3); only behaviour no outcome states becomes a new or changed outcome (see Changing the
  target). Then `__SPECKIT_COMMAND_CONVERGE__` appends the
  fix tasks, then `__SPECKIT_COMMAND_IMPLEMENT__`, which verifies again. For a Not run: what is needed, for
  the user. For an outcome noted in step 5 as already fixed once and still failing: say so and ask the
  user how to proceed instead.
