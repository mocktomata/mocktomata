# Plugins

A new kind of value is recorded and replayed through a plugin.

Read with the [parent spec](../README.md), whose key terms (K1 to K16) this child uses.

Background: [Website: plugin](https://mocktomata.github.io/website/docs/plugin); [Website: incubator](https://mocktomata.github.io/website/docs/incubator).

## Use cases

### UC11 — Support a new kind of value (A3.1)

- **Trigger**: a plugin author publishes a plugin module, and a test author lists it in the configuration.
- **Entry points**:
  - Configuration, primary: the `plugins` setting, a list of plugin module names.
  - Configuration: the `ecmaVersion` setting, which selects the set of built-in plugins.
  - Library: a plugin module's `activate()`, which registers plugins.
- **Inputs**: the plugin modules; the plugins each registers.
- **Success**: every spec offers each value to the plugins, and a plugin that supports the value records it and
  replays it.
- **Extensions**:
  - UC11.1 Two plugins are registered under the same name: loading fails as a duplicate plugin.
  - UC11.2 A registered object is not a plugin: loading fails and names it.

### UC12 — Check a plugin records and replays (A3.2)

- **Trigger**: a plugin author tests a plugin.
- **Entry points**:
  - Library, primary: `incubator(specName, options?, handler)`, `incubator.sequence(specName, options?, handler)`,
    and `incubator.config({ plugins })`.
- **Inputs**: the plugins under test; a test that uses a subject they support.
- **Success**: the same test runs against a save run and then a simulate run of one spec, and the author sees
  whether the replay behaves as the recording did.
- **Extensions**: extensions: none, because a failure of the plugin surfaces as a failure of the test's own
  assertions or as a failure listed in the other children.

## Criteria

- R78 (UC11) A plugin registered later is offered a value before plugins registered earlier, so a configured plugin
  is offered a value before the built-in plugins.
- R79 (UC11.1) Registering a plugin under a name already registered fails as a duplicate plugin, and the error names
  the plugin.
- R80 (UC11.2) Registering an object that is not a plugin fails, and the error names it.
- R81 (UC12) `incubator(specName, handler)` runs the handler against a save run, then against a simulate run of the
  same spec, so the test's assertions are checked against both.
- R82 (UC12) `incubator.sequence()` gives the handler a save spec and a simulate spec of one spec name, so that one
  test can save and then simulate in order, without writing a record where the project keeps its records.

## Open questions

- Q21 This child is thin. The plugin contract (what a plugin receives, and what it must give back to record and to
  replay) belongs to the functional spec, and has none yet. Recommendation: write it beside the plugin types.
