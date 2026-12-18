# Verify Rust instrumentation

[ADR#5736580914](../README.md) chooses generated OpenTelemetry calls for
the contracts they enforce. This page describes what can be checked with
the generator and what still needs a service test.

## Run the consumer tests

From the root of the [shared Weaver package](https://github.com/TrogonStack/trogonstack-weaver-packages),
check out the revision used to generate the application. Use a revision
containing the Rust `visibility_default`, `visibility` and `spans`
fixtures and the `acme.billing.invoice.delivery_delayed` event in `params`.
The older v0.5.0 package predates these fixtures.

```sh
mise run weaver:test:templates
mise run weaver:test:rust
```

The template suite regenerates the fixtures and compares them with the
expected output. The Rust harness checks every generated struct and enum
for an explicit representation, builds the consumer crates, runs tests
and Clippy, and checks the expected diagnostic for each invalid caller.
Run both commands so a stale snapshot cannot hide a template change.

Look under `templates/code/rust/tests/` for the checks.

- `visibility_default/internal.rs` records all signal kinds inside the owning
  crate. Its `compile-fail/` cases verify that other crates cannot use them.
- `visibility/test.rs` calls the exported signals from a separate crate.
  Its negative cases check that unlisted signals stay private, including
  base signals and refinements that share an instrument name.
- `spans/compile-fail/` catches missing required arguments and attempts to
  set a sampling-only attribute on the active span.
- `spans/tests/start.rs` uses a sampler that drops an unlinked span and
  accepts spans with the expected links. Export preserves the remote parent
  and replay timestamps.
- `spans/tests/lifetime.rs` checks context restoration between polls, late
  attributes and cancellation while another context survives.
- `params/test.rs` compares the size and alignment of generated handles and
  attributes with their OpenTelemetry types. The wrappers add no storage.
  Building records, collecting attributes and exporting telemetry still
  have runtime costs.
- `params/tests/operation.rs` verifies that invoice issuance at `Info` and
  the delay at `Debug` both reach the SDK exporter. Both carry the invoice
  ID and the active span's trace and span IDs across a task boundary. The
  test also checks the invoice amount. With explicit no-op
  providers the operation preserves its caller's context without recording.
- The `implicit_*` cases in `params/compile-fail/` and `metrics/compile-fail/`
  check that calling `default()` on a logger, tracer, meter, span or metric
  instrument fails to compile, including observable instruments.
- `params/compile-fail/free_form_diagnostic.rs` passes a message where the
  generated debug event requires a typed invoice ID. Compilation fails.
- `params/compile-fail/wrong_event_attribute.rs` substitutes a typed currency
  for a typed invoice ID. The compiler rejects it even though both wrap strings.
- `params/compile-fail/raw_logger.rs` checks that a raw OpenTelemetry logger
  cannot replace the registry's typed logger.
- `events/test.rs` checks that the injected OpenTelemetry logger receives
  the event name and severity and can decline the event before record creation.
- `entities/test.rs` acts as the application. It builds an SDK resource from
  generated attributes and the schema URL. The harness first runs
  `cargo check --lib` with the SDK only in `[dev-dependencies]`. That check
  would fail if a generated entity still referenced the SDK.
- `metrics/test.rs` checks exported names, units, values and typed attributes.

## Verify Collector filtering

Send the same synthetic operation through the
[Collector logs pipeline](./setup.md#filter-logs-in-the-collector) with
each threshold. Use a second, unfiltered logs pipeline in the test
Collector to inspect its input. Both events should arrive in both runs.
At `Info` only issuance should reach the filtered exporter. At `Debug`
both events should pass. Check that neither setting changes the span,
the invoice amount or the correlation fields.

## Check a consuming library

Regenerate from pinned inputs and fail CI on output drift, including obsolete
and untracked generated files. Build the actual callers. A generator fixture
cannot catch an application that still calls an old starter.

Run these checks from the library crate with its production features enabled.

```sh
cargo check --lib --locked
cargo tree --locked --edges normal
cargo test --locked
```

Reject `opentelemetry_sdk` and exporter crates anywhere in the library's
normal dependency graph. Inspect the graph of the library separately from
the application, where those dependencies are expected. Allow the
`opentelemetry` API and development dependencies used by in-memory tests.

Check the [application setup](./setup.md#pass-the-generated-handles-into-the-library)
separately. Requiring a handle prevents omitting the dependency. A caller
can still explicitly supply the wrong provider. In an integration test, construct
the library with the application's generated tracer and an SDK provider
backed by an in-memory exporter. Run a known operation and check for its
span. Repeat with an explicit no-op provider and check for the same business
result without another exported span.

Check first-party call sites for handwritten spans, instruments, log records
and diagnostic macros, including calls behind debug flags. A crate dependency
check alone cannot tell which functions a caller used. A dependency may
itself use `tracing`.

## What these tests leave open

- The Rust type system checks required arguments and their types. It cannot
  prove that the value is correct, that a conditional requirement applies
  or that the operation was instrumented exactly once.
- Generated event emitters produce named log records with typed attributes
  and no free-form body. A generic event that accepts arbitrary debug text
  would hide the occurrence and its fields from the registry.
- A bridge can preserve parentage for existing internal spans. The reason to
  migrate is the generated contract. The
  [Rust trace guidance](https://github.com/open-telemetry/opentelemetry-rust/blob/main/docs/traces.md)
  describes the tradeoffs.
- The [Rust logging guidance](https://github.com/open-telemetry/opentelemetry-rust/blob/main/docs/logs.md)
  recommends `tracing` for general application logging. We model every
  diagnostic as a [named occurrence](https://opentelemetry.io/docs/specs/semconv/general/events/)
  so that regeneration checks its required fields. Weaver owns the
  [Logs API](https://opentelemetry.io/docs/specs/otel/logs/api/) calls.
- In-memory exporters check SDK records. They cannot prove that a deployment
  preserves context over the wire, routes telemetry to the intended backend
  or meets its performance budget. Exercise the
  [migration checks](./setup.md#migrate-existing-instrumentation) on the
  actual service before retiring its span bridge.
