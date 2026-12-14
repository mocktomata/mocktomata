# Argument matching

A simulate run fails when a value passed in differs from the record where the comparison is due.

Read with the [parent spec](../README.md), whose key terms (K1 to K16) this child uses. The decisions are drawn in
[graph.md](graph.md).

Background: mocktomata#698 (string arguments and the matching level); mocktomata#474, its
[decision](https://github.com/mocktomata/mocktomata/issues/474#issuecomment-6692408907) and
[addendum](https://github.com/mocktomata/mocktomata/issues/474#issuecomment-6694933979), and PR #703.

## Use cases

### UC6 — Fail on a changed interaction (A1.2)

- **Trigger**: in a simulate run, the code calls a stand-in, constructs with one using `new`, or assigns a property on
  one, while the record expects an interaction next.
- **Entry node**: S
- **Entry points**:
  - Library, primary: the stand-ins from `spec(subject)`, from any entry surface.
  - Library: the `argumentMatching` spec option, and the `argumentMatching` configuration setting, to choose the
    matching level.
- **Inputs**: the interaction; the values passed in; the matching level; the run's mask criteria; the record.
- **Success**: an interaction that agrees with the record wherever a comparison is due gets its recorded result, and
  one that differs where a comparison is due fails the run with a mismatch that says where.
- **Extensions**:
  - UC6.1 The interaction differs in kind, target, side, `this`, or property: mismatch.
  - UC6.2 A call or `new` has a different number of arguments: mismatch.
  - UC6.3 A value has a different kind from the recorded one: mismatch.
  - UC6.4 A compared number, boolean, bigint, or string differs: mismatch.
  - UC6.5 A test double simulate handed out is passed where the record holds another value, or the reverse: mismatch.

## Criteria

### Which values are compared

- R41 (UC6.1, E1) In a simulate run, a call, `new`, or assignment that differs from the interaction the record
  expects next in its kind, its target, the side that makes it (the code or the spec subject), its `this`, or the
  property it assigns fails the run with a mismatch that shows the expected and the received interaction.
- R42 (UC6.2, E4) In a simulate run, a call or `new` with a different number of arguments from the recorded one fails
  the run with a mismatch that names the first position past the shorter of the two argument lists.
- R43 (UC6, E3, E5, E6) In a simulate run, a value passed in at a place where the record holds an ignored value is
  accepted whatever it is, at either matching level, for an argument and for an assigned value.
- R44 (UC6.3, E8) In a simulate run, a value passed in whose kind differs from the recorded value at that place
  (string, number, boolean, bigint, `null`, `undefined`, object, array, function) fails the run with a mismatch that
  names the place.
- R45 (UC6.4, E9, E10, E11) In a simulate run, a number, boolean, or bigint passed in is accepted when it is equal to
  the recorded value at that place and fails the run with a mismatch that names the place when it is not, at either
  matching level.
- R46 (UC6, E12, E13) In a simulate run, an object, array, function, class, instance, or promise that the code
  created, passed in where the record holds a value the code created, is accepted whatever its contents, at either
  matching level; strings and numbers inside it are not compared.
- R47 (UC6, E12, E14) In a simulate run, a test double that simulate handed out, passed in where the record shows
  that same recorded value passed in, is accepted.
- R48 (UC6.5, E12, E15) In a simulate run, a test double simulate handed out, passed in where the record holds a value
  the code created or a different handed-out value, fails the run with a mismatch; so does a value the code created,
  passed in where the record holds a handed-out value.
- R49 (UC6, E16, E17, E18) In a simulate run at the behavior level, a string argument of a call or `new` that is equal
  to no string simulate handed out in this run, at a place where the record holds a string the code created, is
  accepted whatever its value.
- R50 (UC6.4, E16, E17, E19, E20, E22) In a simulate run, a string argument at the strings level, or a string
  assigned to a property at either level, at a place where the record holds a string the code created, is accepted
  when it equals the recorded string after the run's mask criteria are applied to both, and fails the run with a
  mismatch that names the place otherwise.

### The matching level

- R51 (UC6) The matching level of a spec is the one its spec option gives, else the one the configuration gives, else
  the behavior level.

### The mismatch

- R52 (UC6) A mismatch on an argument of a call or `new` names the argument's position and the matching level, and
  when the argument is a string it also shows the expected and the received strings, each with the run's mask
  criteria applied.
- R53 (UC6) An interaction that fails with a mismatch gives the code no recorded result, and the run does not go on
  to the next recorded interaction.

## Open questions

- Q13 **How is a value that simulate handed out matched when the code passes it back into a spec'd call or
  assignment?** This blocks mocktomata#474, whose options hand out this run's value in place of the recorded one:
  a replayed value, a substituted value (`ignoreMismatch(value, { replay: 'substitute' })`), or a restored secret
  (`maskValue(value, { restore: true })`). R47 and R48 settle it for test doubles, which have an identity. A string,
  number, boolean, or bigint has only its value, so D7 in [graph.md](graph.md) is open.
  - What the code does today, checked at the behavior level: a string equal to any string simulate handed out stands
    for that handed-out value. Passing it back where the record shows it passed back is accepted. Passing a different
    string there fails, although the behavior level does not otherwise compare strings. Passing the handed-out string
    where the record holds a string the code created also fails. A string the code builds itself that is equal to a
    handed-out one counts as the handed-out one. Numbers, booleans, and bigints are compared by value (R45), so the
    question reaches them only once #474 hands out a value that differs from the recorded one.
  - P1 The value stands for its recorded reference. This is what the code does for strings today, and the #474
    addendum, item 1. Its cost: a value that is equal by coincidence counts as the handed-out one, so whether a call
    matches depends on unrelated data, and the behavior level compares strings in those places without saying so.
  - P2 It does not: a value passed back is matched like any value the code created. Its cost: replay cannot tell the
    code passing back what it received from the code making a new value, and under #474 a substituted value passed
    back is compared as a new value, so it fails where the record shows the recorded value passed back.
  - The owner judged both P1 and P2 unsatisfying.
  - P3, offered for the owner to judge: decide by the record, not by the value. Where the record shows a handed-out
    value passed back, accept the value simulate handed out for it in this run (its recorded form, or its #474
    form), and nothing else. Where the record holds a value the code created, apply R43 to R50 as written, whether or
    not the value happens to equal something handed out. The cost: a place where the code passed back a handed-out
    value by coincidence of equality in the save run is read as a pass-back.
  - Recommendation: settle this before placing #474; P3 removes the dependence on coincidental equality in this run,
    which is the cost P1 and P2 share.
- Q14 R44 lists the kinds a mismatch tells apart. Should `null` and `undefined` count as one kind, so that code that
  passes `undefined` where it used to pass `null` still matches? Today they are different kinds. Recommendation: keep
  them apart, since the dependency may treat them differently.
