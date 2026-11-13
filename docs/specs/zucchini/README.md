# Zucchini

A scenario runs named steps that share one spec.

Read with the [parent spec](../README.md), whose key terms (K1 to K16) this child uses.

Background: [Website: zucchini](https://mocktomata.github.io/website/docs/zucchini).

## Use cases

### UC10 — Compose a test from reusable steps (A1.6)

- **Trigger**: the test author defines steps by clause once, and writes scenarios that run them.
- **Entry points**:
  - Library, primary: `defineStep(clause, handler)` and `scenario(specName, options?)`, whose result gives
    `ensure()`, `setup()`, `run()`, `teardown()`, `spec()`, `mode`, `done()`, `ignoreMismatch()`, and `maskValue()`.
  - Library: `defineParameterType()`, to add a kind of parameter a clause can hold.
  - Library: `scenario.live`, `scenario.save`, `scenario.simulate`, `scenario.mock`, and `scenario.cleanup()`.
- **Inputs**: the clause of each step run, with its parameters; extra arguments; the steps defined.
- **Success**: each clause runs the step it matches, with its parameters, and every subject used in any step of the
  scenario is recorded or replayed in the scenario's one spec.
- **Extensions**:
  - UC10.1 A clause matches no defined step: running it fails as a missing step.
  - UC10.2 A step is defined with a clause already defined: the definition is refused as a duplicate step.
  - UC10.3 A step run to prepare or clean up the environment throws: the scenario goes on.

## Criteria

- R72 (UC10) Running a clause runs the step whose clause it matches, with the parameters parsed from the clause, and
  the extra arguments passed after it.
- R73 (UC10.1) Running a clause that matches no defined step fails as a missing step, and the error names the clause.
- R74 (UC10.2) Defining a step with a clause already defined fails as a duplicate step, and the error names the
  clause.
- R75 (UC10.3) An error thrown by a step run through `ensure()` is not raised to the test; one thrown through
  `setup()` or `teardown()` is not raised and is logged as a warning; one thrown through `run()` is raised.
- R76 (UC10) Every subject handed to the spec in any step of one scenario, or by the scenario itself, belongs to that
  scenario's one spec and its one record.
- R77 (UC10) A value declared ignored, or a mask criterion declared, from inside a step applies to the scenario's spec,
  as it would if the scenario declared it.

## Open questions

- Q19 R75: the website says `teardown()` ignores errors completely, as `ensure()` does, while the code warns for
  `teardown()`. Which is intended? Recommendation: warn, since a failed teardown can leave state for the next test.
- Q20 This child is thin: parameter types and sub-steps are not covered. Recommendation: add them when a change
  touches them.
