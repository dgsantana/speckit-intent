# 0021. The outcome is the target, the route is the agent's

Status: active
Date: 2026-12-02

## Intent

A spec fixes what must hold when the work is done, and leaves how to get there to the agent doing it. The
same spec can then be built by an agent that can run parallel sub-agents and by one that cannot, and both
leave the same record.

## Decision

- **The target is fixed.** These stay the same on every agent:
  - outcomes, each with the check that shows it holds;
  - results recorded only from running those checks;
  - a decision record for a choice that binds beyond the feature;
  - the target hash on a `normal` spec, with a Target changes line for every edit;
  - the user decides: a loosening, the scope, and what lands.
- **The route is the agent's.** Each command states the result its step must leave. The steps it lists are a
  default for an agent with no better way, not a procedure to follow word for word. An agent that can
  orchestrate sub-agents (parallel readers, competing designs scored by judges, reviewers who try to refute
  each finding) may use them at any step. A route that only one agent can take is acceptable when the record
  it leaves is the same. Writing code stays in one context by default: the route may split it across agents
  only for small, self-contained pieces, and only when the user agrees.
- **A `small` spec keeps its plan and tasks files as short as the work allows.** Spec Kit's own scripts
  require both before `tasks` and `implement` run. The plan is Approach and Changes, as before; the tasks are
  one per outcome unless the work needs an order.
- **Seen failing stays as 0018 and 0019 set it**, for every automated check the work adds. What changes is
  its cost: breaks for one suite may share one run, since each failing assertion names its case, and a break
  that cannot be scripted is applied by hand once and undone afterwards.
- **Verify runs a check from a context that did not build the work once per spec**, by default: when no
  Results row is yet checked by `builder + independent` or `independent` (amends 0016's opt-in). How many
  agents, and how they are arranged, is the agent's choice: one sub-agent, or reviewers with different lenses
  whose findings others try to refute. Only a defect or a real coverage gap that survives changes a result (as in 0019). An agent that
  cannot start a sub-agent says so, and the user decides whether to get a check another way. A verify that
  itself runs in a context that did not build the work is that check; its rows say `independent`.
- **Limits on the route belong to the project.** The number of agents at once, and what must not run in
  parallel (builds, test suites on a shared workstation), are written in the project's own instructions, not
  in the preset.

## Rejected

- Write workflows into the commands: agents without orchestration cannot run them, and the commands would
  fork per agent.
- Keep the fixed route and add optional workflow steps: two routes to maintain, and the rigid wording that
  caused lock-ups stays.
- Drop the records as well, and send a plain prompt: the article that prompted this measures task completion.
  It does not measure whether a reader can follow the work a year later, which is what the records are for.
- Several independent reviews by default: a cost every agent pays, whether or not the project wants it.
- Require seen failing for a bug fix only, and accept any other check that asserts the outcome's value: the
  adopting projects' suites have caught regressions on refactors, and a check never seen failing can pass on a
  broken setup (a missing world, a subsystem never started) and give false
  safety exactly when a refactor relies on it. The cost is cut by batching breaks instead.
- Skip plan.md and tasks.md for a `small` spec: Spec Kit's `check-prerequisites` and `setup-tasks` scripts
  refuse to run without them, and patching core scripts is a fork to maintain.
- An independent check on every verify run: the `after_implement` hook runs verify after each convergence,
  so the check would repeat on every fix. Once per spec, unless asked again.

## Evidence

- measured (a geospatial server project, 2026-11-27): one independent reviewer found defects in each of three
  changes, which the builder had missed; the target hash caught a Results update that overwrote Outcomes rows
  (0020).
- reported by the user (an Unreal project, 2026-12-02): its automation suites, each seen failing when added,
  have caught regressions introduced by refactors.
- documented, not checked here: Zmiev, "The bitter lesson ate your AI factory" (2026-10-26) argues that each
  model release makes fixed workflows useless, and cites measurements in which testing instructions and TDD
  prompts made agents worse.
- assumption: reviewers with different lenses and refuters find more real defects than one reviewer, at a
  cost the user accepts. To be measured on the first spec built this way.

## Revisit when

- A spec built by an agent's own route leaves a record a later reader cannot follow.
- The measurement above shows a panel finds no more real defects than one reviewer.

## Changes to the commands

- `specify`, `plan`, `tasks`, `converge`, `verify`: one sentence under Steps marks them as the default route.
  `implement` is Spec Kit's own command and is not changed.
- `tasks`: a `small` spec gets one task per outcome unless the work needs an order.
- `tasks`, `converge`, `analyze`, `verify`: the shared seen-failing rule gains the sentence on batching breaks.
- `verify`: the independent check runs once per spec, arranged by the agent; the Report says how. A verify
  run from a context that did not build the work is the check, and writes `independent`.
- README: the target and the route, and the independent check by default.
