# Caller guide

How a product repository plugs into the pipeline.

## Repository contract

```text
Containerfile*
workflows/
 env.yml
 bootc-debs-builder/packages.yml
 bootc-debs-builder/<package sources>
 tests.yml
docs -> ../<repo>.wiki (symlink; the wiki is the documentation)
```

Every runtime test in `workflows/tests.yml` must include a diagnostic command. The harness rejects incomplete test definitions so a failed boot test always provides actionable state.

## Minimal caller workflow

```yaml
name: Full Pipeline

on:
 push:
 branches: [main]
 workflow_dispatch:

permissions:
 actions: write
 contents: write
 packages: write
 pages: write
 id-token: write
 issues: write

jobs:
 run:
 uses: DaemonCores/DaemonCores-CI/.github/workflows/full-pipeline.yml@main
 secrets: inherit
```

Product repositories normally add scheduled builds, concurrency control, path filters, and manual stage-selection inputs (the `full-pipeline.yml` inputs are in [Workflows-Reference](Workflows-Reference#full-pipelineyml)).

The caller also needs GitHub Pages configured for Actions deployment and the permissions shown above. Cross-repository base rebuilds require a token accepted by the `trigger-pipeline` action.

## Credentials and repository settings

The pipeline uses the following Actions secrets when the corresponding stage or package requires them:

| Secret | Purpose |
|---|---|
| `PIPELINE_PAT` | The only secret a fork has to provide, a fine-grained personal access token limited to the product repositories, with repository permissions Secrets: read and write, and Actions: read and write. It writes the generated secrets (`prepare` job), dispatches the debian-bootc base rebuild and rotates the APT key. GHCR pushes and pulls use the job `github.token` (`packages: write`), no PAT involved. Without it nothing is generated and the pipeline degrades (keyless images, unsigned modules). |
| `APT_GPG_KEY` | Signs the generated APT repository. Auto-generated. |
| `SB_SIGNING_KEY`, `SB_SIGNING_CERT` | Self-signed Secure Boot key and certificate (base64) for the custom EFI bootloader. Auto-generated. |
| `COSIGN_PRIVATE_KEY`, `COSIGN_PASSWORD`, `COSIGN_PUBLIC_KEY` | The repository's own image signing key. Auto-generated. |
| `MODULE_SIGNING_KEY`, `MODULE_SIGNING_CERT` | Kernel module signing key. Auto-generated when module signing is enabled. |

### Generated secrets and the `prepare` job

Each repository owns its keys. The `prepare` job of `full-pipeline.yml` runs `scripts/ensure-secrets.sh`, which creates every missing secret group and never touches an existing one. Secrets created during a run are only visible to the next run, so when `prepare` created some it dispatches the caller workflow again (`gh workflow run`, needs `actions: write`) with the same plan and skips the rest of the current run. The loop ends by itself: the second run finds every secret.

The APT repository key is not committed anywhere. The `apt_key` job waits until the published `gpg.key` has the fingerprint of the `APT_GPG_KEY` secret, then passes its sha256 and the repository URL to the image build as `BOOTC_GPG_SHA256` and `BOOTC_APT_URL` build arguments.

The cosign public key is baked into the images at `/etc/pki/containers/` together with a `policy.json` that makes the host require the signature. Without a key the images are signed keyless and no policy is shipped. Regenerating a key invalidates it for hosts that already pinned the old one. The Secure Boot certificate is self-signed: firmware only trusts it once the user has enrolled it (MOK or db).

## Interface policy

The callers reference this repository at `@main`. Treat workflow input names, manifest structure, artifact names, and tag formats as shared interfaces: coordinate incompatible changes with every caller in the same change set.
