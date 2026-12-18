# Verify Rust instrumentation

[ADR#5736580914](../README.md) chooses generated OpenTelemetry calls for
the contracts they enforce. This page describes what can be checked with
the generator and what still needs a service test.

## Run the consumer tests

From the root of the [shared Weaver package](https://github.com/TrogonStack/trogonstack-weaver-packages),
check out the revision used to generate the application. Use a revision
containing the Rust `spans/tests/lifetime.rs` and `spans/tests/start.rs`
fixtures. The older v0.5.0 package predates these APIs.

```sh
mise run weaver:test:templates
mise run weaver:test:rust
```

The template suite regenerates the fixtures and compares them with the
expected output. The Rust harness builds that output in consumer crates,
runs tests and Clippy, and checks the expected diagnostic for each invalid
caller. Run both commands so a stale snapshot cannot hide a template change.

Look under `templates/code/rust/tests/` for the checks.

- `spans/compile-fail/` catches missing required arguments and attempts to
  set a sampling-only attribute on the active span.
- `spans/tests/start.rs` uses a sampler that drops an unlinked span and
  accepts spans with the expected links. Export preserves the remote parent
  and replay timestamps.
- `spans/tests/lifetime.rs` checks context restoration between polls, late
  attributes and cancellation while another context survives.
- `params/tests/operation.rs` sends a generated event and a diagnostic from a
  spawned task. The log appender correlates both with the invoice span.
  A plain spawn has no active parent in this test. With no-op handles the
  operation preserves its caller's trace context without recording a span.
- `entities/test.rs` builds an SDK resource in the application from generated
  attributes and the schema URL. The generated crate compiles without the SDK.
- `metrics/test.rs` checks exported names, units, values and typed attributes.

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
Review new instrumentation for handwritten spans and instruments. A crate
dependency check alone cannot tell which functions a caller used.

## What these tests leave open

- The Rust type system checks required arguments and their types. It cannot
  prove that the value is correct, that a conditional requirement applies
  or that the operation was instrumented exactly once.
- Generated event emitters produce named log records with typed attributes.
  An arbitrary structured log body needs a representation in the registry
  and generator. Debug formatting a collection turns it into text.
- A bridge can preserve parentage for existing internal spans. The reason to
  migrate is the generated contract. The
  [Rust trace guidance](https://github.com/open-telemetry/opentelemetry-rust/blob/main/docs/traces.md)
  describes the tradeoffs. The [Rust logging guidance](https://github.com/open-telemetry/opentelemetry-rust/blob/main/docs/logs.md)
  covers diagnostics, and the [Logs API](https://opentelemetry.io/docs/specs/otel/logs/api/)
  supports instrumentation libraries emitting records.
- In-memory exporters check SDK records. They cannot prove that a deployment
  preserves context over the wire, routes telemetry to the intended backend
  or meets its performance budget. Exercise the
  [migration checks](./setup.md#migrate-existing-instrumentation) on the
  actual service before retiring its span bridge.
