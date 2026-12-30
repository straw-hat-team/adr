---
id: '0184938998'
title: Domain Names and DNS-Rooted Identifiers Across Products
state: Reviewing
created: 2026-10-03
tags: [naming, dns, api-design, identity, kubernetes, platform-design]
category: Platform
---

# Domain Names and DNS-Rooted Identifiers Across Products

## Context

A developer evaluating Trogon KV needs a product page, documentation, an SDK,
and an API endpoint. A customer who chooses the managed offering also needs a
console. Requiring a domain purchase for each product would make every launch
depend on registrar availability and add a renewal obligation for the lifetime
of its clients.

Google Cloud Pub/Sub gives each of those things an address under an existing
owner: a [product page](https://cloud.google.com/pubsub), a
[documentation section](https://docs.cloud.google.com/pubsub/docs), a shared
console, and the service host `pubsub.googleapis.com`. Its
[Protobuf definition](https://github.com/googleapis/googleapis/blob/master/google/pubsub/v1/pubsub.proto)
uses `google.pubsub.v1`. We adopt the shared sites and short service label.
Our published shared schemas already use `trogon.*`, so products use separate
Protobuf roots as specified in [ADR#6874603764](../6874603764/README.md).

## Resolution

### Give a product one label

- A new product, feature, API, or SDK **MUST** be launchable using paths,
  delegated DNS names, and publisher accounts we control. Its launch **MUST NOT**
  require a new registrable domain. A matching product domain is optional.
- Use **Trogon** in product names such as **Trogon KV**, **Trogon Stack** for
  the developer catalog, and **Trogon Cloud** for the managed offering.
  `TrogonStack` on GitHub and `trogonstack` on npm and Buf identify the
  publisher. A product's display name can keep established spelling such as
  **TrogonAI** or **TrogonDB**.
- A product people adopt independently **SHOULD** have a catalog entry. A
  feature people use through an existing product **SHOULD** have a section of
  that product's page and docs. An independently deployed backend alone does
  not establish a new customer-facing product.
- An owner that publishes its own identifiers **MUST** allocate one short
  DNS label. Start with a lowercase ASCII letter and use lowercase ASCII
  letters, digits, and single hyphens between words. For example, `order-book`
  keeps its hyphen in DNS and npm. Joining the words gives the Protobuf root
  `trogonorderbook` and the Java package `com.trogonstack.orderbook`. The joined label
  **MUST** be a valid Java package segment and unique among owner labels
  after joining, so `order-book` and `orderbook` cannot be distinct owners.
  Record a new schema owner's label in [ADR#6874603764](../6874603764/README.md)
  before publication. The same allocation supplies the authorization
  service prefix under [ADR#3086429157](../3086429157/README.md#authorization-service-prefixes).
  Check its derived names in the registries and DNS zones it will use.
  A product page or a feature by itself creates no requirement to publish a
  package, operate a service, or add a DNS record.

### Allocate the public addresses

| Surface            | Address                             | What belongs there                                       |
| ------------------ | ----------------------------------- | -------------------------------------------------------- |
| Company            | `trogoncompany.com`                 | Company story, careers, legal, catalog link              |
| Product marketing  | `trogonstack.com/products/<name>`   | Product overview, examples, install or signup            |
| Documentation      | `developers.trogonstack.com/<name>` | User guides, tutorials, API and SDK reference            |
| Docs shortcut      | `trogonstack.com/docs/`             | Permanent redirect to the documentation portal           |
| Managed offering   | `trogonstack.com/cloud`             | What Trogon operates, supported products, and pricing    |
| Cloud console      | `cloud.trogonstack.com/<name>`      | Provisioning, accounts, and billing                      |
| Login              | `idp.trogonstack.com`               | Interactive authentication and the OpenID Connect issuer |
| Product API        | `<name>.trogonapis.com`             | Public service endpoint and resource name authority      |
| Customer workloads | `<app>.trogoncloud.com`             | Content customers deploy in the managed offering         |
| Experiments        | `lab.trogonstack.com`               | Experiments before a stable API is allocated             |

All public product and platform documentation **MUST** have its canonical
home at `developers.trogonstack.com`. The portal home indexes the documentation.
Each product gets `/<name>`, with paths below it for features and topics. This
includes end-user manuals, tutorials, SDK guides, and API reference. If a
previous documentation URL has been published, preserve its deep links when
moving the content. Product teams **SHOULD** keep the source versioned with
the product per [ADR#3545947886](../3545947886/README.md).

The catalog **MUST** permanently redirect both `trogonstack.com/docs` and
`trogonstack.com/docs/` to `https://developers.trogonstack.com/`. For a deep
link, remove only the leading `/docs/` and preserve the remaining path and
query string. For example, `trogonstack.com/docs/kv/quickstart` redirects to
`https://developers.trogonstack.com/kv/quickstart`, and
`trogonstack.com/docs/docs` redirects to the Docs product manual at
`https://developers.trogonstack.com/docs`.

Product marketing **SHOULD** live in the shared brand website. A product domain already in use
**MAY** redirect to the canonical page. If a product already has an established
canonical site, the catalog **MAY** link to it directly. Each product **SHOULD**
publish one canonical copy of its marketing content.

#### When the product itself is called Docs

The portal uses the same product label as the catalog. For a product called
**Trogon Docs**, the label would be `docs`.

| Reader's intent          | Address                               |
| ------------------------ | ------------------------------------- |
| Learn about Trogon Docs  | `trogonstack.com/products/docs`       |
| Open the editor          | `docs.trogonstack.com`                |
| Read the editor's manual | `developers.trogonstack.com/docs`     |
| Read its API reference   | `developers.trogonstack.com/docs/api` |
| Call the editor's API    | `docs.trogonapis.com`                 |

The same product label yields the Protobuf root
`trogondocs` and the npm client `@trogonstack/docs` if the product ships one.
These are example allocations. Before assigning the app hostname, the owner
**MUST** check whether anyone already uses it. A host already serving manuals
**MUST NOT** silently start serving an editor. Keep the existing links working
and use another available app hostname until there is an explicit migration.

#### Application hosts

An organization-operated web application that needs its own origin **MAY** use
`<app>.trogonstack.com`. Public application hosts **MUST** resolve to the
public edge. A product **MAY** use its own allocated label for its application
host, as Trogon Docs does in the example. Each label has one owner in this
zone. Other products, applications, and clusters **MUST NOT** take an allocated
label or a reserved platform name such as `cloud`, `developers`, `idp`, `lab`,
or `global`. Private services use
`<service>.<cluster>.trogonstack.com` and follow
[ADR#9147226377](../9147226377/README.md).

The addresses above name Trogon's hosted offering. A team delegated only
`team.example.org` can publish a product page at `team.example.org/products/kv`,
docs at `developers.team.example.org/kv`, and a first-party service at
`kv.api.team.example.org`. Clients take the endpoint from configuration.
The Protobuf package and npm coordinate stay the same. Delegation covers
these first-party services. Customer-controlled content still requires the
isolation described below.

### Name the API, its schemas, and its SDK

For a new public product API, the DNS service label **MUST** be the short
owner label. For example, the Trogon KV endpoint is `kv.trogonapis.com`.
The same name identifies the service in a full resource name, for example
`//kv.trogonapis.com/projects/example/databases/orders`. Reserve
`schemas.trogonapis.com` for non-Protobuf schema identifiers. The API apex
redirects people to `developers.trogonstack.com`. An owner label **MUST NOT** take an
existing or reserved service name. An endpoint already used by clients needs
a compatibility plan before it can move.

A product's Protobuf root **MUST** follow `trogon<product>.`. Replace
`<product>` with the owner label after removing hyphens. For example,
`order-book` gives the root `trogonorderbook.` and the authorization
service prefix `trogonorderbook`. The shared root
`trogon` is reserved for product-independent definitions. An npm SDK uses
the publisher's scope and the product label.

Schemas in `TrogonStack/<repo>` use the Buf module
`buf.build/trogonstack/<repo>` per [ADR#6874603764](../6874603764/README.md).
A feature uses its owner's module.

The table shows proposed coordinates for KV and an example feature that
belongs to TrogonAI.

| Surface                 | Standalone Trogon KV            | Workflows inside TrogonAI                 |
| ----------------------- | ------------------------------- | ----------------------------------------- |
| Product page            | `trogonstack.com/products/kv`   | `trogonstack.com/products/ai/workflows`   |
| Docs                    | `developers.trogonstack.com/kv` | `developers.trogonstack.com/ai/workflows` |
| Cloud console           | `cloud.trogonstack.com/kv`      | `cloud.trogonstack.com/ai/workflows`      |
| Public API              | `kv.trogonapis.com`             | `ai.trogonapis.com`                       |
| Stable Protobuf package | `trogonkv.v1`                   | `trogonai.workflows.v1`                   |
| Example npm SDK         | `@trogonstack/kv`               | Part of the TrogonAI SDK                  |

The same rule gives a standalone editor a product page at
`trogonstack.com/products/editor`. An editor inside TrogonAI belongs at
`trogonstack.com/products/ai/editor`. A stream database adopted independently uses
`stream` as its label. A streams feature of TrogonDB belongs under `db`.
If launched independently, **Trogon Workflows** would use the label
`workflows`, the API host `workflows.trogonapis.com`, and the Protobuf root
`trogonworkflows`. Extracting a feature with published clients requires
keeping its original contract available during migration.
Hosting a product on Trogon Cloud **MUST NOT** change its public schema or SDK
names. A self-hosted installation supplies its own endpoint. Operations owned
by the Cloud control plane use the `cloud` owner.

### Keep durable identifiers and browser boundaries stable

- New product-owned DNS identifiers **MUST** use `<name>.trogonstack.com`.
  KV uses `kv.trogonstack.com/<key>` for a metadata key,
  `<area>.kv.trogonstack.com` for a Kubernetes API group, and
  `com.trogonstack.kv` for a reverse-DNS package prefix. A finalizer uses
  `<area>.kv.trogonstack.com/<finalizer>`. Platform-wide groups and
  reverse-DNS packages use the platform domain. Product and Kubernetes API
  versions follow the lifecycle of their own contracts. Delegating a product
  namespace is a scoped exception to the product-domain preference in
  [ADR#5177934677](../5177934677/README.md). It gives the writer control of
  the prefix without requiring a purchase.
- The existing `trogondb.com/` annotation reservation and documented
  integration prefixes such as `spicedb.trogonapis.com/` retain their
  meanings under [ADR#5177934677](../5177934677/README.md). Writers and
  readers **MUST** preserve existing keys and published Protobuf type names.
  Changing a website, DNS registration, or SDK listing does not migrate them.
  Protobuf `Any` keeps `type.googleapis.com/<fully-qualified-message>`.
- Interactive platform applications, including login and the console, **MUST** use host-only, secure
  cookies. Applications **MUST** use the identity provider for single sign-on.
  The issuer is `https://idp.trogonstack.com`. Services under `trogonapis.com`
  **MUST NOT** set or accept session cookies. Authenticated clients use bearer
  tokens.
- Customer-controlled web content **MUST** be isolated from the console and
  login on a separate registrable domain. Before serving customer hosts on
  `trogoncloud.com`, its entry in the private section of the Public Suffix
  List **MUST** be accepted. Organization-operated services **MUST NOT** use
  the customer-content domain.
- DNS names used for a public endpoint or durable identifier **MUST** remain
  under organizational control. Enable automatic renewal for the registered
  platform and API domains and for the customer-content domain while it serves
  workloads. Before retiring an optional alias, check inbound links, email,
  clients, and identity settings for dependencies.

## Consequences

A new product normally adds a page, a documentation section, and registry
entries only for artifacts it publishes. An independently callable public
service adds a subdomain in the existing API zone. Customers can discover a
product, choose how to run it, and install the same SDK either way. A rebrand
can change the catalog while endpoints, stored identifiers, and generated
clients keep their published names.

## Links

- [Google AIP-122: Resource names](https://google.aip.dev/122)
- [Kubernetes: API groups and versioning](https://kubernetes.io/docs/reference/using-api/#api-groups-and-versioning)
- [Public Suffix List](https://publicsuffix.org/)
