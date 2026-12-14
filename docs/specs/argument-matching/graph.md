# Argument matching: decision graph

The decisions a simulate run makes when the code calls, constructs with `new`, or assigns a property on a stand-in,
and the record expects an interaction next. For a call or `new`, the value checks run for each argument in turn,
and the first argument that fails decides the mismatch. For an assignment, they run once, for the assigned value.

```mermaid
flowchart TD
  S([Interaction arrives: a call, a new, or an assignment, and the record expects an interaction next])
  D1{Same kind of interaction, same target, made by the same side, with the same this or property, as the record expects?}
  D2{Same number of arguments as recorded?}
  D3{Is the recorded value at this place an ignored value?}
  D4{Is the value of the kind the record holds at this place?}
  D5{Equal to the recorded value?}
  D6{Do the value and the recorded value agree on being a test double simulate handed out, and on which one?}
  D7{"open: does a string equal to one simulate handed out stand for that handed-out value? (Q13)"}
  D8{Is the value an assigned value, or an argument at the strings level?}
  D9{Equal to the recorded string once the run's mask criteria are applied to both?}
  OK[The value is accepted]
  M1[[Mismatch: the interaction differs]]
  M2[[Mismatch: the number of arguments differs]]
  M3[[Mismatch at this place]]
  M4[[Mismatch at this place, showing both strings masked]]

  S --> D1
  D1 -- "E1 no" --> M1
  D1 -- "E2 yes, a call or new" --> D2
  D1 -- "E3 yes, an assignment" --> D3
  D2 -- "E4 no" --> M2
  D2 -- "E5 yes, for each argument" --> D3
  D3 -- "E6 yes" --> OK
  D3 -- "E7 no" --> D4
  D4 -- "E8 no" --> M3
  D4 -- "E9 a number, boolean, or bigint" --> D5
  D5 -- "E10 yes" --> OK
  D5 -- "E11 no" --> M3
  D4 -- "E12 an object, array, function, class, instance, or promise" --> D6
  D6 -- "E13 neither is a test double simulate handed out" --> OK
  D6 -- "E14 both are the same handed-out test double" --> OK
  D6 -- "E15 they disagree" --> M3
  D4 -- "E16 a string" --> D7
  D7 -- "E17 the string is equal to no string simulate handed out, and the record holds a string the code created" --> D8
  D7 -- "E21 otherwise" --> D8
  D8 -- "E18 no: an argument at the behavior level" --> OK
  D8 -- "E19 yes" --> D9
  D9 -- "E20 yes" --> OK
  D9 -- "E22 no" --> M4
```

Node D7 is open. Until Q13 is settled, only the E17 path into D8 is specified. On the E21 path, the run today treats
an equal string as the handed-out value itself, as Q13 describes.
