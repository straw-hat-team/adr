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

The creation event **MUST** record the resource ID. The event or its
envelope **MUST** establish the scope.

- If the service derives the ID, the creation event **MUST** also record
  the original inputs and the identity version, even for a single key.
- If the service accepts the caller's public ID unchanged, record only
  `report_id` for the report's identity. There is no separate key and
  no derivation rule to version.

Snapshots used in place of that history **MUST** preserve this information.

### Address the resource by scope and ID

A rule whose inputs include the scope gives each scope its own ID. When
the inputs leave the scope out, two scopes using the same key get the same
ID. The rule **MUST** document which case applies.

If the scope is not an input, the scope and ID identify the resource
together. The service **MUST** address the stream by both, and consumers
**MUST NOT** treat the ID alone as unique across scopes.

For example, `daily` produces the same `report_id` in `ws_north` and
`ws_south`. A stream named after the ID alone would merge two reports, and
a table keyed by the ID alone would overwrite one with the other.

### Why call it a key?

A key is the value or set of values a caller can use to find a resource
within its scope. For example, in `{"report_key": "daily"}`, the lookup
key is `daily`. The report's display name can change from “Daily sales”
to “Morning sales” and callers can still find it by `daily`.

When the service derives an ID from one opaque string, group `key`, `id`
and `version` in the identity. The key preserves the caller's exact input,
the ID addresses the stream and the version tells a reader which rule
connects the two. Use `report_key` and `report_id` when the fields need
qualification.
The ID remains a single value under [ADR#4860595695](../4860595695/README.md).

### What does the identity version cover?

UUIDv5 calls its input within a namespace the _name_. Each rule **MUST**
define the effective UUID namespace and the exact bytes used as the UUID
name. The service selects the rule. Its version belongs in the identity
even when there is no template, because changing the namespace alone can
change the ID. Both V1 and V2 can use UUIDv5 and the same event schema.
The version is independent of the stream position.

The schema or its referenced specification defines how to form the name.
Keeping the namespace in that rule lets a reader reproduce the ID from
the version and inputs without copying the namespace into every event.

- If a caller supplies `west/daily` as one key, the service treats the
  slash as data. A direct rule can use the key's UTF-8 bytes. A template
  containing only a placeholder would produce the same bytes. The
  [current generator](./references/identity-and-filtering.md#when-is-a-key-an-id)
  needs that placeholder because an empty template ignores the key.
- If the service combines named fields, the rule **MUST** preserve their
  order and boundaries. For example, joining with a slash would turn both
  `("a/b", "c")` and `("a", "b/c")` into `a/b/c`. Prefixing each value
  with its byte length keeps those keys distinct.

### Define the rules with `trogon-proto`

Import `trogon/uuid/v1/options.proto` in the service's schema. The report
sets a default namespace for all versions. The run sets its namespace
on V1 alone. A namespace in `format` takes precedence over the enum
default. Both rules use the existing
[UUID options](https://github.com/TrogonStack/trogon-proto/blob/e17274f8109f90cfc52526167087ba2ebda4776d/proto/trogon/uuid/v1/options.proto#L10-L55).

```protobuf
syntax = "proto3";
package example.reports.v1;

import "trogon/uuid/v1/options.proto";

enum ReportIdentityVersion {
  option (trogon.uuid.v1.enum).namespace = { dns: "reports.example" };

  REPORT_IDENTITY_VERSION_UNSPECIFIED = 0;
  REPORT_IDENTITY_VERSION_V1 = 1 [
    (trogon.uuid.v1.enum_value).format = { template: "{key}" }
  ];
}

message ReportIdentity {
  string id = 1;
  string key = 2;
  ReportIdentityVersion version = 3;
}

enum ReportRunIdentityVersion {
  REPORT_RUN_IDENTITY_VERSION_UNSPECIFIED = 0;
  REPORT_RUN_IDENTITY_VERSION_V1 = 1 [
    (trogon.uuid.v1.enum_value).format = {
      namespace: { dns: "reports.example" }
      template: "{report_id}/{business_date}"
    }
  ];
}

message ReportRunIdentity {
  string id = 1;
  string report_id = 2;
  string business_date = 3;
  ReportRunIdentityVersion version = 4;
}
```

With `--trogon_opt=language=rust,features=uuid`, `protoc-gen-trogon`
generates a `uuid5` method and an input type for each V1 rule. The
generator uses the exact enum value name to derive the
[effective namespace](./references/identity-and-filtering.md#what-changes-a-trogon-uuid).
The report and run therefore have different namespaces even though both
use `reports.example` and version number `1`. Preserve the spelling of
published enum values.

### Name the inputs in event data

These JSON examples use the Protobuf field names and numeric enum values.
The workspace `ws_north` scopes both IDs and travels in the envelope.

**Single key.** The service sets `ReportIdentityVersionV1Input.key` to
the caller's `report_key`. For `daily`, the template `{key}` yields the
UTF-8 bytes of `daily`. The service prefixes the resulting UUID with
`rpt_` and records a `ReportIdentity` in `ReportCreated`.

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
date. It builds a `ReportRunIdentityVersionV1Input` from the prefixed
`report_id` and `business_date`. The service prefixes the resulting UUID
with `run_` and records a `ReportRunIdentity` in `ReportRunStarted`.
Consumers can filter by either input.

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

For example, a worker given the workspace and recorded ID can open the
stream directly.
A worker given only the workspace and `daily` can avoid a lookup by
calculating the ID while V1 is the only rule. Once V2 exists, it needs the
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

A subscriber that starts with `ReportPaused` can match `daily` and tell
which rule assigned its ID without fetching `ReportCreated`. A producer
can copy the recorded identity into each event without running the
factory again.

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

### Decide what happens to a key after removal

The same key keeps deriving the same ID after a resource is deleted,
closed or revoked. Each resource **MUST** document what a later creation
with that key does:

- **Reopen**: append another creation event to the same stream. The
  resource keeps its ID and history. This suits a grant that can be
  revoked and granted again.
- **Reserve**: reject the creation. The key stays taken. This suits an ID
  that external records still reference.

A caller that needs a separate resource with its own history uses a new
key. The service **MUST NOT** append a new creation to the old stream by
accident, for example because it only checks for resources that are live.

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
removal, with a matching scope and a different scope. A removal test
**SHOULD** create the key again and verify the documented outcome.

## Links

- [RFC 9562, section 5.5, UUID Version 5](https://www.rfc-editor.org/rfc/rfc9562.html#section-5.5)
- [Protobuf options for UUID namespaces and versioned formats](https://github.com/TrogonStack/trogon-proto/blob/e17274f8109f90cfc52526167087ba2ebda4776d/proto/trogon/uuid/v1/options.proto#L10-L33)
- [Example of a generator deriving a namespace from an enum value name](https://github.com/TrogonStack/protoc-gen/blob/99a88c946fef75b8a4e9e4b7399fd00d76060f3c/cmd/protoc-gen-trogon/generate.go#L83-L104)
