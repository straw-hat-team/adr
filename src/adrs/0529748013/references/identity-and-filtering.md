# Deterministic IDs and event filtering across cloud platforms

Research for [ADR#0529748013](../README.md), checked 2026-12-30.

The common requirement is that the same reference keeps reaching the same
resource. Providers achieve that in different ways. A deployment tool can
reproduce a name from stable inputs. An event-sourced service already has
an authoritative ID in its history. This distinction matters when a new
release changes the rule.

## What gets versioned?

[RFC 9562 §5.5 and §6.5](https://www.rfc-editor.org/rfc/rfc9562.html#section-5.5)
defines UUIDv5 in terms of a namespace and a canonical name. The 5 selects
the UUID algorithm. An application can have V1 and V2 rules that both use
UUIDv5. A change to normalization, field order, literal text or namespace
can change the result even when the algorithm stays the same.

- **Google.** [AIP-123](https://google.aip.dev/123) preserves the order of resource
  name patterns and allows additions at the end. [AIP-180](https://google.aip.dev/180#changing-resource-names)
  requires a resource to keep its name across major API versions.
  These patterns describe public names, independent of any internal hash.
- **AWS.** [CDK logical IDs](https://docs.aws.amazon.com/cdk/v2/guide/identifiers.html) depend on the construct
  path. Changing that path can make CloudFormation replace a resource.
  CDK documents ways to preserve the ID or
  [map old logical IDs to new ones](https://docs.aws.amazon.com/cdk/v2/guide/refactor.html) during refactoring.
- **Azure.** [Bicep role assignment guidance](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/scenarios-rbac)
  recommends retaining existing names when adopting a new naming function.
  [`getRoleAssignmentName()`](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/bicep-functions-resource#getroleassignmentname)
  normalizes case, trims trailing slashes from the scope and extracts the
  role definition GUID.
  Switching functions can produce a different name for the same assignment.

These examples support preserving published results. The choice to store
a rule version in the creation event belongs to this ADR. It answers
which rule assigned the ID.
[AWS event versioning](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/event-sourcing-pattern.html)
and [Azure event upcasting](https://learn.microsoft.com/en-us/azure/architecture/patterns/event-sourcing)
address how consumers read an event whose schema has evolved.

### What changes a Trogon UUID?

The [shared options](https://github.com/TrogonStack/trogon-proto/blob/e17274f8109f90cfc52526167087ba2ebda4776d/proto/trogon/uuid/v1/options.proto#L10-L33)
define a default namespace and a per-version format with an optional
namespace override. The [Rust generator](https://github.com/TrogonStack/protoc-gen/blob/99a88c946fef75b8a4e9e4b7399fd00d76060f3c/cmd/protoc-gen-trogon/generate.go#L76-L105)
then derives a namespace using the **exact enum value name**. Renaming a value can
change every ID derived under that version even if its number stays fixed.

Here is a reproducible example using the standard UUIDv5 function. Let
`base = uuid5(DNS, "reports.example")`, where `DNS` is the standard DNS
namespace. The UTF-8 input is always `daily`. The table shows the UUID
before adding a resource type prefix.

| Effective namespace                         | UUIDv5 for `daily`                     |
| ------------------------------------------- | -------------------------------------- |
| `base`                                      | `e80b987a-a8f1-5f99-ab67-5de89939ce39` |
| `uuid5(base, "REPORT_IDENTITY_VERSION_V1")` | `29b88d58-cabf-521d-a6e2-93263d58a9b3` |
| `uuid5(base, "REPORT_IDENTITY_VERSION_V2")` | `a314ead6-eb65-5ac3-b09c-b8478aa2ea0d` |

The [example schema](https://github.com/TrogonStack/rusty-monorepo/blob/332f52e3f939e70d212cce3e7233aa59fa84bce5/examples/uuid_identity/proto/identity.proto#L5-L13)
and [its tests](https://github.com/TrogonStack/rusty-monorepo/blob/332f52e3f939e70d212cce3e7233aa59fa84bce5/examples/uuid_identity/tests/recipe_tests.rs#L9-L24)
also demonstrate different IDs for identical templates and inputs under
different enum values. Preserve the effective namespace when moving an
existing direct calculation to generated code.

## When is recalculation safe?

- **Google.** [AIP-122](https://google.aip.dev/122) tells clients to store canonical
  resource names. Separately, [Spanner](https://docs.cloud.google.com/spanner/docs/generated-column/how-to) can infer a
  generated primary key component during a lookup when the query fully
  determines its input. That optimization depends on a known expression.
- **AWS.** CDK calculates logical IDs during synthesis. CloudFormation
  uses their stability to track resources across deployments.
- **Azure.** [ARM `guid()`](https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/template-functions-string#guid)
  returns the same value for the same ordered parameters.
  [Durable Task](https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-code-constraints)
  provides replay-safe UUIDv5 generation in orchestrations.
  [Orchestration versioning](https://learn.microsoft.com/en-us/azure/durable-task/common/durable-orchestration-versioning)
  can bind an instance to the version it started with. That protects control flow during
  replay, a different concern from choosing which resource stream to load.

**Implication for the ADR.** A service can recompute an ID to locate a
stream or verify a stored value when it knows the original inputs and
rule. Applying a newer rule to an older key risks choosing the wrong
stream. The service needs to locate the stream before it can read the
creation event. Preserve a way to resolve the scoped key before changing
the rule.

## Which dimensions should travel with each event?

[CloudEvents 1.0.2](https://github.com/cloudevents/spec/blob/v1.0.2/cloudevents/spec.md#subject)
distinguishes an event's identity (`source` and `id`) from its optional
`subject`. Several events about the same report can share a subject.
Each distinct event still needs its own identity.

| Delivery system                | Example of a workspace filter                                            |
| ------------------------------ | ------------------------------------------------------------------------ |
| [Google Cloud Pub/Sub][pubsub] | Use a message attribute. Filters cannot read the body.                   |
| [AWS EventBridge][bridge]      | Match a field such as `detail.workspace_id` in the JSON event.           |
| [Azure Event Grid][grid]       | Match a subject prefix or use an advanced filter on `data.workspace_id`. |

[pubsub]: https://docs.cloud.google.com/pubsub/docs/subscription-message-filter
[bridge]: https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-create-pattern.html
[grid]: https://learn.microsoft.com/en-us/azure/event-grid/event-filtering

[AWS service events](https://docs.aws.amazon.com/eventbridge/latest/ref/events-structure.html)
vary in which affected resource ARNs they provide.
[DynamoDB Streams](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.html)
lets table owners select just the keys, the old or new item image, or both.
[Lambda filters](https://docs.aws.amazon.com/lambda/latest/dg/with-ddb-filtering.html)
can use the keys and available images.
A filter on a new image alone misses deletions where there is no new image.

**Implication for the ADR.** Promise a set of filter dimensions per feed.
Test creation, update and removal against the same positive filter. A
subscriber starting midstream should be able to decide from each event
alone. An opaque key containing separators still counts as one dimension.
If a feed needs a workspace filter, publish the workspace explicitly.
For occasional queries over other fields, a projection can retain those
fields without sending them to every subscriber.

## When is a key an ID?

- **Google.** [AIP-133](https://google.aip.dev/133) calls a caller-selected final
  component of a resource name a resource ID. [AIP-155](https://google.aip.dev/155)
  gives a retry token its own `request_id`.
  [Workload Identity Federation](https://docs.cloud.google.com/iam/docs/workload-identity-federation)
  can map a single claim or an expression over multiple claims to a
  subject. [Its guidance](https://docs.cloud.google.com/iam/docs/best-practices-for-using-workload-identity-federation)
  recommends stable, immutable inputs.
- **AWS.** [CloudFormation](https://docs.aws.amazon.com/cloudformation-cli/latest/userguide/resource-type-schema.html)
  permits one or more properties in a primary identifier.
  [Cloud Control](https://docs.aws.amazon.com/cloudcontrolapi/latest/userguide/resource-identifier.html)
  accepts compound identifiers as named JSON properties or as a string in a
  specified order. A compound identifier need not involve hashing.
- **Azure.** ARM `guid()` accepts one or many strings and joins them with
  hyphens before applying UUIDv5 in a fixed namespace. If both fields
  allow hyphens, `("a-b", "c")` and
  `("a", "b-c")` both produce `a-b-c` before hashing. Define component
  boundaries explicitly when the service owns composition.

**Implication for the ADR.** If the caller chooses the actual public ID,
use `id` alone. Use `key` when a caller supplies one opaque string to
derive a different public `id`. For example, if a caller assembles
`west/daily`, the service takes the entire string, including the slash,
as one input. Hash the agreed bytes directly. A template
with just one placeholder renders those same bytes, given the same
encoding and namespace. The [current generator](https://github.com/TrogonStack/protoc-gen/blob/99a88c946fef75b8a4e9e4b7399fd00d76060f3c/cmd/protoc-gen-trogon/generate.go#L379-L389)
treats an empty template as a fixed value. Removing the placeholder
would therefore give every key the same result. A convenience API for
direct input would need to preserve the existing bytes and namespace.

Where the service owns several values, keep their domain names and
define a canonical encoding. Treating a caller's string as a collection
of such fields would change the contract.
