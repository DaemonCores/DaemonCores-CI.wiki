# Workflows reference

Reusable workflows of `.github/workflows/`, called with `uses: DaemonCores/DaemonCores-CI/.github/workflows/<file>@main`. Generated from the YAML files: inputs, secrets and outputs below are the `workflow_call` interface.

## bootc-build.yml

Name: **Container Image CI**

**Inputs**

| Name | Type | Required | Default | Description |
|---|---|---|---|---|
| `force_no_cache` | boolean | False | False | Force a --no-cache image rebuild (e.g. a .deb changed). |
| `bootc_gpg_sha256` | string | False | — | SHA-256 of the published APT public key, derived by the pipeline from the APT_GPG_KEY secret. Empty keeps the Containerfile default. |
| `apt_url` | string | False | — | Base URL of the published APT repository (empty keeps the Containerfile default). |
| `nosign_images` | boolean | False | False | Also build the unsigned-kernel twin (tag `<tag>-nosign`) of every Containerfile carrying `LABEL org.daemoncores.unsigned-kernel-image`. Used by the both signing mode; the twin installs the -nosign kernel from the same APT suite as the primary image. The twin is built in the same job as its primary image, on the same layers: only the kernel layer and the ones after it are rebuilt. Without this input the twin is neither built nor pushed. |
| `gpu_driver_images` | string | False | false | Also build the `-ia` twin (tag `<tag>-ia`) of every Containerfile carrying `LABEL org.daemoncores.gpu-ia-image`: the same image plus the NVIDIA compute layer (the linux-modules-nvidia plan deb + GPU_IA_PKGS, EULA accepted at install time). Without this input the twin is neither built nor pushed; a push never sets it. String input: '' on a plain push must stay tolerated (the caller forwards a possibly empty value). |

## bootc-debs-builder.yml

Name: **Build & Publish Bootc .deb**

**Inputs**

| Name | Type | Required | Default | Description |
|---|---|---|---|---|
| `arch` | string | False | amd64 | Target architecture (amd64 or arm64). Forwarded to build-one-deb and to the yq binary download. |
| `signing_active` | string | False | no | yes to sign .ko files; empty/no to skip. Forwarded to build-one-deb. |
| `unsigned_kernel` | string | False | no | yes to also build the -nosign kernel twins (both signing mode); anything else drops them from the plan. |
| `gpu_driver` | string | False | no | yes to also build the packages marked when.gpu-driver (opt-in GPU entries, e.g. the proprietary NVIDIA libs; private build); anything else drops them. |
| `deploy_pages` | boolean | False | True | true to upload and deploy the APT repo to GitHub Pages. Set false when a separate debs_publish job handles deployment (prevents duplicate github-pages artifacts when amd64 and arm64 both run publish in the same workflow run). |

**Outputs**

| Name | Description |
|---|---|
| `any_rebuilt` | true if at least one package was rebuilt (not cache-reused). |

## build-env.yml

Name: **Build the deb-builder env image**

**Inputs**

| Name | Type | Required | Default | Description |
|---|---|---|---|---|
| `manifest` | string | False | workflows/env.yml | Path to the build-env recipe in the caller repo. |

## build-one-deb.yml

Name: **Build one bootc .deb**

**Inputs**

| Name | Type | Required | Default | Description |
|---|---|---|---|---|
| `package` | string | True | — | Package name as it appears in the manifest. |
| `manifest` | string | False | workflows/bootc-debs-builder/packages.yml | Path to the package manifest in the caller repo. |
| `container_image` | string | True | — | Pre-baked build-env image the job runs in (ghcr :buildenv tag). |
| `arch` | string | False | amd64 | Target architecture (amd64 or arm64). Selects the yq binary variant and is forwarded to build-deb for deb naming. |
| `signing_active` | string | False | no | yes to sign .ko files with MODULE_SIGNING_KEY/CERT secrets; empty/no to skip. |

## full-pipeline.yml

Name: **Full Pipeline (reusable)**

**Inputs**

| Name | Type | Required | Default | Description |
|---|---|---|---|---|
| `enable_base` | boolean | False | False | Product builds on debian-bootc and may rebuild it (DaemonCores-VE: true). |
| `update_base` | string | False | false | — |
| `rebuild_env` | string | False | false | — |
| `run_debs` | string | False | true | — |
| `run_image` | string | False | true | — |
| `run_iso` | string | False | true | — |
| `gpu_driver` | string | False | false | — |
| `gpu_driver_images` | string | False | false | — |
| `run_img_rpi` | string | False | false | Build Raspberry Pi .img (arm64 only) |
| `run_img_gallium` | string | False | false | Build Linux Gallium .img (arm64 only) |
| `sign_modules` | string | False | — | Override signing mode: nosign \| sign \| both \| "" (use config.yml default). |
| `pipeline_workflow` | string | False | — | Caller workflow file to start again once the signing secrets were generated. Empty: the calling workflow itself. |

## img-builder.yml

Name: **img-builder**

**Inputs**

| Name | Type | Required | Default | Description |
|---|---|---|---|---|
| `target` | string | True | — | Image target: rpi (Raspberry Pi, arm64) or gallium (Linux Gallium, amd64\|arm64). |
| `arch` | string | True | — | Container image architecture to pull (amd64 \| arm64). |
| `product_name` | string | False | — | Product display name (for .img filename branding). |

## iso-builder.yml

Name: **iso**

**Inputs**

| Name | Type | Required | Default | Description |
|---|---|---|---|---|
| `product_name` | string | False | — | — |

## lint.yml

Name: **Lint**

**Inputs**

| Name | Type | Required | Default | Description |
|---|---|---|---|---|
| `make-targets` | string | False | admission check docs-check | Space-separated make targets to run, in order |
| `python-version` | string | False | 3.12 | Python version for the admission toolchain |
| `hadolint-version` | string | False | v2.15.1 | hadolint release tag |
| `hadolint-sha256` | string | False | c7187db94eeeeca956519a6af171adc31453941a1e777961f6e680f697c8c507 | SHA-256 of the hadolint-linux-x86_64 asset for that tag |

## release.yml

Name: **Release**

**Inputs**

| Name | Type | Required | Default | Description |
|---|---|---|---|---|
| `channel` | string | False | edge | edge or stable |
| `prefix` | string | False | v | Tag prefix |

## rotate-apt-key.yml

Name: **Rotate APT signing key**

**Inputs**

| Name | Type | Required | Default | Description |
|---|---|---|---|---|
| `pipeline-workflow` | string | False | pipeline.yml | Caller workflow file that runs the full pipeline |
| `branch` | string | False | main | Branch to rotate on |

**Secrets**

| Name | Required | Description |
|---|---|---|
| `PIPELINE_PAT` | True | — |

## upstream-check.yml

Name: **Check upstream releases**

**Inputs**

| Name | Type | Required | Default | Description |
|---|---|---|---|---|
| `manifest` | string | False | workflows/bootc-debs-builder/packages.yml | Path to the package manifest in the caller repo |
| `arch` | string | False | amd64 | Architecture whose published debs are compared |
