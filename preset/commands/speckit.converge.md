---
description: Compare the code with the spec's outcomes and append tasks for what is still missing.
handoffs:
  - label: Implement
    agent: speckit.implement
    prompt: Complete the convergence tasks
    send: true
scripts:
  sh: scripts/bash/check-prerequisites.sh --json --require-spec --require-tasks --include-tasks
  ps: scripts/powershell/check-prerequisites.ps1 -Json -RequireSpec -RequireTasks -IncludeTasks
  py: scripts/python/check_prerequisites.py --json --require-spec --require-tasks --include-tasks
---

## User Input

```text
$ARGUMENTS
```

## Hooks

Before starting, read `.specify/extensions.yml` if it exists and run each enabled hook under
`hooks.before_converge`: a hook with `optional: false` is executed now and waited for (command id dots
become hyphens); an optional one is offered to the user as a question.
Skip a hook with a non-empty `condition`; the hook runner evaluates those. If the file cannot be
parsed, say so, including that mandatory hooks were
not run. After finishing, do the same for `hooks.after_converge`.

## Principle

Append-only. The one write this command makes is a new group at the end of tasks.md. It changes no
existing task, no spec, no plan and no code.

## Steps

These steps are the default route. An agent may reach the result they leave another way (parallel
readers, competing designs, several reviewers), provided it leaves the same record.

1. Run `{SCRIPT}` from the repository root and parse FEATURE_DIR. Read spec.md, plan.md and tasks.md.

2. For each outcome, read the code the plan and tasks name for it and decide whether it is reached:
   the behaviour exists and its check exists. Judge by intent, as verify does: an outcome whose behaviour
   and evidence exist in another form than its check's wording is reached. A gap is given a task only when
   it is a defect or a coverage gap where it can happen with today's code and inputs, and its wrong handling
   would be noticed or would miss the intent; anything else is reported. Where the spec's Results section
   already records a run,
   use it rather than guessing. Note what is missing, by outcome.

3. Note ticked tasks whose change is not in the code, and code the plan names that serves no outcome.
   Report these; do not untick or remove anything.

4. If nothing is missing, leave tasks.md untouched. Otherwise append a `## Convergence` group (numbered
   `## Convergence 2` and so on if one exists) with one task per gap, continuing the T### sequence, in
   the same format: `- [ ] T### [O#] Description with file path`, following this rule.
   Seen failing: an automated check this work adds counts once it has been seen to fail on its own
   assertion, not on a compile error or a failure elsewhere, with the behaviour its outcome names absent or
   broken: run before the change, or run with that behaviour reverted or broken. Breaks for one suite may
   share one run, since each failing assertion names its case; a break that cannot be scripted is applied by
   hand once and undone afterwards. For a `Never:` check, that behaviour is the code that prevents the
   failure. An `Unchanged:` check also passes before and after the change. A check that only shows something
   exists (a file written, a value constructed, a call returning success) does not count. A check that no
   partial break can isolate (it fails only with the feature removed) may stand when it asserts the
   outcome's value, not mere success, with the reason on its task's note; it is reported as not seen
   failing. A check not worth keeping is dropped rather than kept green; dropping one of the spec's checks
   is a loosening (see Changing the target). Add no verification
   task; verification runs after implementation as a hook.

## Report

Per outcome: reached, or what is missing and the task appended for it. The other findings from step 3.
The next step: `__SPECKIT_COMMAND_IMPLEMENT__`.
