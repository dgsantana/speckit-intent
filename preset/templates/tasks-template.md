# Tasks: [FEATURE NAME]

**Spec**: [link to spec.md] | **Plan**: [link to plan.md]

Format: `- [ ] T### [P?] [O#,...] Description with file path`. `[P]` marks a task that can run in
parallel with its neighbours; `[O#]` names the outcomes it serves. A task that proves an outcome names
the check it adds or runs. The task that completes a check's change carries an indented line saying how
the check was seen failing: what was reverted or broken, and the assertion that failed, or why it stands
without. A compile error, a failure elsewhere, or a check that only shows something exists does not count.
A slow check (an end-to-end run, a packaged build) runs once, in the last group, not after each task.

## When to stop and ask

<!-- Normal size only; a small change removes this section. Building reads it here. -->

The constitution, the spec's Outcomes, Decided and Constraints, and decision records belong to the user;
the plan and these tasks belong to the builder, and are the ones fixed when they disagree with the
user's. A task
found wrong while building is corrected here, in place, with an indented line under it saying why: the
outcome decides. Stop
and ask the user once, only for: **ambiguity** (an outcome reads two ways that lead to different work),
**conflict** (two things the user owns disagree, or a decision record would have to be replaced),
**target** (an outcome must be loosened), an **irreversible** action, or being **stuck** after several
attempts. Decide everything else. Write each answer into the spec, a decision record or the plan; an
answered question is not asked again.

Also stop at each `Checkpoint (user review):` line: report what the group built and what to try, and
wait for the user's word before the next group. Record what they saw, with the date and the commit,
in an indented line under the checkpoint; fix what they raise in the group before going on.

## [Group name, e.g. the first outcome reached end to end]

- [ ] T001 [O1] [Test that holds O1, in path/to/test]
- [ ] T002 [O1] [Change that makes it pass, in path/to/file]

<!-- Large features only: a review point after a group a person can try end to end. -->
Checkpoint (user review): [what to try, and what to look for]

## Done

Verification is not a task: the intent extension checks or carries every outcome after `implement` and writes
the spec's Results. If these tasks were done outside `implement`, run the intent extension's verify
command before calling the work done. Results are written only by it; a task note links to a Results
row rather than repeating its numbers.
