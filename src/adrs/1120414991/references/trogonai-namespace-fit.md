# TrogonAI namespace fit

Checked on 2026-12-21 against public
[TrogonAI main at `3be069d89b851c181c4eee0a07c4f7e98323e855`](https://github.com/TrogonStack/trogonai/tree/3be069d89b851c181c4eee0a07c4f7e98323e855).
This is a source applicability assessment for Draft
[ADR#1120414991](../README.md), not a namespace migration or a conformance
certificate. TrogonAI source files were not changed.

## The business prefix fits

The checked [Buf configuration](https://github.com/TrogonStack/trogonai/blob/3be069d89b851c181c4eee0a07c4f7e98323e855/proto/buf.yaml)
declares `buf.build/trogonstack/trogonai` and its shared `trogon-proto`
dependency. Its owned packages use the `trogonai` root allocated in
Reviewing [ADR#6874603764](../../6874603764/README.md).

Existing examples have the proposed owner/context/unit prefix:

```text
trogonai.workflows.definitions.v1alpha1
trogonai.workflows.runs.v1alpha1
trogonai.session.sessions.v1alpha1
trogonai.board.issues.v1
trogonai.agents.agents.v1alpha1
```

The context is `workflows` and the unit is `definitions` or `runs` in
the workflow examples. Repetition in `agents.agents` and
`session.sessions` retains distinct context and unit slots; it is not a
reason to flatten the namespace. Source shape alone does not establish
that the declared language and responsibility boundary is correct.

Accepted TrogonAI
[ADR#0009](https://github.com/TrogonStack/trogonai/blob/3be069d89b851c181c4eee0a07c4f7e98323e855/docs/adr/0009-protocol-buffers-wire-contracts.md)
already selects stable, versioned Protobuf packages for wire and
schemaless persistence contracts. The proposed namespace rule adds
business organization to that existing schema policy.

## Technical contract roles need their own slot

The source has distinct contracts below an existing unit:

- [Workflow definition state](https://github.com/TrogonStack/trogonai/blob/3be069d89b851c181c4eee0a07c4f7e98323e855/proto/trogonai/workflows/definitions/state/v1alpha1/state.proto)
  uses `trogonai.workflows.definitions.state.v1alpha1` for its persisted
  state representation.
- [The connection directory projection](https://github.com/TrogonStack/trogonai/blob/3be069d89b851c181c4eee0a07c4f7e98323e855/proto/trogonai/connections/connections/projections/v1alpha1/connection_directory.proto)
  uses `trogonai.connections.connections.projections.v1alpha1` for a
  derived storage representation.

The role follows the business pair. These storage packages motivate the
draft's registered optional contract-role slot; they do not introduce
deeper business nesting.

## Read requests and results are API contracts

[Workflow definition queries](https://github.com/TrogonStack/trogonai/blob/3be069d89b851c181c4eee0a07c4f7e98323e855/proto/trogonai/workflows/definitions/queries/v1alpha1/queries.proto)
uses `trogonai.workflows.definitions.queries.v1alpha1` for read requests
and results without a Protobuf `service` declaration. The proposed rule
places API-specific query requests and results under `api` regardless of
that declaration. This existing package is therefore an adoption gap,
not an example of a new business-side technical role.

TrogonAI's Draft
[ADR#0060](https://github.com/TrogonStack/trogonai/blob/3be069d89b851c181c4eee0a07c4f7e98323e855/docs/adr/0060-session-query-contract-separate-from-projection.md)
records the intended distinction between query contracts and projection
storage. Its lifecycle state remains Draft. That distinction remains
useful while API contracts receive the `api` namespace in the proposal.

## Source inventory

The assessment enumerated owned `.proto` files at the pinned Git
revision and read their package and service declarations. It did not
compile a descriptor set or run a new namespace checker.

The snapshot contains 959 files declaring 170 distinct packages, all
under `trogonai`. Package directories match their declarations in this
inventory.

| Lexical package shape                                     | Packages | Files |
| --------------------------------------------------------- | -------- | ----- |
| Context and unit before the version                       | 88       | 756   |
| Context and unit followed by an initially registered role | 52       | 56    |
| One area below the owner root                             | 7        | 65    |
| Other suffixes requiring classification                   | 23       | 82    |

These categories describe spelling, not compliance. They do not prove
business ownership, distinguish a genuine unit from a technical label
in the unit slot, or account for a service declaration inside an
otherwise matching package.

## Adoption work remains explicit

- Existing Protobuf services predate the reserved `api` namespace. The
  snapshot has 24 service declarations in 16 packages, with no package
  under `trogonai.api`. Adoption needs exact legacy exceptions and a
  reviewed contract migration for any future namespace change. The
  published method paths and imported business types need to keep
  working during that transition. These counts cover Protobuf service
  declarations; message-only APIs also require API-scope classification.
- A technical-looking suffix does not exempt a service package. For
  example, the existing
  [schedule query service](https://github.com/TrogonStack/trogonai/blob/3be069d89b851c181c4eee0a07c4f7e98323e855/proto/trogonai/scheduler/schedules/queries/v1/schedule_query_service.proto)
  declares a Protobuf service in
  `trogonai.scheduler.schedules.queries.v1`. Both it and message-only API
  request/result packages need API classification. A NATS binding or the
  absence of a Protobuf service declaration does not exempt an API from
  the reserved namespace.
- Flat packages such as `trogonai.board.v1` and
  `trogonai.peers.v1alpha1` need legacy treatment and ownership review.
  Adding an invented unit solely to satisfy the spelling rule would
  not establish a valid business boundary.
- A matching shape can still contain a technical stand-in for the unit.
  For example,
  [`trogonai.tools.types.v1alpha1`](https://github.com/TrogonStack/trogonai/blob/3be069d89b851c181c4eee0a07c4f7e98323e855/proto/trogonai/tools/types/v1alpha1/resource_parent.proto)
  needs an ownership and package-scope decision. It is not automatically
  a business unit or eligible for promotion to the shared root.
- Additional suffixes, including chains such as
  `trogonai.secrets.broker.custody.state.v1alpha1`, require explicit
  classification. They cannot all be accepted as technical roles by
  default. Existing names can remain in the adoption baseline while
  owners decide whether a suffix is a contract role, a separate unit
  or another context.

Before enabling enforcement, owners need to record contexts, units,
package scopes, the exact adoption baseline and planned compatibility
boundaries. The proposed rule applies to new packages after adoption;
it does not authorize a mechanical rename of these existing contracts.
