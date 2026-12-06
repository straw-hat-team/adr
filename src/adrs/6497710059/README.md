---
id: '6497710059'
title: OCI artifact paths and tags
state: Approved
created: 2026-10-15
tags: [oci, registry, docker, helm, wasm, crossplane, sigstore, naming]
category: Platform
---

# OCI artifact paths and tags

## Context

[ADR#2078011537](../2078011537/README.md) fixes where container images and
Helm charts live in a repository. This ADR fixes where images, charts, Crossplane
packages, Wasm components and their signatures live in a registry and how they
are tagged.

We publish to Amazon ECR, GitHub Container Registry, Google Artifact Registry
and Upbound. Each one takes a different part of the path before we get to name
anything:

- ECR takes only the host, `<account>.dkr.ecr.<region>.amazonaws.com`, and
  needs a repository to exist before a push unless a create-on-push template
  matches its name prefix.
- GitHub Container Registry takes the owner, `ghcr.io/<owner>`, and creates
  packages on push.
- Artifact Registry takes the project and a repository resource,
  `<location>-docker.pkg.dev/<project>/<repository>`, and that repository must
  be created first.
- Upbound addresses Crossplane packages as `xpkg.upbound.io/<organization>/<repository>`.
  Its package identity maps to the general-registry layout below.

Two artifacts with the same name, such as the `api` image and the `api` chart,
land in the same OCI repository unless something else in the path separates
them. Their tags then collide, since both publish `1.2.0`. Helm also decides
part of the path itself: `helm push` appends the chart name to the reference it
is given, and uses the chart version as the tag.

Tags are the other source of drift. Charts and Wasm components only accept
SemVer, while images had been tagged with SemVer, short SHAs, branch names and
`latest`. ECR and Artifact Registry can both reject a push that moves an
existing tag, and Artifact Registry cannot exempt `latest` from that rule.

## Resolution

### Paths

- You **MUST** publish every image, chart and Crossplane package to
  `<registry>/<kind>/<namespace>/<name>`, where `<registry>` is the prefix the
  registry imposes (the ECR host, `ghcr.io/<owner>`, or
  `<location>-docker.pkg.dev/<project>`). Wasm components, mirrors and the
  native Upbound mapping take their own paths, below.
- You **MUST** use one of these kinds as the first segment after the prefix:

  | Kind              | Artifact                                       |
  | ----------------- | ---------------------------------------------- |
  | `images`          | Container images                               |
  | `charts`          | Helm charts                                    |
  | `crossplane`      | Provider, Function and Configuration packages  |
  | `wasm-components` | Wasm components                                |
  | `mirrors`         | Third-party images and charts we copy or cache |

  In Artifact Registry each kind is a Docker-format repository of that name,
  except `mirrors`, which is a remote repository per upstream named
  `mirrors-<upstream>`. In ECR each kind is the prefix of a create-on-push or
  pull-through cache rule.

- You **MUST** keep a mirrored image under `mirrors/<upstream>/<path>`, where
  `<upstream>` names the source registry (`docker-hub`, `quay`) and `<path>`
  and the tags are the upstream ones, unchanged, such as
  `mirrors/docker-hub/library/postgres:16`. It is not ours to rename, and
  keeping it out of `images/` keeps our builds apart from copies. In Artifact
  Registry the remote repository name takes the place of both segments, so
  the same image is `mirrors-docker-hub/library/postgres:16`.
- You **MUST** keep a mirrored third-party Helm chart under
  `mirrors/<upstream>/<path>` in the same way, with its upstream version tag
  unchanged, and a cluster **MUST** pull it from the mirror and never from the
  upstream. You **MUST** pin it to an exact version, never a range.
- A chart published only to an HTTP Helm repository cannot be served by a
  pull-through mirror. You **MUST** pull it at an exact version, push it
  unchanged with `helm push` to `mirrors/<upstream>/<chart>` with the upstream
  version as its tag, and deploy it from there. In Artifact Registry, which
  cannot push into a remote repository, that is a standard repository named
  `mirrors-<upstream>-charts`.
- A mirror is exempt from the [Tags](#tags) rules. It has no build commit of
  ours, and its tags follow the upstream, so a refresh can move a mirrored
  tag when the upstream moves it
  ([ECR](./references/aws.md#creating-repositories)). Deployments still pin
  it by digest.
- For our images, charts and Crossplane packages, you **MUST** set `<namespace>`
  to the source repository's registry-safe name at first publication, such as
  `atlas`. Lowercase it, replace each run of characters outside `[a-z0-9-]`
  with `-`, and trim leading and trailing hyphens. If that would produce an
  empty name or collide with another repository's namespace, record a distinct
  registry-safe mapping before publishing. All such artifacts from that repository
  share the namespace, so registry lifecycle and IAM rules can target it by
  prefix. You **MUST NOT** change a namespace once published: existing
  namespaces are preserved, and a renamed or split repository keeps the
  namespace it started with. It is not the GitHub organization or a Kubernetes
  namespace.
- You **MUST** name an image or chart after the deployable it produces, the
  same `<name>` as its directory under `devops/docker/images/` or
  `devops/helm/charts/`. Push a chart to `oci://<registry>/charts/<namespace>`
  and let Helm append the name.
- You **MUST** publish a Crossplane package at
  `<registry>/crossplane/<namespace>/<name>`. The namespace is the source
  repository's registry-safe name, and `<name>` **MUST** be the package's full
  declared `metadata.name`, such as `provider-widgets`. Keep that full name
  even when it repeats the repository namespace; do not shorten it to its
  kind, such as `provider`, `function` or `configuration`. A repository
  **MAY** publish several packages, including multiple Providers. Each package
  **MUST** have a distinct, stable `metadata.name`, which becomes its final
  path segment within the shared repository namespace.
- On Upbound, you **MUST** map that package to
  `xpkg.upbound.io/<organization>/<package-identity>`, where
  `<package-identity>` is its declared `metadata.name`. For example, a
  `provider-widgets` repository can publish the same package at
  `ghcr.io/acme/crossplane/provider-widgets/provider-widgets:1.2.3` and
  `xpkg.upbound.io/acme/provider-widgets:1.2.3`. This is another distribution
  location for our package, not a third-party `mirrors/` path. The package
  identity and its mapping **MUST** remain stable once published
  ([Crossplane and Upbound](./references/crossplane.md#package-identities)).
- A runtime embedded in a Crossplane package is part of that package. It does
  not need a separate `images/` publication. A separately published runtime
  image **MUST** follow the image path, version and digest rules in this ADR;
  packaging it does not exempt that image from them.
- You **MUST** publish a Wasm component at
  `<registry>/wasm-components/<namespace>/<package>`, from its WIT package
  `<namespace>:<package>`. That namespace is the WIT one, global across the
  registry, and need not match the namespace of any image or chart. In
  `wkg`, set `oci.registry` to the registry host alone and put the rest of
  the prefix in `oci.namespacePrefix`:
  `wasm-components/` on ECR, `<owner>/wasm-components/` on GitHub Container
  Registry, and `<project>/wasm-components/` on Artifact Registry
  ([wkg metadata](./references/versions.md#wkg-and-the-wasm-component-path)).
  On GitHub Container Registry that turns `acme:greeter` into
  `ghcr.io/<owner>/wasm-components/acme/greeter`.
- You **MUST** keep every name unique within its kind and namespace, because
  nothing else in the path tells two deployables apart.
- You **MUST** write every path segment we name in lowercase `[a-z0-9-]`,
  and **MUST NOT** use `.`, `_` or `__` even where the OCI grammar allows
  them. The upstream path of a mirror is not ours, so it stays as it is.
- You **MUST NOT** put an environment or a team in the path. Every
  environment pulls the same artifact, and the exact source repository is
  linked through `org.opencontainers.image.source`, whatever the namespace.

### Tags

- You **MUST** tag a release with its full version, in one of these schemes,
  picked once per project and kept:

  | Scheme | Form                | Example       |
  | ------ | ------------------- | ------------- |
  | SemVer | `MAJOR.MINOR.PATCH` | `1.4.0`       |
  | CalVer | `YYYY.MDD.N`        | `2026.1015.0` |

  In CalVer, `MDD` is the month followed by the day padded to two digits,
  so 5 April is `405`, and `N` counts the releases of that day from `0`.

- You **MUST NOT** pad the month (`2026.0405.0`), add a `v` prefix, or add
  `+` build metadata. A leading zero, a prefix and build metadata all break
  SemVer, which charts and components require, and Helm rewrites `+` to `_`,
  which turns one version into two different tags. A git tag **MAY** keep
  the `v`, as in `v1.4.0`, and the build drops it from the artifact tag.
- You **MUST NOT** count releases within a day with a prerelease such as
  `2026.1015.0-1`, because SemVer sorts a prerelease below its release.
- You **MUST** tag every published artifact with the full commit SHA it was
  built from, marked by where the build came from, except a released chart,
  Wasm component or Crossplane package. A digest identifies the bytes but cannot be looked up in git;
  the commit can.

  | Build          | Image tag              | Chart, component or Crossplane package tag |
  | -------------- | ---------------------- | ------------------------------------------ |
  | Release        | version + `<commit>`   | version                                    |
  | Default branch | `<commit>`             | `0.0.0-sha-<commit>`                       |
  | Pull request   | `pr-<number>-<commit>` | `0.0.0-pr-<number>-<commit>`               |

  Charts and components only accept SemVer, and Crossplane package versions
  follow the same column. Builds that are not a release use a prerelease,
  which sorts below every release. Helm requires a chart's tag to equal its
  version. A released chart, component or Crossplane package carries only the
  version tag, and its commit is read from
  `org.opencontainers.image.revision`. The `pr-` prefix separates preview
  builds from default-branch builds. Include the pull request number so
  readers can identify the publishing pull request even when multiple pull
  requests share the same head commit. A pull request preview **MUST NOT**
  publish a moving `pr-<number>` alias.

  The version in the Release row belongs to the artifact in that column. A
  chart's version is not the version of its image, see the next rule.

- A Crossplane package release **MUST** use the unprefixed full SemVer
  version, such as `1.2.3`. Its Git release tag **MAY** be `v1.2.3`; the
  publisher strips the prefix for the OCI tag. You **MUST NOT** add moving
  tags to Crossplane packages. Build the package from the exact release
  commit, preserve the resulting artifacts, and reuse those bytes for retries
  and every distribution registry. You **MUST NOT** rebuild a package to
  repeat or mirror an existing release.
- You **MUST** version a chart on its own, by changes to the chart (its
  templates, values or schema), and **MUST NOT** derive its version from the
  release of the image it deploys. The chart's `appVersion`, and the image tag
  default in its values, name the image it deploys by default, and users
  **MAY** override the image to deploy another one. A new image release does
  not release the chart by itself. Moving the chart's default image is a chart
  change, so it releases a new chart version. Charts evolve on their own
  schedule, and lockstep versions would publish chart releases with no chart
  change and block a chart-only fix until the application releases.
- The `0.0.0-sha-<commit>` chart of the default branch still points at the
  image of that same commit. The `0.0.0-pr-<number>-<commit>` chart points at
  the `pr-<number>-<commit>` image for the same pull request and commit.

- You **MUST** release an image by adding the version tag to the artifact
  already built for that commit, never by building it again. A rebuild
  produces a new digest, which would either move the commit tag or leave two
  artifacts claiming the same commit.
- You **SHOULD** expire pull request builds after an age the project sets,
  through the registry's cleanup policy matched on the `pr-` and `0.0.0-pr-`
  prefixes, or a scheduled job where the registry has none, as on GitHub
  Container Registry. Artifact Registry cannot delete a tagged artifact from
  a repository with immutable tags, so there immutability wins and pull
  request builds are kept
  ([Artifact Registry](./references/gcp.md#tag-immutability)). You **MUST
  NOT** delete an artifact that carries a release tag.
- You **MUST NOT** move a version or commit tag once it is published.
- You **MUST NOT** publish a tag that moves, such as `latest`, `main`, a
  branch name or a partial version like `1.4`, for an artifact only we deploy.
- You **MAY** add moving tags to an image that others pull, such as an open
  source release, since they expect a pull without a version to work. Only
  these are allowed:

  | Tag         | Points at                               |
  | ----------- | --------------------------------------- |
  | `latest`    | The newest release                      |
  | `<MAJOR>.x` | The newest release of that major, `1.x` |
  | `canary`    | The newest build of the default branch  |

  You **MUST NOT** publish any other moving tag, such as `1`, `1.4` or a
  branch name. Charts and components **MUST NOT** get moving tags at all,
  because their clients resolve version ranges from the SemVer tags
  themselves.

- You **MUST** publish every image and runtime-bearing Crossplane package
  as a multi-platform image index, and **MUST NOT** put an architecture or
  operating system in a tag or path. The client picks its platform from the
  index. A Crossplane package without an architecture-specific runtime, such
  as a Configuration, **MAY** use an architecture-independent package.
- You **MUST** name an image variant, such as a debug or FIPS build, with a
  `-<variant>` suffix on any allowed tag, such as `1.4.0-debug` or
  `latest-debug`, and **MUST NOT** publish it under another name.
- You **MUST** turn on tag immutability wherever the registry offers it. An
  image repository that carries moving tags **MUST** exempt exactly those
  tags and their variants, such as `latest-debug`, which rules out Artifact
  Registry, since it cannot exempt any. On ECR the exemptions are `latest*`,
  `canary*` and `*.x*` ([ECR](./references/aws.md#tag-immutability)).
  GitHub Container Registry has no tag immutability, so there the tag rules
  hold only by convention.
- You **MUST** reference an artifact from a deployment by tag and digest,
  `<name>:<tag>@sha256:<digest>`. The digest is what gets pulled; the tag
  tells a reader which release or commit it is.
- Crossplane package deployments **MUST** pin `spec.package` with the
  native `<package>@sha256:<digest>` form and **MUST** record the unprefixed
  package version in the deployment resource's `app.kubernetes.io/version`
  label. This is a package-client exception to the combined tag-and-digest
  reference above. Crossplane 2.5 accepts that combined reference at the OCI
  parser, but retains its tag in package-source normalization used by the
  dependency lock. Keeping the version alongside the digest avoids changing
  the package's source identity
  ([package references](./references/crossplane.md#deployment-references)).
  The version label does not affect native dependency resolution.
- A Crossplane package with dependencies **MUST** declare each dependency's
  canonical repository source and an exact `sha256:<digest>` version constraint.
  Exact digest constraints are allowed; SemVer constraints cannot match an
  exclusively digest-pinned inventory for that source. Such a dependency graph
  **MUST NOT** be deployed until a separately versioned package declares
  compatible exact digest constraints. Do not change an existing release's
  bytes or use `skipDependencyResolution` to bypass this rule. All parents of a
  shared dependency **MUST** agree on its source and digest. Before adoption,
  you **MUST** verify the complete transitive dependency inventory, matching
  native lock sources and digests, successful dependency resolution, and
  installed, healthy packages on the selected Crossplane release
  ([dependency closure](./references/crossplane.md#dependency-closure)).
- You **MUST** set the `org.opencontainers.image.source` and
  `org.opencontainers.image.revision` annotations, so the artifact itself
  leads back to its repository and commit.

### Signatures, attestations and SBOMs

- You **MUST** store signatures, attestations and SBOMs in the same
  repository as the artifact they describe, attached to its digest. You
  **MUST NOT** publish them under another path or kind.
- You **MUST** copy them with the artifact whenever it moves to another
  registry, with a tool that follows referrers such as `oras copy -r`. A
  plain pull and push copies the artifact and leaves them behind, and
  `cosign copy` is deprecated
  ([signatures](./references/versions.md#signatures)).

- Copying a Crossplane package **MUST** preserve the complete package index,
  its platform manifests and their attached signatures, attestations and
  SBOMs. You **MUST** verify the destination's index and platform digests and
  the copied evidence before treating the secondary publication as complete.
  Additional destination-specific evidence **MAY** be attached, but **MUST
  NOT** replace preservation of the original evidence.

  ```txt
  ghcr.io/<owner>
  ├── images/shop/api                     1.4.0, <commit>, pr-<number>-<commit>
  ├── charts/shop/api                     2.1.0, 0.0.0-sha-<commit>, 0.0.0-pr-<number>-<commit>
  ├── wasm-components/acme/greeter        0.3.0
  ├── crossplane/provider-widgets/provider-widgets 1.2.3
  └── mirrors/docker-hub/library/postgres 16
  ```

## Links

- [Walkthrough: one service from pull request to production](./references/walkthrough.md)
- [Amazon ECR research](./references/aws.md)
- [Artifact Registry research](./references/gcp.md)
- [GitHub Container Registry research](./references/github.md)
- [Versions and tooling research](./references/versions.md)
- [Crossplane packages and Upbound mapping](./references/crossplane.md)
- [ADR#2078011537](../2078011537/README.md): Operational assets
- [OCI Distribution Specification](https://github.com/opencontainers/distribution-spec/blob/main/spec.md)
- [OCI pre-defined annotation keys](https://github.com/opencontainers/image-spec/blob/main/annotations.md)
- [Helm: Use OCI-based registries](https://helm.sh/docs/topics/registries/)
- [Amazon ECR repository creation templates](https://docs.aws.amazon.com/AmazonECR/latest/userguide/repository-creation-templates.html)
- [Amazon ECR image tag mutability](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-tag-mutability.html)
- [Artifact Registry repository and image names](https://cloud.google.com/artifact-registry/docs/docker/names)
- [Working with the GitHub Container Registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)
- [wasm-pkg-tools registry metadata](https://github.com/bytecodealliance/wasm-pkg-tools/blob/main/docs/registry-metadata.md)
- [Semantic Versioning 2.0.0](https://semver.org/)
- [Calendar Versioning](https://calver.org/)
- [OCI image index](https://github.com/opencontainers/image-spec/blob/main/image-index.md)
