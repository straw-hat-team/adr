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
   module inside the crate that records the signals. Use a package revision
   with crate-private signals, explicit providers, `SpanStart`, `in_scope`
   and `into_attributes`.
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

### Expose a signal to another crate

Leave the export lists empty for internal instrumentation. A library can
expose its generated `semconv` module for application setup. Its event
emitters, span starters, metric instruments and their signal-specific
types still have `pub(crate)` visibility. A Cargo package's binary and
library are separate crates.

If another crate owns a legitimate call site, add just that signal to
the file passed to Weaver's `--params`. This example exports invoice
issuance while keeping the delay diagnostic private.

```yaml
params:
  public_events: [acme.billing.invoice.issued]
```

Use `public_spans` for span types and `public_metrics` for metric names.
List full identifiers before stripping vendor prefixes. To share a
refinement, list its own ID. Generation rejects wildcards and names absent
from the generated registry. The enclosing module must also be public
or the owner must re-export the selected API.

## Connect the application

Keep `opentelemetry` in the generated module's normal dependencies. Put
`opentelemetry_sdk` and the OTLP exporter in the application's normal
dependencies. Moving the SDK to `[dev-dependencies]` in a library lets its
tests use in-memory exporters. A deployed service still needs the SDK.

### Build the resource at startup

When upgrading older generated code, replace `Resource::from(entity)` or
`entity.into()` in the application. The entity now supplies attributes
through `into_attributes()`. Use `builder_empty()` to preserve the old
conversion's behavior without implicit resource detectors.

```rust
let resource = opentelemetry_sdk::Resource::builder_empty()
    .with_schema_url(entity.into_attributes(), semconv::SCHEMA_URL)
    .build();
```

For a service that reads `OTEL_SERVICE_NAME` and `OTEL_RESOURCE_ATTRIBUTES`,
use `Resource::builder()` to include the default detectors. Give the
providers the same resource.

Configure the OTLP exporters from the standard `OTEL_*` environment variables
and send all signals to the [Collector](../../1008684393/README.md#telemetry).
Check which settings the pinned SDK reads. In Rust 0.33 the application
handles `OTEL_SDK_DISABLED`, `OTEL_PROPAGATORS` and the signal exporter
selectors. Keep propagation working when export is disabled.

### Pass the generated handles into the library

In the **library**, accept the generated handle in the constructor. For
example, a store that only traces operations needs a tracer. The type
parameter `T` uses the OpenTelemetry API trait so the store can accept
either an SDK tracer or a no-op tracer.

```rust
pub struct Store<T: opentelemetry::trace::Tracer> {
    tracer: semconv::tracer::Tracer<T>,
}

impl<T: opentelemetry::trace::Tracer> Store<T> {
    pub fn new(tracer: semconv::tracer::Tracer<T>) -> Self {
        Self { tracer }
    }
}
```

In the **application**, use the same generated module as the library.
Build the tracer from the application's configured SDK tracer provider
(`traces`) and pass it into the store.

```rust
use semconv::{options::InstrumentationOptions, tracer::Tracer};

let tracer = Tracer::new(&traces, InstrumentationOptions::default());
let store = Store::new(tracer);
```

The store passes `&self.tracer` to its generated span starters. Methods
that put the span in a context require `T::Span: Send + Sync + 'static`.
`InstrumentationOptions::default()` supplies empty scope attributes. It
never selects a provider.

For a test that disables recording, pass a tracer built with the API's
no-op provider to the same constructor.

```rust
let traces = opentelemetry::trace::noop::NoopTracerProvider::new();
let tracer = Tracer::new(&traces, InstrumentationOptions::default());
let store = Store::new(tracer);
```

When upgrading, replace `Tracer::default()`, `Meter::default()` and
`Logger::default()` at the application boundary. Start spans through
their generated starters and build metric instruments from the injected
meter. Pass an observation callback for observable instruments.

## Enable a diagnostic

Describe the occurrence in the registry, even if you only need the log
during an investigation. For example, the `params` fixture defines
`acme.billing.invoice.delivery_delayed` with a required invoice ID.
Generate the module inside the billing library. Keep the fixture's
`instrumentation_name: synthetic-billing` and `vendor_prefixes: [acme]`.
Omit its `public_*` lists. The fixture needs those exports because its
integration tests call the generated APIs from a separate crate.

In the **application**, use the SDK's standard log exporter. Import the
library's generated setup types and pass the handles to the library. The
application needs no custom severity processor.

```rust
use billing::{semconv::{logger::Logger, meter::Meter, options::InstrumentationOptions}, Billing};

let logger = Logger::new(&logs, InstrumentationOptions::default());
let meter = Meter::new(&meters, InstrumentationOptions::default());
let billing = Billing::new(logger, &meter);
```

In the **library**, build the private invoice instrument once and report
the delay at `Debug`. Neither recording API appears in the constructor.

```rust
use opentelemetry::{logs::Severity, Context};
pub mod semconv;
use semconv::{
    attribute::BillingInvoiceId, event, logger::Logger, meter::Meter, metric::BillingInvoiceAmount,
};

pub struct Billing<L: opentelemetry::logs::Logger> {
    logger: Logger<L>,
    amount: BillingInvoiceAmount,
}

impl<L: opentelemetry::logs::Logger> Billing<L> {
    pub fn new(logger: Logger<L>, meter: &Meter) -> Self {
        Self { logger, amount: BillingInvoiceAmount::new(meter) }
    }

    fn record_amount(&self, invoice: BillingInvoiceId, amount: f64) {
        self.amount.record(amount, invoice, []);
    }

    fn delivery_delayed(&self, invoice: BillingInvoiceId) {
        event::emit_billing_invoice_delivery_delayed(
            &Context::current(),
            &self.logger,
            invoice,
            [event::BillingInvoiceDeliveryDelayedOption::Severity(Severity::Debug)],
        );
    }
}
```

The generated emitter checks the injected logger's `event_enabled` before
creating a record. The registry's `opt_in` annotation documents intent and
sets no runtime filter.

If you need logs from a dependency that uses `tracing`, restrict the
appender to the dependency's targets and exclude the exporter's own
transport to prevent feedback. Generated emitters send records directly
to the injected logger.

### Filter logs in the Collector

Use a Collector distribution that includes the
[filter processor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/processor/filterprocessor).
The following fragment uses the syntax verified with Collector Contrib
0.163.2. Add the processor to the existing logs pipeline ahead of batching.
Keep the deployment's receiver and exporter names.

```yaml
processors:
  filter/billing:
    error_mode: propagate
    log_conditions:
      - >-
        instrumentation_scope.name == "synthetic-billing"
        and log.severity_number >= SEVERITY_NUMBER_TRACE
        and log.severity_number < SEVERITY_NUMBER_INFO

service:
  pipelines:
    logs:
      receivers: [otlp]
      processors: [filter/billing, batch]
      exporters: [otlp/backend]
```

A match drops the record. Use the library's `instrumentation_name` for
`instrumentation_scope.name`. This rule drops Trace and Debug records for
the `synthetic-billing` instrumentation scope. It preserves unspecified
severity and leaves other scopes alone. Change `SEVERITY_NUMBER_INFO` to
`SEVERITY_NUMBER_DEBUG` and apply the Collector configuration to forward
the delay event. Restore the original rule after the investigation.

Both events leave the process in either configuration. Keep sensitive
fields out of the records and account for the cost of sending them to the
Collector. A downstream filter cannot prevent that work.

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
