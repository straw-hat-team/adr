---
id: '2884299420'
title: Permission catalog files follow GCP's IAM permission and role resources
state: Draft
created: 2026-12-08
tags: [authorization, iam, spicedb, schema, catalog]
category: Platform
---

# Permission catalog files follow GCP's IAM permission and role resources

## Context

[ADR#3086429157](../3086429157/README.md) requires every product to publish
a permission catalog and lists what each entry records.
[ADR#6705650166](../6705650166/README.md) puts each service's entries in
`authz/<prefix>/catalog.yaml`. Neither defines the file: its fields, their
spelling, how predefined roles are declared, how module files become one
product catalog, or what CI checks.

Without a format, each service invents one. Field names drift from GCP's,
entries copy values that other rules already derive, and nothing proves
that the catalog and the schema describe the same permissions. Nothing
says how a permission or role leaves the catalog either, so retired
entries either linger forever or break the roles that hold them.

GCP IAM already publishes both registries as API resources. The
[`Permission`](https://cloud.google.com/iam/docs/reference/rest/v1/permissions/queryTestablePermissions#permission)
resource has `name`, `title`, `description`, `stage`, and
`customRolesSupportLevel`. The
[`Role`](https://cloud.google.com/iam/docs/reference/rest/v1/organizations.roles#Role)
resource has `name`, `title`, `description`, `stage`, and
`includedPermissions`. Reusing those shapes lets role editors,
documentation, and tooling that know GCP read the catalog without a
translation table.

## Resolution

Chosen option: each module's `catalog.yaml` holds its permissions and its
predefined roles, spelled as GCP's `Permission` and `Role` resources, plus
the product fields that GCP leaves implicit. The composer merges module
catalogs into one generated product catalog, and CI checks it against the
compiled schema.

### File

- A module's `catalog.yaml` **MUST** be a YAML mapping with the keys
  `service`, `permissions`, and `roles`. `service` **MUST** equal the
  [allocated module prefix](../3086429157/README.md#authorization-service-prefixes).
  A [private core](../6705650166/README.md#core) uses its local prefix
  with an empty `permissions` list and only basic roles, if any.
  `roles` **MAY** be empty.
- The file **MUST** validate against
  [`catalog.schema.json`](./references/catalog.schema.json), which
  describes the catalog and knows no enforcement engine, and **SHOULD**
  reference it in a `yaml-language-server` comment so editors validate it
  as it is written.
- A product that enforces with SpiceDB **MUST** also validate the file, on
  its own, against
  [`spicedb-catalog.schema.json`](./references/spicedb-catalog.schema.json).
  That schema checks only the [SpiceDB rules](#spicedb-annotations), so
  each validation stays independent of the other.
- Fields **MUST** use GCP's lowerCamelCase JSON names wherever GCP defines
  the field, and the same convention for product fields.
- Entries **MUST NOT** record what another rule already derives. The
  SpiceDB relation for a permission is its name with dots replaced by
  underscores in `snake_case`, as
  [ADR#6705650166](../6705650166/README.md) defines, so it is not a field.

For a product module, `<service>` is `trogon<product>`. The example
uses `docs` for `<product>`, so `authz/trogondocs/catalog.yaml` declares
`service: trogondocs`.

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/straw-hat-team/adr/main/src/adrs/2884299420/references/catalog.schema.json
# Excerpt: the trogondocs.documents.list and trogondocs.documents.getIamPolicy entries are omitted.
service: trogondocs
permissions:
  - name: trogondocs.documents.get
    title: Get document
    description: Read a document's content and metadata.
    stage: GA
    customRolesSupportLevel: SUPPORTED
    annotations:
      docs.example.com/owner-team: documents
      spicedb.trogonapis.com/resource-type: trogondocs/document
      spicedb.trogonapis.com/permission: get
      spicedb.trogonapis.com/check-target: resource
  - name: trogondocs.documents.create
    title: Create document
    description: Create a document in a folder.
    stage: GA
    customRolesSupportLevel: SUPPORTED
    annotations:
      spicedb.trogonapis.com/resource-type: trogondocs/folder
      spicedb.trogonapis.com/permission: create_document
      spicedb.trogonapis.com/check-target: parent
  - name: trogondocs.documents.setIamPolicy
    title: Set document allow policy
    description: Replace the role bindings on a document.
    stage: PREVIEW
    customRolesSupportLevel: NOT_SUPPORTED
    dependencies: [trogondocs.documents.getIamPolicy]
    annotations:
      spicedb.trogonapis.com/resource-type: trogondocs/document
      spicedb.trogonapis.com/permission: set_iam_policy
      spicedb.trogonapis.com/check-target: resource
roles:
  - name: roles/trogondocs.documentReader
    title: Document Reader
    description: Read documents and their metadata.
    stage: GA
    includedPermissions:
      - trogondocs.documents.get
      - trogondocs.documents.list
```

### Permissions

Each permission entry has GCP's `Permission` fields:

- **`name`**: The catalog name, `<service>.<resourceCollection>.<verb>`,
  following the naming rules of [ADR#3086429157](../3086429157/README.md).
  Its service segment **MUST** equal the file's `service`.
- **`title`**: A short label for role editors, at most 100 bytes.
- **`description`**: What the permission allows, at most 300 bytes,
  written for the person choosing permissions for a role.
- **`stage`**: `PREVIEW` or `GA`, the launch stages of
  [ADR#1121224116](../1121224116/README.md), or `DEPRECATED` once the
  permission is marked for removal under that ADR's deprecation rule.
  Deprecation is a notice, not a launch stage. The stage is informational
  and does not change what a check returns. GCP's IAM API still uses the
  legacy `ALPHA` and `BETA` values, which catalogs **MUST NOT** use.
- **`customRolesSupportLevel`**: `SUPPORTED` or `NOT_SUPPORTED`, whether
  customers can put the permission in custom roles. A custom role freezes
  the permission until it is [retired](#retiring-a-permission), so only
  permissions the product is ready to keep belong there. The field is
  required; an omitted level does not mean supported, unlike GCP's API. A
  `PREVIEW` or `DEPRECATED` permission **MUST** be `NOT_SUPPORTED`. GCP's
  `TESTING` value **MUST NOT** be used.

It adds one product field that GCP keeps out of the resource:

- **`dependencies`**: Other catalog permissions this one is only effective
  with. Role editors **SHOULD** warn when a role includes this permission
  without them. Omit the field when there are none.

The SpiceDB mapping that [ADR#3086429157](../3086429157/README.md)
requires is not a catalog field. It lives in
[SpiceDB annotations](#spicedb-annotations), because it describes how one
product enforces the permission, not what the permission is.

### Predefined roles

Predefined roles are part of the catalog, as GCP publishes them beside its
permissions. Each role entry has GCP's `Role` fields:

- **`name`**: `roles/<service>.<roleName>`, where `<service>` **MUST**
  equal the file's `service`. A module **MUST NOT** declare another
  service's predefined roles.
- **`title`**, **`description`**: As for permissions.
- **`stage`**: As for permissions.
- **`disabled`**: `true` when the role is switched off, as
  [ADR#3086429157](../3086429157/README.md) defines it. Omit it otherwise.
  GCP encodes this as a `DISABLED` stage; the catalog keeps it separate.
- **`includedPermissions`**: Catalog permissions only, and only the
  module's own. A predefined role **MAY** include `NOT_SUPPORTED`
  permissions; that is how such permissions reach principals at all.

Custom roles are customer data, so they **MUST NOT** appear in any catalog
file.

### Annotations

Products extend catalog entries through `annotations` instead of adding
fields, as [AIP-128](https://google.aip.dev/128) does for Google APIs:

- Any permission or role entry **MAY** have `annotations`. Their shape, key
  syntax, and prefix ownership follow
  [ADR#5177934677](../5177934677/README.md). Unprefixed keys belong to the
  module that owns the entry; keys shared across modules or read by
  product tooling **SHOULD** use a prefix, such as
  `docs.example.com/owner-team`.
- Catalog entries are resources, not written records, so they **MUST NOT**
  have `transient_annotations`. The generated catalog carries each entry's
  `annotations` unchanged.
- Annotations **MUST NOT** change what a permission or role grants. Tools
  **MUST** ignore keys they do not recognize.
- A key that tooling relies on **MUST** have a published JSON Schema that
  CI validates, as the [SpiceDB annotations](#spicedb-annotations) do.
  State a role editor or a check reads to decide access, such as
  `disabled`, **MUST** stay a typed field.

### SpiceDB annotations

This ADR reserves the `spicedb.trogonapis.com/` prefix for the SpiceDB mapping, as
[ADR#5177934677](../5177934677/README.md) requires before a prefix is
used. Only these keys exist under it, and
[`spicedb-catalog.schema.json`](./references/spicedb-catalog.schema.json)
defines them:

- **`spicedb.trogonapis.com/resource-type`**: The SpiceDB definition the
  application checks, such as `trogondocs/document`.
- **`spicedb.trogonapis.com/permission`**: The permission on that definition,
  such as `get`.
- **`spicedb.trogonapis.com/check-target`**: `resource` when the check runs on
  the resource the action names, and `parent` when it runs on an existing
  parent, such as creating a document or listing a folder's documents.

In a product that enforces with SpiceDB, every permission entry **MUST**
have all of these keys, and role entries **MUST NOT** have any key under
the prefix. Each key is a plain string, so editors validate it as it is
written; a single key holding JSON would hide the mapping from that
validation.

Role names contain `.`, which SpiceDB object IDs reject. A product
**SHOULD** store a role's object ID as its full name in unpadded base64url,
as AuthZed recommends for IDs outside SpiceDB's character set:

- Encode every role name, even one that is already a valid object ID.
  Encoding only some would leave a stored ID that cannot say whether it
  was encoded.
- Use the URL alphabet (`-` and `_`) without `=` padding. Base64url is
  one-to-one, so two names never share an ID; padding and the standard
  alphabet only add a second spelling for the same role.
- Use one shared encoder wherever the product writes or checks the ID.
- SpiceDB caps object IDs at 1,024 bytes, so a role name **MUST NOT**
  exceed 768 bytes, which encodes to at most 1,024.

`roleObjectId` in
[`spicedb-catalog.schema.json`](./references/spicedb-catalog.schema.json)
defines the encoded form for tooling that validates IDs.

### Basic roles

Basic roles span every service, so no module owns them whole:

- The core module's catalog **MUST** declare each basic role the product
  offers, with its `name`, `title`, `description`, and `stage`, and with
  `includedPermissions` limited to the core's own permissions.
- A module **MAY** list a basic role by `name` with only
  `includedPermissions`, to add its own permissions to it. It **MUST NOT**
  set the other fields, which the core owns.
- The generated catalog holds the union of every contribution, the same
  way partials contribute relations to the core role in
  [ADR#6705650166](../6705650166/README.md).

### Product catalog

- The composer **MUST** merge every module's `catalog.yaml` into
  `authz/gen/catalog.json`, sorted by name, and commit it. CI **MUST**
  regenerate it and fail when the result differs from the committed file.
  Role editors and documentation **MUST** read that file, not module
  sources.
- In a product that enforces with SpiceDB, the file sits beside
  `authz/gen/schema.zed`, and the schema artifact from
  [ADR#6705650166](../6705650166/README.md) **MUST** carry `catalog.json`,
  so a cluster's catalog and schema always come from the same release.

### Checks

CI **MUST** fail the composer and every service pull request when any of
these does not hold:

- Every module file validates against `catalog.schema.json`.
- Before merging catalogs, each `service` matches the owner and module
  verified by the [module ownership checks](../6705650166/README.md#checking-module-ownership).
  JSON Schema checks the spelling only. Two modules claiming the same
  `service` fail even when their permission and role names are disjoint.
- Every permission and predefined role uses that exact `service` segment.
  For example, `roles/docs.reader` fails for `service: trogondocs`.
  [Basic roles](#basic-roles) retain their unqualified names.
- Every `name` is unique across the product catalog.
- Every `title` is at most 100 bytes and every `description` at most 300
  bytes in UTF-8. The JSON Schema bounds characters, not bytes, so this
  check runs outside it.
- Every `dependencies` and `includedPermissions` entry names a permission
  in the catalog.
- Against the base branch, no permission is removed unless the base
  already marks it `DEPRECATED`, no predefined role is removed unless the
  base already marks it `disabled`, and no `name` is renamed.

In a product that enforces with SpiceDB, CI **MUST** also fail when any of
these does not hold:

- Every module file validates, on its own, against
  `spicedb-catalog.schema.json`.
- Each generated relation and binding permission uses the full service
  prefix, is unique within its definition and fits the 64-character limit.
- Every permission has a relation in the module's
  `<prefix>_role_permissions` partial and a permission in its
  `<prefix>_role_binding_permissions` partial, and each such relation and
  permission has a catalog entry. The catalog and the schema list the
  same permissions.
- Every `spicedb.trogonapis.com/resource-type` names a definition the
  module may reference under [ADR#6705650166](../6705650166/README.md#modules).
  Its `spicedb.trogonapis.com/permission` exists on that definition in the
  compiled schema.

zed validates the schema, not the catalog, so these checks are a separate
tool run by the same CI job.

### Changing the catalog

Changes follow expand and contract, as schema changes do in
[ADR#6705650166](../6705650166/README.md):

- Follow [Changing a service prefix](#changing-a-service-prefix) when a
  published prefix changes. Never rename a permission or predefined role
  in place.
- Add a permission's catalog entry and its schema relations in the same
  pull request. Add it to roles only once it is deployed.
- A published permission's meaning **MUST NOT** change. Add a new
  permission and [retire](#retiring-a-permission) the old one.
- Lowering `customRolesSupportLevel` stops role editors from offering the
  permission; custom roles that already include it keep it. The change
  **MUST** be announced.

### Changing a service prefix

During a [prefix migration](../6705650166/README.md#migrating-an-existing-prefix),
the old and new modules coexist. Each predefined role **MUST** contain
only its own module's permissions throughout the migration.

1. Deploy the replacement permissions. Create equivalent predefined
   roles in the new module, preserving disabled state. For example,
   `roles/<oldService>.documentReader` keeps `<oldService>.documents.get`
   and `roles/<newService>.documentReader` includes `<newService>.documents.get`.
2. Each module contributes its own permissions to basic roles. Customers
   update their own custom roles. Keep the old permissions available to
   existing callers through cutover.
3. Under the migration's write controls, map each predefined role binding
   to the replacement role on the corresponding resource. Preserve
   principals, conditions and expirations. Apply revocations to both
   bindings while the two models coexist.
4. Follow the deprecation and notice rules for [predefined roles](#retiring-a-predefined-role)
   and [permissions](#retiring-a-permission). Complete their retirement
   only after cutover. Removing old bindings and basic role contributions
   **MUST NOT** remove their replacements.

### Retiring a permission

A permission leaves the catalog in steps, each released before the next
starts:

1. **Deprecate.** Set `stage: DEPRECATED` and
   `customRolesSupportLevel: NOT_SUPPORTED`, so role editors stop
   offering it. The description **MUST** name the replacement, if any.
   For a replacement in the same module, add it to the predefined roles
   that include the old permission. For a [prefix change](#changing-a-service-prefix),
   bind the replacement roles in the new module instead. Announce the
   retirement date. Products **MUST** document the minimum notice they give.
2. **Stop checking.** Move every check to the replacement, or drop it.
   From this point the permission grants nothing, wherever it is held.
3. **Remove it from roles.** On or after the announced date, remove it
   from the module's predefined roles. The product then deletes the
   relationships that hold it in custom roles. This is the one change
   [ADR#3086429157](../3086429157/README.md) allows the product to make to
   a custom role; it cannot change access, because step 2 already made
   the permission inert.
4. **Remove the entry.** Delete the catalog entry and its schema relations
   in the same pull request, after the relationships are gone, following
   the contract step of [ADR#6705650166](../6705650166/README.md).

A product **MAY** stop after step 2 and keep an inert, deprecated
permission indefinitely. A permission that was never `SUPPORTED` was never
in a custom role, so step 3 only touches predefined roles. Deprecation
makes every permission `NOT_SUPPORTED`, so the current level does not tell;
the catalog history does.

### Retiring a predefined role

Customers bind predefined roles, so retiring one follows the same steps on
the bindings instead of the roles:

1. **Deprecate.** Set `stage: DEPRECATED`, name the replacement role in
   the description, and announce the retirement date. Role editors
   **SHOULD NOT** offer the role for new bindings.
2. **Disable.** Set `disabled: true`. Existing bindings remain but grant
   nothing, and clearing the flag restores them, so this is the step to
   watch for breakage.
3. **Remove.** On or after the announced date, the product deletes the
   bindings that reference the role, then deletes the role entry. The
   role name **MUST NOT** be reused.

## Considered alternatives

- **Keep the field list only in ADR#3086429157.** Rejected because a
  prose list does not fix spelling, required fields, or how files merge,
  which is where services already diverge.
- **Keep the SpiceDB mapping as a typed `spicedb` field.** Rejected
  because it is how one product enforces a permission, not part of the
  permission, and annotations already carry product extensions.
- **Hold the SpiceDB mapping in one annotation with a JSON value.**
  Rejected because editors cannot validate a JSON string against a schema
  and every change rewrites the whole value. Separate keys can be added
  later without breaking existing entries.
- **Record the SpiceDB relation name in each entry.** Rejected because
  the name is derived; a recorded copy can only disagree with it.
- **Put predefined roles in a separate `roles.yaml`.** Rejected because
  the role and its permissions change together in one pull request and
  are checked together. GCP lists both as one registry per service.
- **Use GCP's `primaryPermission` alias for renames.** Deferred. An alias
  needs both names to resolve to one SpiceDB relation, which the derived
  relation rule does not allow. Deprecate and replace instead.
- **Keep GCP's `TESTING` support level.** Rejected because it describes
  Google checking existing permissions for custom role compatibility
  after the fact, and overlaps `stage: PREVIEW`. Here each permission's
  support is decided when it is added.
- **Never remove a deprecated permission while a custom role holds it.**
  Rejected because one customer who never edits a role would keep the
  permission and its schema relation alive forever. Removing an inert
  permission changes no access.
- **Record the hierarchy levels where each permission applies.** Deferred.
  GCP hides permissions that cannot take effect at a level, but it
  computes that from its resource types rather than storing it, and its
  main use, project-level custom roles, does not exist here. A list on
  every permission would drift from the schema. A role editor that needs
  the warning can propose declaring, once per resource type, which levels
  it attaches to.
- **Generate the catalog from the schema.** Rejected because titles,
  descriptions, stages, and support levels are product decisions the
  schema does not hold. The checks keep the two in step instead.

## Consequences

Every service writes catalog entries in one shape that GCP-literate tools
and people already read, and a catalog entry cannot exist without the
schema relations behind it, or the reverse. Retiring a permission or role
is slow by design, but it has an end: once the entry grants nothing, the
product clears it out of customer roles and bindings instead of waiting on
every customer.

## Links

- [Catalog JSON Schema](./references/catalog.schema.json)
- [SpiceDB catalog JSON Schema](./references/spicedb-catalog.schema.json)
- [ADR#3086429157](../3086429157/README.md): GCP-aligned authorization vocabulary with SpiceDB
- [ADR#6705650166](../6705650166/README.md): Authorization models live in authz/ and deploy through one schema writer
- [ADR#1917971986](../1917971986/README.md): Organization, workspace, folder, and project
- [ADR#1121224116](../1121224116/README.md): Adopt Preview and General Availability for product launches
- [ADR#5177934677](../5177934677/README.md): Annotations and Transient Annotations
- [AIP-128: Declarative-friendly interfaces](https://google.aip.dev/128)
- [GCP IAM `Permission` resource](https://cloud.google.com/iam/docs/reference/rest/v1/permissions/queryTestablePermissions#permission)
- [GCP IAM `Role` resource](https://cloud.google.com/iam/docs/reference/rest/v1/organizations.roles#Role)
- [GCP custom role support levels](https://docs.cloud.google.com/iam/docs/custom-roles-permissions-support)
- [GCP role launch stages](https://docs.cloud.google.com/iam/docs/roles-overview#role-stages)
- [SpiceDB identifiers and encoding](https://authzed.com/docs/spicedb/migrate-to-spicedb/overview#identifiers)
