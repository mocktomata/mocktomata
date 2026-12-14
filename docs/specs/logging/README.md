# Logging

A run's activity is available to inspect after it.

Read with the [parent spec](../README.md), whose key terms (K1 to K16) this child uses. What logs must not hold is
[masking](../masking/README.md) R62.

Background: [Website: spec, reporter](https://mocktomata.github.io/website/docs/spec).

## Use cases

### UC13 — Inspect what a spec did (A1.7)

- **Trigger**: the test author wants to see what a spec did, such as to debug a mismatch or to check that no secret was
  logged.
- **Entry points**:
  - Library, primary: the reporter that `mockto` and `incubator` pass to the handler, and that `komondor` and
    `scenario` give with the spec.
  - Library: the `logLevel` and `emitLog` spec options; the `logLevel` and `emitLog` configuration settings.
- **Inputs**: the log level; whether to print.
- **Success**: the entries the run logged, at or above its level, can be read from the reporter after the run.
- **Extensions**: extensions: none, because logging does not fail a run; the outcomes it reports are the other
  children's.

## Criteria

- R83 (UC13) Every entry a spec logs at or above its log level can be read from that spec's reporter after the run,
  and no entry below its level is logged.
- R84 (UC13) A spec whose option to print logs is on also prints each entry it logs; with it off, the spec prints nothing.
- R85 (UC13) A spec's log level and its option to print logs are the ones its spec options give, else the ones the configuration
  gives.

## Open questions

- Q22 The default of `emitLog` is stated three ways: the website and the spec options say off; the configuration type
  says on; the code leaves it unset, which is off. Which is intended? Recommendation: off, as the website says.
- Q23 The default log level is unset in the code, which leaves it to the logging library, while the spec options say
  information when `emitLog` is off and debug when it is on. Recommendation: state the defaults in this child once Q22
  is settled.
