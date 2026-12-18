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

## Resolution

Use the [shared Weaver Rust templates](https://github.com/TrogonStack/trogonstack-weaver-packages/tree/main/templates/code/rust)
to call the OpenTelemetry API directly for the signals we define. The same
rule applies inside a library, inside a service and at a process boundary.
The application owns the SDK.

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

The application configures the logger to select registered events by name
and severity. For example, it can enable a debug event for delayed invoice
delivery while investigating a backlog. The call always supplies the invoice
ID required by the registry. Disabling the event leaves that contract in
place. No flag, build profile or time limit can waive it.

### Library responsibilities

- An instrumented library **MUST** accept the generated handles or instruments
  it needs at construction. It **MUST** work with no-op handles when its caller
  has no SDK. Code that emits no telemetry needs no telemetry dependency.
- Generated code and context helpers may depend on the `opentelemetry` API.
  Libraries **MUST NOT** require `opentelemetry_sdk` or exporters at runtime,
  install a subscriber or look up providers in process globals. Tests may
  inject SDK providers with in-memory exporters.
- Keep instrumentation local to the operation. A library can bundle generated
  instruments behind its own methods so its business methods need no SDK types.

### Application responsibilities

- At startup the application **MUST** configure the resource, providers,
  propagation, sampling and exporters once. It builds and injects the handles.
  It may share that setup through a runtime crate. The application owns
  flushing and shutdown within its termination deadline.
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
