# Handoff — file map

- `.github/workflows/` — reusable workflows
 (`full-pipeline.yml`, `bootc-build.yml`, `bootc-debs-builder.yml`,
 `build-deb.yml`, `build-env.yml`, `img-builder.yml`,
 `iso-builder.yml`, `kernel-pve.yml`, `lint.yml`,
 `patch-guard-refresh.yml`, `release.yml`, `rotate-apt-key.yml`,
 `upstream-check.yml`, `docs-wiki-sync.yml`).
- `bootc-debs-start/`, `bootc-debs-end/` — the deb wave bookends (apt
 repository preparation and reprepro publish).
- `manifest-expand/` — the variant expander: also carries the
 `when.gpu-driver` filter (`GPU_DRIVER`), mirroring `UNSIGNED_KERNEL`.
- `build-deb/` — the shared deb builder (sources deb_helpers, exports
 CI_SCRIPTS, runs the product build block).
- `manifest-expand/` — variant resolution of house manifests.
- `next-version/` — version bump helper.
- `trigger-pipeline/`, `upstream-track/` — pipeline triggering and
 upstream watch (require-patches resolution).
- `image-test/`, `sign-image/`, `kickstart/` — boot test harness, image
 signing, ISO kickstart assets.
- `scripts/deb_helpers.sh`, `scripts/apply_overlays.sh` — the shared
 helper library consumed by product repositories.
- `tests/` — pytest suites pinning helper/script semantics.
- `docs/` — contains the `DaemonCores-CI.wiki` symlink to the sibling
 handoff wiki clone.
- `Makefile`, `pyproject.toml` — lint/test entrypoints.

## Sister repositories

- `DaemonCores-VE` — the main consumer of the deb helpers and the
 apply_overlays loop.
- `debian-bootc` — the base image pipeline these flows also serve.
- The migration state file lives at
 `~/.hermes/plans/lxc-migration-state.md` (master, ordered lanes).