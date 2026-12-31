---
id: '0529748013'
title: Keep deterministic resource IDs stable across derivation versions
state: Draft
created: 2026-12-30
tags: [identity, event-sourcing, uuid, protobuf]
category: Platform
---

# Keep deterministic resource IDs stable across derivation versions

## Context

A caller creates a report with the key `daily`. The service derives a
resource ID using version 1 of its UUIDv5 rule. A year later, a worker
tries to pause the report. If it runs the same key through version 2, it
can address a different stream and leave the original report running.

A subscriber also wants every event for `daily` in a given workspace,
including events delivered without the creation event. Carrying the
original key on each event makes that possible. The producer can copy
the recorded identity without deriving the ID again.

The [comparison of cloud platforms](./references/identity-and-filtering.md)
shows where repeatable calculations work and which fields different
brokers can filter. This decision concerns an event stream whose creation
event already records its resource ID.

## Resolution

For an event-sourced resource, the same scoped key **MUST** resolve to
the same resource ID throughout its lifetime. A service can read the
recorded ID, recalculate it deterministically, or do both.

### Establish identity at creation

The resource owner **MUST** define the scope in which a key identifies
one resource, for example a workspace. Within that scope, the service
**MUST** resolve an existing key before assigning a new identity. Concurrent
requests to create the same resource **MUST** agree on one ID.

When the caller provides one opaque string, group the identity as
`id`, `key` and `version`. The key is the exact input, the ID is the
result and the version identifies the derivation rule. This version is
independent of the event schema, stream position and UUID algorithm version.
Use `report_key` and `report_id` when the fields need qualification.
The ID remains a single value under [ADR#4860595695](../4860595695/README.md).

The service selects the identity version. Each UUIDv5 rule **MUST** define
the effective UUID namespace and the exact bytes used as the UUID name.
A direct string rule can use the key's UTF-8 bytes without a template.
Treat the entire key as one value, even if it contains separators.
When the service combines named fields itself, the rule **MUST** preserve
their order and boundaries, for example by prefixing each value with
its byte length. The rule belongs in the schema or its referenced
specification. The caller supplies the key and does not choose the namespace.

The creation event **MUST** record the assigned ID, original inputs and identity
version together. The event or its envelope **MUST** establish the scope.
Snapshots used in place of that history **MUST** preserve this information.

### Name the inputs in event data

These JSON examples show the identity fields of events in workspace
`ws_north`. The workspace scopes both IDs and travels in the envelope.
Both examples use the [versioned namespace calculation](./references/identity-and-filtering.md#what-changes-a-trogon-uuid)
with the DNS name `reports.example`.

**Single key.** A caller supplies `report_key` with the value `daily`.
The service uses the UTF-8 bytes of `daily` under `REPORT_IDENTITY_VERSION_V1`.
Inside `ReportCreated`, the enclosing `identity` makes the shorter names
`key` and `id` unambiguous.

```json
{
  "identity": {
    "id": "rpt_29b88d58-cabf-521d-a6e2-93263d58a9b3",
    "key": "daily",
    "version": 1
  }
}
```

**Composite key.** The service allows one run per report and business
date. In `ReportRunStarted`, `id` identifies the run and `report_id`
references the report. Keep both inputs under their domain names so
consumers can filter by either field.

```json
{
  "identity": {
    "id": "run_5508f50b-0314-54b1-8366-0c23bcb14195",
    "report_id": "rpt_29b88d58-cabf-521d-a6e2-93263d58a9b3",
    "business_date": "2026-12-31",
    "version": 1
  }
}
```

`REPORT_RUN_IDENTITY_VERSION_V1` uses the template
`{report_id}/{business_date}`. Neither the prefixed UUID nor the
`YYYY-MM-DD` date can contain a slash. The rendered string is internal
to the rule. The event needs no additional `key` field.
`ReportRunFinished` carries the same identity, including version 1.

### Resolve an existing identity

Later commands, retries, background work and replay **MUST** resolve to
the original stream. A factory **MAY** derive the ID again from the same
inputs under the original rule. If the result disagrees with a recorded
ID, the service **MUST** report the mismatch and **MUST NOT** redirect
the operation to the calculated ID.

For example, while V1 is the only rule, a worker can calculate the ID
for `daily` on every request. Once V2 exists, that worker needs the
original version or a mapping to the assigned ID. It **MUST NOT** assume
that a missing version means the latest version.

### Carry the dimensions consumers filter on

Later events **MUST** identify the same resource. An event that carries
the ID and its derivation inputs **MUST** also carry the original identity
version. An event that references the resource by ID and scope alone
**MAY** omit the version. Repeated identity fields **MUST** agree with
the creation event.

For example, a report stream supports filtering by workspace, key and
identity version across its full history. If V1 assigned the report ID,
`ReportPaused` and `ReportDeleted` still carry V1 after V2 becomes the
default for new reports.

| Event           | Fields carried for identity and filtering |
| --------------- | ----------------------------------------- |
| `ReportCreated` | Workspace, ID, key and identity version   |
| `ReportPaused`  | Workspace, ID, key and identity version   |
| `ReportDeleted` | Workspace, ID, key and identity version   |

A contract that promises consumers can filter individual events without
a lookup **MUST** carry each promised field on every covered event or its
envelope. For a mutable dimension, record its value at the time of the
event. Use explicit fields for these dimensions.
[ADR#5177934677](../5177934677/README.md)
reserves annotations for opaque metadata. Consumers can filter after
delivery. Filtering before delivery also requires a store or broker that
can select on those fields. For example, a Pub/Sub subscription filter
needs a message attribute even if the payload already includes the key.

### Preserve old identities when the rule changes

A published rule **MUST** remain reproducible. Changes that alter the
result require a new version. For example, a generator that derives a
namespace from an enum value's name makes that spelling part of the
rule. Renaming the value can change the ID even if its number stays fixed.

Before enabling a new version, the service **MUST** be able to find
existing resources by their scoped keys. The version in the creation
event alone cannot help a caller that needs to locate the stream before
reading it. One approach is to build a lookup from creation events and
maintain it as part of creation.

The write path **MUST** enforce uniqueness in both directions across
all derivation versions, even during concurrent creates or while a
lookup lags behind the event stream.

- A retry with the same scoped key **MUST** resolve to the original ID.
- If a different key already owns the proposed stream ID in that scope,
  the service **MUST** reject the conflicting creation without changing
  the existing assignment or appending to the existing stream.

## Consequences

Repeating identity fields lets consumers process individual events
independently. It increases event size and exposes each repeated value to
every recipient. Include only fields suitable for that audience. An
external feed can expose just the ID when recipients cannot see the key.

Compatibility tests **SHOULD** pin an input and expected ID per rule,
then verify that a later command, replay and a retried creation still
reach the original resource after a version change. A collision test
**SHOULD** force two different keys under different versions to produce
the same stream ID and verify that the original stream stays unchanged.
Filter tests **SHOULD** include every covered event type, including
removal, with a matching scope and a different scope.

## Links

- [RFC 9562, section 5.5, UUID Version 5](https://www.rfc-editor.org/rfc/rfc9562.html#section-5.5)
- [Protobuf options for UUID namespaces and versioned formats](https://github.com/TrogonStack/trogon-proto/blob/e17274f8109f90cfc52526167087ba2ebda4776d/proto/trogon/uuid/v1/options.proto#L10-L33)
- [Example of a generator deriving a namespace from an enum value name](https://github.com/TrogonStack/protoc-gen/blob/99a88c946fef75b8a4e9e4b7399fd00d76060f3c/cmd/protoc-gen-trogon/generate.go#L83-L104)
