# Handoff — dev flow

## Repository shape

- The local wiki lives as a sibling clone (`../DaemonCores-CI.wiki`)
 exposed through the `docs/DaemonCores-CI.wiki` symlink (the
 compressed-llm docs model, no dependency on the reference).
- Hooks: the global `core.hooksPath` delegator runs repository hooks;
 a repository-level `commit-msg` guard refuses AI attribution lines in
 the message. The doc-sync pair installed this evening:
 - `post-commit` marks `docs-sync-pending` when source paths changed
 without a docs/wiki touch;
 - `pre-push` refuses a main push while the marker exists, while the
 wiki is dirty, or when the pushed commit is fresher than the last
 dated entry of the wiki `Handoff-Changes.md`.
- The wiki clone carries a `pre-commit` (commit on main only) and a
 `.gitattributes` with `merge=union` on the pages two lanes prepend to.

## Commit rules

- Zero AI attribution in any commit (message, author, body); the "why"
 of a fix goes into the body.
- British spelling in prose and documentation.
- Handoff pages updated in the same commit as the change: state →
 Current-State, scripts → Features/File-Map, traps → Known-Issues,
 everything → Changes (dated entry).

## Validation gates

- Shell: `bash -n` and shellcheck on scripts; strict (`set -euo
 pipefail`) inside the build shell where helpers are sourced.
- Python: pytest under `tests/`; ruff/mypy configured in
 `pyproject.toml`; caches (.ruff_cache, .mypy_cache, .pytest_cache)
 stay ignored.
- Overlay semantics: dry-run ALL before applying, drift exits 3 with a
 summary annotation.

## Standard kernel helper (2026-10-29)

- `scripts/kernel_helpers.sh` (sourced by `deb_helpers.sh` — kernel
 functions reach every build shell implicitly, like the `deb_*` family)
 covers the TWO kernel modes with parameterised primitives, data-driven:
 - `kernel_fetch_source` (kernel.org tarball, debian-bootc mode),
 `kernel_pve_prepare` (PVE packaging git mirror tree + config deltas,
 VE mode), `kernel_apply_patches` (canonical patches schema from a
 patches.yml FILE or the native `PATCHES_JSON` entry export; sha256
 patch-guard when the manifest carries a lock, all-or-nothing dry-run
 otherwise), `kernel_merge_config`, `kernel_flavour_kcflags`,
 `kernel_build_debs`.
- The patches remain DECLARATIVE (never bashified): a patches.yml file per
 repo (debian-bootc) or a native `patches:` key in the entry
 (DaemonCores-VE kernel-pve), same schema; build-deb exports the native
 set as compact JSON in `PATCHES_JSON`, hashed in the content hash.
- Consumers: VE `kernel-pve` class entry (x64v1/v2/v3 + disabled arm64 via
 the `kernel-arm` manifest-expand flag), debian-bootc `linux-image` +
 `linux-modules-arm-device` (their lib/kernel-source.sh and
 lib/kernel-patches.sh are retired into the helper; kernel-signing.sh and
 kernel-prepare.sh stay repo-local).
- `HELPERS_VER` bumped to 3 in every consuming entry of both manifests.
- Bump `HELPERS_VER` whenever kernel_helpers.sh changes (like deb_helpers).
- `HELPERS_VER` has NO standalone marker/version file in `scripts/`: the
 field in each consuming `packages.yml` entry IS the marker itself
 (hashed per entry by the manifest). Document it rather than adding an
 offsetting `scripts/HELPERS_VER` file — the bump is signalled by
 editing the manifests directly.
- Contract tests: `tests/test_kernel_helpers.py` (file/JSON source
 equivalence, {seriesdir} resolution, flavour flags).
- **Per-demand report.** Decisions go to Handoff-Decisions.
