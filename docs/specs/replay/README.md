# Replay

A simulate run hands the code the values the record holds, without the real dependency.

Read with the [parent spec](../README.md), whose key terms (K1 to K16) this child uses. Whether a value passed in
matches the record is decided in [argument-matching](../argument-matching/README.md); this child covers what the code
receives.

Background: [docs/design.md](../../design.md): subject profiles and the get-order invariant; [Website: special handling](https://mocktomata.github.io/website/docs/special-handling): `instanceof`.

## Use cases

### UC5 — Replay a dependency to the code (A1.1, A5.1)

- **Trigger**: the code under test interacts with a stand-in in a simulate run (set, or resolved from auto).
- **Entry points**:
  - Library, primary: the stand-in that `spec(subject)` resolves to, from any entry surface.
- **Inputs**: the record; the interactions the code makes, in order; the values the code passes in.
- **Success**: each interaction the code makes gets the result the record holds for it, each callback the code passed
  in is called as the record shows, and nothing reaches the real dependency.
- **Extensions**:
  - UC5.1 The code makes a call, a `new`, or an assignment after the record has no interaction left: the run fails as
    an interaction the record lacks.
  - UC5.2 The code hands the spec a subject the record does not hold: the run fails as a subject the record lacks.
  - UC5.3 The code reads a property that the record does not expect next: the read gives `undefined`, and the run does
    not fail.
  - UC5.4 A value the code passes in differs from the record: see [argument-matching](../argument-matching/README.md).
  - UC5.5 The code checks a replayed instance with `instanceof` against a class the spec was not given: the check is
    false.

## Criteria

### What the code receives

- R30 (UC5) During a simulate run, no interaction reaches a real spec subject, nor any value the real subject handed
  out in the save run.
- R31 (UC5) A string, number, boolean, bigint, `null`, or `undefined` handed out to the code in a simulate run is the
  value the record holds for that interaction, except where [masking](../masking/README.md) R65 or
  [ignore-mismatch](../ignore-mismatch/README.md) R56 says otherwise.
- R32 (UC5) An object, function, class, instance, or promise handed out to the code in a simulate run is a test
  double: reading a recorded property gives the recorded value, calling it or constructing with it gives the recorded
  result, and a promise settles the way the recorded one settled, with the recorded value.
- R33 (UC5) An interaction whose recorded result is a thrown value throws that recorded value in a simulate run.
- R34 (UC5) When the record shows a spec subject handing back an object, function, or string that the code passed in,
  the code receives the value it passed in during this run, not the recorded one.
- R35 (UC5) A callback the code passed in is called during a simulate run when the record shows the subject calling
  it, with the arguments the record holds, and the value it returns goes back into the replay as a value passed in.
- R36 (UC5) A recorded value handed out more than once in a simulate run is the same test double each time.

### When replay cannot continue

- R37 (UC5.1) A call, `new`, or assignment the code makes after the record has no interaction left fails the run as an
  interaction the record lacks, and the error names the spec and the interaction.
- R38 (UC5.2) A subject handed to a simulating spec that the record does not hold fails the run as a subject the
  record lacks, and the error names the spec and shows the subject.
- R39 (UC5.3) A property read that the record does not expect as the next interaction gives `undefined` and does not
  fail the run.
- R40 (UC5.5) In a simulate run, a replayed instance is an `instanceof` a class, and of the classes it extends, when
  that class was handed to the spec before the instance was created.

## Open questions

- Q8 R39: a property read must come in the recorded order, or it gives `undefined`. [docs/design.md](../../design.md)
  argues that reads should be allowed out of order, repeated, or missing, as long as calls and `new` keep their order,
  so that a refactor that reads a property earlier does not break replay. Is that the intended outcome? If so, R39
  is replaced by it and the gap is tracked. Recommendation: adopt the design note's rule, since R39 can hand the code
  `undefined` with no failure to explain it.
- Q9 R31: a handed-out value that is a recorded ignored value or a masked string comes back in its recorded form.
  mocktomata#474 proposes options to hand out this run's value instead. Its placement is blocked by
  [argument-matching](../argument-matching/README.md) Q13, which must be settled first.
