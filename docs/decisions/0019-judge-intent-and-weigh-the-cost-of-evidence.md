# 0019. Judge intent, and weigh the cost of evidence

Status: active
Date: 2026-11-27

## Intent

A spec makes work better without making it slower than the risk warrants: verify says whether the work
does what each outcome is for, the work it asks for fixes defects and real risks, and checks cost what the
risk is worth.

## Decision

- **Verify judges intent.** Evidence that shows an outcome holds counts even when its form differs from
  the check's wording (another test of the same behaviour, the same path reached through a different
  call), provided it goes through what the outcome names. Pass is the check or named equivalent evidence
  meeting its threshold. Partial is met in part or a real risk left unshown; this reverses 0014's "Partial
  also covers an outcome proven in a different form than claimed". Verify still lowers no threshold and
  drops no outcome.
- **Findings are sorted** as defect (fix), coverage gap (evidence missing for a real risk; name it) or
  wording (the check's text and the evidence's form differ; record it, change no result). The independent
  check sorts its findings the same way, and only a defect or a real coverage gap it finds changes a
  result; this amends 0016's rule that an independent failure is Fail or Partial. Converge gives tasks to
  defects and real gaps only.
- **One test for "real".** An edge case, a coverage gap or a converge task counts when it can happen with
  today's code and inputs, and its wrong handling would be noticed or would miss the intent. Edge cases
  are notes for the builder otherwise; this narrows 0008's rule that an edge case whose wrong handling
  would miss the intent becomes an outcome.
- **Checks name the kind of evidence and its threshold,** not a particular test's name, call path or call
  order, unless the outcome is about that path. The cheapest evidence that can show the outcome is chosen;
  a slow check (an end-to-end run, a packaged build) only where cheaper evidence cannot show it, and in the
  last group of tasks rather than after each one.
- **Seen failing keeps its force** with one release (amends 0018): a check that no partial break can
  isolate, failing only with the feature removed, may stand when it asserts the outcome's value rather than
  mere success, with the reason on its task's note, and is reported as not seen failing. A check not worth
  keeping is dropped rather than kept green; dropping one of the spec's checks is a loosening and goes
  through Changing the target. The wording is identical in the four commands, and the test now covers it.
- **`small` is the default size** (amends 0011), whatever the number of files; `normal` for work that adds
  an interface, data shape, dependency or decision others build on, or that needs checkpoints a person
  reviews between groups of tasks. A large mechanical change can therefore be small and carry no target
  hash; the checkpoint trigger keeps the stop-and-ask rules where a person reviews along the way.

Project rules may tighten or specialise any of this (an Unreal project naming its tiers of evidence, for
example) in their own planning and testing guidance.

## Rejected

- Keep judging against the check as written: verify then marked outcomes Partial for calling one public
  entry point rather than another that reaches the same code, and for not proving an order among event
  handlers that no frame can observe; the convergence that followed fixed sentences, not behaviour.
- Treat every listed edge case as an obligation: the same spec gained code and a test for a level that no
  longer existed, because an edge case named it.
- Drop seen failing for slow checks: a test that never fails proves nothing; the release covers only checks
  no partial break can isolate, asserting a value, with the reason written down.
- Release a check whenever breaking it is impractical: that readmits existence-only checks, which fail only
  when the whole feature is reverted, the case 0018 excludes.
- Size by file count: a mechanical change touching many files carried the full normal ceremony with no
  decision anyone would build on. Normal stays for what others build on, and for work reviewed in stages.
- Let the plan pick any check and rerun slow ones per fix: the cost of a packaged run repeated after each
  small fix was most of a day in the evidence below, and confirmed nothing the first run had not.

## Evidence

- measured: one Unreal spec (load progress, 2026-11-27) had seven outcomes and about ten packaged runs of
  ten minutes each; the first independent verify marked five outcomes Partial, with about half of its
  findings wording or edge cases that could not happen, and three real defects among them.
- measured: the same spec's re-verify by intent passed all seven outcomes and still reported two real
  coverage gaps, so judging intent did not hide what mattered there.
- assumption: other projects with slow builds (game engines, large native code) see the same cost; fast
  projects lose nothing, since their cheapest evidence is already the test suite.

## Revisit when

- A verify by intent passes work that later fails in a way its outcome named.
- Small changes turn out to need the normal path (0011's trigger), for example a large small change that
  moved its target unnoticed.
