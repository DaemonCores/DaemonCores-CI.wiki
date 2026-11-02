# Handoff — features

## Reusable workflows (`.github/workflows/`)

- `full-pipeline.yml` — change planning + end-to-end orchestration.
- `bootc-build.yml` — OCI image build (podman registry layer cache;
 no-cache only on cron or force_no_cache; corrupt-blob retry without
 `--cache-to`).
- `bootc-debs-builder.yml` + `bootc-debs-start` / `bootc-debs-end` — deb
 packaging wave: dependency-ordered builds, signed APT repository at
 the end (reprepro with `--ignore=unknownfield`).
- `build-deb` — the shared deb builder script: runs the product
 `BUILD` block in a strict shell with the deb helpers implied.
- `build-env.yml`, `img-builder.yml`, `iso-builder.yml`,
 `sign-image`, `release.yml`, `lint.yml`, `rotate-apt-key.yml`,
 `upstream-check.yml`, `next-version`, `trigger-pipeline`,
 `upstream-track`, `image-test` — the rest of the pipeline stages.
- `kernel-pve.yml` — reusable PVE kernel + XanMod build (x86 + arm64
 jobs; debs as artifacts only, never auto-installed).
- `patch-guard-refresh.yml` — regeneration of the overlay sha256 locks.
- `docs-wiki-sync.yml` — wiki/doc synchronisation of the pipeline.

## Scripts (`scripts/`)

- `deb_helpers.sh` — the single-copy helper library for the house deb
 model (overlay, patch, overlay-tree classes), imported implicitly by
 the builder.
- `apply_overlays.sh` — generic overlay + patch loop: recursive find of
 mirrored `.patch` paths, dry-run ALL before applying, drift exit 3,
 `.patch`/lock files stripped from the output tree.
- `gateway-reconcile.sh` — renders a traefik file-provider `dynamic.yml`
 from the gateway bloc embedded in the guest NOTES (`pvesh`, read-only,
 atomic, idempotent); delivered dormant on the test host, activation gated
 behind the thaw. Format B arbitrated 2026-10-30: a yaml fenced
 `routers:` mapping inside the `<!--gateway ... gateway-->` markers
 (PyYAML required); flat variant A refused loudly. Format + trade-offs:
 VE wiki compose-variant-a-plan.md ("Gateway via CT NOTES").

## Python tooling (`tests/`)

- `test_apply_overlays.py` — 4 passing tests pinning the overlay
 semantics.
- `test_gateway_reconcile.py` — 7 passing tests pinning the gateway
 NOTES-bloc semantics (rendering, idempotence, skip-with-warning,
 variant-A refusal, unparsable-YAML refusal).
- pytest + ruff + mypy configured in `pyproject.toml`.