---
id: '5588951337'
title: Name single-package repositories after their package
state: Draft
created: 2026-12-06
tags: [naming, repository, packages, rust, elixir, typescript, go]
category: Platform
---

# Name single-package repositories after their package

## Context

Package names are copied and searched across manifests, import paths, URLs,
local checkout directories and code search. When a repository name differs from
the name of the package it holds, every one of those places needs a
transformation, and a reader has to guess which spelling the other side used.

[ADR#5842232571](../5842232571/README.md) already marks the language in the
`<extension>workspace/` directory names of multi-language repositories. A
repository that holds one package in one language has no such directory, so its
name is the only place left to carry the language.

## Resolution

A repository that holds a single package in a single language **MUST** be named
`<package>.<extension>`: the package name verbatim, spelled as its ecosystem
spells it, followed by the source file extension of the language.

The repository name follows the package name, never the other way around. It
copies the package name's separators exactly, `_` or `-`, and you **MUST NOT**
rename a package to fit a repository name. A crate `embedded_nats_server`
lives in `embedded_nats_server.rs`, and an npm package `foo-bar` lives in
`foo-bar.ts`.

| Language   | Repository name | Notes                                                             |
| ---------- | --------------- | ----------------------------------------------------------------- |
| Rust       | `<package>.rs`  | `embedded_nats_server.rs` holds the crate `embedded_nats_server`. |
| Elixir     | `<app>.ex`      | The OTP application name, verbatim.                               |
| TypeScript | `<package>.ts`  | The package name, verbatim, without its npm scope.                |
| Go         | `<package>.go`  | The `package` clause name; the module path then ends in it.       |

For example, the Rust package `embedded_nats_server` lives in
`TrogonStack/embedded_nats_server.rs`
(<https://github.com/TrogonStack/embedded_nats_server.rs>).

Keeping the stem identical means none of the places above needs a
transformation. The suffix marks the language, consistent with the
`<extension>workspace/` names of [ADR#5842232571](../5842232571/README.md).

This is an organization convention. Rust, Elixir and the other ecosystems have
no such suffix convention of their own, and the suffix is never part of the
package name.

### Go

The Go module path follows the repository URL, so the import path carries the
suffix (`github.com/TrogonStack/foo.go`) while the `package` clause stays
`foo`. Tools derive the name `foo` from the last path element `foo.go` by
stopping at the first character that is not valid in an identifier, so
`goimports` and `gopls` resolve the import to `foo` without an alias.

There is precedent. [nats-io/nats.go](https://github.com/nats-io/nats.go) is
imported as `github.com/nats-io/nats.go` and used as `nats`, and
`gopkg.in/yaml.v3` is used as `yaml`.

### Out of scope

The rule does not apply to:

- Multi-language repositories and monorepos.
- Repositories whose name a tool or registry dictates, such as Terraform
  `terraform-provider-<name>`, Homebrew `homebrew-<tap>` and Crossplane
  `provider-<name>`.
- Language-neutral repositories, such as schemas, protobuf definitions, GitHub
  Actions collections and agent skills.
- Products, sites and services, such as a repository named after a domain.

Existing repositories **MAY** keep their current names. Renaming is not
required by this rule.

## Links

- [ADR#5842232571](../5842232571/README.md)
- [ADR#3522444690](../3522444690/README.md)
- [nats-io/nats.go](https://github.com/nats-io/nats.go)
- [gopkg.in/yaml.v3](https://gopkg.in/yaml.v3)
