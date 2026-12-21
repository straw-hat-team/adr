---
id: '1120414991'
title: Require bounded contexts and business units in Protobuf packages
state: Draft
created: 2026-12-21
tags: [protobuf, naming, domain-modeling, api-design]
category: Platform
---

# Require bounded contexts and business units in Protobuf packages

## Context

A fictional library publishes a `Loan` record and a circulation API.
Putting every new concept directly under its product root leaves a flat
catalog whose business boundaries readers must infer. A stream-specific
package rule also leaves CRUD records and other processes without
guidance.

The package is the durable namespace: it appears in descriptors,
generated types, stored message identities and `Any` type URLs. This
decision therefore starts with Protobuf. Schema directories follow the
package; handwritten application directories can align with it.

## Decision drivers

- Make the business boundary explicit in every new business package.
- Give resources, aggregates and processes the same namespace structure.
- Check the structure from descriptors before publishing schemas.
- Preserve published and persisted identities during adoption.

## Considered options

- **One flat business area below the owner root.** Short names, but a
  package name does not distinguish a context from one of its concepts.
- **Subdomain, context, then unit.** Turns a business-to-implementation
  mapping into a required tree. A context can address several subdomains,
  and a subdomain can have several realizing contexts.
- **Context and unit below the owner root.** Names the implementation
  boundary and the concept within it. Chosen below.

## Resolution

New product-owned business definitions **MUST** use:

```text
<root>.<bounded_context>.<unit>[.<contract_role>].<version>
```

### Interpret the segments

| Segment           | Meaning                                                                         |
| ----------------- | ------------------------------------------------------------------------------- |
| `root`            | The stable schema owner allocated by [ADR#6874603764](../6874603764/README.md). |
| `bounded_context` | The boundary within which the model and its language have consistent meanings.  |
| `unit`            | A named business concept or process within that context.                        |
| `contract_role`   | An optional registered technical contract role belonging to that unit.          |
| `version`         | The package contract version, such as `v1alpha1`, `v1beta1` or `v1`.            |

The root identifies the product or tool that owns the schemas. A deployed
service, application or Protobuf `service` declaration does not
automatically create a new root. The words `bounded_context` and `unit`
are placeholders replaced by their allocated names.

A unit can describe a resource, aggregate, entity, value concept or
process. Use the specific word when that layer matters. Resource retains
its generic meaning from [ADR#1394819661](../1394819661/README.md).
An aggregate can use CRUD persistence; event sourcing adds stream
history. A table, endpoint or message alone does not establish an
aggregate.

The unit **MUST** immediately follow the context in a business package.
A new business package **MUST NOT** omit either segment, combine them
into one compound segment or insert another business grouping between
them. Technical names such as `common`, `shared` or `types` **MUST NOT**
stand in for a business context or unit. The reserved `api` segment
**MUST NOT** be allocated as a product's business context label.

Context and unit labels **MAY** repeat when each names its own concept.
For example, `catalog.catalog` can name the catalog resource within the
catalog context. Repetition does not collapse either required segment.

A context's realized subdomains **MUST** be recorded in repository
documentation or an existing model. A subdomain adds no mandatory
package segment. When Atlas records the mapping, its `BoundedContext`
namespace identifies the context and `realizes` names the `Subdomain`
references.

### Separate contract roles within a unit

A unit **MAY** add one of the following technical role segments before
the version when the contract needs a distinct consumer or evolution
boundary:

| Role          | Contract                                               |
| ------------- | ------------------------------------------------------ |
| `state`       | The unit's persisted state or snapshot representation. |
| `events`      | Facts recorded by the unit.                            |
| `projections` | Derived read-model storage representations.            |

For example, the fictional library can define
`trogonbookclub.circulation.loan.state.v1` separately from
`trogonbookclub.circulation.loan.projections.v1`. Each package follows
its own compatibility and version rules. API request and result
contracts use the reserved `api` namespace below.

These roles **MUST** follow an existing context/unit pair. They
**MUST NOT** replace either business segment, introduce another business
boundary or be chained together. A new role requires an amendment to
this registry; a repository-local alias cannot create one. Separate
files within a package remain sufficient when no separate contract
boundary is needed.

Business and role packages **MUST NOT** declare Protobuf services or
contain API-specific request and result contracts. A package's purpose
determines that distinction; omitting a Protobuf `service` declaration
does not move an API contract into the business namespace.

### Define business records and API contracts

For a fictional owner represented here by `trogonbookclub`:

```proto
package trogonbookclub.circulation.loan.v1;
```

The package can define `Loan`, whose fully qualified name becomes
`trogonbookclub.circulation.loan.v1.Loan`. The unit segment is `loan`;
the message name follows the complete package.

An API contract dedicated to that unit **MUST** use:

```proto
package trogonbookclub.api.circulation.loan.v1;
```

The literal `api` segment retains its role from draft
[ADR#8687490511](../8687490511/README.md). It identifies a service
contract and is excluded when counting business segments. API-specific
query and command requests, responses, errors and supporting types
**MUST** use this namespace, whether the interface uses HTTP, gRPC,
NATS request/reply or another binding. A Protobuf `service` declaration,
when present, shares the package with those contracts.

For example, `GetLoanRequest` and `GetLoanResponse` belong to
`trogonbookclub.api.circulation.loan.v1`. The returned `Loan` record
remains in `trogonbookclub.circulation.loan.v1`; the response imports
that business type. An operation **MAY** take or return an independently
meaningful business type directly, as draft
[ADR#8687490511](../8687490511/README.md) permits.

The same placement applies when messages describe an API but no
Protobuf `service` is declared. A separate peer `queries` or `commands`
package outside `api` **MUST NOT** be used to bypass this rule.

An API deliberately spanning units in one context **MAY** use
`<root>.api.<bounded_context>.<version>`. An API deliberately spanning
contexts **MAY** use `<root>.api.<version>`. Its scope **MUST** be
documented. Those service packages **MUST NOT** become homes for
independent business definitions that bypass the context/unit rule.

Service packages **MAY** import business packages. Business packages
**MUST NOT** depend on service packages, directly or transitively,
including service packages that predate the reserved `api` segment.
RPC contracts and imported business packages retain their own contract
versions; matching version numbers are not required.

### Mirror packages in schema directories

Approved [ADR#4711775939](../4711775939/README.md) requires the
directory path to mirror the package. The examples therefore live at:

```text
proto/
  trogonbookclub/
    circulation/loan/v1/loan.proto
    circulation/loan/state/v1/state.proto
    circulation/loan/projections/v1/projection.proto
    api/circulation/loan/v1/loan_service.proto
```

The service file imports
`trogonbookclub/circulation/loan/v1/loan.proto`. Code generation and
language namespace options follow [ADR#6874603764](../6874603764/README.md);
generated code goes to its consuming language workspace under
[ADR#4711775939](../4711775939/README.md).

Handwritten source namespaces **MAY** mirror the context/unit pair.
Their application and package layouts remain separate decisions. A
monorepo can contain several contexts below its allocated owner root,
and one context can span applications without changing its schema
identity.

### Compose with the existing namespace proposals

This draft proposes a refinement to the optional `area` in Reviewing
[ADR#6874603764](../6874603764/README.md): covered business definitions
use the mandatory context/unit pair. It also extends the area-specific
form in draft [ADR#8687490511](../8687490511/README.md) to
`<root>.api.<bounded_context>.<unit>.<version>`, retaining its wider
API forms only for the documented scopes above. It also makes explicit
that API-specific message contracts use `api` even without a Protobuf
`service` declaration.

Owner allocations, the shared `trogon.` root, version rules and
standard `Any` type URLs remain governed by
[ADR#6874603764](../6874603764/README.md). Product-independent shared
definitions follow that proposal's shared-package criteria and do not
acquire invented business contexts to fit this rule. Third-party
packages retain their own names.

For an owner that also exposes Kubernetes resources, API-group alignment
is at the context level. The owner **MUST** record the correspondence
between its Protobuf context label and that context's allocated API
group. Units in the context share the group; the unit, contract role and
reserved `api` segments do not add DNS labels. Protobuf package versions and API
group versions follow their own contract lifecycles. This is the proposed
refinement of the area-alignment rule in
[ADR#6874603764](../6874603764/README.md).

Adopting this proposal requires reconciling those package forms and the
alignment rule in the related proposals. Linking them here does not
advance any ADR's lifecycle state.

### Check adoption before publication

Adopting repositories **MUST** inspect their owned Protobuf descriptors
in CI, using explicit owner, context and package-scope declarations.
The check **MUST** reject missing context or unit segments in new
business packages, extra business grouping levels, unclassified owned
packages and unregistered owner roots. It **MUST** distinguish business,
service-contract and eligible shared packages, validate the position of
registered contract roles, and check service import direction over the
resolved dependency graph. Any Protobuf `service` declaration identifies
a service package, including in a legacy package without an `api` marker.
Package-scope declarations and interface bindings **MUST** also account
for message-only API contracts; the absence of a `service` declaration
is insufficient to classify a package as business data.

`buf lint` and `buf breaking` **MUST** run under the existing schema
rules. Their standard checks cover package/path alignment, style and
compatibility; the adopting repository supplies the additional
namespace-structure check. Review **MUST** establish that a context's
language is coherent, a unit belongs there and an API's claimed scope
is accurate.

Existing nonconforming packages **MUST** be recorded as exact legacy
exceptions with a reason and a fixed adoption revision. An exception
**MUST** identify a package that existed at that revision. CI **MUST**
reject a new nonconforming package even if the change adds it to the
exception list. Each entry **MUST** identify the existing violations it
covers; it **MUST NOT** exempt new independent business units or new
forbidden dependencies merely because they are added to an old package.

A package move changes fully qualified names, generated APIs, service
method paths where applicable and `Any` type URLs. Owners **MUST NOT**
rename published packages in place merely to adopt this convention.
Migration **MUST** preserve consumer and stored-data compatibility
through an explicitly versioned replacement or compatibility mechanism.
Renaming the directory or source modules alone does not migrate those
identities.

## Consequences

Consumers can read the owner, business context and unit from a type's
package before inspecting its fields. Names and generated modules become
longer, and repositories maintain explicit context and package-scope
declarations for the namespace check.

The proposal establishes business package boundaries. Cross-context
integration rules and authorization remain separately governed. A
package prefix by itself establishes neither access nor deployment
ownership.

The [TrogonAI fit assessment](./references/trogonai-namespace-fit.md)
records a checked source snapshot, matching business prefixes and the
legacy or classification work still needed for adoption. A matching
package shape alone does not prove the proposed business boundary.

## Links

- [ADR#4711775939](../4711775939/README.md): Schema source directories;
  Approved
- [ADR#6874603764](../6874603764/README.md): Protobuf Package Namespaces
  Across Products; Reviewing
- [ADR#8687490511](../8687490511/README.md): Reserve api for Protobuf
  service contracts; Draft
- [ADR#1394819661](../1394819661/README.md): Resource Is the Generic
  Noun, Object Is a Runtime Term; Approved
- [Atlas strategic model](https://github.com/TrogonStack/atlas/blob/main/proto/trogonatlas/strategic/v1alpha1/strategic.proto)
