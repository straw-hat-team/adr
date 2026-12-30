---
id: '6705650166'
title: Authorization models live in authz/ and deploy through one schema writer
state: Draft
created: 2026-12-07
tags: [directory, authorization, spicedb, zed, gitops, deployment]
category: Platform
---

# Authorization models live in authz/ and deploy through one schema writer

## Context

[ADR#3086429157](../3086429157/README.md) defines the authorization
vocabulary, the permission catalog, and how catalog names map to SpiceDB.
It does not say where those sources live, how several services contribute
to one model, or how the model reaches a running SpiceDB.

A SpiceDB instance holds exactly one schema, and `WriteSchema` replaces all
of it. Services that share resources share one permission system, so they
cannot each write their own piece at runtime. SpiceDB's composable schemas
let many `.zed` files compile into one schema: `use import` pulls files in,
and `use partial` lets a file add relations and permissions to a definition
another file owns. Composition happens in tooling; SpiceDB only ever sees
the compiled result.

[ADR#9316364013](../9316364013/README.md) reserves root directories for
schema sources and forbids naming one after the tool that processes it, so
neither `spicedb/` nor `zed/` can hold these files.

## Resolution

Chosen option: reserve `authz/` for authorization model sources, let each
service own a module under its catalog prefix, compose modules in one
place per SpiceDB instance, and deploy the compiled schema through a
single in-cluster writer that runs before the code that depends on it.

### Directory

- You **MUST** keep authorization model sources in `authz/` at the
  repository root, and **MUST NOT** use `spicedb/`, `zed/`, `permissions/`,
  or `policies/`. `permissions/` and `policies/` already name concepts in
  [ADR#3086429157](../3086429157/README.md).
- You **MUST** keep only hand-written sources in `authz/`: `.zed` schema
  files, permission catalog entries, and zed validation files. It also
  holds the files that describe the model as a module, `deps.toml` and its
  `deps.lock`, as `wit/` and `proto/` keep theirs under
  [ADR#4711775939](../4711775939/README.md), and the compiled schema in
  `authz/gen/`. Configuration that drives a tool, such as the fetch task,
  goes under `.config/<tool>/`.
- You **MUST** commit the compiled schema as `authz/gen/schema.zed`, written
  by `zed schema compile authz/root.zed --out authz/gen/schema.zed`, so
  every pull request shows the exact schema SpiceDB will receive. CI
  **MUST** regenerate it and fail when the result differs from the
  committed file. You **MUST NOT** edit it by hand.
- You **MUST NOT** commit fetched modules. `deps.lock` pins them, and the
  compiled schema records what they contributed.
- You **MUST** keep the top level of `authz/` to `root.zed`, `deps.toml`,
  `deps.lock`, `gen/`, an optional `README.md`, and one directory per module
  named after its prefix. `gen` **MUST NOT** be used as a prefix. Nothing else belongs there.
- You **MUST NOT** keep documentation in `authz/` beyond that `README.md`
  and comments in the sources. Guides and diagrams go with the rest of the
  repository's documentation.
- You **MAY** place `authz/` next to a single service when the model
  belongs to that service alone. It **MUST** still use the same name.

### Modules

A module is the part of the model one service owns.

- A module **MUST** live in `authz/<prefix>/`. Replace `<prefix>` with
  the [authorization service prefix](../3086429157/README.md#authorization-service-prefixes).
  For a product module the path is `authz/trogon<product>/`. For example,
  `<product>` set to `docs` gives `authz/trogondocs/`.
- Every definition in a module **MUST** be named `<prefix>/<resource>`,
  with a singular `snake_case` resource, such as `trogondocs/document`. A module
  **MUST NOT** define anything outside its prefix.
- A module directory **MUST** be flat and hold only `.zed` files,
  `catalog.yaml`, and zed validation files.
- A module **MUST** keep the same path, `authz/<prefix>/`, in the
  repository that owns it and in the composer. zed resolves imports and
  validation `schemaFile` paths by location, not by name as WIT resolves
  `deps/`, so moving a module breaks its references.
- A module **MUST** provide `module.zed`, which imports every other schema
  file in the module and nothing outside it. zed rejects imports that
  leave their directory, so the root, not the module, wires modules
  together.
- A module **MUST** provide `catalog.yaml`, holding its permission catalog
  entries in the format of [ADR#2884299420](../2884299420/README.md), and
  **MUST** provide at least one zed validation file whose `schemaFile` is
  `../root.zed`. A module cannot be validated alone, because it references
  core definitions.
- A module **MUST** reference only its own definitions, core definitions,
  and shared module definitions. A shared module exists to be referenced
  by other modules, such as one holding the user type of an identity
  provider, and has its own owner like any module. A module **MUST NOT**
  reference another service's module. A type two services both need moves
  to the core or to a shared module.
- `CODEOWNERS` **MUST** name the owning team for each `authz/<prefix>/`.

### Core

The core is the shared part of the model that modules contribute to. It
**MUST** hold the role and role binding definitions that modules spread
their partials into. It **MAY** also hold principals, groups, service
accounts, and the resource hierarchy, or leave any of them to shared
modules. What else goes in the core is the owner's call; this ADR does not
prescribe it.

- The core **MUST** live in `authz/<core prefix>/` and follows the module
  rules except that its owner is the platform team that owns the SpiceDB
  instance.
- Each composer has one core. Its owner **MAY** choose an instance-local
  prefix such as `iam` when the core publishes no permissions or predefined
  roles and stays private to that instance. Its catalog still uses the
  chosen prefix as `service` and may declare basic roles. A local prefix
  **MUST NOT** equal `gen` or start with `trogon`.
- A core that publishes service permissions or predefined roles, or ships
  as a reusable module, **MUST** use an allocated prefix. When combining
  two instances, reconcile their core types and object IDs under one core
  before importing any relationships.
- `authz/root.zed` **MUST** import the core and each module's
  `module.zed`, and nothing else.

### Custom roles are data

Custom roles from [ADR#3086429157](../3086429157/README.md) are created by
customers at runtime, so roles **MUST** be relationship data, not schema.
Each catalog permission becomes a relation on the core role and a
permission on the core role binding:

- A module **MUST** contribute its permissions to the core through
  partials named `<prefix>_role_permissions` and
  `<prefix>_role_binding_permissions`. The core definitions spread each
  module's partials.
- The relation for a catalog permission **MUST** be its catalog name in
  `snake_case` with dots replaced by underscores: `trogondocs.documents.get` is
  `trogondocs_documents_get`, and `trogondocs.documentVersions.get` is
  `trogondocs_document_versions_get`. The result **MUST** fit SpiceDB's
  identifier limit of 64 characters.
- Composition **MUST** fail when two modules claim the same relation.
  `zed validate` reports the duplicate; `zed schema compile` does not, so
  CI **MUST** run validation and not only compilation.

```txt
authz
├── root.zed            # use import; imports iam/* and each <prefix>/module.zed
├── gen
│   └── schema.zed      # compiled, committed, checked by CI
├── iam
│   ├── principal.zed
│   ├── role.zed        # definition iam/role { ...trogondocs_role_permissions }
│   └── role_binding.zed
└── trogondocs
    ├── module.zed      # imports role.zed and document.zed
    ├── role.zed        # partial trogondocs_role_permissions, trogondocs_role_binding_permissions
    ├── document.zed    # definition trogondocs/document { permission get = ... }
    ├── catalog.yaml
    └── validation.yaml # schemaFile: "../root.zed"
```

In this example, the core role declares `relation disabled: iam/principal:*`.
The binding checks the role's computed permissions so a disabled role
grants nothing. Each helper includes the full catalog relation name.

```zed
// authz/trogondocs/role.zed
use partial

partial trogondocs_role_permissions {
    relation trogondocs_documents_get: iam/principal:*
    relation trogondocs_documents_update: iam/principal:*

    permission has_trogondocs_documents_get = trogondocs_documents_get - disabled
    permission has_trogondocs_documents_update = trogondocs_documents_update - disabled
}

partial trogondocs_role_binding_permissions {
    permission trogondocs_documents_get = principal & role->has_trogondocs_documents_get
    permission trogondocs_documents_update = principal & role->has_trogondocs_documents_update
}
```

```zed
// authz/trogondocs/document.zed
definition trogondocs/document {
    relation binding: iam/role_binding

    permission get = binding->trogondocs_documents_get
    permission update = binding->trogondocs_documents_update
}
```

The role `roles/trogondocs.documentReader` uses the
[encoded object ID](../2884299420/README.md#spicedb-annotations).
Writing the following relationship puts the permission in the role.

```text
iam/role:cm9sZXMvdHJvZ29uZG9jcy5kb2N1bWVudFJlYWRlcg#trogondocs_documents_get@iam/principal:*
```

Binding that role to Alice on the budget
document lets `trogondocs/document:budget#get` succeed for her and
`trogondocs/document:budget#update` fail. A new custom role is new relationship
data, with no schema change. The example omits the resource hierarchy.

### Composer

Exactly one repository composes the model for each SpiceDB instance.

- While one service uses the instance, that service's repository **MUST**
  be the composer: its `authz/` holds `root.zed`, the core, and its own
  module.
- When a second service needs the instance, the core and `root.zed`
  **MUST** move to a composer repository with their history, and each
  service keeps its own module in its own `authz/<prefix>/`. Paths inside
  `authz/` do not change, so the schema does not change.
- A composer **MUST** list remote modules in `authz/deps.toml`, naming
  each module's repository, path, and tracked branch, and **MUST** pin
  each to a commit in `authz/deps.lock`, the same file names WIT uses.
  zed has no dependency manager, so a mise task fetches each module into
  `authz/<prefix>/`. A composer repository holds only the core, so its
  `.gitignore` ignores every `authz/` subdirectory except the core and `gen/`.

  ```toml
  # authz/deps.toml
  [trogondocs]
  repository = "https://github.com/acme/docs"
  path = "authz/trogondocs"
  branch = "main"
  ```

- Products that must not share access data **MUST** use separate SpiceDB
  instances, each with its own composer.

### Checking module ownership

Service and composer CI **MUST** check the
[allocation](../3086429157/README.md#authorization-service-prefixes)
before fetching modules into `authz/` or merging their catalogs.

- Check the source owner against a pinned revision of the allocation
  list. Recompute the prefix from the registered labels and require an
  exact match. Reject aliases and unallocated prefixes except for the
  [private core](#core) and [existing names](#migrating-an-existing-prefix).
- Reject a second claim on the same prefix, even if the two modules define
  different resources. Otherwise the second fetch can overwrite the first
  directory. A service testing a change replaces its own pinned copy.
- For a dependency, the `deps.toml` key, locked source and path must
  identify that module. After fetching, verify its directory, definitions,
  partials and [catalog](../2884299420/README.md#checks) against the claim.
  Apply the same checks to local sources, including the sole core.
- Reject generated names that collide or exceed SpiceDB's identifier
  limits. Never truncate a prefix to make a name fit. Choose a shorter
  label before allocation or shorten the unpublished resource or verb.

### Changing a module

1. The service changes `authz/<prefix>/` in the same pull request as the
   code that needs it.
2. The service's CI fetches the composer at its default branch, replaces
   its own module with the local copy, and runs every validation file. A
   change that breaks another module fails in the service's pull request.
3. After merge, automation opens a composer pull request that bumps
   `deps.lock` and regenerates `authz/gen/schema.zed` in the same pull
   request, so the schema change is reviewed as a diff. The composer's CI
   validates, checks the compiled schema, and merges the bump when it
   passes.

Changes **MUST** follow expand and contract. Add a definition, relation, or
permission and deploy it before any code uses it. Remove one only after no
deployed code uses it and its relationships are deleted. SpiceDB rejects a
write that removes a relation still holding relationships, which is a
backstop, not the process.

### Migrating an existing prefix

A published short prefix **MAY** remain only for its existing owner and
instance. Record the owner, prefix and deployed revision in the composer's
`authz/README.md`. CI **MUST** restrict this exception to the recorded
source and existing names. Migrate before combining conflicting models.

1. Allocate the new prefix. Deploy new definitions and catalog entries
   alongside the old ones. Keep existing names and meanings intact.
   Prepare roles under the [catalog rules for prefix changes](../2884299420/README.md#changing-a-service-prefix).
2. Before copying relationships, the operator **MUST** either block
   authorization writes through an atomic cutover or start synchronizing
   both models. Map resource and subject types, encoded role IDs and
   bindings. Preserve conditions and expirations.
3. Compare grants, denials and revocations on both paths before moving
   callers. A mismatch blocks cutover. A successful comparison **MUST NOT**
   end synchronization. A revocation accepted on either path **MUST**
   take effect on both. Retrying the copy **MUST NOT** restore a revoked
   grant.
4. Move all readers and writers to the new prefix. Reject writes to the
   old prefix and drain in-flight changes. Verify both models still agree
   before ending synchronization or resuming writes. Then retire old
   catalog entries and remove old relationships before removing the
   schema they reference. Keep the old prefix reserved.

### Deployment

- The composer's CI **MUST** build one schema artifact per change: an
  image holding the zed CLI and `authz/gen/schema.zed`, released under the
  tag format of [ADR#6193134117](../6193134117/README.md). The same
  artifact is promoted from cluster to cluster.
- The artifact **MUST** be deployed through GitOps under
  [ADR#6561361204](../6561361204/README.md) and
  [ADR#6028263456](../6028263456/README.md), as an `authz/` stage. While a
  service is the composer, the stage belongs to that service's unit,
  chained before its `app/` stage with `dependsOn`. A composer repository
  gets a unit of its own holding only that stage. The stage runs a
  Kubernetes Job that calls `zed schema write` and then reads the schema
  back to confirm it. Its Flux `Kustomization` **MUST** set
  `wait: true`, so a failed write stops the rollout, and `force: true`,
  because a Job cannot be changed in place.
- The writer Job **MUST** set `ttlSecondsAfterFinished`, so Kubernetes
  removes it once it finishes and Flux recreates it on its next
  reconciliation. A write that failed while SpiceDB was down then runs
  again without a new release. The Job always writes the schema of the
  release it belongs to, so rerunning a successful write changes nothing.
- No CI job **MUST** write a schema. The writer Job **MUST** be the only
  workload that mounts the schema-write credential.
- Every other service that uses the instance **MUST** add an `authz/`
  stage that verifies instead of writing: it reads the live schema and
  fails unless every definition, relation, and permission the release's
  module declares is present with the same type or expression. That
  covers every member its partials add to the core role and role binding,
  including helper permissions such as `has_trogondocs_documents_get`.
  Additions the release does not know about **MUST NOT** fail the check,
  so an older release can still roll back onto a newer schema. The
  service's `app/` stage depends on it, so code never runs ahead of its
  schema.
- Services **MUST** write relationships only for definitions under their
  own prefix. Relationships on core definitions, including roles and role
  bindings, **MUST** go through the core owner's API.

Open-source SpiceDB has no scoped credentials: every preshared key can
write schemas and any relationship. The single writer and the prefix
rules are therefore enforced by which workload holds which key and by
review, not by SpiceDB. AuthZed's commercial editions offer restricted API
access that can enforce both.

## Consequences

Each service changes its part of the model in the same pull request as
its code, while one place owns the compiled schema and its deployment.
Adding a service means adding a `deps.toml` entry, an import in
`root.zed`, and partial spreads in the core role definitions. Schema
changes take two merges once a composer repository exists, one of them
automated.

## Links

- [ADR#9316364013](../9316364013/README.md): Reserved repository directories
- [ADR#3086429157](../3086429157/README.md): GCP-aligned authorization vocabulary with SpiceDB
- [ADR#4711775939](../4711775939/README.md): Schema source directories
- [ADR#2884299420](../2884299420/README.md): Permission catalog files follow GCP's IAM permission and role resources
- [SpiceDB composable schemas](https://authzed.com/docs/spicedb/modeling/composable-schemas)
- [SpiceDB schema language](https://authzed.com/docs/spicedb/concepts/schema)
- [zed validation files](https://authzed.com/docs/spicedb/modeling/validation-testing-debugging)
- [Flux Kustomization `wait` and `force`](https://fluxcd.io/flux/components/kustomize/kustomizations/)
