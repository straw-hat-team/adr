# Setup

How the telemetry crate from
[ADR#5736580914](../README.md#the-telemetry-crate) is built, and the
configuration that enforces the boundary. This guide uses the
[versions listed in tracing limitations](./limitations.md#versions).

## Startup

The telemetry crate exposes one function that `main` calls before anything
else, and returns a guard that `main` holds until exit.

- Build the resource with `Resource::builder()`, not `builder_empty()`. Only
  the former reads `OTEL_SERVICE_NAME` and `OTEL_RESOURCE_ATTRIBUTES`.
- Leave the exporter unconfigured in code. `opentelemetry-otlp` reads
  `OTEL_EXPORTER_OTLP_ENDPOINT`, `_PROTOCOL`, `_HEADERS`, `_TIMEOUT` and
  `_COMPRESSION`, with the per-signal variants taking precedence, and the SDK
  reads `OTEL_TRACES_SAMPLER` and `OTEL_TRACES_SAMPLER_ARG`.
- Read `OTEL_SDK_DISABLED`, `OTEL_PROPAGATORS` and
  `OTEL_TRACES_EXPORTER`, `OTEL_METRICS_EXPORTER`, `OTEL_LOGS_EXPORTER` in the
  telemetry crate. The Rust SDK does not read them; Spin
  ([env.rs](https://github.com/spinframework/spin/blob/main/crates/telemetry/src/env.rs))
  and wasmCloud
  ([otel.rs](https://github.com/wasmCloud/wasmCloud/blob/main/crates/wash-runtime/src/observability/otel.rs))
  implement them the same way.
- Install a [`TextMapCompositePropagator`](https://docs.rs/crate/opentelemetry/0.33.1/source/src/propagation/composite.rs)
  with `global::set_text_map_propagator`. Combine `TraceContextPropagator`
  for `traceparent` and `tracestate` with `BaggagePropagator` for `baggage`.
  Keep propagation active when export is disabled.
- Register `global::set_meter_provider` so the metric instruments resolve.

The subscriber stacks the layers on one registry, each with its own filter:

```text
registry
├── fmt layer                         filter: RUST_LOG
├── tracing-opentelemetry layer       filter: hyper, h2, tonic, reqwest off
└── appender-tracing bridge layer     filter: hyper, h2, tonic, reqwest off
```

Per-layer filters let local output and exported telemetry differ. The
transport filter on the OpenTelemetry layers stops the exporter's own HTTP and
gRPC traffic from being exported in turn
([basic-otlp example](https://github.com/open-telemetry/opentelemetry-rust/blob/main/opentelemetry-otlp/examples/basic-otlp/src/main.rs)).

## Shutdown

After draining requests, explicitly shut down the tracer, logger and meter
providers while the runtime is still available. Give the whole operation a
deadline shorter than the remaining termination grace period. Run blocking
provider calls on a separate thread and wait for completion only until that
deadline. In 0.33.1 the
[meter provider](https://docs.rs/crate/opentelemetry_sdk/0.33.1/source/src/metrics/meter_provider.rs)
ignores the timeout passed to `shutdown_with_timeout`. A synchronous
`force_flush` can also block before shutdown begins.

Use the guard's `Drop` only as a fallback. An abort skips destructors, and a
panic hook that waits on the exporter can deadlock if the exporter panicked.

## Boundaries

Install middleware on HTTP requests, gRPC calls and NATS messages. Skip
operational routes under `/-/` and `grpc.health.v1` before creating spans,
as required by [ADR#1008684393](../../1008684393/README.md#telemetry).

1. On receipt, use `extract_with_context(&Context::new(), carrier)`. An
   absent or malformed `traceparent` then starts a fresh trace instead of
   inheriting an unrelated span on the worker thread.
1. Start the server or single-message consumer span with the extracted
   context as its parent. Use `parent.with_span(span)` to retain baggage.
   Run the handler with `FutureExt::with_context` so its context is active
   on every poll. For batch consumers, supply the
   [message links](./limitations.md#links) before sampling.
1. On send, start a client or producer span under the active context. Use
   `inject_context` with that outgoing span's context so the next service
   sees the outgoing span ID in `traceparent`. Propagate `tracestate` and
   permitted baggage with it. Keep the outgoing context current during I/O.

`tower-http`'s `TraceLayer` builds a `tracing` span but does not extract or
inject context. Use a tower layer on the gRPC server and channel to handle
metadata. For `async-nats`, implement the OpenTelemetry `Injector` and
`Extractor` over the message headers, following
the W3C `traceparent` header NATS uses for message tracing
([NATS ADR-41](https://github.com/nats-io/nats-architecture-and-design/blob/main/adr/ADR-41.md)).

### Tasks and threads

Keep the bridge's default `with_context_activation(true)`. A handler's
`#[instrument]` span then inherits the edge context. Inside that span use
`tokio::spawn(fut.in_current_span())` for a task, or capture
`tracing::Span::current()` and call `span.in_scope(...)` on a worker thread.

When the only active span comes from the OpenTelemetry API, there is no
`tracing` span for `.in_current_span()` to capture. Expose a wrapper in the
telemetry crate that calls `fut.with_current_context()` before spawning.
For blocking work, capture `Context::current()` before dispatch and attach
it inside the closure for the duration of the work.

## Tests

Use `InMemorySpanExporter` and `InMemoryLogExporter` from
`opentelemetry_sdk` with the `testing` feature. Scope the subscriber to the
test future with `.with_subscriber(...)` and pass it to spawned tasks with
`.with_current_subscriber()`. A thread-local default alone misses work that
moves to another runtime thread. Close the spans and flush before asserting.

- Send a sampled request with trace state and baggage. Check the parent IDs
  from the remote span through the server, handler and client spans. Extract
  the outbound headers and compare the trace ID, client span ID, trace state
  and baggage with the expected values.
- Spawn work before and inside the handler's first `tracing` span. Check that
  each log carries the trace ID and the span ID active at its spawn point.
- Repeat with missing and malformed trace headers under an unrelated ambient
  span. Check that neither request inherits that span or the previous
  request's baggage.

## Enforcement

Run `cargo deny check bans` in CI to reject direct dependencies on the
listed crates outside the allowed wrappers. This example covers the
[documented versions](./limitations.md#versions) with the default OTLP HTTP
exporter. Replace `telemetry` with the name of the workspace's telemetry crate.

```toml
# deny.toml
[bans]
deny = [
  { crate = "opentelemetry", wrappers = [
    "telemetry",
    "opentelemetry_sdk",
    "opentelemetry-http",
    "opentelemetry-otlp",
    "opentelemetry-proto",
    "opentelemetry-appender-tracing",
    "tracing-opentelemetry",
  ] },
  { crate = "opentelemetry_sdk", wrappers = ["telemetry", "opentelemetry-otlp", "opentelemetry-proto"] },
  { crate = "tracing-opentelemetry", wrappers = ["telemetry"] },
  { crate = "opentelemetry-http", wrappers = ["telemetry", "opentelemetry-otlp"] },
  { crate = "opentelemetry-otlp", wrappers = ["telemetry"] },
  { crate = "opentelemetry-proto", wrappers = ["telemetry", "opentelemetry-otlp"] },
  { crate = "opentelemetry-appender-tracing", wrappers = ["telemetry"] },
]
```

Each `wrappers` list names the allowed direct dependents of one crate. For
example, `opentelemetry-otlp` needs `opentelemetry-http` for HTTP export and
has its own ban so application crates cannot use the exporter directly.
Review the graph when adding crates or changing features. If you enable
`jaeger_remote_sampler`, add `opentelemetry_sdk` to the wrappers for
`opentelemetry-http`. Give new OpenTelemetry crates their own bans.

Configure Clippy to flag diagnostic macros and span guards held across
`.await`.

```toml
# clippy.toml
disallowed-macros = [
  { path = "log::log", reason = "use tracing" },
  { path = "log::trace", reason = "use tracing" },
  { path = "log::debug", reason = "use tracing" },
  { path = "log::info", reason = "use tracing" },
  { path = "log::warn", reason = "use tracing" },
  { path = "log::error", reason = "use tracing" },
  { path = "std::println", reason = "use tracing" },
  { path = "std::eprintln", reason = "use tracing" },
  { path = "std::dbg", reason = "use tracing" },
]
await-holding-invalid-types = [
  { path = "tracing::span::Entered", reason = "use .instrument() for futures or in_scope for synchronous work" },
  { path = "tracing::span::EnteredSpan", reason = "use .instrument() for futures or in_scope for synchronous work" },
]
```

Set the lint levels in the workspace root so violations fail CI.

```toml
# Cargo.toml
[workspace.lints.clippy]
disallowed_macros = "deny"
await_holding_invalid_type = "deny"
```

Opt each package into the workspace lints in its own manifest, including
the root package if there is one.

```toml
# Member Cargo.toml
[lints]
workspace = true
```

Run `cargo clippy --workspace --all-targets` in CI. If a command line tool
uses `println!` for its output, scope `#[allow(clippy::disallowed_macros)]`
to the function that renders that output.
