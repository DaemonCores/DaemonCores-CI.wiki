# Actions reference

Composite actions of the repository root, used as `uses: DaemonCores/DaemonCores-CI/<action>@main`. Generated from each `action.yml`.

## bootc-debs-end

Publish bootc debs to GitHub Pages as an APT repo (checkout, download-artifact, create-apt-repo, deploy-pages with retries)

**Inputs**

| Name | Required | Default | Description |
|---|---|---|---|
| `repo_name` | True | — | Name of the APT repository published on GitHub Pages |
| `apt_gpg_key` | True | — | GPG private key used to sign the APT repository (passed by caller from secrets.APT_GPG_KEY) |
| `skip_pages` | False | false | Set to true to skip the GitHub Pages upload and deploy steps (used when another job handles deployment). |

**Outputs**

| Name | Description |
|---|---|
| `any_rebuilt` | true if at least one package was rebuilt (not cache-reused). |

## bootc-debs-start

Checkout and prepare the workspace for building bootc debs. The build toolchain is baked into the per-repo :buildenv image the build jobs run in (see the build-env workflow), so nothing is installed here.

No inputs or outputs.

## build-deb

Build one bootc .deb, skipping the build when neither its overlay sources, its upstream version, its env (version) nor its build script changed since the last published run (the previous .deb is downloaded from the APT repo on Pages instead). Writes /debs/.meta/<package>.json for the publish step.

**Inputs**

| Name | Required | Default | Description |
|---|---|---|---|
| `package` | True | — | Logical package name (metadata key and default deb glob). |
| `build` | True | — | Shell script that produces the .deb(s) into /debs. |
| `sources` | False | — | Space/newline-separated files or dirs whose contents are hashed. |
| `upstream` | False | — | apt package name to resolve for repacks; empty for custom packages. |
| `env` | False | — | KEY=VALUE lines exported for the build (e.g. FANCTL_VER, GH_TOKEN). Non- secret keys also feed the content hash; secret-looking keys are excluded. |
| `extra-env` | False | — | Additional KEY=VALUE lines merged into the build env BEFORE hashing. Use for CI-injected build-affecting flags (e.g. MODULE_SIGNING_ACTIVE=yes) that do not live in the manifest. Unlike secret-env, these lines ARE included in the content hash, so toggling them invalidates the cache. |
| `deb-glob` | False | — | Glob (relative to /debs, without .deb) matching this package output. Defaults to <package>_*. |
| `pages-url` | False | — | APT repo base URL. Derived from the repository if empty. |
| `skip` | False | false | 'true' when there is nothing to build (no eligible upstream release yet): the last-good published deb is kept, without a failure. A package with no published deb to keep still fails. |
| `arch` | False | amd64 | Target architecture for the build (e.g. amd64, arm64). |

**Outputs**

| Name | Description |
|---|---|
| `skipped` | true when the cached deb was reused, false when it was built. |
| `hash` | Computed content hash for this package. |
| `build_failed` | true when the build failed and the last-good published deb was kept instead (the pipeline continues; an issue should be opened). |

## image-test

Install the freshly built bootc image onto a virtual disk, boot it under QEMU/KVM (UEFI), and run the repo's workflows/tests.yml over SSH. Fails (blocking the push) if any test fails. Runs on an ubuntu-latest runner (KVM available), not in a container.

**Inputs**

| Name | Required | Default | Description |
|---|---|---|---|
| `image` | True | — | Local image ref to test (already built in podman storage). |
| `tests` | False | workflows/tests.yml | Path to the tests manifest in the caller repo. |
| `memory` | False | 4096 | VM memory in MiB. |
| `vcpus` | False | 2 | VM vCPUs. |
| `arch` | False | amd64 | Target architecture: amd64 or arm64. Selects the QEMU binary, UEFI firmware, and filters arch-specific tests. |
| `ram-idle-max-mb` | False | 15 | Idle RAM budget in MiB for the boot-fresh gate: the image boot fails when MemTotal-MemAvailable exceeds it at idle. 0 disables the gate. |

## manifest-expand

Expand the `variants:` templates in a bootc-debs-builder packages.yml into one plain package entry per variant, and optionally drop the other arch's packages. Called by every manifest-driven workflow so the expansion lives in exactly one place.

**Inputs**

| Name | Required | Default | Description |
|---|---|---|---|
| `manifest` | False | workflows/bootc-debs-builder/packages.yml | Path to the packages.yml manifest in the caller workspace. |
| `out` | False | /tmp/packages-resolved.yml | Where to write the resolved manifest. |
| `arch` | False | — | Target architecture. When set, packages whose when.arch differs are dropped in the same pass. Empty keeps every arch. |
| `unsigned-kernel` | False | — | `no` drops the packages marked `when: {unsigned-kernel: true}` (the -nosign kernel twins built only by the both signing mode). Empty or `yes` keeps them. |
| `gpu-driver` | False | — | `no` drops the packages marked `when: {gpu-driver: true}` (the opt-in GPU userspace entries, e.g. the proprietary NVIDIA libraries). Empty keeps them. |

**Outputs**

| Name | Description |
|---|---|
| `manifest` | Path to the resolved manifest. |
| `packages` | JSON array of the resolved package names. |

## sign-image

Installs cosign and signs the given image references with the repository's own key (COSIGN_PRIVATE_KEY, see ensure-secrets.sh). Falls back to keyless GitHub OIDC signing when the repository has no key yet. The calling job needs `id-token: write` for the keyless fallback.

**Inputs**

| Name | Required | Default | Description |
|---|---|---|---|
| `refs` | True | — | Newline-separated image references pinned by digest (registry/name@sha256:...). |
| `private-key` | False | — | secrets.COSIGN_PRIVATE_KEY (empty: keyless). |
| `password` | False | — | secrets.COSIGN_PASSWORD. |

## trigger-pipeline

Dispatch another repository's workflow via workflow_dispatch and block until that run completes, failing this step if the triggered run fails. Used to rebuild an upstream base image before a downstream build starts.

**Inputs**

| Name | Required | Default | Description |
|---|---|---|---|
| `repo` | True | — | Target repository as owner/repo (e.g. DaemonCores/debian-bootc). |
| `workflow` | False | pipeline.yml | Workflow file to dispatch in the target repo. |
| `ref` | False | main | Git ref (branch/tag) to run the target workflow on. |
| `token` | True | — | Token with Actions read+write on the target repo (classic PAT with "repo" + "workflow" scope, or a fine-grained token granting Actions: read and write). The default GITHUB_TOKEN cannot dispatch cross-repo. |
| `poll_interval` | False | 20 | Seconds between run-status polls while waiting. |

## upstream-track

Resolve the latest upstream release of the entries a package lists under `track:` in the manifest (version plus the SHA-256 of its release assets) and merge them into the package env, so a package follows its upstream without a version or checksum committed in the repository. An entry that cannot be resolved stays unset and the build fails, which keeps the last-good published deb.

**Inputs**

| Name | Required | Default | Description |
|---|---|---|---|
| `package` | True | — | Package name as it appears in the manifest. |
| `manifest` | False | workflows/bootc-debs-builder/packages.yml | Path to the (expanded) package manifest. |
| `env` | False | — | The package env as KEY=VALUE lines (from the manifest). |
| `source-manifest` | False | — | The manifest `manifest` was expanded from; `require-patches` is relative to its directory. Defaults to `manifest`. |
| `strict` | False | false | true to fail the step when an entry cannot be resolved. |
| `token` | False | — | Token for the GitHub API (rate limit only). |

**Outputs**

| Name | Description |
|---|---|
| `env` | The package env with the tracked variables merged in. |
| `skip` | 'true' when a kernel entry has no eligible release yet (upstream patches or checksums not published); there is nothing to build. |
