## 2026-11-13 09:0x — the ostree hold was a version-blind GHSA gate

- Run 43367174658: ostree (amd64+arm64) held by the security gate with
  five published GHSA advisories; the elected release is 2026.6, and
  EVERY advisory is patched in <= 2026.5 (verified against the repo
  advisory payloads). The gate held on the existence of the advisories,
  never comparing the candidate to their patched versions. bootc then
  died on its ostree dependency with no prior deb (the cache map was {}).
- Fix: gate_ghsa takes the candidate version and holds only while it
  stays below the highest declared patched version; no patched version =
  unconditional hold; the no-version call (commit pins) keeps the old
  behaviour. track.sh passes the release id. New test pins the two sides.

## 2026-11-13 01:2x — the 2h rebuild loop: hashes.json was reset to {}

- Root cause of every kernel rebuilding on every run (scoped or push):
  bootc-debs-end assembled `debs-cache/hashes.json` from `{}` plus the
  CURRENT run's .meta files, then pruned; the carried-over packages got
  their .meta back but any package absent from the current run fell out
  of the map, so the next build-deb found no prior hash and rebuilt it.
- Fix `e160221`: the map SEEDS from the published one
  (`${PAGES_URL:-https://<owner>.github.io/<repo>}/debs-cache/hashes.json`)
  before the metas overlay it — the cache is monotonic across partial,
  scoped and cancelled runs.
- Live state: hashes.json currently serves `{}` (the loop's residue);
  the next publish repopulates it from the run's metas + this seed.

## 2026-11-12 14:0x — the scoped-cycle closure + hermetic election fixtures

- `only-deps-closure.py` rides the bootc-debs-builder filter: the kept
  entries bring their TRANSITIVE deps (a gpu/modules entry needs its
  profile kernel; the debs ride the content cache, so the cycle stays a
  minutes affair). The plain filter died on the empty /tmp/prior pool
  (run 43224452266).
- The election contract tests were NON-hermetic: their green state since
  this morning ran on REAL kernel trees leaked into /tmp/dc-kernel-elect
  by production runs; purged, the five lost their fixture tarballs.
  The fixtures now serve real tiny tarballs + real fuzz-0 bore patches;
  the compared KERNEL_SHA256 are the fixture tarballs' own digests
  (`_tarball_digest`). Suite: 309/309 local.
- Closure order bug (run 43227139474): the first version closure-ran on
  the ALREADY-filtered manifest (`only closure: kept 1/1`) — the full
  expanded map is captured BEFORE the keep filter (`$man.full.json`)
  and the closure+prune rewrite it in place; suite 309/309.

## 2026-11-12 01:0x — verdict 43103418468 + the union-era module flow aligned

- Run 43103418468 (tip 16000c8, ISO=false): ALL linux-image kernels GREEN
  (amd64 vm/ia ×4 + arm64 flavours — the 3-day goal). 17 failures = the
  kernel CONSUMERS, two causes:
  1. gpu debs (×8): the union carries CONFIG_GENDWARFKSYMS=y; the entry
     env lacked dwarf.h (libdw-dev only installed in the linux-image
     entry) → gendwarfksyms HOSTCC fatal.
  2. linux-modules-<device> (×9): modpost 'exported twice' — the union
     config compiles the builtin core IN the modules-only tree, so the
     seeded -i vmlinux-only.symvers duplicates every export.
- Fixes (the union config is IMMUTABLE, owner arbitration R-869b — not a
  line of it moved): kernel_prepare gains libdw-dev (CI commit, this
  batch); packages.yml device + gpu blocks stop seeding -i vmlinux
  exports (modpost reads the local vmlinux.a natively; inter-module
  symbols still resolved by .ko scanning; the nvidia external build keeps
  its FULL symvers copy).
- Proof run scoped to the 17 deb jobs (only_deb passthrough), cycle until
  green, then the full debs+image run.

## 2026-11-11 — tests realigned to the product kernel-src move (R-871b/R-874b)

- Commit `1640bb8` (CI): the kernel-data contract tests read the canons
  from debian-bootc `kernel-src/` (patches/{kernel,pve}.yml, config.cfg,
  modules/embeded, per-profile patches/gpu/{ia,gaming}); the engine keeps
  NOTHING (build-deb/kernel-shared gone, `CI_KERNEL_SHARED` export gone,
  `shared_data_hash` = none); the upstream-track election fixture builds
  `kernel-src/patches` next to the tracked manifest (require-patches:
  engine resolves from the product checkout since `bc2bbf9`); the
  check_kconfig tests honour the advisory-era `check()` signature
  (defects/advisory tuple + prompted symbols).
- Gates: pytest 309 passed (0 failures — was 13 red). The repo `make
  admission` tool-upgrade drift is documented in Known-Issues (ruff part).
- `b808ede`: the yapf half of the same drift is realigned on the four
  scripts + the one test the upgraded formatter flags (formatter-only;
  the wiki commit rides both).
- Run of proof `43051394445` (tip `bc2bbf9` + track.sh fix): verdict
  UNKNOWN — the Forgejo host is unreachable from this session (direct
  HTTPS and SSH relay both dead, no route); re-check on network return.
- Wiki: DaemonCores-CI.wiki commit (this entry + Known-Issues lint-drift
  note).
- `40e29b7` (same day, post-report): the tracked `docs/` wiki symlink broke
  the actions download staging (`Could not find
  .../DaemonCores-CI-<sha>/docs`) — every reusable-job setup since
  `b808ede` died in 3 min. The symlink was dropped from git (it stays on
  disk, gitignored); setup PASS proven by the runners of run 43103418468
  (full pipeline ISO=false on debian-bootc tip 16000c8, arm64 wave0 kernel
  builds in flight at 21:4x, ~2h to verdict). Background watcher armed.

## 2026-11-03 — build-deb/kernel-shared: the engine owns the shared kernel set

- Commit `128d4d0`: `build-deb/kernel-shared/` (canonical patches-shared.yml + kconfig fragments incl. gpu/), `CI_KERNEL_SHARED` export in run_build, `shared_data_hash` term in content-hash.sh (only for builds whose build script references CI_KERNEL_SHARED), kernel_helpers reference-mode wording + tests retarget.
- Owner arbitration 2026-11-03 12:55; consumers: debian-bootc `35f4d6d`, DaemonCores-VE `654c8fb` (VE drops DC_DATA_REF/dc_data_fetch distfetch, adds rolling PVE repo anchor + real-kernel series detection, restores lane-local kernel-pve/kconfig sur-rides).
- Gates green: CI make test 262 passed, debian-bootc 139 + docs-check, VE yamllint, bash -n both kernel build blocks.

## 2026-11-02 — extra build contexts + bib image wiring; prepare.sh python3-yaml

- `build-arch.sh` provides the named build contexts a Containerfile requires:
  `ci` is the builtin DaemonCores-CI scripts checkout and any other context is
  declared on the file with `LABEL org.daemoncores.extra-contexts=name:path`;
  `context_hash.py` adds the declared context files to the content hash (no
  formula change for files without the label). The product-side consumer is
  the Debian `bib_<arch>` image (debian-bootc `Containerfile.bib`); the boot
  test skip list gains `bib` (tag "iso bib").
- `prepare.sh` installs `python3-yaml`: `ci_image_hash` loads the context
  hash, which imports PyYAML through `check_build_context.py`; without the
  package the copied-file hashing silently degraded to an empty context on an
  image-build runner.
- The ISO job mounts the builder's fresh store and pulls the payload and the
  installer refs INTO it before `podman run`: `containers-storage:` refs do
  not pull, so an empty store dies on "does not resolve to an image ID"; the
  pull uses the GHCR authfile copied earlier in the job.

## 2026-10-30 — cross-reference re-anchored after the docs/ fold

- Audit of the only file deleted from the tracked `docs/` tree (commit 2df2552,
 the symlink itself): no docs content ever lived in this repository, and this
 wiki already carries the full handoff set plus `reference/`.
- One dangling pointer fixed: [Handoff-Current-State](Handoff-Current-State)
 pointed at `docs/kernel-nvidia-pve-host-plan.md`, which does not exist in the
 CI wiki — the kernel plan is a page of the VE wiki, now linked as such.

## 2026-10-30 — deb source-build helper
- `dee562b` `deb_source_build`: upstream-source packages (clone, pinned
 commit, patch_guard vs the source lane locks, deb-tree overlays
 re-targeted onto the source tree, `make deb`). First caller: the VE
 pve-cluster lane (VE `6a218dd`).
- Same commit: manifest-expand now substitutes `{variant}` in `deb-glob`;
 the literal glob meant built debs never matched the package metadata.

## 2026-10-29 — standard kernel helper + kernel-arm manifest-expand flag

- scripts/kernel_helpers.sh (sourced by deb_helpers.sh): standard kernel
 build primitives for both kernel modes — kernel.org (debian-bootc
 linux-image) and the PVE packaging (VE kernel-pve). The patches consume
 the canonical declarative schema: a patches.yml file or the native
 `patches:` key of an entry, exported as compact JSON in PATCHES_JSON by
 build-one-deb (hashed in the content hash). Contract tests:
 tests/test_kernel_helpers.py.
- manifest-expand: new `kernel-arm` flag — a package marked
 `when: {kernel-arm: true}` is kept only when the caller sets
 KERNEL_ARM=yes (the VE kernel-pve arm64 variant is coded and disabled).
- The kernel-pve reusable workflow (.github/workflows/kernel-pve.yml) is
 DEPRECATED (manual dispatch only) — the production path is the
 kernel-pve entry of the VE packages.yml deb pipeline; see
 [Handoff-Dev-Flow](Handoff-Dev-Flow) for the helper standard.

## 2026-10-29 — docs/ becomes a direct wiki symlink across DaemonCores

- The three DaemonCores repositories replaced their `docs/` directory with a
 direct `docs -> ../<repo>.wiki` symlink; the trees (reference set, audits,
 tech-debt, handoff plans) were folded into the sibling wikis.
- `check_docs` now verifies only link targets carrying a real file extension:
 the check runs over whole wikis whose pages link each other without an
 extension (`scripts/check_docs.py`, covered by `tests/test_shared_checks.py`).
- Repository references re-pointed; the DaemonCores-VE and debian-bootc
 docs-wiki-sync workflows were removed (the wiki is the source).

## 2026-10-29 — the GPU lane: when.gpu-driver flag and the -nvidia image twin

- `manifest-expand` learns `when.gpu-driver` (the `GPU_DRIVER=no` filter
 mirroring the unsigned-kernel twins) so the opt-in deb entries (e.g. a
 future ROCm/oneAPI pair) stay out of public plans; the deb builder carves
 a dispatch-only `gpu_driver` checkbox through `bootc-debs-builder.yml`
 and `full-pipeline.yml`.
- `bootc-build.yml` gains the `-nvidia` image twin (the `-nosign` pattern):
 Containerfiles carrying `LABEL org.daemoncores.nvidia-image` are planned
 as `<tag>-nvidia` only when `gpu_driver_images` is set, one extra
 `GPU_EXTRA_PKGS` build-arg layer (default `nvidia-driver
 nvidia-kernel-dkms`, `vars.NVIDIA_EXTRA_PKGS` to override), its own
 content-hash salt. A push never builds an EULA artefact.
- `kernel-pve.yml` gains `gpu-sets`, merged as `KERNEL_GPU` from
 `kernel-pve/kconfig/gpu/` in the calling repo: ONE transverse kernel
 build, vendor configs as modules, NVRM stays out-of-tree.
- Matrix contract: every wave1 entry now carries an `nvidia` boolean.

## 2026-10-30 — the GPU twins renamed ia/gaming + the idle RAM gate

The 29/10 `-nvidia` twin above is SUPERSEDED by two usage variants
(debian-bootc `ea0d4cc` follows; DaemonCores-VE `GPU-Support.md` is the
record):

- `<tag>-gaming` — PUBLIC display twin: planned on the
 `org.daemoncores.gpu-gaming-image` label alone (no input), amd64 +
 arm64, `GPU_GAMING_PKGS` (mesa/vulkan + graphics firmware, override via
 `vars.GPU_GAMING_PKGS`).
- `<tag>-ia` — NVIDIA compute twin (EULA accepted at install): planned
 under the dispatch-only `gpu_driver_images` input on the
 `org.daemoncores.gpu-ia-image` label, AMD64 ONLY — `linux-modules-nvidia`
 is an amd64-only plan deb. `GPU_IA_PKGS` default `nvidia-driver
 nvidia-settings firmware-misc-nonfree` (`vars.NVIDIA_IA_PKGS`).
- Each twin keeps its own content-hash salt (`ia_hash` / `gaming_hash`).
 Every matrix entry now carries `nvidia` AND `gaming` booleans; the tags
 step gained the missing `GAMING` env.
- `5082bd4` (image-test): the boot-fresh idle RAM gate — `ram_gate` reads
 MemTotal-MemAvailable from the guest right after `wait_boot` and fails
 the job over `RAM_IDLE_MAX_MB` (default 15 MiB, `0` disables), catching
 a service creeping into the boot path before any test runs.

# Handoff — changes

## 2026-10-30 — shared deb helpers and kernel-pve reusable build

- `8c47c77` `scripts/deb_helpers.sh`: shared helpers for the bootc-debs
 manifests (overlay + patch model) — the single copy consumed by
 DaemonCores-VE packages.yml builds.
- `5a2d300` `apply_overlays.sh`: patches applied from the mirrored file
 paths (recursive find), dry-run before any modification, `.patch`/lock
 files removed from the build tree; re-validated on real trixie trees
 of four repacked packages.
- `5b2b890` + `424b1c3` `build-deb.sh`: helpers sourced implicitly for
 every build, inside the build shell itself (strict mode inherited,
 helper import dropped from build blocks).
- `ca995e0` `kernel-pve.yml`: reusable kernel build (PVE packaging +
 XanMod), x86 and arm64 jobs, debs as artifacts only.
- `tests/test_apply_overlays.py`: 4 tests, passing.

## 2026-10-23 — debs end-stage and diagnostics

- `4bc7c9e` reprepro installed before apt-repo-action; `28bdf76` sudo
 apt-get; `27c5d8b` reprepro wrapped with `--ignore=unknownfield` for
 the Limit field compatibility.
- `1ef3504` ci-ssh-debug: removed the head cap on `systemctl cat
 networking.service`.

## 2026-10-21/22 — boot contract fixes

- `abbc7da` install-fs: fstab written and var subvol populated (/var and
 /etc read-only at boot fixed); diagnostics dumps around it (`81fc07e`,
 `e0d7420`); journald debug injection (`47631aa`, `ef80f7d`).
- `68b0dde` image-test: grace-period + single attempt instead of an SSH
 retry loop.
- `17b4bcf` bootc-build: retry without `--cache-to` on corrupt storage
 blobs; `f302db0` podman registry layer cache with no-cache only on
 cron or force_no_cache.
- `c0cac4d` + `d0bbdd0` OVMF varstore handling in image-test.
- `c046b4d` diag(ssh): TCP probe + verbose SSH output + network state.
- `bd0aec6` upstream-track: require-patches resolved next to the source
 manifest, missing patch file fails the stage.
- `f39589a` e2e: Arch compatibility, btrfs fixes, persistent journal.

## 2026-10-20

- `8af9a6c` unsigned-kernel test: exact twin_suffix matrix check;
 `9171d35` bootc-build leftover discover loop removed (shell syntax).
## 2026-10-30 — Doctrine: one build-farm, declarative manifests
- Decision recorded in Handoff-Decisions (single shared engine, content-addressed builds, nightly flag-gated heavy stages). GPU support design (2 image lines + EULA at install) referenced in VE wiki GPU-Support.
- `44ac22d` gateway: traefik-kop abandoned (decision 2026-10-30) — new
 `scripts/gateway-reconcile.sh` + `tests/test_gateway_reconcile.py`
 (6/6): gateway declarations read from the CT NOTES delimited bloc
 (flat key=value variant A), render a file-provider dynamic.yml
 (read-only pvesh, atomic, idempotent, variant-B refused). Delivered
 dormant on the test host (unit disabled, thaw gates activation).
- `bb68207` gateway: bloc format arbitrated to the fenced-YAML variant B
 (lead 2026-10-30) — `scripts/gateway-reconcile.sh` +
 `tests/test_gateway_reconcile.py` (7/7): router semantics unchanged,
 container format now a yaml fenced `routers:` mapping inside the same
 `<!--gateway ... gateway-->` markers (PyYAML required); flat variant A
 now refused with exit 4. Re-deployed dormant on the test host (same sha,
 unit still disabled); CT 120 NOTES rewritten to format B (prose kept,
 forge + portfolio, git-pages still omitted - pages domain pending).
- (this commit) gateway: refusal of a routers block without a yaml fence
 covered by test (8/8), exit-code header doc aligned (variant A and
 fence-less blocs abort loudly the run; exit 5 covers missing PyYAML).

## 2026-10-30 — CI repo exits the wiki fold (docs symlink retired)

- `DaemonCores-CI` no longer carries a `docs/` symlink: the repo is the
 reusable-action surface for every product pipeline (debian-bootc etc. call
 `full-pipeline.yml@main`), and GitHub Actions staging chokes on a dangling
 wiki symlink while extracting the action archive — every job died at step
 staging since 2df2552/932604c (runs from 2026-10-29 21:19). The symlink is
 removed; the wiki fold rule stays in force on the product repos (VE,
 debian-bootc), where the sibling wiki clone exists next to the checkout.
 `docs-wiki-sync.yml` is removed too: it pushed `docs/*.md` to a GitHub wiki
 that is disabled for this repo and presumed a real `docs/` directory.
 The wiki clone stays LOCAL (no reachable origin); this Handoff-Changes entry
 is the dated record. The DaemonCores pre-push gate no-ops here by design
 (no docs link found -> exit 0).

## 2026-10-31

- Handoff state refreshed in this wiki (Current-State, Known-Issues)

## 2026-11-11 — PVE/containers networking block on the shared kernel config
- `build-deb/kernel-shared/config` gains the PVE/containers netfilter/block/qdisc block (commit 31269e7, follows 37dd31b FUSE). Proven by `olddefconfig` on the 7.2.15 tree over the published x64v2 built config as seed: all 40 requested symbols resolve, none silently dropped.
- 7.2 traps the audit surfaced: `NF_TABLES_NAT` no longer exists (NAT rides `NF_TABLES_INET`); `VRF` is renamed `NET_VRF` and needs `IP_MULTIPLE_TABLES` + `IPV6_MULTIPLE_TABLES`; the iptables NAT/filter/mangle family is hidden behind `NETFILTER_XTABLES_LEGACY` + `IP_NF/IPTABLES_LEGACY` + `NETFILTER_ADVANCED` (also gates `BRIDGE_NETFILTER`).
- Lanes dispatched: debian-bootc 42939827030, VE 42939887825. Pending: green CI + publish, then verify the final per-lane `.config` (bridge/tun/veth present at boot), and the separate nvidia `gsp_tu10x.bin` firmware ticket.

## 2026-11-11 — ISO live-boot regression: root cause, fix, first ISO boot test
- Root cause (owner's screenshot, dracut emergency at initrd-switch-root): the shared kernel config never enabled `CONFIG_SQUASHFS` — the live ISO root is `/LiveOS/squashfs.img` (bootc-image-builder `--type iso`), so the live initramfs could not mount the real root. Disk images never boot through squashfs, which is why every kernel lane and every image boot test stayed green while every published ISO was dead on boot.
- Fix a9bee44: `CONFIG_SQUASHFS=m` on the shared config (ISO9660 `=y` and loop `=y` were already on). Verified by olddefconfig on 7.2.15 over the published x64v2 built config seed.
- Test ec2eb81: iso-builder now QEMU-boots the freshly built ISO before upload (serial console; pass = switch-root/systemd progress; hard fail on any dracut emergency) — a dead ISO can no longer reach the release.

## 2026-11-11 (follow-up) — first ISO smoke run: KVM-denied on hosted runners
- Run 42942557939: kernels/images/debs all green (the PVE-block, legacy-xtables chain and SQUASHFS=m config are live in the published builds); both Build ISO jobs red on the new smoke test itself — hosted runners expose /dev/kvm but deny the runner user (Permission denied).
- Fix 43d8f7c: smoke test always TCG (`-accel tcg`), boot budget 900 s. Verification dispatched ISO-only on both lanes (debian 42956882012, VE 42956970449) — no kernel rebuild needed, the debs are already published.

## 2026-11-11 (2d follow-up) — smoke test v3: direct kernel boot with a serial console
- The in-ISO grub kargs are osbuild defaults (`console=tty0 … quiet`) — no serial console at all, so the previous cdrom boot could never speak to the headless test (both debian smoke attempts died silently: the arm64 one at KVM-denied, the amd64 one ran 900 s unread).
- Fix: QEMU boots the ISO kernel/initrd directly (extracted with xorriso) and appends `console=ttyS0,115200`, testing the same live path (stage2 → squashfs root → switch root).
- A/B-proven locally: booting the published edge.762 ISO from a joined download (sha256 verified) reproduces the owner's exact failure on the serial log (`Failed to start initrd-switch-root.service - Switch Root`, rdsosreport: not found emergency) and the test flags it — the same script on the new (SQUASHFS=m) ISO is the CI pass condition.
- Erratum: the earlier VE run "success" was vacuous — VE has no `Containerfile.iso`, its ISO stage is skipped by design (full-pipeline gate).

## 2026-11-11 (root cause) — the live ISO never had dracut live support in its initramfs
- Extracting the ISO's rebuilt initramfs (the deb's own initrd) shows a disk-model dracut (ostree/bootc/overlay-root/lunmask ...) and ZERO live modules — no `90dmsquash-live`, no `90livenet`, no `45url-lib`, no kernel squashfs.ko in the initramfs. The boot therefore never attempted the `/LiveOS` mount: initrd.target reached, `initrd-switch-root.service` fails, dracut emergency (reproduced locally twice with rd.debug on the shipped edge.762 ISO; the rdsosreport-not-found emergency is itself broken because Debian's dracut lacks that helper too).
- Root cause: Debian's dracut package ships no live modules at all; the bootc ISO pipeline `--add`s dmsquash-live/livenet when rebuilding the live initramfs (upstream requires them; the bib precheck reads the SOURCE container's declared module list via lsinitrd, which is why the build stayed green). Our bib `patch_dracut.py` guard silently filtered the requested live modules that the Debian tree does not ship.
- Fix (debian-bootc e2476fd): `Containerfile.iso` vendors the live modules from a sha256-pinned dracut-ng 106 tarball (same major as the in-tree Debian dracut) into `/usr/lib/dracut/modules.d` (90dmsquash-live, 90livenet, 45url-lib, 99img-lib, 45net-lib), with a loud presence assert. livenet/url-lib may still be skipped by dracut for the missing network module (harmless offline); dmsquash-live only needs dm/rootfs-block/img-lib/overlayfs, all present.
- The kernel `CONFIG_SQUASHFS=m` (a9bee44) remains required: the live mount needs the module; the ISO's own dracut now also instmods squashfs/loop/iso9660/erofs from the rebuilt initramfs.

## 2026-11-11 (arbitration) — the ISO lane runs the ANACONDA installer pipeline, which Debian cannot satisfy
- Manifest evidence (job 130349923497): `--type iso` on a Debian base runs the org.osbuild.anaconda pipeline (anaconda dbus stages + `osbuild.ks` kickstart + squashfs), with the anaconda-tree deployed from our own container. Upstream's bootc-installer type relies on installing anaconda from the CONTAINER's own repositories — which is impossible on Debian (no anaconda package exists there).
- The pipeline "succeeds" only because the anaconda stages write their configs blindly; the dracut stage then requests the `anaconda` live-root module, which the Debian tree does not ship, so our bib `patch_dracut.py` guard filters it — exactly why the rebuilt live initramfs had no way to mount the install media and the boot died at initrd-switch-root (this layer sat ON TOP of the missing dmsquash-live modules fixed in e2476fd: both were needed even on the anaconda path).
- Owner arbitration pending: (A) implement a true container-live ISO in our bib fork (squashfs of the ISO container + container kernel/initrd + live kargs — matches the "no anaconda, no kickstart" intent of the iso-builder comment) — an implementation lane; or (B) accept the anaconda path cannot be satisfied on Debian. The vendored dmsquash-live modules (e2476fd) are reusable for (A).
