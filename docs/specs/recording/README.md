# Recording

A save run keeps every interaction with its spec subjects in a record that is found again.

Read with the [parent spec](../README.md), whose key terms (K1 to K16) this child uses.

Background: [replay](../replay/README.md), which reads what this child writes; [masking](../masking/README.md), which removes declared secrets before the record is written.

## Use cases

### UC4 — Keep a run's interactions (A1.1)

- **Trigger**: a spec in save mode (set, or resolved from auto) is finished.
- **Entry points**:
  - Library, primary: `spec.done()` from any entry surface.
  - Library: the `specPath` spec option, to place the record somewhere other than the calling test file.
- **Inputs**: the interactions of the run; the spec name; the test file that declared the spec, or the spec path.
- **Success**: the record holds every interaction of the run, and a later simulate run of the same spec finds it.
- **Extensions**:
  - UC4.1 The run meets a value that no loaded plugin supports: the value passes through unrecorded and the log warns.
  - UC4.2 The spec is never finished: no record is written.

## Criteria

- R23 (UC4) The record of a save run holds, in the order they happened and each with its result, every interaction
  between the code and a spec subject, and every interaction between a spec subject and a value the code passed to
  it, such as a call the subject makes to a callback.
- R24 (UC4) A simulate run of a spec whose code makes the same interactions as the save run that wrote its record
  completes without failing.
- R25 (UC4) A value that takes part in several interactions of a save run is recorded once, so that in a simulate run
  each of those interactions refers to the same value.
- R26 (UC4) A record is found again by its spec name and the test file that declared the spec: the same spec name in
  two test files gives two records, and two spec names in one file give two records.
- R27 (UC4) A spec given a spec path writes and reads its record at that path, not at the calling test file.
- R28 (UC4.1) A value that no loaded plugin supports, met during a save run, reaches the code unchanged, and the log
  warns that no plugin was found for it, unless it is a number or a boolean, which the record holds as it is.
- R29 (UC4.2) A save run whose spec is never finished writes no record and leaves any existing record unchanged.

## Open questions

- Q6 Is the record format a contract, so that a record saved by one major version replays in the next? Records are
  committed to source control, so a break forces every user to save again. Recommendation: make it a criterion of this
  spec ("a record saved by version N replays in version N+1") and track the format itself in the functional spec.
- Q7 Should a person be able to read and review a record in a pull request? A record is the evidence of what the
  dependency did. Recommendation: yes, as a criterion that the record is text whose diff shows the changed
  interactions; the layout stays in the functional spec.
