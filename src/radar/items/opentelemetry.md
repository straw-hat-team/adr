---
name: OpenTelemetry
quadrant: platforms
history:
  - edition: '2026.2'
    ring: adopt
tags: [observability, tracing]
---

# OpenTelemetry

Instrumentation is written against the OpenTelemetry APIs and shipped through the collector, so the choice of
backend stays a deployment decision instead of a rewrite. Reaching for a vendor agent or a proprietary SDK
instead needs a justification.

Rust services and libraries use Weaver-generated OpenTelemetry spans, metrics and log events.
Every diagnostic has a semantic convention, including debug and trace logs. The application
configures the SDK, injects the handles and selects which events to emit.
See [ADR#5736580914](../../adrs/5736580914/README.md).
