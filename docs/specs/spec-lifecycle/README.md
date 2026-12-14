# Spec lifecycle

A spec runs in the mode its test and its configuration ask for, and finishes.

Read with the [parent spec](../README.md), whose key terms (K1 to K16) this child uses.

Background: [Website: configuration](https://mocktomata.github.io/website/docs/configuration); [Website: spec](https://mocktomata.github.io/website/docs/spec).

## Use cases

### UC1 — Record once, then replay (A1.1, A5.1)

- **Trigger**: the test author runs a test that starts a spec and hands it a subject.
- **Entry points**:
  - Library, primary: `mockto(specName, options?, handler)` and its mode-specific forms `mockto.save`,
    `mockto.simulate`, `mockto.live`, `mockto.mock`; then `spec(subject)`, `spec.mode`, and `spec.done()` in the
    handler.
  - Library: `komondor(specName, options?)` and its mode-specific forms, returning the spec.
  - Library: `scenario(specName, options?)` of zucchini (see [zucchini](../zucchini/README.md)).
- **Inputs**: the spec name; the spec options (how long the spec waits for activity, the record's location when the
  caller is not the test file, the log level, whether logs are printed, the matching level); one or more subjects.
- **Success**: on the first run, with no record, the real subjects are used and the record is written when the spec
  is finished; on later runs the record is replayed and the real subjects are not used. Finishing the spec gives the
  test the record.
- **Extensions**:
  - UC1.1 The spec name is empty: the spec refuses the first subject.
  - UC1.2 The run is in simulate mode and no record exists for the spec: the spec fails as record not found.
  - UC1.3 No loaded plugin supports the subject: the spec refuses the subject.
  - UC1.4 The record needs a plugin that is not loaded: the spec fails and names each missing plugin.
  - UC1.5 The test ends without finishing the spec: see UC3.

### UC2 — Run a suite in one chosen mode (A2.1)

- **Trigger**: the CI operator sets an override mode before the suite runs.
- **Entry points**:
  - Environment, primary: the override mode, file path filter, and spec name filter variables.
  - Configuration file: a `mocktomata.json` at the project root, or a `mocktomata` section in `package.json`.
  - Library: `config()` called before any spec is used.
- **Inputs**: an override mode (save, simulate, or live); optionally a file path filter and a spec name filter.
- **Success**: every spec that would run in auto mode and passes both filters runs in the override mode instead.
- **Extensions**:
  - UC2.1 A spec fails a filter: it runs in auto mode.
  - UC2.2 A spec is started in an explicit mode: it keeps that mode.
  - UC2.3 Both a configuration file and a `package.json` section exist: loading the configuration fails as ambiguous.
  - UC2.4 A setting has a value outside its allowed set, or the configuration has a property it does not know:
    loading fails and names the setting.
  - UC2.5 `config()` is called after a spec has been used: the call is refused.

### UC3 — Release specs that were never finished (A1.1)

- **Trigger**: a test ends without finishing its spec, because the author forgot to or because the test failed first.
- **Entry points**:
  - Library, primary: `mockto.cleanup()`, `komondor.cleanup()`, `scenario.cleanup()`, `incubator.cleanup()`, called
    after all tests.
- **Inputs**: none.
- **Success**: after cleanup, no spec keeps the test process waiting.
- **Extensions**:
  - UC3.1 Cleanup is not called: a spec with no activity for a period derived from its timeout stops waiting on its
    own and logs that it timed out.

## Criteria

### Modes

- R3 (UC1) In auto mode with no record for the spec, the run uses the real subjects and writes a record when the spec
  is finished.
- R4 (UC1) In auto mode with a record for the spec, the run replays the record and no interaction reaches a real
  subject.
- R5 (UC1) In save mode, the run uses the real subjects and writes a record when the spec is finished, replacing any
  record the spec had.
- R6 (UC1) In live mode, the run uses the real subjects, reads no record, writes no record, and finishing the spec
  gives an empty record.
- R7 (UC1.2) In simulate mode with no record for the spec, the spec fails as record not found and names the spec and
  its file.
- R8 (UC1) The spec reports its mode once its first subject is created, and the mode it reports is save or simulate
  for a spec started in auto mode, never auto.
- R9 (UC1) Finishing a spec in save or simulate mode gives the test the spec record of the run.
- R10 (UC1.1) A spec with an empty spec name refuses its first subject, in every mode except live.
- R11 (UC1.3) A subject that no loaded plugin supports is refused with an error that shows the subject.
- R12 (UC1.4) A simulate run whose record needs plugins that are not loaded fails before it creates a stand-in, and
  the error names every missing plugin.

### Override

- R13 (UC2) A spec started in auto mode, with an override mode set and no filter, runs in the override mode.
- R14 (UC2.1) A spec started in auto mode whose test file path does not match the file path filter, or whose spec name
  does not match the spec name filter, runs in auto mode.
- R15 (UC2.2) A spec started in an explicit mode (save, simulate, live, or mock) runs in that mode whatever the
  override mode is.
- R16 (UC2) When the same setting is given in more than one place, `config()` wins over the environment, and the
  environment wins over the configuration file.
- R17 (UC2.3) When both a configuration file and a configuration section in the package manifest exist, loading the
  configuration fails as ambiguous.
- R18 (UC2.4) A configuration whose setting has a value outside its allowed set fails to load, and the error names the
  setting and the value.
- R19 (UC2.5) A call to `config()` after a spec has used the configuration is refused.

### Finishing

- R20 (UC3) After cleanup is called, no unfinished spec keeps a timer or other handle that holds the test process
  open.
- R21 (UC3.1) A spec that has had no interaction for three times its timeout stops waiting without cleanup, and its log
  says the spec timed out.
- R22 (UC1) A simulate run that is finished while the record still expects interactions completes without failing,
  and its log names the next interaction the record expected.

## Open questions

- Q3 Two specs with the same spec name in one test file: the website says one of them fails, but nothing in the code
  checks it, and both write to one record. Should the second be refused (a criterion), or is it the author's
  responsibility (a non-goal)? Recommendation: refuse it in save mode, where it silently overwrites.
- Q4 R22: a simulate run that ends with recorded interactions left only logs it, at information level. Should a
  missing interaction fail the run, as an extra one does? The log text says the log might be removed. Recommendation:
  keep it a log, and state the reason (work the dependency does for recording, such as serialization) in R22's use
  case once the owner confirms.
- Q5 R21: the idle period is fixed at three times the timeout, and the code notes that it may need to be configurable
  for slow CI. Is three times a decided outcome or an encoding to move to the functional spec? Recommendation: keep
  "a multiple of the timeout" here and move the factor down.
