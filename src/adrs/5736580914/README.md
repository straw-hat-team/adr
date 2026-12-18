---
id: '5736580914'
title: Rust services and libraries use Weaver-generated OpenTelemetry instrumentation
state: Draft
created: 2026-10-22
tags: [rust, weaver, tracing, opentelemetry, otel, observability, logging, metrics, telemetry]
category: General
---

# Rust services and libraries use Weaver-generated OpenTelemetry instrumentation

## Context

A store knows when it lost a change event. The application that opened the
store knows its deployment identity, sampling policy and Collector endpoint.
The store needs to report the loss even when different programs use it.
Requiring the store to configure an exporter would force every caller to
accept its choice of backend and runtime.

[ADR#1008684393](../1008684393/README.md#telemetry) specifies how services
export telemetry. [ADR#4711775939](../4711775939/README.md#opentelemetry-semantic-conventions)
gives the semantic convention registry a home in `otel/registry/`. We still
need to ensure that [Rust](../1631648331/README.md) callers follow that
registry when they record an operation.

Both a `tracing` span and an OpenTelemetry span can preserve the correct
parent. A handwritten call to either API can also omit a required attribute,
use the wrong type or turn an array into debug text. Generating only the
attribute keys leaves those mistakes possible. A typed span starter can
require an attribute as an argument and restrict which fields can be set
after sampling. Changing that contract makes affected callers fail to
compile when we regenerate and build them.

A diagnostic can be useful for only a few minutes. Even then, whoever enables
it needs to know what happened and which fields it carries. A registered
event gives it a stable name and typed fields. An operator can then turn on
the detail for an investigation without changing the code.

Weaver's Rust templates already accepted caller-supplied providers in
v0.5.0. They also let a library call `Logger::default()` and silently
discard every event, even when the application had configured an exporter.
Separately, the [entity template](https://github.com/TrogonStack/trogonstack-weaver-packages/blob/a21e283b526eb6e42557b1ba7a0d6c198ded833f/templates/code/rust/entities.rs.j2#L73-L84)
generated a conversion to `opentelemetry_sdk::Resource`. Any crate compiling
those entities needed the SDK, even if it never called the conversion.

## Resolution

**Instrumented libraries depend on the OpenTelemetry API. The application
owns the SDK and passes each library the instruments it needs.**

The `opentelemetry` crate defines the API for recording spans, metrics and
logs. Services and libraries call it through the same typed interfaces from
the [shared Weaver Rust templates](https://github.com/TrogonStack/trogonstack-weaver-packages/tree/main/templates/code/rust).
The `opentelemetry_sdk` crate implements that API. The application configures
its providers and connects them to exporters.

**Weaver wraps OpenTelemetry handles for type safety only.** A generated
`Logger<L>` stores just the OpenTelemetry logger `L`. Rust's
`#[repr(transparent)]` gives both types the same layout. The registry
determines which calls and attributes compile. Passing a currency where
an invoice ID is required fails to compile even though both wrap strings.

At startup a server creates an SDK tracer provider, builds the
store's generated tracer from that provider and passes it to `Store::new`.
When the store starts a span, the server's SDK processes it. A test that
wants to disable recording passes a tracer built from an explicit no-op
provider to the same constructor.

### Recording an operation

| Intent                                                        | Interface                   |
| ------------------------------------------------------------- | --------------------------- |
| Trace work, including internal calls and transport operations | Generated span starter      |
| Count, measure or observe a value                             | Generated metric instrument |
| Log an occurrence at any severity, including debug and trace  | Generated event emitter     |

- Define or import each span, metric and log event in the registry.
  New instrumentation **MUST** use the generated interfaces. Callers **MUST NOT**
  rebuild instruments from constants, create parallel spans with `#[instrument]`
  or `tracing::span!`, or encode metrics as log messages.
- Every log we write **MUST** use the generated emitter for the occurrence,
  including temporary diagnostics and logs disabled by default. Callers
  **MUST NOT** use handwritten log records, logging macros or a generic
  message event to bypass the registry.
- Set the parent, kind, sampling attributes and any links needed by the sampler
  before starting a span. Make its OpenTelemetry `Context` current while the
  operation runs. Carry that context into related tasks and across transport
  boundaries. A thread-local guard **MUST NOT** span an `.await`.

### Choosing which logs to emit

The library reports a delivery delay as a registered `Debug` event with
the required invoice ID. The application configures filtering on its
OpenTelemetry provider at startup. The generated emitter asks the injected
OpenTelemetry logger's `event_enabled` method whether to create a record.
The wrapper stores no threshold and makes no filtering decision.

An operator can lower the application's minimum from `Info` to `Debug`
to see the delay. The library makes the same typed call in both cases.
No flag, build profile or time limit can waive the registry contract.

### Library responsibilities

- An instrumented library **MUST** require the generated handles or instruments
  it needs at construction and accept both SDK and no-op implementations.
  It **MUST NOT** supply its own fallback, read logging configuration or choose
  a minimum severity. Code that emits no telemetry needs no telemetry dependency.
- Libraries **MUST** keep `opentelemetry_sdk` and exporters out of their
  normal dependency graph, including generated code. Tests may use the SDK
  as a development dependency. Libraries **MUST NOT** install a subscriber
  or look up providers in process globals.
- Keep instrumentation local to the operation. A library can bundle generated
  instruments behind its own methods so its business methods need no SDK types.

### Application responsibilities

- At startup the application **MUST** configure the resource, providers,
  propagation, sampling, log filtering and exporters once. It **MUST** construct
  the generated handles and pass each library the ones it needs. It may share
  that setup through a runtime crate. The application owns flushing and
  shutdown within its termination deadline.
- To disable recording, the caller **MUST** explicitly supply handles
  built from OpenTelemetry no-op providers. Generated handles, spans and
  metric instruments do not implement `Default`. Omitting a required
  dependency is a compile error.
- Generated entities supply typed attributes. The application combines
  them with the registry schema URL to [build the SDK resource](./references/setup.md#connect-the-application).
- Services **MUST** follow [the OTLP and serving rules](../1008684393/README.md#telemetry).
  Isolate any bridge needed for dependency output in the application.
  Each operation **MUST** have one owner during migration.
- Pin the generator and registry inputs. CI **MUST** check regeneration,
  compile the consumers and verify the library dependency boundary. Test
  exported records, including parentage, field types, cancellation and
  diagnostic filtering.

This costs a generation step and requires compatible OpenTelemetry API
versions across consumers. When the registry or template lacks a capability,
extend it and test the generated caller before migrating that operation.

## Links

- [Set up and migrate Rust instrumentation](./references/setup.md)
- [Verify the decision and understand the limits](./references/limitations.md)
- [Tech Radar for OpenTelemetry](../../radar/items/opentelemetry.md)
- [OpenTelemetry client design principles](https://opentelemetry.io/docs/specs/otel/library-guidelines/)
- [Rust tracing guidance](https://github.com/open-telemetry/opentelemetry-rust/blob/main/docs/traces.md)
- [Rust logging guidance](https://github.com/open-telemetry/opentelemetry-rust/blob/main/docs/logs.md)
