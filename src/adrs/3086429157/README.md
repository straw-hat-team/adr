---
id: '3086429157'
title: GCP-aligned authorization vocabulary with SpiceDB
state: Draft
created: 2026-11-30
tags: [authorization, naming, taxonomy, iam, spicedb]
category: Platform
---

# GCP-aligned authorization vocabulary with SpiceDB

## Context

[ADR#8779742261](../8779742261/README.md) reserves `principal` for an
authenticated actor and [ADR#1394819661](../1394819661/README.md) chooses
`resource` for a governed thing. Neither defines how actions, permissions,
relations, relationships, grants, and roles differ.

GCP IAM is the reference for product-facing vocabulary: principals receive
roles on resources through role bindings in allow policies. AWS IAM and
Azure RBAC use related words with different meanings, especially `role`.
The [cloud terminology research](./references/cloud-terminology.md) records
the first-party evidence and the differences this proposal preserves.

SpiceDB remains the implementation reference. Its schema
distinguishes stored relationships from computed permissions, and its
`subject` is broader than an individual caller. Treating these words as
synonyms hides which facts applications write and which answers they check.

## Resolution

Chosen option: use GCP-aligned IAM vocabulary for product contracts,
retain the existing actor/resource definitions, and map explicitly to
SpiceDB's native schema and API terms. This proposal defines language
and naming; it does not select a hosting service, deploy SpiceDB, or specify
an identity schema for every product.

### Vocabulary

- **Principal**: An authenticated identity acting through a governed surface. A human or
  service account can be a principal. Example: The identity making an API request.
- **Service account**: A non-human identity used by a workload or automation. Its role
  bindings determine its access; the account is not itself a permission collection.
  Example: `deployment-worker`.
- **Impersonation**: An authorized caller acting as a service account through credentials
  issued for that account. The caller and effective principal remain distinguishable.
  Example: A maintainer obtains short-lived credentials for `deployment-worker`.
- **Resource**: The governed thing against which access is evaluated, identified by type
  and ID. Example: `trogondocs/document:budget`
- **Subject**: The participant referenced on the subject side of a SpiceDB relationship
  or check. A relationship subject may
  reference an individual resource or a set selected by a subject relation. Example:
  `iam/principal:alice`, `iam/group:finance#member`
- **Action**: An operation the application attempts. Its authorization contract identifies
  the permissions and resources to check. Example: Updating a document's content.
- **Permission**: A named authorization requirement for an operation or predicate on a
  resource type. SpiceDB implements it as a computed set of subjects. Example:
  `trogondocs.documents.update`, implemented as `permission update = writer`.
- **Relation**: A named, typed schema slot describing how a resource relates to subjects.
  Example: `relation writer: iam/principal`
- **Relationship**: A stored fact filling a relation on a particular resource with a
  particular subject, optionally conditioned or expiring. Example:
  `trogondocs/document:budget#writer@iam/principal:alice`
- **Grant**: An access-conferring assignment, expressed through relationships and
  interpreted by permission expressions. Example: Assigning Alice as a document writer.
- **Permission catalog**: The published list of every permission a product defines,
  with the metadata role editors and enforcement need. Example: The entry for
  `trogondocs.documents.get`.
- **Role**: A named collection of permissions, following GCP's meaning. It is not an
  assumable identity. Example: `roles/trogondocs.documentReader` includes `trogondocs.documents.get`.
- **Basic role**: A broad, product-maintained role spanning every service, following GCP's
  meaning. Example: `roles/reader`.
- **Predefined role**: A role the product creates and maintains for one service, granting
  granular access. Example: `roles/trogondocs.documentReader`.
- **Custom role**: A role a customer defines by selecting permissions from the catalog,
  owned by an organization. Example: `organizations/acme/roles/docsAuditor`.
- **Role binding**: An association of a role with one or more identity selectors on a
  resource, optionally subject to a condition. Example: Bind Document Reader to the
  finance group's members on the budget document.
- **Allow policy**: The resource's collection of role bindings and policy metadata.
  Example: The budget document's reader and writer bindings.
- **Policy**: A named set of access rules. Use `allow policy` for the bindings that grant
  access. Only allow policies grant. Schema expressions implement policy; a relationship
  is not itself an entire policy.
- **Deny policy**: A resource's rules that block permissions for selected identities
  regardless of their roles, following GCP's meaning. A **limit** from
  [ADR#1917971986](../1917971986/README.md) is the product's deny mechanism. Example:
  Deny `trogondocs.documents.update` to everyone outside the finance group on the budget folder.
- **Principal access boundary policy**: GCP's separate mechanism, attached to a set of
  principals rather than a resource, that caps which resources those principals can
  reach. It can only block access. This ADR defines no product equivalent; the term
  **MUST NOT** be used for resource limits.
- **Condition**: An expression constraining when a binding grants access. A SpiceDB
  caveat can implement a condition; the terms name different layers.
- **Caveat**: A named SpiceDB expression attached to a relationship that conditions
  whether the relationship contributes to a check. Example: Access valid only within an
  allowed network.
- **Authorization context**: Inputs used to evaluate conditions for a check, distinct from
  identity and stored assignments. Example: The request's verified network address.
- **Capability**: A general product ability in prose. It is not a separate authorization
  primitive or a synonym for a stored permission. Example: A product's sharing capability.

`principal` names the actor; `subject` names a position in the authorization
model. A group reference is not thereby an authenticated principal. The same
resource may appear on either side of different relationships. Products
**MUST NOT** rename SDK fields such as `subject` or `object_type` merely to
match domain prose; external namespaces retain their native spelling.

GCP also calls groups and sets of identities principals. This ADR preserves
the narrower actor meaning in [ADR#8779742261](../8779742261/README.md).
Use **identity selector** for the single identity, group membership, or set
selected by a role binding. This is our boundary term, not a claim that GCP
uses it as a replacement for principal. Prefer `principals` over GCP's legacy
`members` spelling when discussing identities; reserve `member` for actual
group membership and preserve external API fields unchanged.

Existing hierarchy ADRs use “per capability” to mean per governed ability.
At the SpiceDB boundary, products **MUST** identify the concrete permission
that implements each such ability. This use of capability does not introduce
bearer tokens or an object-capability security model.

### Service accounts are identities; roles are permission collections

Products **MUST** use **service account** for a non-human identity and
**role** for a collection of permissions. Say “impersonate a service
account” and “grant a role”; **MUST NOT** call a permission collection an
assumable identity or describe impersonation as assuming a role.

Create a service account when a workload needs a distinct identity,
independent lifecycle, or an identity that authorized callers can act as.
Create or reuse a role when a set of permissions needs a name. Grant that
role through a binding on the relevant resource. A service account can
receive multiple roles, and a role can be granted to multiple service
accounts or human principals. Products **MUST NOT** create one service
account per role merely to represent a permission bundle.

A service account participates in different relationships:

- As a **principal**, it receives roles on the resources it accesses.
- As a **resource**, it has access rules governing who can manage or
  impersonate it. Permission to impersonate it is separate from the
  permissions it receives on other resources.

For example, `deployment-worker` is a service account. A Deployment
Publisher role contains the permissions to publish releases. A binding
grants that role to the account on a release repository. A separate
binding permits a maintainer to impersonate that account. The maintainer
can then obtain short-lived credentials and publish as `deployment-worker`.
Another service account can receive the same Deployment Publisher role
without sharing the identity or the impersonation binding.

For products supporting impersonation:

- The credential issuer **MUST** authorize the caller to impersonate the
  target account before issuing credentials. Possessing a role that the
  target also holds **MUST NOT** confer impersonation permission.
- Resource checks **MUST** use the effective service-account principal
  for impersonated requests. The caller's own roles are not implicitly
  added to that account's permissions.
- Audit records **MUST** distinguish the initiating caller from the
  effective principal and retain the delegation chain when present.
- Credentials **SHOULD** be short-lived. Having a service account does
  not require distributing a long-lived account key.

In GCP specifically, Service Account Token Creator is a role granting
credential-creation permissions on a target service account. Service
Account User instead permits attaching the account to a workload resource;
it does not by itself authorize minting short-lived impersonation
credentials. These GCP role names explain the distinction; they do not
register equivalent roles or implement credential issuance in this product.

SpiceDB can evaluate the permission to impersonate a target service account
and the effective account's permissions on application resources. The
identity or credential service authenticates callers and issues credentials;
SpiceDB relationship writes alone do not switch identities or mint tokens.

### Authorization service prefixes

A product's authorization service prefix **MUST** be `trogon<product>`.
Use the registered Protobuf root `trogon<product>.` without its trailing
dot. Replace `<product>` with the [owner label](../0184938998/README.md)
after removing hyphens. For example, `order-book` becomes `orderbook`,
so the prefix is `trogonorderbook`.

- Use the allocation in [ADR#6874603764](../6874603764/README.md) even
  when the product has no Protobuf packages or runs its own SpiceDB
  instance. One prefix belongs to one module across all repositories and
  deployments. Several APIs served by that module share its prefix.
- A product **MUST** register each additional independently owned module
  as `<ownerLabel>-<moduleLabel>` in the same allocation list. Both
  labels follow the owner label rules. Remove the hyphens from each
  label to form `trogon<product><module>`. For example, `docs-search`
  gives `trogondocssearch`, excluding a separate owner named `docssearch`.
  A shared module needs its own allocation.
- A repository move, display name change, API version or deployment split
  **MUST NOT** change an allocation. Prefixes **MUST NOT** be reassigned.
  Only the [private core](../6705650166/README.md#core) may choose a new
  instance-local prefix. For published names, follow the
  [migration rules](../6705650166/README.md#migrating-an-existing-prefix).

The examples use hypothetical products Docs and Reports. For Docs,
replace `<product>` with `docs`. The resulting `trogondocs` fills both
`<prefix>` in the schema and `<service>` in the catalog.

| Surface                   | Pattern                                 | Example                           |
| ------------------------- | --------------------------------------- | --------------------------------- |
| Protobuf root             | `trogon<product>.`                      | `trogondocs.`                     |
| Protobuf package          | `trogon<product>.<version>`             | `trogondocs.v1`                   |
| Authorization prefix      | `trogon<product>`                       | `trogondocs`                      |
| Module directory          | `authz/<prefix>/`                       | `authz/trogondocs/`               |
| SpiceDB definition        | `trogon<product>/<resource>`            | `trogondocs/document`             |
| SpiceDB object            | `<prefix>/<resource>:<id>`              | `trogondocs/document:42`          |
| Catalog service           | `service: <service>`                    | `service: trogondocs`             |
| Catalog permission        | `<service>.<resourceCollection>.<verb>` | `trogondocs.documents.get`        |
| Predefined role           | `roles/<service>.<roleName>`            | `roles/trogondocs.documentReader` |
| Relation on the core role | `<prefix>_<resource_collection>_<verb>` | `trogondocs_documents_get`        |

For the core role relation, convert the collection and verb to
`snake_case` as [ADR#6705650166](../6705650166/README.md#custom-roles-are-data)
requires. For example, `trogondocs.documentVersions.getIamPolicy` becomes
`trogondocs_document_versions_get_iam_policy`.

Reports can independently define `trogonreports/document`. A grant on
`trogondocs/document:42` then identifies exactly one object even if
`trogonreports/document:42` exists. Neither owner may claim
`docs/document` or the shared root `trogon`.

### Naming rules

- Schema definitions **SHOULD** use singular nouns. Definitions, relations,
  and permissions **SHOULD** use lowercase `snake_case`, within SpiceDB's
  identifier constraints. A product **MUST** distinguish its principal types
  explicitly; the generic noun does not require one `principal` definition.
- Service-account names **SHOULD** describe the workload or responsibility,
  such as `deployment-worker`, rather than the current role assignment.
  Account identifiers **MUST** remain separate from role identifiers; a
  role change does not rename the account. Product identity names need
  not use a GCP service-account email address or a SpiceDB type name.
- Relations **SHOULD** be nouns that read as a relationship to the resource:
  `reader`, `writer`, `member`, `parent`. A relation **MUST NOT** be named
  `permission`, `action`, or `access` merely to avoid naming its meaning.
- Public permission identifiers **MUST** follow GCP's
  `<service>.<resourceCollection>.<verb>` form: `trogondocs.documents.get`,
  `trogondocs.documents.list`, `trogondocs.documents.create`, `trogondocs.documents.update`,
  `trogondocs.documents.delete`. These names belong to the product's permission
  catalog, not Google's IAM registry. Each segment has its own casing:
  - The service segment **MUST** equal the
    [allocated prefix](#authorization-service-prefixes) exactly. It starts
    with a lowercase ASCII letter and contains only lowercase ASCII letters
    and digits.
  - The collection segment follows Google's
    [AIP-122](https://google.aip.dev/122) collection identifiers: plural
    lowerCamelCase, such as `documents` or `documentVersions`. Use the
    singular only when the noun has no distinct plural, and never coin a
    plural by adding `s`.
  - The verb uses lowerCamelCase, such as `get`, `approve`, or
    `getIamPolicy`. Use domain verbs such as `approve` or `dismiss` where
    they convey a different operation.
  - Catalog names **MUST NOT** contain underscores or hyphens.
    `trogondocs.document_versions.get` is wrong; `document_versions` is only a
    valid local SpiceDB spelling.
- Local SpiceDB operation permissions **SHOULD** be verbs: `get`, `list`,
  `create`, `update`, `delete`, `share`, `manage_members`. New names
  **SHOULD NOT** carry redundant `can_`, `allow_`, or `_permission` affixes.
  Use `get` for retrieving one resource and `list` for enumerating a
  collection; products **MUST** define the information each permits.
  Neither implies the other. Prefer `update` over `edit` for ordinary
  modification, without forcing domain operations into CRUD.
- Computed predicates **MAY** use nouns such as `effective_member`.
  SpiceDB permits noun permissions; the noun/verb convention does not
  redefine every permission as an application action.
- Products **MUST** record, in the permission catalog, the mapping from
  each catalog permission to its SpiceDB resource type, local permission
  name, and check target.
  For example, `trogondocs.documents.get` maps to `trogondocs/document#get`
  on the document. `trogondocs.documents.create` can map to
  `trogondocs/folder#create_document` on its parent.
  Dotted catalog names **MUST NOT** be passed as local SpiceDB identifiers.
  Compound GCP-style verbs, such as `getIamPolicy`, use a recorded local
  spelling such as `get_iam_policy`. Application action names and transport
  method names **MUST NOT** be treated as permission names without mapping.
- Role names and IDs follow the [role types](#role-types) section. Role
  identifiers **MUST NOT** be used as principal IDs.
- Products **MUST** define what broad names such as `manage` include.
  `owner` **MUST NOT** mean “all permissions” by convention. Ownership and
  mutation authority retain the meanings reserved by the existing ADRs;
  `managed_by` is not an access grant.

### Role types

Products **MUST** use GCP's role types and **MUST NOT** add others.

| Type       | Maintained by | Name format                        | Permission updates                       |
| ---------- | ------------- | ---------------------------------- | ---------------------------------------- |
| Basic      | Product       | `roles/<roleName>`                 | Product updates them                     |
| Predefined | Product       | `roles/<service>.<roleName>`       | Product updates them                     |
| Custom     | Customer      | `organizations/<orgId>/roles/<id>` | Customer updates them, never the product |

Role names are [AIP-122](https://google.aip.dev/122) resource names:
alternating collection and ID segments, where everything before `roles/`
is the parent that owns the role. The name alone shows the role's scope:

- **Global**: `roles/trogondocs.documentReader` has no parent. The product owns
  it, exactly one exists, and it can be granted anywhere. Only basic and
  predefined roles are global.
- **Per parent**: `organizations/acme/roles/docsAuditor` belongs to that
  organization. Its ID only needs to be unique within the parent, and it
  can only be granted on the parent and its descendants. Custom roles are
  always per parent, and customers **MUST NOT** create global roles.

Because scope is part of the name, `roles/docsAuditor` and
`organizations/acme/roles/docsAuditor` never collide, a custom role cannot
impersonate a product role, and the name maps directly to the role's API
path, such as `GET /v1/organizations/acme/roles/docsAuditor`.

**Basic roles** grant broad access across every service. Products that
offer them **MUST** use GCP's current names, `roles/admin`, `roles/writer`,
and `roles/reader`, rather than the legacy `roles/owner`, `roles/editor`,
and `roles/viewer`, and **MUST** document their permissions like any other
role. Documentation **MUST** recommend predefined or custom roles instead
of basic roles in production.

**Predefined roles** grant granular access for one service. The service
owns them and adds catalog permissions to them as the service grows, so
holders keep working without customer action. Their role name and role ID
are the same value. Role names are lowerCamelCase, such as
`roles/trogondocs.documentReader`. Removing a permission from a predefined role
is a breaking change that **MUST** be announced.

**Custom roles** bundle catalog permissions a customer selects, to enforce
least privilege. They follow GCP's rules, except for who owns them:

- A custom role is always owned by exactly one organization from
  [ADR#1917971986](../1917971986/README.md), such as
  `organizations/acme/roles/docsAuditor`, and can be granted on any
  resource in that organization. Workspaces, folders, and projects
  **MUST NOT** own custom roles.
- The role ID is everything after `roles/`. It contains only ASCII
  letters, digits, underscores, and periods, is at most 64 bytes, and
  **MUST NOT** change after creation.
- The product **MUST NOT** change a custom role's permissions, except to
  remove a permission that is being retired and already grants nothing,
  as [ADR#2884299420](../2884299420/README.md) describes. When a
  custom role was based on predefined roles, its description records
  them, so the customer can compare it after those roles change.
- Products **MUST** document a per-organization limit on custom roles. GCP
  allows 300 per organization.
- Only a small set of trusted principals **SHOULD** be able to edit
  custom roles.

Every role has these components, following GCP:

- **Name**: The identifier role bindings reference.
- **ID**: The name for basic and predefined roles; the part after `roles/`
  for custom roles.
- **Title**: A human-readable label of at most 100 bytes. It need not be
  unique and can change at any time.
- **Description**: Optional, at most 300 bytes.
- **Stage**: `PREVIEW` or `GA`, the launch stages of
  [ADR#1121224116](../1121224116/README.md), or `DEPRECATED` once the role
  is marked for removal under that ADR's deprecation rule. Deprecation is a
  notice, not a launch stage. The stage is informational and does not
  change what the role grants. GCP's IAM API still uses the legacy
  `ALPHA`, `BETA`, and `EAP` values, which products **MUST NOT** use.
- **Disabled**: Whether the role is switched off. A disabled role can still
  be bound but grants nothing. GCP encodes this as a `DISABLED` stage;
  products **MUST** keep it separate, because it is the role's state, not
  its launch maturity.
- **Permissions**: Catalog permissions only.
- **ETag**: A version marker that rejects concurrent overwrites.

Deleting a custom role follows GCP's lifecycle. The role is suspended: it
cannot be used in new role bindings, and existing bindings remain but grant
nothing. It can be undeleted for 7 days, which restores its previous state.
After that, permanent deletion removes every binding that references it.
Its ID **MUST NOT** be reused within the owner until permanent deletion
finishes.

### Permission catalog

Products **MUST** publish a permission catalog. Each service owns the
entries under its service segment and keeps them in its `authz/` module,
as [ADR#6705650166](../6705650166/README.md) defines. The product aggregates those entries
into one catalog that role editors, documentation, and enforcement read.
Roles **MUST** contain only catalog permissions.
[ADR#2884299420](../2884299420/README.md) defines the file format.

Each catalog entry records:

- **Name**: The catalog identifier, such as `trogondocs.documents.approve`.
- **Title and description**: What the permission allows, written for the
  people choosing permissions for a role.
- **Custom role support level**: `SUPPORTED` means the permission works in
  custom roles. `NOT_SUPPORTED` means it **MUST NOT** be added to a custom
  role. Entries **MUST** state the level explicitly; unlike GCP's API, an
  omitted level does not mean supported. GCP's `TESTING` level is not
  used.
- **Dependencies**: Other permissions this one is only effective with,
  such as `trogondocs.documents.setIamPolicy` needing
  `trogondocs.documents.getIamPolicy`. Role editors **SHOULD** warn when a role
  includes one without the other.
- **SpiceDB mapping**: The resource type, local permission name, and check
  target described in the naming rules.

A published permission name **MUST NOT** change meaning. Replace it with a
new name and keep the old one until no role references it.

### Deny policies take precedence

Limits from [ADR#1917971986](../1917971986/README.md) follow GCP's deny
policy semantics. A deny rule never grants access. When one applies to a
principal and permission, the principal is denied regardless of any role
binding, because limits are evaluated before grants, as GCP checks deny
policies before allow policies. Deny rules on an ancestor apply to every
descendant. Governance access that ADR#1917971986 places outside limits,
such as audit and recovery held at the root, remains outside them.

### Bind roles, write relationships, check permissions

Describe product access management as “grant a role to these identities on
this resource,” represented by a role binding in an allow policy. Describe
the implementation as relationship writes and permission checks. A binding
is a product contract; it need not correspond to a single relationship.

Products **MUST** document each role's permission collection and how a
binding maps to SpiceDB. A fixed role may map to a relation such as `reader`;
custom roles require an explicit model for their definitions and assignments.
SpiceDB does not provide a native GCP role-binding or allow-policy document.
This terminology does not imply arbitrary custom-role support.

Applications **MUST** authorize operations through named permissions rather
than checking a caller's direct role or relation. SpiceDB can check
relations, but doing so couples enforcement to one assignment path and can
miss access computed through groups or inheritance.

Applications **MUST NOT** describe writing a permission as a SpiceDB data
operation. Relationships are written against relations; permissions are
computed from the schema and relationship graph. A parent relationship or
group membership is a relationship, but is not necessarily itself a grant.
Likewise, deleting one grant does not necessarily remove effective access:
another permitted path may remain.

An action **MAY** require multiple permission checks. Creating a resource
**SHOULD** check a create permission on an existing parent or collection;
the resource being created does not yet exist. Products **MUST** document
the target and permission for each protected action.

For example, this illustrative schema uses a unified principal type:

```text
definition iam/principal {}

definition iam/group {
    relation member: iam/principal
}

definition trogondocs/document {
    relation reader: iam/principal | iam/group#member
    relation writer: iam/principal | iam/group#member

    permission get = reader + writer
    permission update = writer
}
```

Writing `trogondocs/document:budget#writer@iam/group:finance#member` assigns the finance
group's members as writers. Checking `trogondocs/document:budget#update` for
`iam/principal:alice` asks whether Alice has effective update permission. A
product can expose a Document Writer role containing `trogondocs.documents.get`
and `trogondocs.documents.update`, with a binding mapped to the `writer` relation.
SpiceDB has no separate `role` declaration in this schema. The role's
permission collection, stored relationship, and computed permission each
describe a different concept. The example does not implement `list`,
custom roles, or the complete resource hierarchy.

With caveats, a check can return permission, no permission, or conditional
permission with missing context. Applications **MUST NOT** treat conditional
permission or a check error as authorization to proceed. Context that affects
access **MUST** come from the authority responsible for that fact rather than
being trusted merely because the caller supplied it.

This vocabulary preserves the existing hierarchy semantics:
[ADR#1917971986](../1917971986/README.md) combines grants by union and limits
by intersection per governed ability. SpiceDB does not impose those product
rules automatically; permission expressions must implement them explicitly.

## Considered alternatives

- **Use AWS IAM's role meaning.** Rejected because an assumable identity
  with temporary credentials is different from the permission collection
  this product needs to name.
- **Use Azure's role assignment and operation strings.** Viable, but GCP's
  role binding and permission naming better match the requested language.
  Azure's `scope` remains useful for describing a grant's extent, not as a
  replacement for the existing resource `parent` field.
- **Use action, permission, and capability interchangeably.** Rejected
  because an attempted operation, a computed authorization answer, and a
  general product ability have different responsibilities.
- **Call every subject a principal.** Rejected because structural resources
  and subject sets can occupy the subject position without being callers.
- **Use `snake_case` collection segments to match SpiceDB.** Rejected
  because catalog names are product-facing and follow GCP and AIP-122;
  the recorded mapping already translates them to local identifiers.
- **Let projects own custom roles, as GCP does.** Rejected because a GCP
  project is a hierarchy node, while a project in
  [ADR#1917971986](../1917971986/README.md) is a resource that its work
  references through `project_id`. It has no descendants, so a role it
  owned could not be granted on its tasks without a new inheritance rule.
  Adding an owner later is compatible; removing one is not.
- **Use unqualified `roles/` names for custom roles.** Rejected because
  two owners could choose the same ID, and the owner determines where the
  role can be granted.
- **Use the stage values of GCP's IAM API.** Rejected because they keep
  the Alpha and Beta stages Google retired in 2020 and mix the disabled
  state into the launch stage.
- **Invent a storage-neutral name for every SpiceDB term.** Rejected because
  translating relation and relationship into new synonyms makes schemas,
  SDK calls, and operational documentation harder to compare.

## Consequences

Products can explain an access decision as a principal attempting an action
on a resource, checked through permissions computed from relationships.
Roles become explicit permission collections and bindings, with schema
mappings rather than labels that silently stand for direct relations.
Services take on publishing and maintaining catalog entries, and role
editors can only offer permissions the catalog marks as usable. Existing
published identifiers are not renamed by this proposal; new authorization
contracts follow the naming rules when this ADR is approved.

## Links

- [Cloud terminology comparison and source evidence](./references/cloud-terminology.md)
- [ADR#6705650166](../6705650166/README.md): Authorization models live in authz/ and deploy through one schema writer
- [ADR#2884299420](../2884299420/README.md): Permission catalog files follow GCP's IAM permission and role resources
- [GCP IAM overview](https://docs.cloud.google.com/iam/docs/overview)
- [GCP roles overview](https://docs.cloud.google.com/iam/docs/roles-overview)
- [GCP allow policies](https://docs.cloud.google.com/iam/docs/policies)
- [GCP deny policies](https://docs.cloud.google.com/iam/docs/deny-overview)
- [GCP principal access boundary policies](https://docs.cloud.google.com/iam/docs/principal-access-boundary-policies)
- [ADR#1121224116](../1121224116/README.md): Adopt Preview and General Availability for product launches
- [GCP custom roles](https://docs.cloud.google.com/iam/docs/understanding-custom-roles)
- [GCP custom role management](https://docs.cloud.google.com/iam/docs/creating-custom-roles)
- [GCP custom role support levels](https://docs.cloud.google.com/iam/docs/custom-roles-permissions-support)
- [AIP-122: Resource names](https://google.aip.dev/122)
- [GCP service accounts](https://docs.cloud.google.com/iam/docs/service-account-overview)
- [GCP service account impersonation](https://docs.cloud.google.com/iam/docs/service-account-impersonation)
- [GCP service account authentication roles](https://docs.cloud.google.com/iam/docs/service-account-permissions)
- [SpiceDB schema language reference](https://authzed.com/docs/spicedb/concepts/schema)
- [SpiceDB relationships](https://authzed.com/docs/spicedb/concepts/relationships)
- [SpiceDB caveats and conditional checks](https://authzed.com/docs/spicedb/concepts/caveats)
