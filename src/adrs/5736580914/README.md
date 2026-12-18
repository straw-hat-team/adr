---
id: '5736580914'
title: Rust telemetry is written with tracing and exported through OpenTelemetry
state: Draft
created: 2026-10-22
tags: [rust, tracing, opentelemetry, otel, observability, logging, metrics, telemetry]
category: General
---

# Rust telemetry is written with tracing and exported through OpenTelemetry

## Context

[ADR#1008684393](../1008684393/README.md#telemetry) sends traces, metrics and
logs over OTLP to an OpenTelemetry Collector, and
[ADR#1631648331](../1631648331/README.md) makes Rust the language for new
services and programs. Rust offers two APIs to write that telemetry against:
the `tracing` crate, bridged to OpenTelemetry by `tracing-opentelemetry` and
`opentelemetry-appender-tracing`, or the `opentelemetry` crate directly. Each
codebase picking its own leads to broken traces, because the two APIs keep
separate ideas of the current span.

Rust services often depend on `tracing` through Tokio, hyper, tower or tonic.
The `tracing-opentelemetry` layer on a `tracing-subscriber` registry can
export the spans and events those libraries emit.

Going OpenTelemetry-direct everywhere does not remove `tracing`. It adds a
second system next to it:

- `tracing` tracks its own current span and OpenTelemetry tracks its own
  `Context`. `tracing-opentelemetry` bridges them in both directions since
  0.32. With context activation enabled, a `tracing` span with the default
  parent takes the current OpenTelemetry `Context` as its parent. Entering
  the span activates a matching `Context`. An explicit `parent: None` starts
  a new trace.
  Mixing both APIs freely in the same code still produces traces with the
  wrong shape
  ([opentelemetry-rust#1690](https://github.com/open-telemetry/opentelemetry-rust/issues/1690)),
  and the OpenTelemetry Rust maintainers closed the unification discussion
  calling a single context unrealistic
  ([opentelemetry-rust#1571](https://github.com/open-telemetry/opentelemetry-rust/issues/1571)).
- OpenTelemetry's current `Context` is thread-local. Wrapping a handler with
  `FutureExt::with_context` activates it on each poll, including calls the
  handler awaits inline. A separately spawned task needs its own wrapper.
  `tracing` offers `.instrument()` for the same purpose.
- OpenTelemetry Rust has no logging API for application code. Its Logs Bridge
  API "is not intended to be called by application developers directly", and
  `opentelemetry-appender-tracing` is the appender that takes `tracing` events
  ([docs/logs.md](https://github.com/open-telemetry/opentelemetry-rust/blob/main/docs/logs.md)).

`tracing` has been at 0.1 for years and leaves export to subscribers.
The `opentelemetry` API has changed across minor releases. For example,
[0.32 removed several `SpanBuilder` methods](https://docs.rs/crate/opentelemetry/0.33.1/source/CHANGELOG.md)
and moved sampling types into `opentelemetry_sdk`.
Its Traces API and SDK are still Beta, and 1.0 has no date
([project status](https://github.com/open-telemetry/opentelemetry-rust#project-status)).
`tracing-opentelemetry` has to move in lockstep with every OpenTelemetry minor.
Keeping OpenTelemetry behind a facade limits the code affected by upgrades.

`tracing` still cannot express everything in the OpenTelemetry data model.
The OpenTelemetry Rust project's own guidance says to use `tracing` for logs
and events, the OpenTelemetry Metrics API for metrics, and the OpenTelemetry
Tracing API for spans
([docs/traces.md](https://github.com/open-telemetry/opentelemetry-rust/blob/main/docs/traces.md),
work in progress). It also narrows where that matters: for internal spans,
in-process work that never crosses a process boundary, `tracing` through the
bridge gives a result "nearly identical" to the OpenTelemetry API. The gaps
sit at the edges and in a few kinds of data:

- **Edge spans:** span kind, a remote parent and links matter most on the
  server, client, producer and consumer spans at a process boundary. Through
  `tracing`, the bridge needs the parent, kind and sampling links before
  the underlying OpenTelemetry span starts. By the time an `#[instrument]`
  function body runs, the span has already been entered
  ([tracing-opentelemetry#253](https://github.com/tokio-rs/tracing-opentelemetry/issues/253)),
  and `otel.name` or `otel.kind` recorded later are silently dropped
  ([tracing-opentelemetry#240](https://github.com/tokio-rs/tracing-opentelemetry/issues/240)).
- **Metrics:** the `MetricsLayer` has no units or descriptions, takes only
  static names, and degrades filtering for every layer.
- **Recorded spans:** `tracing` has no explicit start or end timestamps, so a
  span replayed from recorded data cannot be expressed.
- **Structured values:** array attributes, structured log bodies such as
  GenAI message content, and `valuable` cannot be passed through as typed
  structures.
- **Baggage:** `tracing` has no notion of it.

Every limitation, with its workaround and the upstream issue, is in
[tracing limitations](./references/limitations.md).

The costs are not the same size. Those gaps cover the boundary middleware,
metric instruments and a handful of call sites, and all of them can live in
one crate. Going OpenTelemetry-direct everywhere touches every instrumented
function, adds manual context passing across `.await`, and puts every call
site on OpenTelemetry's breaking releases. The trade flips only for a program
whose telemetry is mostly in the gaps, such as one that mostly emits GenAI
events with structured bodies or mostly replays spans.

## Resolution

Chosen option: application code writes logs and spans with `tracing`, and
everything that needs the OpenTelemetry API lives in one telemetry crate,
because it keeps OpenTelemetry's release churn and context handling out of
domain code while using the OpenTelemetry API exactly where `tracing` falls
short.

### Application code

- Application and library code **MUST** write logs as `tracing` events and
  internal spans as `tracing` spans, through `#[instrument]`,
  `.instrument()` or `tracing::span!`.
- Events **SHOULD** set `name:` and `target:` explicitly. Without `name:`, the
  appender exports a synthesized `event <file>:<line>` as the event name
  ([opentelemetry-rust#3797](https://github.com/open-telemetry/opentelemetry-rust/issues/3797)).
- Attribute and event names **MUST** follow the OpenTelemetry semantic
  conventions, written as dotted `tracing` field names such as
  `"http.request.method"`.
- Code **MUST NOT** hold a `Span::enter` guard across `.await`. Use
  `.instrument()` for futures and `in_scope` for synchronous work. Carry an
  active `tracing` span into spawned tasks with `.in_current_span()`. When
  only an edge context is active, use the telemetry crate's
  [task wrapper](./references/setup.md#tasks-and-threads).
- Code **MUST NOT** use the `log` crate macros, `println!`, `eprintln!` or
  `dbg!` for diagnostics.
- Code outside the telemetry crate **MUST NOT** depend on `opentelemetry`,
  `opentelemetry_sdk`, `tracing-opentelemetry` or any other OpenTelemetry
  crate.

### The telemetry crate

- A program **MUST** keep all OpenTelemetry code in a single telemetry crate
  of its workspace. It is the only place that installs the providers and the
  only crate allowed to use the OpenTelemetry API.
- It **MUST** install the providers once, at startup, from the standard
  `OTEL_*` environment variables
  ([ADR#1008684393](../1008684393/README.md#telemetry)): `tracing-subscriber`
  with the `tracing-opentelemetry` layer for spans, the
  `opentelemetry-appender-tracing` layer for logs, the W3C Trace Context and
  Baggage propagators, and the OTLP exporters.
- It **MUST** filter the exporter's own transport crates (`hyper`, `h2`,
  `tonic`, `reqwest`) out of the OpenTelemetry layers, so exporting telemetry
  does not produce telemetry
  ([opentelemetry-rust#2877](https://github.com/open-telemetry/opentelemetry-rust/issues/2877)).
- It **MUST** flush and shut the providers down on exit, with a bounded
  timeout.
- Edge spans (server, client, producer and consumer) **MUST** be created by
  boundary middleware in the telemetry crate, which extracts or injects the
  W3C `traceparent`, `tracestate` and `baggage` headers and sets the span kind
  at creation. It **SHOULD** use the OpenTelemetry Tracing API for edge spans
  and **MUST** make the edge span current while the handler runs so internal
  spans and logs share its trace.
- Metrics **MUST** use the OpenTelemetry Metrics API, with instruments
  declared in the telemetry crate and exposed to application code as
  functions or types named for the domain. Metrics **MUST NOT** go through the
  `tracing-opentelemetry` `MetricsLayer`.
- Recorded spans with explicit timestamps, array attributes and structured log
  bodies **MUST** be emitted through functions in the telemetry crate that use
  the OpenTelemetry API and the active `Context`.
- Baggage is context propagation, not span data. The telemetry crate **MUST**
  create it, attach it to the `Context`, and extract and inject it at service
  boundaries alongside the trace context.
- All OpenTelemetry crates **MUST** stay on one minor version across the
  workspace, upgraded together with the matching `tracing-opentelemetry`.

### Enforcement

- The dependency boundary **MUST** be enforced in CI with `cargo-deny`, using
  `bans.deny` with `wrappers` that names the telemetry crate and the
  OpenTelemetry crates that depend on each other.
- Clippy **SHOULD** deny the `log` macros, `println!`, `eprintln!`, `dbg!`,
  and span guards held across `.await`, with `disallowed-macros` and
  `await-holding-invalid-types`.

The configuration for both is in [setup](./references/setup.md#enforcement).

### Exceptions

- A program whose telemetry is mostly in the gaps above **MAY** use the
  OpenTelemetry API throughout, and **MUST** record that in its own ADR that
  links here.
- This ADR **SHOULD** be revisited when OpenTelemetry Rust reaches 1.0 for
  traces, or when the share of code that needs the OpenTelemetry API stops
  being an exception.

## Links

- [Tracing limitations](./references/limitations.md)
- [Setup](./references/setup.md)
- [ADR#1008684393](../1008684393/README.md)
- [ADR#1631648331](../1631648331/README.md)
- [Tech Radar: OpenTelemetry](../../radar/items/opentelemetry.md)
- [Tech Radar: Rust](../../radar/items/rust.md)
- [OpenTelemetry Rust traces guidance](https://github.com/open-telemetry/opentelemetry-rust/blob/main/docs/traces.md)
- [OpenTelemetry Rust logs guidance](https://github.com/open-telemetry/opentelemetry-rust/blob/main/docs/logs.md)
- [tracing-opentelemetry](https://github.com/tokio-rs/tracing-opentelemetry)
