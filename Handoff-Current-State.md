# Handoff — current state

## Update 2026-11-03 14:00 — the engine owns the shared kernel set

Owner arbitration 2026-11-03 12:55: the canonical shared kernel build data
(patch parity) lives HERE — `build-deb/kernel-shared/` (patches-shared.yml +
7 kconfig fragments incl. the GPU sets). `build-deb/build-deb.sh` exports it
as `CI_KERNEL_SHARED` next to `CI_SCRIPTS`; `content-hash.sh` appends a
`shared_data_hash` term only for builds referencing it (published cache
formula byte-identical elsewhere). Commit `128d4d0`. Consumers: debian-bootc
`35f4d6d`, DaemonCores-VE `654c8fb` — both carry no copy and no cross-repo
dist fetch; the former debian-bootc data (7733e6f pins) is retired.
Gates: CI make test 262 passed; debian-bootc 139 passed + docs-check;
VE yamllint/check green; both kernel build blocks `bash -n` green.

## Update 2026-11-01 04:30 (supersedes the blocks below where they differ)

- Run in progress: debian-bootc Full Pipeline 41267411283 on `bc33fd0` (image builds still running). Failed jobs of that run, causes read from the logs: `linux-modules-nvidia` (modpost unresolved DRM symbols: the vmlinux-only Module.symvers hides the exports of drm modules; fix = full Module.symvers, edited in the working tree of debian-bootc `packages.yml`, NOT yet committed), `linux-modules-rpi4/rpi5` (patch `rocknix-btrtl-rtl8733bu` refused at fuzz 0, hunk offset 186 lines; fix = per-patch `fuzz: 2` in `kernel/patches.yml` plus `kernel_patch_fuzz` in `kernel_helpers.sh`, edited, NOT yet committed, tests pass 123 + 9), `gpu-userspace-gaming-x64v3` (GitHub HTTP 502, transient).
- Uncommitted work: DaemonCores-CI `scripts/kernel_helpers.sh` (kernel_patch_fuzz); debian-bootc `packages.yml`, `kernel/patches.yml`, `tests/unit/test_kernel_patches.py`, `tests/unit/test_locale_keyboard.py` (committed `8045ef1`, unpushed); wiki citations shifted. Push only after run 41267411283 ends (a push cancels it).
- Open items unchanged: drift warning, dc-gpu-apply cause unproven, arm64 ram gate (508 vs 15 MiB), wiki pushes pending, NVIDIA user-space from NVIDIA's repository unproven in a run.

## Update 2026-11-01 (supersedes the blocks below where they differ)

Decisions: [Handoff-Decisions.md](Handoff-Decisions.md).

- Active goal (Stop hook): all CI optimisations written in one md and produced, full pipeline under 45 min, functional conditional rebuild under 15 min, night-time CI debugging. NOT met: no green run under 15 min yet, several levers not yet produced. Optimisation list: DaemonCores-CI `OPTIMIZATION.md` (`e8f0830`); debug log: `DEBUG.md` Ticks 11-13. A recurring re-arm cycle re-fires the autonomous Secure Boot task; each tick: read DEBUG.md, advance one proven step.
- Secure Boot (Tick 13): enforced and green on the amd64 image-test (run 41249914654, `ia2.log` lines 3132-3133 `set variable SecureBootEnable: True`). Nothing left to debug there.
- Open failure: `dc-gpu-apply.service` fails on the image with `ldconfig: Renaming of /etc/ld.so.cache~ to /etc/ld.so.cache failed: No such file or directory` (`src/basepostinstall/usr/lib/systemd/system/dc-gpu-apply.service`, `dc-gpu` `run_ldconfig`). Cause NOT proven (two concurrent ldconfig reproduce the message locally; nothing shows two on the image). A diagnostic was added to the `no failed systemd units` test in `debian-bootc/workflows/tests.yml` and pushed.
- nvidia `linux-modules-nvidia` amd64: cause 1 proven locally (`make olddefconfig` + `modules_prepare`, fix `dbd3dfe`), cause 2 proven by `conftest.sh:6104` (Module.symvers with vmlinux exports, fix `660399e`). Not yet validated by a full run.
- RUN IN PROGRESS: Full Pipeline run 41250424265 on debian-bootc (dispatched after `660399e` + diag). To read: `linux-modules-nvidia` result, nvidia image, ldconfig diag lines, arm64 (RAM idle 501/510 MiB above the 15 MiB gate = another party's work), `nvidia-persistenced` without candidate (unexplained).
- Patch guard : `patches.lock.json` + `patch-guard-refresh.yml` (fix `4be7dbf`, lock `b471d05`); the bot PR is refused by a repository setting; branch `ci/kernel-patch-references` still exists (delete only after confirmation). linux-image and device modules already run with `PATCH_GUARD_UPDATE: "1"` (`packages.yml:141`, `:419`); only the nvidia entry applied the lock strictly. NOT implemented: remove lock + refresh, `patch --fuzz=0` in `kernel_apply_patches` (`kernel_helpers.sh:229-231`), embedded hashes compared with the previous deb as a drift warning; overlay `*-src` / pve-cluster-src locks are a separate mechanism and stay. Planned after the current run (it invalidates caches).
- Kernel PVE lib REMOVED : `DaemonCores-VE kernel-pve/lib/`, both `kernel-pve.yml` workflows deleted; the statements below about the sanctioned `lib/` port and `kernel-pve.yml` are obsolete. VE commit `d9c9a95` pushed.
- Local wiki commits NOT PUSHED (owner agreement awaited): CI wiki 6 commits, VE wiki 3, debian-bootc wiki citation shifts. Push targets: CI and debian-bootc wikis `main` and `main:master`; VE wiki `main` only. Push order: DaemonCores-CI, debian-bootc, wikis.
- Remaining levers to produce: `chain:`, functional conditional rebuild, L1 (remove `-nosign`, risks via AskUserQuestion), L12, L5, L6, L8, calibrated boot timeout (`DEBUG.md:565`), xz/zstd, build-once `arch: all`, partial publication, MOK, YAML tests `arch:`, bootloaders; then prove a run under 15 min.
- Constraints in force: no new pkexec/root (owner went to bed); nothing offensive in any git repository; no server-specific hosts/IPs in project docs; never touch another party's uncommitted files (`bootc-build.yml`, `tests/test_image_ci.py`, `tests/test_unsigned_kernel.py`); no AI attribution in commits; never change kernel_signing.sh or the sig_enforce assertions of `tests.yml`.

## Update 2026-10-31 (supersedes the dated block below where they differ)

- Pipeline repo state: DaemonCores-CI `main` at the latest pushed commit, debian-bootc `main` at `3f16398` (conditional rebuild `80ebca9`, installer language/keyboard `3998654`). decisions in [Handoff-Decisions](Handoff-Decisions); CI optimisation levers in `DaemonCores-CI/OPTIMIZATION.md`; debugging log in `DaemonCores-CI/DEBUG.md`.
- Latest full run 41238278585 (MEASURED): conditional rebuild works (wave 0 about 90 s); amd64 `no failed systemd units` passes; failures: `linux-modules-nvidia` wave1 (patch drift), `iso` image (published `bootc-installer` deb has a corrupt `data.tar.gz`), `nvidia` image (missing `linux-modules-nvidia`), arm64 RAM idle gate (another party's work).
- Uncommitted work of another party that must not be touched: `bootc-build.yml` `ram-idle-max-mb`, the `ram_gate` block of `image-test/image-test.sh`, `tests/test_image_ci.py`, `tests/test_unsigned_kernel.py`.

## Where the project stands (2026-10-30)

- The shared packaging layer is in place and consumed by
 DaemonCores-VE: `scripts/deb_helpers.sh` (house deb model: overlay,
 patch, overlay-tree classes) and `scripts/apply_overlays.sh` (mirror
 tree, dry-run ALL before applying, drift exit 3 + summary).
- `build-deb.sh` sources the deb helpers **implicitly** in the build
 shell itself (strict mode inherited); build blocks in product
 manifests stay pure calls and data. Any helper shape change is
 signalled to consumers by bumping `HELPERS_VER` across their entries.
- `apply_overlays.sh` treats each `.patch` as living **at the mirrored
 path** of the file it patches, recursively found, and removes the
 `.patch`/lock files it copied into the build tree before producing
 the deb (`5a2d300`), re-validated on fresh `dpkg-deb -R` trees of
 pve-manager 9.2.9, qemu-server 9.2.9, libpve-storage-perl 9.1.9,
 libtemplate-perl 2.27-1+b8 with `patch_guard.py` rc=0 and pytest 4/4.
- The reusable **`kernel-pve.yml`** workflow is committed (`ca995e0`):
 a job per architecture (x86_64 v1/v2/v3 transverse variants + arm64
 cross) building PVE kernel 7.0 + XanMod debs — debs land as ARTIFACTS
 ONLY, never auto-installed. Verified beforehand: the Debian bootc
 kernel pipeline is not the CI blocker. GO-gated for the first run.
- Stages repaired this season and now green on their contracts:
 `bootc-debs-end` (reprepro installed before apt-repo-action, wrapped
 with `--ignore=unknownfield` for the Limit field),
 `install-fs` (fstab written and var subvol populated — /var and /etc
 no longer read-only at boot), bootc-build (registry layer cache,
 retry without `--cache-to` on corrupt blobs), image-test (OVMF
 handling, grace-period + single SSH attempt, 60s timeouts).

## Open TODO

- manifest-expand does not substitute `{variant}` inside the `deb-glob`
 template — owed when DEB_GLOB drives artefact listing/waiting.
- `deb_helpers.sh` re-verifies the rewritten `Version:` and the
 `EXTRA_EXEC` exec bits; `deb_overlay_apply` passes
 `--remove-empty-files` to `patch` (deletion patches remove the file
 for real, no 0-byte residue) — HELPERS_VER bumped to 2 in every
 consuming manifest (DaemonCores-VE + debian-bootc).
- Content-hash coverage of `build-deb` does not span `apply_overlays.sh`
 — a helper change needs a manual `HELPERS_VER` bump for now.
- Kernel lane K-04+: GO, first build-only run, then the PVE host anomaly
 investigation (pveproxy/pve-cluster inactive, /etc/pve absent).

## Invariants (never violate)

- Reusable workflows are thin callers' contract: product repos keep
 their manifests; this repo owns shapes and helpers.
- Deb artefacts are never auto-installed from CI.
- `scripts/` helpers are the single copy: a helper is never re-hosted in
 a product repository (the sanctioned lib/ port of kernel-pve in VE is
 the sole exception, ported verbatim).
- Every script passes `bash -n` / shellcheck; Python tests under
 `tests/` run with pytest.

## Impact map

- `deb_helpers.sh` shape change → every `packages.yml` consumer entry
 (HELPERS_VER), and `build-deb.sh` sourcing line.
- `apply_overlays.sh` semantics → patch_guard locks of every overlay
 package (pve-manager, qemu-server, libpve-storage-perl,
 libtemplate-perl, ifupdown2, systemd-timesyncd trees).
- `kernel-pve.yml` → the VE kernel plan (page [Kernel nvidia PVE host plan](https://github.com/DaemonCores/DaemonCores-VE/wiki/kernel-nvidia-pve-host-plan) in the VE wiki)
 and the transverse variant decision.