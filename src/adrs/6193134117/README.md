---
id: '6193134117'
title: Release tags name the component and version
state: Draft
created: 2026-12-07
tags: [release, git, tags, release-please, versioning, naming]
category: Platform
---

# Release tags name the component and version

## Context

Release tags come in two shapes today. Repositories with several packages tag
`<component>@v<version>`, such as `trogon_dylint_lints@v0.4.0`, while
repositories with one package tag `v<version>`, such as `v0.4.0`. The shape
depends on how many packages a repository happens to hold, not on what is
released.

A bare `v0.4.0` does not say what was released. It changes shape when a
package moves into or out of a repository with other packages, and it cannot
be used anywhere a release is addressed by name alone. A registry that keeps
its own copy of each release, such as a Cargo registry built on GitHub
releases, derives the download location from the package name and version
only, so it needs one predictable tag for every package.

Some tools read the version from the tag themselves and accept no other
shape. Go resolves a module version from `v<version>`, or `<path>/v<version>`
for a module in a subdirectory, and the Terraform Registry publishes a
provider only from a `v<version>` tag.

## Resolution

### Format

- You **MUST** tag every release of a package `<component>@v<version>`,
  whether or not its repository holds other packages. For example,
  `embedded_nats_server@v0.1.0` or `@trogonstack/oxlint-plugin@v0.0.2`.
- The `v` **MUST** directly precede the version. It marks where the version
  starts, so a reader or tool always knows which part of the tag is the
  version, even when the component itself contains `@`, digits or a
  version-like suffix, such as `@trogonstack/oxlint-plugin@v0.0.2` or
  `http2@v1.0.0`. Anything we later add to a tag can then sit outside the
  `v<version>` part without conflicting with it, and tools that parse tags
  keep working, so the format can grow without a breaking change.
- `<component>` **MUST** be the package's published name, spelled exactly as
  its registry spells it: the Cargo `[package].name`, the npm `name` with its
  scope, the Hex application name. A release with no registry, such as a
  service, uses the deployable name its images and charts use, as defined in
  [ADR#6497710059](../6497710059/README.md).
- `<version>` **MUST** be the full version in the scheme its project picked
  under [ADR#6497710059](../6497710059/README.md), with no build metadata.
- The GitHub release **MUST** have the same name as its tag.
- A copy of a release kept elsewhere, such as in a package registry, **MUST**
  use the tag of the release it copies, so one name finds the release in both
  places.
- A publishing pipeline **MUST** refuse a release whose tag is not the
  package's own name and version read from the package itself.

### Exceptions

- A Go module **MUST** use the tag Go requires instead: `v<version>` for a
  module at the repository root, and `<path>/v<version>` for a module in a
  subdirectory. `<path>` is the module's directory without a trailing
  major-version directory, so a module in `v2/` tags `v2.0.0` and one in
  `sub/v2/` tags `sub/v2.0.0`.
- A Terraform provider **MUST** live at the root of its own
  `terraform-provider-<name>` repository and tag `v<version>`. The Terraform
  Registry only publishes providers from repositories named that way, and
  only from a `v<version>` tag, so a provider in a subdirectory cannot be
  published whatever it is tagged.
- A legacy package **MAY** keep tagging `v<version>` when it already
  released under that tag and its consumers resolve releases by the tag's
  shape, so a new shape would break them. Examples are a GitHub Action used as
  `uses: owner/repo@v1`, or an install script or Homebrew formula that builds
  its download URL from `v<version>`. The package **MUST** be the only package
  in its repository and **MUST** opt in explicitly through the shared
  release-please action. A new package **MUST NOT** use this exception. The
  exception is a stopgap, not a permanent shape: a legacy package **SHOULD**
  move to `<component>@v<version>` as soon as its consumers allow, and
  **MUST** move no later than its next major version, since that release
  already breaks its consumers. It keeps its old tags where they are.
- There are no other exceptions. A repository with a Go module and other
  packages tags the Go module the Go way and every other package
  `<component>@v<version>`.

### Enforcement

- You **MUST** set every package's `component` explicitly in
  `.github/release-please-config.json`, and configure the tag as:

  ```json
  {
    "include-component-in-tag": true,
    "include-v-in-tag": true,
    "tag-separator": "@",
    "packages": {
      ".": { "component": "embedded_nats_server" }
    }
  }
  ```

- A Go module at the repository root, including a Terraform provider, uses
  `"include-component-in-tag": false`. A Go module in a subdirectory uses
  `"tag-separator": "/"` with `component` set to its directory without a
  trailing major-version directory.
- The shared release-please action in
  [TrogonStack/github-actions](https://github.com/TrogonStack/github-actions/tree/main/actions/release-please)
  rejects any configuration that resolves to another tag shape, so a
  repository cannot release outside this format. A legacy package opts in
  with the action's `legacy-v-tag: true` input and
  `"include-component-in-tag": false`.

### Migration

- You **MUST NOT** delete or move a tag that anything outside our own release
  pipelines has consumed. Lockfiles, pinned references and the Go checksum
  database record it, and they break when it changes. A release that nothing
  has consumed yet **MAY** be deleted and cut again under the new tag.
- When switching a repository to this format, you **MUST** first tag, for
  each package, the commit of its latest release with the new tag of that
  same version, such as `trogonobjectid@v0.4.0` on the commit of `v0.4.0`.
  Release-please finds a package's previous release by its component and
  version, and otherwise by that exact tag, so each package's history starts
  at its own last release: changes that shipped are not listed again, and
  unreleased changes still reach its next changelog and version. A package
  whose existing tags already carry its component, such as
  `my_package-v1.0.0`, needs no new tag, since its releases already
  match by component and version. Old tags stay where they are.

## Consequences

- A tag names its package and version wherever it appears, in a release list,
  a registry, a lockfile or a log, and it keeps that name when the package
  moves between repositories.
- Single-package repositories get longer tags, such as
  `embedded_nats_server@v0.1.0` instead of `v0.1.0`.
- `@` is valid in git ref names; only the sequence `@{` is not. It appears
  literally in GitHub release URLs, such as
  `releases/download/embedded_nats_server@v0.1.0/embedded_nats_server-0.1.0.crate`.

## Links

- [release-please manifest configuration](https://github.com/googleapis/release-please/blob/main/docs/manifest-releaser.md)
- [Go module version tags](https://go.dev/ref/mod#vcs-version)
- [Publishing Terraform providers](https://developer.hashicorp.com/terraform/registry/providers/publishing)
- [git check-ref-format](https://git-scm.com/docs/git-check-ref-format)
