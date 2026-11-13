# Masking

A declared secret appears in no artifact.

Read with the [parent spec](../README.md), whose key terms (K1 to K16) this child uses. How masks take part in
comparing strings is [argument-matching](../argument-matching/README.md) R50 and R52.

Background: [Website: spec, maskValue()](https://mocktomata.github.io/website/docs/spec); mocktomata#463 and mocktomata#474.

## Use cases

### UC8 — Keep a secret out of artifacts (A1.4, A4.1)

- **Trigger**: the test author declares a mask criterion for a secret the code sends to or receives from a dependency,
  such as a token or a password, before the spec's first subject.
- **Entry points**:
  - Library, primary: `spec.maskValue(value, replaceWith?)`, from any entry surface.
  - Library: `maskValue()` of a zucchini scenario, and the one a step receives.
- **Inputs**: a string or a regular expression; optionally a placeholder.
- **Success**: no artifact of the run holds what the criterion matches, while in a save run the real dependency and
  the code still see the real value.
- **Extensions**:
  - UC8.1 The criterion is declared after the spec's first subject: the run warns.
  - UC8.2 The secret is not a string, such as a number: it is not masked.
  - UC8.3 The secret differs between the save run and the simulate run, and a regular expression matches both: the
    two masked forms are compared.

## Criteria

- R60 (UC8) In a save run, each occurrence of a string criterion's value in a recorded string is replaced by the
  criterion's placeholder in the record.
- R61 (UC8) In a save run, each recorded string is replaced in the record as a replace with a regular expression
  criterion gives: every match when the expression is global, the first match otherwise.
- R62 (UC8) In save and simulate runs, every log entry the run produces has the run's mask criteria applied, in the
  way R60 and R61 apply them to the record.
- R63 (UC8) The message of every error a save or simulate run raises, and every value the error carries for a
  program to read, has the run's mask criteria applied.
- R64 (UC8) In a save run, the real subject receives the real value the code passes in, and the code receives the
  real value the real subject hands out.
- R65 (UC8) In a simulate run, a string the record holds in masked form is handed out to the code in that masked
  form.
- R66 (UC8) A criterion declared without a placeholder uses a default placeholder, the same for every criterion and
  every run.
- R67 (UC8.1) A criterion declared after the spec's first subject is created makes the run log a warning that names
  the late declaration and does not show the value.

## Open questions

- Q15 UC8.1: a criterion declared after the first subject only warns, and it is then not applied to the run's record
  or logs, so the secret it names can be written. `ignoreMismatch()` refuses the same late call (ignore-mismatch R57).
  Should a late mask be refused, or applied to the rest of the run? Recommendation: refuse it, as ignore-mismatch
  does, since a warning that the record holds a secret comes after the secret is written.
- Q16 UC8.2: only strings are masked. A numeric secret, such as a PIN or an account number, cannot be kept out of
  the record. Is that a non-goal? Recommendation: make it a non-goal, and say in the docs to pass such a value as a
  string.
- Q17 R65: a masked string comes back masked, so code that needs the real secret where it is handed out, such as to
  decode a token, gets the placeholder. mocktomata#474 proposes an option to restore it; its placement waits on
  [argument-matching](../argument-matching/README.md) Q13, since a restored secret can be passed back into a call.
