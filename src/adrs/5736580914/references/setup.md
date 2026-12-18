# Set up Rust telemetry

Use this guide to apply [ADR#5736580914](../README.md) to an application
and the libraries it calls. The examples use the Rust fixtures in the
[shared Weaver package](https://github.com/TrogonStack/trogonstack-weaver-packages/tree/main/templates/code/rust).

## Generate the library interfaces

1. Declare or import the semantic conventions in
   [`otel/registry/`](../../4711775939/README.md#opentelemetry-semantic-conventions).
   Give a span its kind, naming rules and required attributes. Mark any
   optional attributes that influence sampling as sampling-relevant.
1. Pin Weaver, the registry dependencies and the shared templates and policies.
   Check the registry and generate the `code/rust` target into a dedicated
   module. Use a package revision with `SpanStart`, `in_scope`,
   `with_minimum_severity` and `into_attributes`.
   [Verify the output](./limitations.md#run-the-consumer-tests)
   before upgrading a pin.
1. Set the instrumentation name and version for the code that records the
   signals. The registry supplies the schema URL. The application supplies
   `service.name` on its resource, so the same library can run in different
   services.
1. Keep the OpenTelemetry API available to the generated module. Use a Rust
   toolchain with async closures (1.85 or later) and meet the minimum versions
   of the pinned dependencies. Keep the SDK and exporters in the application.
   An instrumented library can use the SDK as a development dependency.

## Connect the application

Build the resource and providers once. Use `Resource::builder()` to include
the default detectors for `OTEL_SERVICE_NAME` and `OTEL_RESOURCE_ATTRIBUTES`.
For a generated entity, move the attributes into the application's resource
builder. This replaces `Resource::from(entity)` in older generated code.

```rust
let resource = opentelemetry_sdk::Resource::builder()
    .with_schema_url(entity.into_attributes(), semconv::SCHEMA_URL)
    .build();
```

Configure the OTLP exporters from the standard `OTEL_*` environment variables
and send all signals to the [Collector](../../1008684393/README.md#telemetry).
Check which settings the pinned SDK reads. In Rust 0.33 the application
handles `OTEL_SDK_DISABLED`, `OTEL_PROPAGATORS` and the signal exporter
selectors. Keep propagation working when export is disabled.

Build the generated handles from the matching providers. For example, a store
can accept a generated meter and construct its counters once. A component
that also traces operations and emits events can take a tracer and logger.
The constructors accept providers through OpenTelemetry API traits. Read
`minimum_severity` from application configuration as an OpenTelemetry
`Severity`, for example `Severity::Info`.

```rust
let meter = semconv::meter::Meter::new(&meters, Default::default());
let tracer = semconv::tracer::Tracer::new(&traces, Default::default());
let logger = semconv::logger::Logger::new(&logs, Default::default())
    .with_minimum_severity(minimum_severity);
```

For a program without an SDK, use the handles' no-op defaults. The generated
tracer and logger keep their concrete types. A field written as
`semconv::tracer::Tracer` selects the no-op tracer. To accept either provider,
make the component generic over the OpenTelemetry API type.

```rust
struct Store<T: opentelemetry::trace::Tracer> {
    tracer: semconv::tracer::Tracer<T>,
}

let instrumented = Store { tracer };
let disabled = Store { tracer: semconv::tracer::Tracer::default() };
```

Methods that put the span in a context require `T::Span: Send + Sync + 'static`.
Choose the handles when constructing the component. Its business methods use
the same generated calls in either case.

## Enable a diagnostic

Describe the occurrence in the registry, even if you only need the log
during an investigation. For example, the `params` fixture defines
`acme.billing.invoice.delivery_delayed` with a required invoice ID.
Generate the emitter and call it where the delay is detected.

```rust
use opentelemetry::{logs::Severity, Context};
use semconv::{attribute::BillingInvoiceId, event};

event::emit_billing_invoice_delivery_delayed(
    &Context::current(),
    &logger,
    BillingInvoiceId::from("invoice-1"),
    [event::BillingInvoiceDeliveryDelayedOption::Severity(Severity::Debug)],
);
```

The generated logger skips records below the configured minimum. For the
rest it checks the provider's `event_enabled` with the severity and registered
name before creating a record. Without an explicit minimum the logger passes
all levels to the provider. The registry's `opt_in` annotation documents
intent and does not install a runtime filter.

With a minimum of `Info` the fixture records invoice issuance. Set the
minimum to `Debug` when constructing the logger to also see the delay.
Restore the threshold when the investigation ends. Both configurations
require the same typed invoice ID. Keep flags and environment lookups
out of the operation itself.

If you need logs from a dependency that uses `tracing`, restrict the
appender to the dependency's targets and exclude the exporter's own
transport to prevent feedback. Generated emitters send records directly
to the injected logger.

## Trace an operation

Start the generated span with the active context. Pass the same parent to
`in_scope` so the operation retains the parent's baggage. The generated
future makes the span current on each poll and ends it on completion or
cancellation. Record the outcome inside the closure while the typed handle is
still available. This example uses the `spans` fixture and a caller-supplied
future that returns a generated task ID.

```rust
let parent = opentelemetry::Context::current();
let span = trace::start_myapp_task_run(
    &parent,
    &tracer,
    trace::MyappTaskRunName::ByState,
    attribute::MyappTaskState::Queued,
    [],
);
span.in_scope(&parent, async |active| {
    let id = run_task().await;
    active.set_attributes([trace::MyappTaskRunAttr::TaskId(id)]);
}).await;
```

When spawning related work, capture the context **before** dispatch. Inline
awaits run within their caller's scope. A task scheduled independently may
run on a different thread.

```rust
use opentelemetry::context::FutureExt;

let child = tokio::spawn(task.with_current_context());
```

For synchronous work on a worker thread, capture `Context::current()` on
the caller and attach it for the duration of the worker closure. Keep
thread-local guards out of async suspension points.

## Cross a transport boundary

Use a composite W3C Trace Context and Baggage propagator at the HTTP, gRPC or
messaging adapter. Skip operational endpoints under `/-/` and
`grpc.health.v1` before creating spans.

- On receipt, extract against a fresh context with
  `extract_with_context(&Context::new(), carrier)`. An invalid or missing
  trace header then cannot pick up an unrelated ambient parent.
- Start the generated server span with the extracted parent. For a batch
  consumer, collect the message contexts and supply links before sampling
  through `tracer::SpanStart::new(&parent).with_link(message_span_context)`.
  Chain `with_link` for each message. A link added after start cannot affect
  the sampling decision.
- On send, create the client or producer span first. Inject its context
  into the outgoing headers so the receiver sees that span's ID. Propagate
  `traceparent`, `tracestate` and only the baggage allowed across that
  boundary. Keep the span alive through the I/O it measures.
- To replay a recorded span, pass `SpanStart::new(&parent).with_start_time(start)`
  to the starter and call `end_with_timestamp(end)` on the returned span.

## Shut down

Drain requests, then flush and shut down the providers while the runtime
is available. Bound the entire operation by the remaining termination grace
period. Run blocking provider calls on a separate thread and wait only until
the deadline. The [0.33.1 meter provider](https://docs.rs/crate/opentelemetry_sdk/0.33.1/source/src/metrics/meter_provider.rs)
ignores the argument to `shutdown_with_timeout`. A preceding synchronous
`force_flush` may also block.

## Migrate existing instrumentation

1. Capture the current trace shape, event names, metric units and field types
   for an operation, including its failure path. Identify which layer owns
   each span, including spans emitted by dependencies.
1. Define an event for each diagnostic you retain. Generate its typed
   interfaces and replace the old call in the same change. Remove the
   corresponding `#[instrument]`, manual span or logging macro.
   Preserve externally consumed names and units or coordinate their migration.
1. Compare the emitted records through a Collector. Check the incoming parent,
   the outgoing span ID, the final outcome, cancellation and any duplicate
   records. Check the logs with debug disabled and enabled. Test disabled
   export too.
1. Remove span and log bridges once no dependency needs them. Keep the
   [verification checks](./limitations.md) in CI.
