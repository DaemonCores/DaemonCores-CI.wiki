# Handoff — configuration

- **Pipeline stages** (`.github/workflows/`): `full-pipeline.yml`
 detects affected stages from the caller; reusable callers keep their
 own triggers; product repositories only add thin caller files.
- **Deb wave**: bootc-debs-start prepares the environment; build-deb
 exports `CI_SCRIPTS` (the path to this repository's scripts —
 helpers and apply_overlays reachable from any product build);
 bootc-debs-end installs reprepro and publishes the signed apt
 repository with `--ignore=unknownfield` compatibility wrapping.
- **Build caches**: podman registry layer cache is on by default;
 no-cache only on cron runs or `force_no_cache`; a corrupt storage
 blob triggers a retry without `--cache-to`.
- **Boot tests**: image-test boots variants on native runners with a
 boot-fresh idle RAM gate: `RAM_IDLE_MAX_MB` (default 15 MiB, `0` off) —
 `MemTotal-MemAvailable` read over SSH right after `wait_boot`, the job
 fails over budget before the test manifest runs.

 grace period plus a single SSH attempt (60s boot / 60s reboot
 timeouts); OVMF_DIR is refreshed after install_deps.
- **Kernel build**: `kernel-pve.yml` is reusable by callers (`workflow_call`),
 emits x86_64 variants and an arm64 cross job; artefacts land as CI
 artifacts only.
- **Python tooling**: pytest suites under `tests/`; ruff and mypy
 configured in `pyproject.toml`; caches (`.ruff_cache`,
 `.pytest_cache`, `.mypy_cache`, `.venv`) stay out of git.
## 2026-11-11 — kernel base config ownership: from the engine to debian-bootc (owner order)
The kernel base config (now the FULL SERVER union) lives in `debian-bootc/workflows/bootc-debs-builder/kernel-src/config`; the lane reads it from the repo checkout. The engine `kernel-shared/` keeps only patch data and the cross-lane kconfig fragments (patches-shared.yml, gpu/flavours, pages) and exports them as CI_KERNEL_SHARED. Strictly no kernel package data in DaemonCores-CI. A pending owner question remains: whether the patches/*.yml + kconfig fragments should also move out of the engine under the same rule.
