---
description: Check spec, plan and tasks against each other, read-only, and report where they disagree.
scripts:
  sh: scripts/bash/check-prerequisites.sh --json --require-spec --require-tasks --include-tasks
  ps: scripts/powershell/check-prerequisites.ps1 -Json -RequireSpec -RequireTasks -IncludeTasks
  py: scripts/python/check_prerequisites.py --json --require-spec --require-tasks --include-tasks
---

## User Input

```text
$ARGUMENTS
```

## Scripts

Extension scripts below come in two runtimes: the `sh` form when `.specify/init-options.json` has
`"script": "sh"` (or, without that file, on Linux and macOS), the `ps` form when it has `"script": "ps"`.

## Hooks

Before starting, read `.specify/extensions.yml` if it exists and run each enabled hook under
`hooks.before_analyze`: a hook with `optional: false` is executed now and waited for (command id dots
become hyphens); an optional one is offered to the user as a question.
Skip a hook with a non-empty `condition`; the hook runner evaluates those. If the file cannot be
parsed, say so, including that mandatory hooks were
not run. After reporting, do the same for `hooks.after_analyze`.

## Principle

Read-only. Report disagreements between the artifacts, and between them and the code they name; change
nothing. A finding is concrete: the line, what it says, what contradicts it.

## Steps

1. Run `{SCRIPT}` from the repository root and parse FEATURE_DIR and AVAILABLE_DOCS. Read spec.md,
   plan.md, tasks.md, `.specify/memory/constitution.md` if present, and any document the plan links.

2. Check, and record each failure with its location:
   - **Target** (`normal` specs only): run
     `.specify/extensions/intent/scripts/bash/target-hash.sh --check` (sh) or `pwsh -NoProfile -File .specify/extensions/intent/scripts/powershell/target-hash.ps1 -Check` (ps).
     `changed` with a difference that no line in the spec's Target changes section explains is a high
     finding (find the edits with `git log -p -- <spec>` and
     `git diff -- <spec>`); `unrecorded` after planning is a medium one.
   - **Coverage**: every outcome is served by a plan Change and by at least one task; every Change and task
     names an outcome that exists.
   - **Checks**: every outcome has a check with a pass threshold, and each ticked task that adds an
     automated check says how it was seen failing, or why it stands without, by this rule.
     Seen failing: an automated check this work adds counts once it has been seen to fail on its own
     assertion, not on a compile error or a failure elsewhere, with the behaviour its outcome names absent
     or broken: run before the change, or run with that behaviour reverted or broken. Breaks for one suite
     may share one run, since each failing assertion names its case; a break that cannot be scripted is
     applied by hand once and undone afterwards. For a `Never:` check, that behaviour is the code that
     prevents the failure. An `Unchanged:` check also passes before and after the change. A check that only
     shows something exists (a file written, a value constructed, a call returning success) does not count.
     A check that no partial break can isolate (it fails only with the feature removed) may stand when it
     asserts the outcome's value, not mere success, with the reason on its task's note; it is reported as
     not seen failing. A check not worth keeping is dropped rather than kept green; dropping one of the
     spec's checks is a loosening (see Changing the target).
   - **Format**: every task line is `- [ ] T### [P?] [O#,...] Description with file path`, numbered in
     order.
   - **Consistency**: no constraint is broken by a plan Change; no plan Choice contradicts the spec or a
     decision record it names; terms mean the same thing across the three files.
   - **Evidence**: no outcome or task rests on an `assumption` without a task or check that measures it
     first.
   - **Verification**: when every task is ticked, each Results row was written by intent.verify (it
     carries a "checked by" value). Missing Results, or rows without one, are a medium finding: run
     verify.
   - **Code**: files and interfaces the plan names exist where it says, or the plan says it creates them.
   - **Constitution**: any rule the artifacts break, quoted.

3. Grade each finding: **high** (an outcome cannot be reached or verified as written), **medium** (work
   or a check is missing), **low** (wording or format).

## Report

A table: id, severity, location, finding, suggested fix. Then the counts per severity and the coverage
line `outcomes served: N/M`. Offer to apply the fixes; apply none without the user's go-ahead.
