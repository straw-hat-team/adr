# Crossplane package registry conventions

## Package identities

Crossplane packages include Providers, Functions and Configurations. A package
uses OCI distribution, while its package metadata declares its Crossplane
identity. The Crossplane runtime reads `metadata.name` from `crossplane.yaml`
separately from parsing its registry reference
([metadata parsing](https://github.com/crossplane/crossplane-runtime/blob/v2.5.0/pkg/xpkg/name.go),
[registry client](https://github.com/crossplane/crossplane-runtime/blob/v2.5.0/pkg/xpkg/client.go)).

The ADR therefore assigns distinct roles to the path components:

| Component               | Meaning                                                                |
| ----------------------- | ---------------------------------------------------------------------- |
| `crossplane`            | The artifact kind                                                      |
| `<namespace>`           | The source repository's registry-safe name, fixed at first publication |
| `<name>`                | The full package `metadata.name`, such as `provider-widgets`           |
| Package `metadata.name` | The package-native identity, such as `provider-widgets`                |

The general-registry example is
`ghcr.io/acme/crossplane/provider-widgets/provider-widgets:1.2.3`.
The repository namespace and package name repeat because they identify
separate things: where the source lives and which package it produces.

A repository can publish multiple independently named packages, including
multiple Providers. For example, a `database-providers` repository can publish:

```text
ghcr.io/acme/crossplane/database-providers/provider-widgets:1.2.3
ghcr.io/acme/crossplane/database-providers/provider-gadgets:2.0.0
```

Their package metadata names are `provider-widgets` and `provider-gadgets`.
Each full name stays at the end of its path. The same rule applies to Functions
and Configurations. This is our naming policy; Crossplane does not require a
repository to contain only one package or a registry basename to match the
package metadata name.

Upbound's publishing guide addresses a repository as an organization or user
plus a repository name. Its Marketplace listing is
`https://marketplace.upbound.io/<package_type>/<organization or user>/<repository>/`
([publishing packages](https://docs.upbound.io/manuals/marketplace/repositories/publish-packages/)).
The ADR maps the same example to
`xpkg.upbound.io/acme/provider-widgets:1.2.3`, using the package-native identity
as the Upbound repository name. This mapping is our naming policy; the guide's
example does not require our general-purpose registry's nested path.

## Versions

The `v` prefix in common Crossplane examples is not a requirement to introduce
another artifact-tag scheme. Crossplane 2.5 uses Masterminds SemVer to read
package version constraints and candidate versions
([dependency manager](https://github.com/crossplane/crossplane/blob/v2.5.0/internal/controller/pkg/revision/dependency.go),
[pinned dependencies](https://github.com/crossplane/crossplane/blob/v2.5.0/go.mod)).
A normal full version such as `1.2.3` is a SemVer value. The ADR keeps the existing
unprefixed artifact rule, while Git release tags may retain `v1.2.3`.

Upbound documents a package version tag as a semantic versioning number. Its
examples use a prefix, but the text does not state that the prefix is required
([publishing packages](https://docs.upbound.io/manuals/marketplace/repositories/publish-packages/)).
A first publication still has to verify that the selected registry accepts the
chosen version and that its listing and package retrieval identify the same
immutable release.

## Deployment references

Crossplane 2.5's registry client parses references with go-containerregistry
([client](https://github.com/crossplane/crossplane-runtime/blob/v2.5.0/pkg/xpkg/client.go)).
The pinned go-containerregistry `v0.22.1` parser accepts a combined
`repository:1.2.3@sha256:<digest>` reference. It removes the tag from its parsed
repository context but preserves the original input in `Digest.String()`
([digest parser](https://github.com/google/go-containerregistry/blob/v0.22.1/pkg/name/digest.go)).

Crossplane runtime `v2.5.0`'s `ParsePackageSourceFromReference` removes only the
identifier from that original string. For a combined reference the identifier
is the digest, so the remaining source includes `:1.2.3`
([source normalization](https://github.com/crossplane/crossplane-runtime/blob/v2.5.0/pkg/xpkg/name.go)).
Crossplane's revision controller writes that normalized source into the package
lock
([dependency manager](https://github.com/crossplane/crossplane/blob/v2.5.0/internal/controller/pkg/revision/dependency.go)).
This is a package-source identity issue, not rejection by the OCI parser.

The ADR therefore uses a digest-only package reference and records its version
beside it:

```yaml
apiVersion: pkg.crossplane.io/v1
kind: Provider
metadata:
  name: provider-widgets
  labels:
    app.kubernetes.io/version: 1.2.3
spec:
  package: ghcr.io/acme/crossplane/provider-widgets/provider-widgets@sha256:<digest>
```

The label is deployment metadata, not input to Crossplane's dependency solver.
This policy keeps digest pinning and a canonical package source. It leaves the
existing image and chart tag-and-digest rule unchanged.

## Dependency closure

Crossplane 2.5 records the reference identifier as the installed lock version.
For a digest-pinned package that value is `sha256:<digest>`, rather than the
release's SemVer number
([lock entry](https://github.com/crossplane/crossplane/blob/v2.5.0/internal/controller/pkg/revision/dependency.go#L144-L153)).
When checking dependency compatibility, it first accepts an exact digest
constraint and compares it directly with the installed versions. SemVer matching
instead skips non-SemVer versions such as digests
([digest matching](https://github.com/crossplane/crossplane/blob/v2.5.0/internal/controller/pkg/revision/dependency.go#L276-L299),
[SemVer matching](https://github.com/crossplane/crossplane/blob/v2.5.0/internal/controller/pkg/revision/dependency.go#L339-L351)).

The native lock API allows a digest constraint, and the resolver installs it
using `repository@sha256:<digest>` without selecting a version tag
([lock API](https://github.com/crossplane/crossplane/blob/v2.5.0/apis/pkg/v1beta1/lock.go#L89-L120),
[digest selection](https://github.com/crossplane/crossplane/blob/v2.5.0/internal/controller/pkg/resolver/reconciler.go#L487-L492),
[package reference](https://github.com/crossplane/crossplane/blob/v2.5.0/internal/controller/pkg/resolver/reconciler.go#L801-L811)).
Use the canonical repository without a tag or digest as the dependency source,
and put the exact digest in its `version` constraint. For example, a
Configuration's package metadata can declare:

```yaml
spec:
  dependsOn:
    - provider: ghcr.io/acme/crossplane/database-providers/provider-widgets
      version: sha256:<verified-index-digest>
```

Replace the placeholder with the verified package index digest. The declaration's
repository must match the installed package's normalized lock source; identical
bytes at another registry path do not establish the same dependency identity.
All parents of a shared dependency must agree on its source and digest, including
transitive dependencies. The resolver rejects conflicting digest pins and mixed
digest/SemVer parent constraints
([parent constraints](https://github.com/crossplane/crossplane/blob/v2.5.0/internal/controller/pkg/resolver/reconciler.go#L624-L647)).
The version label on an installed package does not change this matching behavior.

A package that declares a SemVer range, including an exact SemVer constraint,
cannot satisfy that constraint using an inventory containing only digest versions
for the dependency source. Such graphs are blocked by this policy. Select a new,
separately versioned package release declaring compatible exact digest constraints
before deployment. Do not rewrite existing release bytes, substitute a version
label, or disable dependency resolution to bypass the declared constraints.
Packages without dependencies do not need dependency declarations added.

Before adopting a dependency-bearing installation, verify the selected Crossplane
release against the complete intended dependency graph with native dependency
resolution enabled. Confirm that every installed package's lock source and digest
match the reviewed inventory, dependency resolution reports no missing or
incompatible dependencies, and all packages are installed and healthy. Resolver
source support for exact digest constraints does not itself prove that a specific
package graph has passed those installation checks.

## Runtime and distribution integrity

A Provider or Function package can carry its runtime, while a Configuration
has no controller runtime of its own
([Providers](https://docs.crossplane.io/v2.5/packages/providers/),
[Functions](https://docs.crossplane.io/v2.5/packages/functions/),
[Configurations](https://docs.crossplane.io/v2.5/packages/configurations/)).
The embedded runtime belongs to the package publication. An external runtime
image remains a separately published image under the image rules.

Registry relocation must preserve the package and its attached evidence. A
multi-platform package has evidence on the index and potentially on individual
platform manifests. Verifying only the root index is insufficient to show that
platform attestations and SBOMs arrived. The ADR's existing requirement to
copy referring artifacts and verify the destination applies to each of those
subjects, rather than replacing the original evidence with a new signature.
See [signature transport](./versions.md#signatures) for the distinction between
OCI referrers and legacy signature tags.
