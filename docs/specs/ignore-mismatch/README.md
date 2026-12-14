# Ignore mismatch

A value declared as changing between runs does not fail the replay.

Read with the [parent spec](../README.md), whose key terms (K1 to K16) this child uses. How a simulate run accepts a
value at an ignored place is [argument-matching](../argument-matching/README.md) R43.

Background: [argument-matching](../argument-matching/README.md) R43 and Q13; mocktomata#474 and PR #703.

## Use cases

### UC7 — Accept a value that changes between runs (A1.3)

- **Trigger**: the test author knows a value the code passes to a dependency changes on every run, such as a
  timestamp, a random number, or a generated id, and declares it before the spec's first subject.
- **Entry points**:
  - Library, primary: `spec.ignoreMismatch(value)`, from any entry surface.
  - Library: `ignoreMismatch(value)` of a zucchini scenario, and the one a step receives.
- **Inputs**: the value of this run.
- **Success**: the save run's record marks the value as ignored; a later simulate run accepts a different value in
  its place, and the code receives the recorded results.
- **Extensions**:
  - UC7.1 The declaration comes after the spec's first subject: it is refused.
  - UC7.2 The value is not a number, boolean, bigint, or string: the declaration has no effect.
  - UC7.3 The value is declared only in a simulate run, not in the save run that wrote the record: the declaration has
    no effect, and the value is compared as usual.
  - UC7.4 The value changes and the code uses it more than once in the simulate run: see Q10.
  - UC7.5 The run is in live mode: the declaration has no effect.

## Criteria

- R54 (UC7) In a save run, every place where a declared value appears, by strict equality, in an interaction with a
  spec subject is marked as ignored in the record.
- R55 (UC7.3) Which places of a simulate run are ignored is decided by the record alone: a declaration made in the
  simulate run marks nothing, and a place the save run did not mark is compared as usual.
- R56 (UC7) In a simulate run, wherever the record shows an ignored value handed out to the code (returned, read from
  a property, thrown, resolved, or passed to a callback), the code receives the recorded value, not the value of this
  run, even when the code passed a different value in its place.
- R57 (UC7.1) A declaration made after the spec's first subject is created is refused with an error that names the
  declaration, and the record is unchanged by it.
- R58 (UC7.2) A declared value that is not a number, boolean, bigint, or string marks nothing in the record and raises
  no error.
- R59 (UC7.5) In a live run, a declaration has no effect: the real subjects receive and hand out the real values.

## Open questions

- Q10 UC7.4: a value declared ignored is recorded once, however many times it is used. In a simulate run where it
  changed, its first use is accepted (R43), but its second use fails with a mismatch, because the new value does not
  stand for the ignored place again. The #474 addendum, item 4, decided that every use of the new value must be
  accepted, and PR #703 fixes it with the mechanism that Q13 in
  [argument-matching](../argument-matching/README.md) questions. Should that rule be a criterion here now, on its
  own, apart from #474? Recommendation: yes, as "in a simulate run, every use of the value that took an ignored
  place is accepted at the places where the record shows the ignored value", since the default behavior owes it, and
  track the gap against it.
- Q11 UC7.2: a value of another kind, such as a `Date` (which the website's own example uses) or an object, is
  dropped without a word. Should the declaration be refused, or warn? Recommendation: warn, naming the kind, so the
  author knows the declaration did nothing.
- Q12 A short or common value, such as `1` or `'a'`, marks every place it appears, including places unrelated to the
  changing value. Is that the intended outcome (strict equality, R54), or should the author be able to limit a
  declaration to some places? Recommendation: keep R54, and document the risk.
