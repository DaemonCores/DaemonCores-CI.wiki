# Pipeline

`full-pipeline.yml` is the reusable workflow that builds a DaemonCores bootc operating-system image end to end. Product repositories keep their Containerfiles, package manifests, tests and release triggers; the pipeline implementation lives here.

## Stages

1. determine which stages are affected by the caller's changes (`prepare` / `changes` jobs);
2. optionally rebuild an upstream base repository;
3. build per-architecture package-builder images (`build-env.yml`);
4. build Debian packages in dependency waves and publish a signed APT repository (`bootc-debs-builder.yml`, `build-one-deb.yml`);
5. discover root-level `Containerfile*` variants;
6. build and boot-test image variants on native amd64 and arm64 runners (`bootc-build.yml`);
7. publish per-architecture images and multi-architecture manifests to GHCR;
8. build online and offline installer ISOs (`iso-builder.yml`);
9. optionally build Raspberry Pi or Linux Gallium disk images (`img-builder.yml`).

The reusable workflows and their interfaces are listed in [Workflows-Reference](Workflows-Reference), the composite actions in [Actions-Reference](Actions-Reference).

## Which workflow does what

| Workflow | Responsibility |
|---|---|
| `full-pipeline.yml` | Change planning and end-to-end orchestration. |
| `build-env.yml` | Builds the caller's manifest-defined package build environment for amd64 and arm64. |
| `bootc-debs-builder.yml` | Reads `packages.yml`, computes dependency waves, and publishes the resulting APT repository. |
| `build-one-deb.yml` | Builds or reuses one content-addressed Debian package. |
| `bootc-build.yml` | Discovers image variants, builds them natively, runs QEMU tests, scans images with Trivy (report only), signs images, and publishes manifest lists. |
| `iso-builder.yml` | Produces online and offline installer ISOs from a Fedora Anaconda environment. |
| `img-builder.yml` | Produces opt-in raw disk images for supported targets. |
| `docs-wiki-sync.yml` | Copies `docs/*.md` into a repository wiki (obsolete for DaemonCores repos whose `docs/` is a wiki symlink). |
| `upstream-check.yml` | Fails when a package tracking an upstream release does not ship that release in the published APT repository. |
| `release.yml` | Publishes a GitHub release from Conventional Commits (see [Release channels](#release-channels)). |
| `lint.yml` | Provisions the lint toolchain (checksum-pinned hadolint) and runs the caller's `make admission check docs-check`. |
| `rotate-apt-key.yml` | Rotates the APT signing key (`APT_GPG_KEY`) from CI and restarts the caller's pipeline, which republishes the repository. Needs `PIPELINE_PAT`. |

## Image variants

Each root-level `Containerfile*` becomes an image variant. `Containerfile` maps to the `latest` family; `Containerfile.nvidia` maps to the `nvidia` family. Each tag has one image per architecture (`<tag>_<arch>`) and a multi-arch manifest list `<tag>`.

- A Containerfile carrying the `org.daemoncores.unsigned-kernel-image` label also gets a `<tag>-nosign` twin when the `both` signing mode is active: the same image on the unsigned kernel package, for amd64 and the plain-tag arm64 kernel only.
- `Containerfile.base` is not an image variant: it is the shared base every other Containerfile builds on (`BASE_IMAGE`, default `localhost/debian-bootc-base`). Each build job builds it once, then the image, then its twin on the same layers, and pushes only the images the run asked for; the base is never pushed.

## Package waves

Package dependencies declared in `packages.yml` are converted into build waves. Independent packages build in parallel; a package is scheduled after every declared dependency. Each package is content-addressed: when neither its sources, its upstream version, its env nor its build script changed, the last published deb is reused instead of rebuilt (action `build-deb`).

## Rolling upstream releases

A package that builds an upstream project can follow its latest GitHub release instead of pinning a version and checksum in the repository:

```yaml
- name: bootc
 track:
 BOOTC_VER: # env variable that receives the tag
 repo: bootc-dev/bootc
 strip-v: false # true drops the projecting "v"
 digests: # env variable -> release asset name
 BOOTC_VENDOR_SHA256: "bootc-{version}-vendor.tar.zstd"
```

`build-one-deb.yml` resolves `track:` before the build; the resolved values feed the content hash, so a new release rebuilds the package. The asset checksums come from the release API, so downloads stay verified. When the new release does not build, `build-deb` keeps the last-good published deb, opens a broken-build issue and retries on the next run: a bad upstream release never reaches the image. A tracked kernel with no eligible release yet (its patches or its tarball checksum are not published upstream, or only older releases qualify) is not a failure: `upstream-track` reports `skip=true` and `build-deb` keeps the last-good published deb with a green job. `upstream-check.yml` reports, from a scheduled caller, the packages stuck on an older release.

## Release channels

`release.yml` derives the version from Conventional Commits since the last stable tag (`vX.Y.Z`): a breaking change (`type!:` or a `BREAKING CHANGE:` footer) bumps the major, `feat` the minor, `fix`, `perf` and `revert` the patch. Other types (`docs`, `chore`, `ci`, `refactor`, ...) release nothing.

- `edge` tags every releasable commit as a pre-release (`vX.Y.Z-edge.N`, `N` being the commit count since the last stable tag).
- `stable` refuses any trigger other than `workflow_dispatch`: promoting to stable stays a manual decision.

The caller owns the triggers, for example `on: push` on `main` for `edge` and `workflow_dispatch` for `stable`.
