# speckit-intent

A Spec Kit preset and two extensions that keep Spec-Driven Development pointed at outcomes. A spec says
what must be true when the work is done and how each part of that is checked; the plan and tasks stay
short; verification records what was actually observed. Extra documents (research, data model,
contracts, quickstart) are written only when they carry something the work depends on.

It follows the shape of [IntentSpec](https://intentspec.org/) (goal, outcomes, constraints, edge cases,
verification, evidence) inside Spec Kit's own files and commands, so the CLI, agent integrations,
branch hooks and anything that reads `tasks.md` keep working.

| Component | Kind | What it changes |
|---|---|---|
| `preset/` (`intent`) | Preset | Replaces `spec-template`, `plan-template`, `tasks-template` and the `specify`, `clarify`, `plan`, `tasks`, `analyze`, `converge`, `checklist` commands with outcome-first versions |
| `extensions/intent` | Extension | Adds `speckit.intent.verify` and runs it after `implement` |
| `extensions/companion` | Extension | Adds `speckit.companion.show`: visual questions in a local browser tab, each settled choice recorded in the spec or plan |
| `extensions/feature-id` | Extension | Names feature directories `<yyyyMMdd>-<hash>-<slug>` instead of `NNN-slug`; allocator, audit and migration scripts |

Core `implement` and `constitution` are untouched. So is `taskstoissues`: core up to Spec Kit 1.2, and
from 1.3 the opt-in `github` extension (`specify extension add github`, command
`speckit.github.taskstoissues`); the `[O#]` labels stay in issue titles. `clarify`, `analyze` and
`converge` are replaced because the core versions inventory `FR-###`, `SC-###` and user stories and
write answers into those sections, which an intent spec does not have. `checklist` is replaced because
the core version asks its questions as a table of lettered options to type back.

Every command that asks the user something carries the same "Asking the user" rule: use the agent's
structured question tool when it has one (`AskUserQuestion` in Claude Code), one decision per question
with the recommendation first, and propose an order rather than asking the user to rank a list. Spec Kit
(checked up to 1.4.0) has no notion of such tools, so without this the agent prints tables and waits for
a typed letter.

## Why replace instead of compose

Spec Kit presets can prepend, append or wrap core commands. A short preamble on top of a 345-line core
command leaves the agent two sets of instructions to reconcile, and in practice it drifts back to the
heavier one. The replaced commands are deliberately small and keep what other tools rely on: the
setup scripts, hook dispatch, `.specify/feature.json`, and the `- [ ] T### ...` task format. The cost is
that upstream changes to the replaced commands do not flow in; review the Spec Kit changelog on upgrade.

## The artifacts

**spec.md**: frontmatter `id`, `size` (`small` or `normal`) and `status` (`draft`, `verified`, `partial`,
`failed`, and `dropped` set by hand); Goal; an Outcomes table where every outcome carries its check, with
behaviour that must not change written as `Unchanged:` outcomes and ways the intent could still be missed
as `Never:` outcomes; Decided, for choices the user made that the work follows; Constraints; Out of scope;
Edge cases; Evidence tagged `measured`, `documented` or `assumption`; at most three Open questions; Target
changes, logged when Outcomes or Constraints change after planning; Results, written only by
verification, including a person's observation when that is the check.

**plan.md**: Approach (interfaces and pseudo-code, no implementations); Changes mapped to the outcomes
they serve; Choices that are hard to reverse, with the rejected alternative; Risks; links to any
supporting document and why it exists.

**tasks.md**: `- [ ] T### [P?] [O#,...] Description with file path`, grouped so each group reaches an
outcome end to end. An automated check counts once it has been seen to fail on its own assertion (not a
compile error) with the behaviour its outcome names absent or broken, and the task records how.
Verification is not a task: the intent
extension runs it after `implement`.

**Results** (written by `speckit.intent.verify`): per outcome Pass, Fail, Partial or Not run, with the
evidence, the code checked and who checked it. Verify judges each outcome by its intent: evidence of
another form than the check's wording counts, and a difference nobody could notice is wording. It sorts
findings as defect, coverage gap (a real risk left unshown) or wording; `converge` gives tasks to the first
two only. A defect against what an outcome already says is fixed under it as it stands; only behaviour no
outcome states changes the target. Verify changes no code; its report sends failures to `converge` and
`implement` (see `extensions/intent/commands/speckit.intent.verify.md` and decisions 0019 and 0020).

**Cost of evidence.** A check names the kind of evidence and its threshold, not a particular test or call
path, and is the cheapest that can show its outcome. A slow check (an end-to-end run, a packaged build)
is named only where nothing cheaper can show the outcome, and runs once at the end. A later verify re-runs
only the checks whose reach the commits since changed, and carries the rest from their commit. Edge cases are notes
for the builder; one becomes an outcome only when it can happen today and would be noticed. A project can
specialise this in its own planning and testing guidance, for example naming its tiers of evidence.

**Two sizes.** `specify` labels each change `small` by default (a bug fix, or any change that adds no
interface, data shape, dependency or decision others build on, however many files it touches) or
`normal`, says why, and the user can override it. A small change gets a spec of Goal, Outcomes and Results
(for a bug, a single
`Never:` outcome), a plan of Approach and Changes, and none of the target hash, decision records or stop
rules below. In both sizes, every section that would be empty is left out.

An outcome or its check can change after the spec is written, when planning, tasking or verification
shows it was wrong. Tightening it, or correcting a check that tested the wrong thing, is recorded in the
spec and needs no approval. Loosening it (dropping an outcome or lowering a threshold) needs the user's
confirmation first: otherwise the agent can make the work pass by moving the target.

For a normal change, `plan` records a hash of the spec's Outcomes and Constraints (`target_hash`,
computed by the `target-hash` script). Any later edit to them adds a line to the spec's Target changes section
and re-records the hash; `analyze` and `intent.verify` report a change that no line explains, and carry
on. This detects a moved target; it does not prevent one, and it never stops the work.

A normal `tasks.md` carries a short "When to stop and ask" section, read by whoever builds from it:
`implement`, or an agent resuming from the task list. The constitution, the spec and decision records
belong to the user; the plan and tasks belong to the builder and give way when they disagree, and a task
found wrong is corrected in place with one line on why. The build stops for the user only for ambiguity,
a conflict between things the user owns (including replacing a decision record), a loosened target, an
irreversible action, or being stuck. Each answer is written into the files and not asked again. A task
that depends on an assumption measures it first.

Results are written only by `intent.verify`. If tasks are done outside `implement`, its hook does not
run; `tasks.md` ends by saying to run verify then, and `analyze` flags ticked tasks without verified
Results. An outcome's measured result lives in Results; other files point to its row. Measurements taken
before the change, which motivated it, stay in Evidence.

`intent.verify` is run by the agent that built the work. Once per spec it also has a context that did not
build the work try to show it fails: one fresh, read-only sub-agent by default, or a panel of reviewers
whose findings others try to refute, where the agent can run one. Adding `independent` to its input asks
for another such check.

The outcomes with their checks, the Results, the decision records, the target hash and the user's
decisions are the target, and they are the same on every agent. Each command's steps are the default
route to it; an agent that can orchestrate sub-agents may take another, provided it leaves the same
record (decision 0021). Writing code stays in one context unless the user agrees to split a small,
self-contained piece. A verify that runs in a context that did not build the work is itself the independent
check, and its rows say `independent`. Seen failing is unchanged: every automated check the work adds is seen
to fail once, and breaks for one suite may share one run.

## Install in a project

To have an agent do it, open the agent in the project's root and paste:

```text
Install speckit-intent in this project. Clone it with
  git clone https://github.com/dgsantana/speckit-intent.git "$HOME/.speckit-intent"
(or update an existing clone with git -C "$HOME/.speckit-intent" pull --ff-only), then follow the
"Install in a project" section of "$HOME/.speckit-intent/README.md" step by step.
```

The steps below are written to be followed as they stand, by a person or an agent:

- Run every command from the project root. On Windows run them in PowerShell 7 (`pwsh`); on Linux and
  macOS in bash. Where a step shows a `powershell` and a `bash` block, run the one for that shell.
- Where a step says to ask the user, ask with the agent's question tool if it has one, recommendation
  first. If the user cannot be asked, take the default the step names and say so in the report.
- Commit nothing; the user decides that after step 9.

1. **Check the tools.** Run each command; the version must be at least the one shown.

   | Command | Needs | If missing or older |
   |---|---|---|
   | `git --version` | any | install Git |
   | `pwsh --version` | 7.2 | Windows only: install PowerShell 7: <https://learn.microsoft.com/powershell/scripting/install/installing-powershell> |
   | `perl -v` | 5.10 | Linux and macOS only; it ships with Git and with the system |
   | `specify --version` | 1.1.1 (tested up to 1.4.0) | `uv tool install specify-cli`, or `uv tool upgrade specify-cli`; without `uv`, install it first: <https://docs.astral.sh/uv/getting-started/installation/> |
   | `node --version` | 18 | needed only for the visual companion; see step 4 |

   If Git, PowerShell (Windows), Perl (Linux, macOS) or Spec Kit is missing or too old, stop and tell the user what to install. Do not
   install system software without asking.

2. **Set up Spec Kit, if it is not set up.** If `.specify/integration.json` exists, go to step 3.
   Otherwise ask the user which agent integrations the project uses, by Spec Kit's names
   (`specify integration list` shows them all; Claude Code is `claude`, Codex CLI is `codex`, GitHub
   Copilot is `copilot`). Order does not matter for speckit-intent; the first becomes Spec Kit's
   default. Default if the user cannot be asked: the integration of the agent running these steps; if
   none in the list matches it, stop and report that.

   ```powershell
   specify init --here --force --non-interactive --integration <first> --script ps
   specify integration install <each further one>
   ```

   ```bash
   specify init --here --force --non-interactive --integration <first> --script sh
   specify integration install <each further one>
   ```

   The script type decides which form of the extension scripts the commands run: `ps` the PowerShell
   ones, `sh` the bash ones. A team on both picks one; `pwsh` runs on Linux and macOS too.

   `--here` in a folder that has files needs `--force`, and without `--non-interactive` the command
   cancels itself when no one answers its prompt and still exits 0. `--force` writes Spec Kit's files
   into the folder: `.specify/` and each integration's command folder (for example `.claude/skills/`,
   `.agents/skills/`, `.github/skills/`). If `.specify/` or one of those command folders already exists,
   ask the user before running the commands, and stop if the user says no. Other content of `.claude/` or
   `.github/` (settings, workflows) does not count.

   Check that `.specify/integration.json` now exists and lists every integration under
   `installed_integrations`; do not rely on exit codes here. `specify integration install` uses the
   project's script type; it needs no `--script`. It may refuse with "Installing multiple integrations
   is only automatic when all involved integrations are declared multi-install safe" (Copilot does):
   run the same command again with `--force`. That message also suggests `specify integration switch`;
   never run it, because it replaces the default integration. After `--force` it may warn that shared
   infrastructure paths already exist and suggest `specify init --here --force` or
   `specify integration upgrade --force`: that warning is expected; do not run either.

3. **Get the clone.** If `$HOME/.speckit-intent` does not exist, clone it; if it does, update it:

   ```text
   git clone https://github.com/dgsantana/speckit-intent.git "$HOME/.speckit-intent"
   git -C "$HOME/.speckit-intent" pull --ff-only
   ```

   The install copies what it needs into the project; the clone is used only to install and update.

4. **Choose the extensions.** Ask the user the questions that apply:
   - Dated feature IDs (`feature-id`)? Recommended when more than one person or agent opens specs on
     separate branches; for a single author, leave it out with `-NoFeatureId` (`--no-feature-id` in bash). Count the authors with
     `git shortlog -sn --all`: recommend it for more than one, and recommend leaving it out for one. If
     the user cannot be asked, follow that recommendation.
   - Visual companion (`companion`)? Shows layouts and diagrams in a browser tab while specifying;
     needs Node.js 18. Leave it out with `-NoCompanion` (`--no-companion` in bash). Default: install it if step 1 found Node.js 18
     or later. If Node.js is missing or older, do not ask: leave it out and tell the user why.

5. **Run the installer once**, adding each switch chosen in step 4. The two switches are independent;
   with neither, both extensions are installed. Run one command only: a second run with different
   switches removes the extensions the first one installed.

   ```powershell
   pwsh -NoProfile -File "$HOME/.speckit-intent/install.ps1" [-NoFeatureId] [-NoCompanion]
   ```

   ```bash
   "$HOME/.speckit-intent/install.sh" [--no-feature-id] [--no-companion]
   ```

   Read the result from its last line and its exit code:
   - `RESULT: installed for: <integrations>` and exit code 0: the installer has checked that every
     integration has the intent commands. Check that the list matches `installed_integrations`.
   - `RESULT: incomplete; ...` and exit code 2: the integrations after `skipped:` still have the core
     commands. The lines starting with `skipped <integration>:` say why; report them to the user as
     printed.
   - Any other exit code: the installer failed; report its output.

6. **Check the template.** The `TEMPLATE_CONTENT` that
   `.specify/scripts/powershell/resolve-template.ps1 spec-template -Json` (or
   `.specify/scripts/bash/resolve-template.sh spec-template --json`) prints contains `## Outcomes`.

7. **Check the constitution.** Read `.specify/memory/constitution.md`. If it is still Spec Kit's
   unfilled template (headings like `[PRINCIPLE_1_NAME]`, with example principles in comments), it has
   no rules: say so, and suggest the user fills it in later with the `constitution` command. Otherwise
   list for the user each rule that demands artifacts this preset makes optional or does not use: a
   research file or data model for every feature, `FR-###` requirements, user stories, a decision record
   for every choice. Suggest loosening them in the same change; edit nothing without the user's
   go-ahead.

8. **Check existing specs**, if `feature-id` was installed and `specs/` exists:

   ```powershell
   pwsh -NoProfile -File .specify/extensions/feature-id/scripts/powershell/new-feature-id.ps1 -Verify
   ```

   ```bash
   .specify/extensions/feature-id/scripts/bash/new-feature-id.sh --verify
   ```

   It prints JSON. `FAILURES` empty and exit code 0 means every directory is fine; each entry in
   `FEATURES` has a `STATUS` of `ok` or `legacy`. Otherwise report the `FAILURES` entries and their
   `STATUS`. Migrating legacy names is a separate decision for the user
   ([Moving an ongoing project](#moving-an-ongoing-project-from-nnn--numbering)), never part of the
   install.

9. **Report.** Show the user `git status --short`. `.specify/feature.json`, which `specify` rewrites on
   each run, is local state rather than part of a spec; projects may git-ignore it. The install adds or
   changes `.specify/` and each integration's command folder (the folders the installer printed in step 5,
   plus the default integration's, such as `.claude/skills/`); a fresh Spec Kit setup also adds the
   integration folders themselves. These are meant to be committed so the whole team gets the same
   commands. Spec Kit may suggest adding agent folders to `.gitignore` because they can hold personal
   settings and credentials: commit the command folders, and if personal files such as
   `.claude/settings.local.json` appear in `git status`, point them out so the user can ignore them. On
   Windows with `core.autocrlf=true`, files can show as modified while `git diff` is empty: only their
   line endings differ, and `git add` clears them with nothing to commit. To upgrade Spec Kit later, see
   "Upgrading Spec Kit" below. Committing is the user's call. Start a new agent
   session if the new commands do not appear.

### How the installer works

Use the script rather than `specify preset add` directly. Spec Kit (checked up to 1.4.0) registers
preset and extension commands for the active integration only, so a project with omp, Claude Code and
Codex installed would get the intent commands in one of them and keep the core ones in the others. The
script installs through Spec Kit for the default integration, renders each other integration in a
temporary copy of the project, and brings back only this repository's command files. It also turns
development-mode symbolic links into ordinary files, so the result can be committed, and ignores the
`.specify-dev` staging folder.

Commands are materialised at install time: rerun the script after updating the clone, after
`specify integration upgrade`, or after adding an integration. It is safe to run repeatedly; an extension
left out with `-NoFeatureId` or `-NoCompanion` is removed, hooks included, if an earlier run installed
it. An integration for which Spec Kit renders no intent command is reported as skipped, not installed.

Each run overwrites `.specify/presets/intent/` and the extension folders under `.specify/extensions/`.
A project change to an intent template does not belong there: put the whole changed template in
`.specify/templates/overrides/<name>.md`, which Spec Kit resolves above every preset. That copy no
longer receives changes to the intent template, so compare it after each update.

### Upgrading Spec Kit

After `uv tool upgrade specify-cli`, the project still has the old core scripts in `.specify/scripts/`.
To refresh them:

1. Start from a clean `git status`, so the upgrade's changes can be reviewed.
2. Run `specify integration upgrade <integration> --force` for each installed integration. Without
   `--force` it always refuses: it sees this repository's commands as files modified since installation,
   and it exits 0 without upgrading.
3. Run the installer again (step 5).
4. Check the template again (step 6), and review `git diff`.

Between steps 2 and 3, every integration except the default one has the core commands again; step 3
puts the intent commands back. On a test project upgraded from 1.1.1 to 1.4.0, and on five live
projects with Claude, Codex and omp installed, in PowerShell and bash, this refreshed the core scripts,
kept the verify hook, left the default integration unchanged, and removed the core `taskstoissues`
command (see above).

`--force` overwrites files, so an agent in auto mode may be refused permission for step 2. A person then
runs it, for example by typing `! specify integration upgrade claude --force` in Claude Code.

Projects that set rules in `.specify/memory/constitution.md` keep them; the commands read it. That is why
step 7 checks it: a rule there that demands artifacts this preset makes optional gives the agent two
conflicting instructions again.

## Feature IDs

Sequential IDs make the next number a function of what one person can see. Two branches that cannot see
each other take the same number, and neither is wrong. A dated ID derives its hash from the feature's
name: two features collide only when they are given the same name, which is worth knowing.

```text
20260918-92526bb-standard-geospatial-formats
```

The hash is SHA-1 over the slug, truncated to 7 hex characters and widened only if a different slug in the
same tree holds that prefix. It is always produced by the script, never written by hand or by a model.
It adds no uniqueness the slug does not already have; it is a short, stable handle for the feature in
commit messages and conversation, the way a short git hash is, and it lets the audit catch a slug edited
by hand. Widening depends on what the allocating branch can see, so in theory two branches could pick
different lengths for the same slug; at 7 hex characters a prefix clash between different slugs is
roughly one in 268 million per pair.

The audit fails any directory whose hash does not match its own slug, and any slug used by more than one
directory. The second is how two branches that started the same feature on different days find out at
merge time.

Use it on repositories where more than one person or agent opens specs on separate branches. A
single-author repository gains little.

### Allocate and audit

The extension runs the allocator as the mandatory `before_specify` hook, so a normal `specify` run needs
nothing extra. Directly:

```text
pwsh -NoProfile -File .specify/extensions/feature-id/scripts/powershell/new-feature-id.ps1 -Name "<feature name>"
pwsh -NoProfile -File .specify/extensions/feature-id/scripts/powershell/new-feature-id.ps1 -Verify
.specify/extensions/feature-id/scripts/bash/new-feature-id.sh --name "<feature name>"
.specify/extensions/feature-id/scripts/bash/new-feature-id.sh --verify
```

The bash scripts take the same options in `--kebab-case` (`-Apply` is `--apply`, `-AllowDirty` is
`--allow-dirty`) and print the same JSON.

### Moving an ongoing project from NNN- numbering

This covers Spec Kit's `timestamp` numbering (`yyyyMMdd-HHmmss-slug`) as well; a timestamp directory
keeps the date in its name.

Existing `NNN-slug` directories keep working without migrating: the audit reports them as legacy, the
allocator only creates dated IDs, and the two coexist. Migrating renames them so the register reads one
way.

1. **Pick the moment.** Run it on the integration branch (`dev`, `develop`), with no uncommitted work.
   Open feature branches are easiest to bring across when they are few. If you have just installed or
   reinstalled speckit-intent, commit that first: the install changes tracked files, and `-Apply`
   refuses a tree with tracked changes.
2. **Dry run**, and read the list of renames and of files whose references will be rewritten:
   ```text
   pwsh -NoProfile -File .specify/extensions/feature-id/scripts/powershell/migrate-feature-ids.ps1
   .specify/extensions/feature-id/scripts/bash/migrate-feature-ids.sh
   ```
   Dates come from the oldest commit on any branch that added each `spec.md`, so every branch derives the
   same names. Changelogs and `history/` folders are left alone (`-Keep` changes the patterns), because
   they describe what happened under the old names. Installed tool files under `.specify/extensions/` and
   `.specify/presets/` are never rewritten.

   Short references such as `specs/021` are rewritten too, when one directory has that number. Listed
   under UNRESOLVED, for a person to fix: prose ("spec 021", "specification 021"), a number two
   directories share, a path into another tree (`../other/specs/021`), and a `specs/NNN-slug` that names
   no directory here (a spec planned but never created).

   If the repository's documents cite another repository's specs, pass `-Foreign '<pattern>'` (for
   example `'ACME|AcmeCorp/'`). A reference written right after the pattern (as in
   `` `AcmeCorp/acme` `specs/001` ``) is left alone and listed under FOREIGN, since the number may be theirs;
   update those from the other repository's mapping file once it migrates. Elsewhere on the same line,
   references are still rewritten.
3. **Apply and commit** the renames, the rewritten references and `.specify/feature-id-migration.json`
   together, as one commit that does nothing else:
   ```text
   pwsh -NoProfile -File .specify/extensions/feature-id/scripts/powershell/migrate-feature-ids.ps1 -Apply
   pwsh -NoProfile -File .specify/extensions/feature-id/scripts/powershell/new-feature-id.ps1 -Verify
   .specify/extensions/feature-id/scripts/bash/migrate-feature-ids.sh --apply
   .specify/extensions/feature-id/scripts/bash/new-feature-id.sh --verify
   ```
4. **Bring open feature branches across.** Either merge or rebase the integration branch into them (git
   follows the renames), or run the same migration on the branch after the mapping file has reached it.
   The mapping is authoritative, so the branch takes identical names and the later merge is a no-op
   rename. A spec created only on that branch is renamed by date from history as usual.
5. **Leave branch names alone.** A branch called `007-streaming-raster-ingest` keeps its name until it
   merges; `.specify/feature.json` is what points tools at its spec, and the migration rewrites it.
   New branches take the dated ID.

Going forward: start every spec through `specify` (the hook allocates the ID), never type an ID, and run
`-Verify` when reviewing a branch that adds or renames a spec.

### Renaming a feature

Rename the slug deliberately, run the allocator for the new name, move the directory to the ID it
returns, update references, and run `-Verify`. Do not change the date: it records allocation, not
status.

## Decision records

A plan's Choices record what was chosen for that feature and what was rejected. A choice that binds
beyond the feature also gets a decision record, so it is found by the next feature rather than buried in
an old plan. `plan` writes it into the project's existing decisions folder, in its format, when there is
one (`docs/decisions`, `docs/adr`, `adr`, `doc/adr`). Otherwise it asks once whether to keep records in
`docs/decisions/`, and remembers the answer in `.specify/intent.json`. Records there are
`<yyyyMMdd>-<slug>.md` from the preset's `decision-template`: intent, decision, rejected alternatives,
evidence tiers, and a concrete trigger for revisiting it. Small changes write no records. `intent.verify` reports a result that contradicts a linked record's
evidence or meets its trigger.

## Visual companion

When a question during `specify`, `clarify` or `plan` is clearer shown than described (a layout, a
diagram, visual options side by side), the agent offers a browser tab once, then writes screens to it and
reads the user's clicks back. Each option on a screen is a working prototype the user can try (select a row,
fold a group, type in a field) before choosing it with its own Choose control. The server is Superpowers' visual companion (MIT, see
`extensions/companion/NOTICE`), changed to make no request outside the local server and started by a
PowerShell or bash launcher. What it adds over the original is the trail: a choice the browser settles is written
into the spec or the plan's Choices, with the options not taken as rejected alternatives, and the deciding
screen is copied to `<feature>/design/`. Session files under `.specify/companion/` stay out of git.

## Tests

```text
pwsh -NoProfile -Command "Invoke-Pester -Path tests"
```

Requires Pester 5.5 or later (`Install-Module Pester -Scope CurrentUser`) and Node.js for the companion
tests.

The bash ports are held to the PowerShell scripts by a parity suite, which runs both on identical
throwaway projects (PowerShell in a container) and compares their JSON, exit codes and rewritten files:

```text
tests/parity/parity.sh
```

It needs bash, perl, git, jq and podman.

## Decisions

Choices about this repository, with what each protects and the alternatives rejected, are in
[docs/decisions](docs/decisions/README.md).

## Layout

```text
install.ps1      installs into the current project, for every integration
install.sh       the same, in bash
preset/
  preset.yml
  commands/      speckit.{specify,clarify,plan,tasks,analyze,converge,checklist}.md
  templates/     spec-template.md, plan-template.md, tasks-template.md, decision-template.md
extensions/
  intent/        extension.yml, commands/speckit.intent.verify.md,
                 scripts/{powershell,bash}/target-hash.{ps1,sh}
  companion/     extension.yml, NOTICE, commands/speckit.companion.show.md,
                 scripts/companion/ (vendored server), scripts/{powershell,bash}/{start,stop}-companion.{ps1,sh}
  feature-id/    extension.yml, commands/speckit.feature-id.allocate.md,
                 scripts/powershell/{feature-id-lib,new-feature-id,migrate-feature-ids}.ps1,
                 scripts/bash/{FeatureIdLib.pm,new-feature-id.sh,migrate-feature-ids.sh}
tests/           Pester tests for the scripts and for consistency across commands;
                 parity/ holds the bash-versus-PowerShell suite
docs/decisions/  decision records for this repository
```
