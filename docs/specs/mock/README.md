# Mock

A test runs against a supplied mock until the real dependency exists.

Read with the [parent spec](../README.md), whose key terms (K1 to K16) this child uses.

Background: [Website: spec](https://mocktomata.github.io/website/docs/spec).

## Use cases

### UC9 — Test against a mock first (A1.5)

- **Trigger**: the test author writes a test for code whose dependency does not exist yet, and gives the spec a mock
  of it.
- **Entry points**:
  - Library, primary: `mockto.mock(specName, options?, handler)` or `komondor.mock(specName, options?)`, then
    `spec(subject, { mock })`.
- **Inputs**: the subject, which may be a placeholder; the mock.
- **Success**: in mock mode the code runs against the mock; once the dependency exists, the same test, started in
  another mode, ignores the mock and records or replays the real subject.
- **Extensions**: extensions: none, because the mock is the test author's own object: mocktomata neither records nor
  checks it, so whatever the mock does is what the code gets.

## Criteria

- R68 (UC9) In mock mode, a spec given a mock resolves to that mock, and the run reads no record and writes none for
  it.
- R69 (UC9) In mock mode, a spec given no mock behaves as a spec in auto mode for that subject.
- R70 (UC9) In every mode other than mock, the mock option is ignored, and the spec treats the subject as if no mock
  were given.
- R71 (UC9) In mock mode, finishing a spec that only resolved to mocks gives an empty record.

## Open questions

- Q18 This child is thin. It covers only what the code and the website show. Is mock mode meant to stay as a step
  before the dependency exists, or to grow, for example to record against a mock? Recommendation: keep it as it is.
