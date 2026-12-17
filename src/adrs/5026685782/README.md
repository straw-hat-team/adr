---
id: '5026685782'
title: Secret Locator URI Syntax
state: Draft
created: 2026-12-16
tags: [secret, configuration, uri]
category: Platform
---

# Secret Locator URI Syntax

## Context

A database password can live in a mounted file during development and in
Vault in production. The component that reads the password needs to know
where to find it. The application using the database can keep the same
opaque reference in both environments.

- A `SecretRef` identifies a secret to a consumer. The consumer cannot infer
  its storage location from the reference.
- A `SecretLocator` tells a resolver where to read the secret.
- A `SecretValue` is the sensitive material the resolver retrieves.
  [ADR#3610135900](../3610135900/README.md) defines its marker for scanners.
  [ADR#4689777057](../4689777057/README.md) covers encoding configuration values.

## Resolution

Use a URI for a secret locator. A URI fits in a single configuration field
and gives tools a common way to select a resolver. Each scheme below defines
how to interpret the rest of the URI.

For example, the application holds an opaque reference.

```yaml
database:
  passwordRef: ref_7k2m
```

The resolver owns the mapping from that reference to a locator.

```yaml
secrets:
  ref_7k2m:
    locator: vault://kv/production/database#password
```

To read from a mounted file instead, change only the locator to
`file:///run/secrets/database-password`. The YAML is illustrative. This ADR
specifies only the locator string.

### Schemes

Each scheme defines a configuration convention. The resolver translates the
locator into a provider operation. Brackets mark optional parts of the URI.

```text
scheme://authority/path[?version=ID][#field]
```

The authority identifies a resource or region. The resolver gets trusted
network endpoints from its own configuration.

| Source                              | Example locator                                   |
| ----------------------------------- | ------------------------------------------------- |
| Local file                          | `file:///run/secrets/database-password`           |
| Vault KV v2                         | `vault://kv/production/database#password`         |
| AWS Secrets Manager                 | `aws+sm://us-east-1/production/database#password` |
| AWS Systems Manager Parameter Store | `aws+ps://us-east-1/production/database/password` |
| Google Cloud Secret Manager         | `gcp://example-project/database-password`         |
| Doppler                             | `doppler://example-project/prd/DATABASE_PASSWORD` |

- `file` uses an empty authority and an absolute local path. Read the file
  bytes unchanged, including any trailing newline.
- `vault` uses the mount as the authority and the path within the mount as
  the entry name. The fragment is required and selects a field from the
  entry's data map.
- `aws+sm` uses the region as the authority. Remove the first slash from
  the path to get the secret name, here `production/database`. Return the
  whole value unless a field selects a string in a JSON object.
- `aws+ps` uses the region as the authority. Keep the leading slash in
  the hierarchical parameter name, here `/production/database/password`.
- `gcp` uses the project ID as the authority and a single path segment as
  the secret ID. Read the payload of the global secret version.
- `doppler` uses the project slug as the authority. The path contains the
  config slug followed by the secret name, one segment each.

### Parsing and selection

- Writers and readers **MUST** use the URI form above, a subset of
  [RFC 3986](https://www.rfc-editor.org/rfc/rfc3986). Use lowercase schemes
  and lowercase ASCII authorities without percent escapes. Only `file`
  permits an empty authority. Reject user information, ports, empty paths
  and names invalid for the selected provider.
- Readers **MUST** split URI components and path segments before decoding
  percent escapes. Decode each segment and selector once as UTF-8, preserving
  case and literal `+`. Reject malformed escapes, control characters, empty
  segments, `.`, `..`, and embedded slashes or backslashes, including their
  encoded forms, before any path normalization.
- The optional query `?version=ID` pins a version. Use a positive decimal
  version for Vault, Parameter Store and Google Cloud, or a Secrets Manager
  version ID for `aws+sm`. Without a pin, read the current version (Vault
  and Parameter Store latest, Secrets Manager `AWSCURRENT`, Google Cloud
  `latest`). File and Doppler always read the current value. Readers
  **MUST** reject other queries, empty or repeated selectors and unsupported
  pins. A missing pinned version **MUST NOT** fall back to the current one.
- The fragment `#field` selects one case-sensitive, top-level string field
  on `vault` or `aws+sm`. Dots are literal. Readers **MUST** reject fragments
  on other schemes and fail on a missing field or a value of the wrong type.

For example, `vault://kv/production/database?version=3#password` selects
the `password` field from version 3 of the entry. Omitting `#password`
would leave the required Vault field unspecified. Moving `?version=3`
after the fragment would make it part of the field name.

### Resolution and failure

- A resolver **MAY** support a subset of these schemes. It **MUST** document
  that subset and resolve only fields explicitly declared as locators.
  It **MUST NOT** interpret an opaque reference or a retrieved value as
  another locator, even if it looks like a URI.
- Operators **MUST** configure credentials, trusted endpoints and access
  policies separately. A locator **MUST NOT** contain secret material.
  Resolvers **MUST** enforce allowed sources and paths before reading,
  including preventing file access outside permitted roots through symlinks.
- An invalid or unsupported locator, denied read or missing resource
  **MUST** fail resolution. Readers **MUST NOT** use the locator text as
  a fallback value. Errors and logs **MUST** identify the configuration
  field without exposing the locator or secret value.

## Links

- [RFC 3986, URI generic syntax](https://www.rfc-editor.org/rfc/rfc3986)
- [RFC 8089, the file URI scheme](https://www.rfc-editor.org/rfc/rfc8089)
