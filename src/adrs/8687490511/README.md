---
id: '8687490511'
title: Reserve api for Protobuf service contracts
state: Draft
created: 2026-12-14
tags: [protobuf, grpc, naming, api-design]
category: Platform
---

# Reserve api for Protobuf service contracts

## Context and problem statement

A library's circulation service returns a `Loan` from `RenewLoan`. A
reminder job reads the same record to find its due date. If the only
definition of `Loan` lives in the file that declares `LoanService`, the
job has to import the service definition to read a date.

[ADR#6874603764](../6874603764/README.md) describes package roots, areas
and versions. How can a reader tell which types belong to a service and
which ones other programs can use independently?

## Decision drivers

- Make a service contract recognizable from its fully qualified name.
- Let a service and a background job share a record without duplicating it.
- Make the direction of dependencies checkable from Protobuf imports.

## Considered options

### Keep the service and its resources in one package

Google's [AIP-191](https://google.aip.dev/191#single-package) requires
one versioned package per API. For example,
[Pub/Sub](https://github.com/googleapis/googleapis/blob/master/google/pubsub/v1/pubsub.proto)
defines `Publisher`, `GetTopicRequest` and `Topic` in `google.pubsub.v1`.
Google uses `google.api` for shared definitions such as the
[HTTP annotation](https://github.com/googleapis/googleapis/blob/master/google/api/annotations.proto).

This keeps an API self-contained. [AIP-215](https://google.aip.dev/215)
directs other APIs to reference its resources by name. The reminder job,
however, needs to decode a stored record. Separate files can isolate
imports within one package, but the package name alone cannot tell a
reviewer which files define the service.

### Reserve a package for service contracts

Keep one versioned package per API and reserve `api` immediately after
the owner root. This gives an import checker a consistent way to identify
service packages across products. It lengthens service names and adds an
import when a service uses a domain record.

## Decision outcome

Reserve the singular `api` segment immediately after a product or tool's
root for service contracts. This extends Google's versioned package
convention so that tooling can identify service dependencies.

### Choose a package

- New services **MUST** use `<root>.api.<version>` for a product-wide
  API or `<root>.api.<area>.<version>` for an API dedicated to one area.
- Each service and its RPC-specific requests, responses and supporting
  types **MUST** share a package. They **SHOULD** share a file unless
  separate files make a large API easier to navigate.
- A type that has meaning or consumers independent of the service
  **MUST** live outside the reserved namespace. An RPC **MAY** take or
  return that type directly. A view tailored to one RPC stays in its
  service package.

In this library example, `<root>` follows the pattern `trogon<lib>`.
The placeholder `<lib>` stands for the owner's DNS label with hyphens
removed. For the fictional label `book-club`, `trogon<lib>` expands to
`trogonbookclub` under [ADR#0184938998](../0184938998/README.md).

| Package                    | Definitions                                            |
| -------------------------- | ------------------------------------------------------ |
| `trogon<lib>.api.v1`       | `LibraryService` for operations across areas           |
| `trogon<lib>.api.loans.v1` | `LoanService`, `RenewLoanRequest`, `RenewLoanResponse` |
| `trogon<lib>.loans.v1`     | `Loan`, including its due date                         |

The file `proto/trogon<lib>/api/loans/v1/loan_service.proto` imports
`trogon<lib>/loans/v1/loan.proto`. The `loan` field of
`RenewLoanResponse` has type `trogon<lib>.loans.v1.Loan`. The reminder
job imports only the domain file.

### Shared definitions

`<root>` identifies a product or tool. Only
[trogon-proto](https://github.com/TrogonStack/trogon-proto) publishes
packages under the shared root `trogon.*`, such as `trogon.uuid.v1`.
Products **MUST NOT** define packages under that root. Even if the
service and reminder job share `Loan` through a library, it still
belongs to `trogon<lib>.loans.v1`.

Under [ADR#6874603764](../6874603764/README.md), a shared definition
**MUST** be product-independent and either reusable across products or
part of a platform-wide decision. Authors **MUST** reuse equivalent
Protobuf well-known types and Google API definitions. For example,
import `google/api/annotations.proto` to use `google.api.http`.

In a hypothetical `trogon.api.v1alpha1` package, `api` would name a
shared area. Such a package would need its own shared definitions
beyond those available in `google.api`. This decision creates no such
package.

### Check dependencies

Service packages **MAY** import domain packages. Domain packages
**MUST NOT** depend on service packages, directly or transitively.

Repositories **MUST** check resolved Protobuf imports in CI. The check
**MUST** treat a package as a service package if either condition holds.

- The package starts with a product or tool root followed by `.api.`.
  This naming rule excludes the shared `trogon.` root and `google.api`.
- Any file in the package declares a `service`. This covers older
  contracts even when the imported file contains only messages.

The check accepts the import from `loan_service.proto` to `loan.proto`.
It rejects a path from a domain file through a shared file to
`loan_service.proto`. Importing `google.api` annotations remains valid.

### Interpret the name

The same convention applies to public and private services.
[ADR#1008684393](../1008684393/README.md) governs audiences and
listeners. A package name grants no access.

When matching a package to a Kubernetes API group under
[ADR#6874603764](../6874603764/README.md), owners **MUST** ignore the
reserved `api` segment. The area in `trogon<lib>.api.loans.v1` is
`loans`. For the `book-club` owner, the corresponding group is
`loans.book-club.trogonstack.com`. DNS retains the hyphen.

An owner with a single area **MAY** treat that API as product-wide and
omit the area on both sides. In that case, `trogon<lib>.api.v1` pairs
with `book-club.trogonstack.com/v1`.
For an owner with several areas, a product-wide service package alone
does not identify a Kubernetes group.

## Consequences

The service and the reminder job can use one definition of `Loan`.
Changes to that record affect both consumers. A renewal confirmation
message belongs in `RenewLoanResponse`, where it can change without
affecting stored loans.

Moving a published service changes its gRPC method paths. Moving a
message changes its fully qualified name and its `Any` type URL.
Owners **MUST NOT** rename published packages in place just to adopt this
convention. Existing services can adopt it in a new major version.
Third-party contracts keep their original names.
