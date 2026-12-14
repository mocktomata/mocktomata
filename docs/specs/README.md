# mocktomata

A test runs its code against a saved recording of an external dependency's behavior in place of the live dependency.

## What

Code that talks to the outside world (an HTTP client, a database gateway, a library owned by another team) is hard
to test. A test that calls the real dependency is slow, needs the network and credentials, and fails when the
service is down or its data changes. A test that uses hand-written mocks is fast, but each mock is a guess at how the
dependency behaves. The guess goes stale without anyone noticing, and writing it costs as much as the test.

mocktomata records how the dependency actually behaved while the test ran against it, and replays that recording on
later runs. The same test then runs as an end-to-end test against the real dependency, or as an isolated test
against the recording, by a switch of mode and with no change to the test. On replay, mocktomata checks that the
code still interacts with the dependency the way it did when the recording was made, and fails the test when it does
not.

## Non-goals

- N1 Inventing behavior the record does not hold. During simulation, an interaction the record lacks is never
  forwarded to the real dependency, and no result is made up for it.
- N2 Checking the code's own results. The test's assertions do that. mocktomata checks only the interactions between
  the code and its spec subjects.
- N3 Detecting that the real dependency changed its behavior since the record was saved (contract testing). A live
  run uses the real dependency without comparing it with the record.
- N4 Finding secrets on its own. Only values the test author declares for masking are kept out of artifacts.
- N5 Sharing one record between specs. A record belongs to one spec name in one test file.
- N6 Choosing where records are stored or how they travel (file system, remote service). This spec requires only that
  a saved record is found again by its spec name and location.

## Key terms

- K1 **Spec**: one named unit of recording and replay, identified by its spec name and the test file that declares it.
- K2 **Spec subject**: a value the test hands to a spec so that its behavior is recorded or replayed, such as a
  dependency's client object or function. Calling a spec on a subject gives back a stand-in the code uses in its place.
- K3 **Spec record**: what a save run keeps of a spec: the values involved and the interactions between them, in the
  order they happened.
- K4 **Run**: one execution of a spec, from its creation until it is finished.
- K5 **Mode**: how a run treats its spec subjects. In **save** mode the real subjects are used and the record is
  written. In **simulate** mode the record is replayed and the real subjects are not used. In **live** mode the real
  subjects are used and nothing is read or written. **Auto** mode resolves to simulate when a record exists and to
  save otherwise. **Mock** mode uses a mock the test supplies, and otherwise behaves as auto.
- K6 **Interaction**: one of reading a property, assigning a property, calling a function, or constructing with
  `new`, and its result (a returned value or a thrown value). Interactions happen between the code and a spec subject,
  and between a spec subject and values the code passed to it, such as a callback the subject calls.
- K7 **Value passed in**: a value the code gives to a spec subject or to something the subject handed out: an argument
  of a call or `new`, the `this` of a call, a value assigned to a property, or a value a callback returns to the
  subject.
- K8 **Value handed out**: a value a spec subject gives to the code: a returned value, a thrown value, a property
  value read, a resolved promise value, or an argument the subject passes to a callback of the code.
- K9 **Test double**: the stand-in a simulate run hands out for a recorded object, function, class, instance, or
  promise. It behaves as the record says the real value behaved.
- K10 **Mismatch**: a simulate run's failure because an interaction differs from the record.
- K11 **Ignored value**: a value passed to `ignoreMismatch()` in a save run, so that the record marks it as one that may
  change between runs.
- K12 **Mask criterion**: a string or a regular expression passed to `maskValue()`, with the placeholder that replaces
  each occurrence it matches.
- K13 **Artifact**: anything a run produces that can outlive it or be read by others: the spec record, the logs, and
  the messages of the errors it raises.
- K14 **Matching level**: the setting that decides which arguments of calls and `new` a simulate run compares with
  the record. The **behavior level** is the default; the **strings level** also compares strings.
- K15 **Plugin**: a unit that teaches mocktomata how to record and replay one kind of value, such as functions,
  promises, or strings.
- K16 **Entry surface**: a function the test author starts a spec from. Each gives the same spec capabilities in a
  different shape: `mockto` (a handler per spec), `komondor` (a spec object), and `scenario` of zucchini (steps). The
  `incubator` gives plugin authors a save run and a simulate run of one spec.

## Actors and goals

| ID | Actor | Goal |
| --- | --- | --- |
| A1.1 | Test author | A test runs against the real dependency once, then against its record on later runs, with no hand-written mock. |
| A1.2 | Test author | A test fails when the code's interactions with a dependency no longer match the record. |
| A1.3 | Test author | A value that changes between runs, such as a timestamp or a generated id, does not fail the replay. |
| A1.4 | Test author | A secret the code sends to or receives from a dependency is kept out of every artifact. |
| A1.5 | Test author | A test is written against a mock while the real dependency does not exist yet. |
| A1.6 | Test author | Tests are composed from named, reusable steps that share their specs. |
| A1.7 | Test author | What a spec did during a run can be inspected after the run. |
| A2.1 | CI operator | A whole suite runs in one chosen mode without editing the tests, for example live as acceptance tests or save to refresh every record. |
| A3.1 | Plugin author | mocktomata records and replays a kind of value it does not support out of the box. |
| A3.2 | Plugin author | A plugin is checked to record a value and replay it faithfully. |
| A4.1 | Repository reader (never invokes it) | Records and logs committed or shared hold no secret that was declared for masking. |
| A5.1 | Owner of the external service (never invokes it) | A simulate run sends nothing to the service. |

## Use cases

Each child spec holds the use cases of one capability. A child is read with this parent's terms.

| Child | Outcome | Use cases | Depth |
| --- | --- | --- | --- |
| [spec-lifecycle](spec-lifecycle/README.md) | A spec runs in the mode its test and configuration ask for, and finishes. | UC1, UC2, UC3 | full |
| [recording](recording/README.md) | A save run keeps every interaction with its spec subjects in a record that is found again. | UC4 | thin |
| [replay](replay/README.md) | A simulate run hands the code the values the record holds, without the real dependency. | UC5 | full |
| [argument-matching](argument-matching/README.md) | A simulate run fails when a value passed in differs from the record where the comparison is due. | UC6 | full |
| [ignore-mismatch](ignore-mismatch/README.md) | A value declared as changing between runs does not fail the replay. | UC7 | full |
| [masking](masking/README.md) | A declared secret appears in no artifact. | UC8 | full |
| [mock](mock/README.md) | A test runs against a supplied mock until the real dependency exists. | UC9 | thin |
| [zucchini](zucchini/README.md) | A scenario runs named steps that share one spec. | UC10 | thin |
| [plugins](plugins/README.md) | A new kind of value is recorded and replayed through a plugin. | UC11, UC12 | thin |
| [logging](logging/README.md) | A run's activity is available to inspect after it. | UC13 | thin |

## Criteria

### Adapters

These hold for every entry surface (K16).

- R1 (UC1) A spec started from `mockto`, `komondor`, or `scenario` offers the same capabilities: create a stand-in for
  a subject, read the run's mode, finish the run, declare an ignored value, and declare a mask criterion.
- R86 (UC1) The same calls on the same subjects give the same record, and replay the same way, whichever of `mockto`,
  `komondor`, or `scenario` started the spec.
- R2 (UC1) Each failure a spec can raise is told apart from every other by a program that catches it, the way it is
  told apart stays the same across minor releases, and it differs per cause: record not found, mismatch, an
  interaction the record lacks, a subject the record lacks, an unsupported subject, a plugin the record needs that is
  not loaded, an empty spec name, a declaration made after the first subject, a duplicate or missing step, and a
  duplicate plugin.

## Open questions

- Q1 The website documentation (`spec.md`, the `ignoreMismatch()` section) says strings are never compared, which
  predates the matching level (#698), and shows `ignoreMismatch(new Date())`, which has no effect (see
  [ignore-mismatch](ignore-mismatch/README.md) Q11). Recommendation: update the website from these specs once they
  are agreed.
- Q2 Is the record format a contract across major versions, so that records saved by one major version replay in the
  next? Nothing states it today. Recommendation: decide it in [recording](recording/README.md), where Q6 tracks it.

## References

- [docs/design.md](../design.md): notes on subject profiles (input, output, target) and the get-order invariant.
- [docs/boundary.md](../boundary.md), [docs/case-studies.md](../case-studies.md): background on what mocktomata is for.
- User documentation: <https://mocktomata.github.io/website>.
- mocktomata#474 and PR #703: replaying this run's values during simulation, on hold until these specs place it.
- mocktomata#698: string arguments and the matching level.
