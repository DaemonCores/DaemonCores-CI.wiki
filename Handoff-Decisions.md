# Handoff — decisions

- **Implicit helper sourcing.** The deb helpers are sourced by
 `build-deb.sh` inside the build shell itself (`set -euo pipefail`
 inherited) rather than requiring an import line in every product
 build block. One behaviour point, zero per-product boilerplate; the
 build blocks stay pure calls and data.
- **Mirror-tree patches.** Overlay `.patch` files sit at the mirrored
 path of the file they patch (a repo convention, not loose files at
 the package root); apply_overlays resolves them by recursive find.
 Drift skips to last-good with an annotation instead of shipping a
 partially patched deb.
- **Shared helpers live once, here.** The single copy in `scripts/` is
 consumed by product repositories via `CI_SCRIPTS`; re-hosting a
 helper in a product repo is refused (the verbatim `lib/kernel-pve-*`
 port in VE is the sanctioned lib/ case).
- **Debs are never auto-installed from CI.** The kernel lane and the
 deb wave stop at artefacts; installation decisions stay with the
 product images and the host operator.
- **Kernel variants are transverse, not fine-grained.** One source, one
 config, one patchset, three -march variants (x64v1/v2/v3); the
 installer selects at install time (first-boot variant switching is
 impossible on bootc). Verified first that the Debian bootc kernel
 pipeline is untouched by this lane.
- **Diagnostics stay opt-in.** SSH/network debug stages (ci-ssh-debug
 family) are preserved as tools for the boot contract work rather
 than being removed, but are not wired into routine runs.
## 2026-10-30 — One build-farm, declarative manifests (lead)
- DaemonCores-CI is the ONLY shared engine (build-deb.sh + deb_helpers + manifest-expand + patch_guard); product repos (VE, debian-bootc) are thin declarative manifests (`packages.yml`, class-variants) — no packaged build logic in product repos ever again.
- Nothing builds twice: everything is content-addressed (`sources` hashes + upstream version + build hash); heavy builds (kernel, GPU drivers) rebuild ONLY when an input changes.
- Heavy stages (kernel, NVIDIA) run nightly/manual behind variant flags (`when:`), never per-push; artifacts-only, never auto-installed.
- Any new build farm need (astralemu, ...) = a manifest in THIS engine, never a new pipeline .

## 2026-10-31 — standing decisions consolidation


- bootupd, ostree and bootc are mandatory on amd64 and arm64; never disable them on arm64 — why: the distribution would hit a wall.
- ARM boot: U-Boot was the initial plan but Fedora's grub is the only boot manager suited to bootc by default; research the best ARM option supporting all devices; keep the generic Halium-style build for odd devices.
- Secure Boot signing applies to ARM too; package dependencies must allow cleanly removing a package to separate Android boot without conflicts or manual package lists.
- Features (package dedup, YAML per-arch variable blocks) belong in DaemonCores-CI for every consuming repo, never a custom translator for debian-bootc.
- Signing key may be stored as a secret written during a run and emptied afterwards; concurrency + auto-cancel avoids double runs.
- Option B for signing: permanent signing key auto-created as a secret by the CI and kept (no ephemeral key, to keep the module cache); image signing optional via workflow checkbox; option A refused — why: anti open source.
- config.yml selects default among nosign, sign, both; it lives in the distributions (and optionally in the CI repo); if signing, sign everything including ARM; default set to both.
- ARM CI must enforce 100% of tests like x86.
- Graphical ISO installer built from bootc-installer/Fisherman packaged as .deb from source in our CI; the image stored on the ISO and installed to disk is the clean official base (offline `--installer-payload-ref`, net-install pull when no payload is given). Superseded mechanism: `apt2ostree` is not an apt installer on an existing image — it is a from-scratch bootstrap ("performs the same task as debootstrap/multistrap", input a package list) [src: url: https://github.com/stb-tester/apt2ostree]; research with sources in the debian-bootc wiki page `iso-installer-design`.
- Two generic ISOs (arm, amd) with net-install menu for other variants; automatic size detection chooses full ISOs or a single minimal net-install ISO when too heavy for GitHub releases.
- Container files must use the existing folder structure copied from / to /, no printf/mkdir/copy scripting.
- Package files integrated into debs must be generic, separate from ISO-specific files.
- Do not remove apt clean; a hook already does it.
- Keep bootc-installer (with GNOME); logo SVGs: transparent background, Debian colors, Lucide-style icons with descriptive text, no grid, black text in light theme and white in dark theme with Debian-color title underline, black logo identical to white (no rotate), SVGs validated.
- Never fix by removal; do not remove bootc compatibility.
- Podman is required for autoupdate images and openssh for CI tests.
- Use existing end-of-install scripts in bootc packages (one already handles grub); verify ARM grub is Fedora's.
- dhcpd must not be disabled; ifupdown fallback to connect without DHCP is a requirement; network fixes can be taken from the reference Proxmox install.
- DNS: Cloudflare primary, Google secondary (Mullvad closed).
- ISO builds run after the image builds since they consume OCI images.

- CI must generate recipe.json automatically from what it is programmed to build; never keep a hardcoded recipe.json 
- Do not look to Proxmox for answers; the project is custom and the need differs.
- A bootc install error must fail the CI run immediately — why: letting the run continue is a waste of time.
- Do not fix blindly; search the problem on the internet first — why: going in circles.
- Use gh workflow for CI actions.
- The global container does not run on systemd-networkd and never will; do not touch the service; read the source before writing.
- Build the container locally before running make e2e.
- Drop btrfs compress for CI tests (kernel cannot be changed in GitHub CI); keep it in prod.
- Stay on the goal: make the VM work for CI tests; network already designated as the culprit.

- Cut running CI jobs rather than wait on them.
- Do not hand-edit patch-file hashes; derive the hash list from the package version variable so the rolling release is autonomous; only one rarely used manual bump number remains — why: manual hash commits defeat the rolling release.
- The e2e boot test must use boot time as measured, then a 3s SSH timeout (no 60s, no 15-minute wait); after VM boot failure to reach SSH, crash the whole test and fail the job — why: SSH is instantaneous and GitHub CI is not free (50-minute runs unacceptable).
- Boot the test VM once; no repeated reboots; a failing test ends the run.
- Never remove SSH/tty login dependencies from the kernel packaging; when the documentation says no it means no; add the necessary dependencies to the kernel instead — why: boot/login depend on them and it was already refused the day before.
- Enable logs (journald debug) for the minimal-image failure so it can be debugged.
- Override systemd services with drop-ins instead of replacing them, following how the project does it.
- Run the linter in a pre-commit hook and respect it.
- Read the bootc documentation before proposing fixes; no hallucinated fixes.

- Never amend or edit commits that are already pushed; commit edits only before push — why: pushed history was being rewritten.
- Zero tolerance for removing features; fixing never means deleting 
- Do not disable a feature via a workaround such as a dummy binary or `exit 0`; repair the cause.
- Build the package and image locally and prove the fix in QEMU on the workstation before pushing; no more pushing speculative fixes 
- Fix doc URLs, raw markdown links, gaps and duplicates; add a status (fixed) column to problem tables.
- Doc pages must be corrected, never removed.
- The doc skill must be used systematically and docs kept up to date (third reminder) — why: only handoffs existed, no docs.
- Secure Boot must be fixed so signed images can be tested in CI — why: it is a real hole in the CI.
- Never hardcode the kernel/module signature; the build already has a conditional signature system.
- Add VM tests for signed/unsigned/Secure Boot variants in the tests YAML file.
- YAML only; never JSON in YAML.
- Put an `arch: arm64|amd64` field in the same test file so tests combine with the match.
- nosign concerns only the kernel (no MODULE_SIG_FORCE-like constraint); Secure Boot and all other signatures apply to everyone — why: immutable bootc moves module certification to CI.
- The signing key is the project's own 100% authentic key (not Debian/Fedora/Microsoft); MOK enrollment is automated by the installer.
- The embedded boards (Pi-type, any vendor, any version) vs UEFI is the criterion, never 4k vs 16k page size.
- Build 4k and 16k kernels as separate images for now.
- dc-zramctl is out of scope for this session.
- Never duplicate modules across kernels: it is an apt install of module + kernels a+b+c.
- Multi-OCI and multi-kernel are not fixed options: apply all compatible levers to both.
- Install the kernel as the last layer; chain builds in one job; push everything at once.
- Signing becomes an install-time variable in a custom bootc-installer step.
- Gaming and ia images contain drivers for ALL brands (including NVIDIA); only configs and build optimizations differ; no hardware discrimination.
- Boot-test timeout is conditional, computed from previous runs, to cover emulated-CPU boots.
- Put the image builds in the same run (one job, one apt install, one cache download, one push, VM re-imaged between tests) — why: CI minutes multiply by number of jobs, images are ~80% identical.
- Chain and parallelize intelligently, using the explicitly named packages; do not build all packages in one job.
- The nosign image variants should be gone (50 kernel image builds is wrong).
- (Run 41238278585) No corrective change for the corrupt published bootc-installer deb until its origin is proven (build artifact of the same run is sound).
- Fix for the corrupt arch-all deb lives in bootc-debs-end (separate downloads, deterministic merge, unpack check): a per-package arch-all build-once change is a separate lever, not mixed into this fix.
- (Tick 10) A cached deb that does not unpack is treated as a cache miss (rebuilt), not reused; this breaks the loop where the conditional rebuild republished the same corrupt file.

## : strict dry-run + drift warning replaces the committed lock

Lead agreed to integrate the fixes of the two uncovered points into the proposal. Choice: remove patches.lock.json and the refresh workflow; kernel_apply_patches dry-runs with zero fuzz; per-build hashes of the touched files are embedded in the deb and compared with the previously published deb as a warning only. Why: a bot-refreshed lock validates nothing, and committing from CI is avoidable. 

## : kernel-pve lib duplicates the CI helpers

Confirmed by reading: DaemonCores-VE kernel-pve/lib/{kernel-pve-build,kernel-pve-patches}.sh are ported copies of scripts/kernel_helpers.sh (kernel_pve_prepare, kernel_apply_patches). The deb lane (VE packages.yml:287) already uses the CI helpers; the lib is kept only for the deprecated reusable workflow kernel-pve.yml. Nothing deleted. ..

## outcome

Owner chose to remove the kernel-pve lib and the deprecated workflow (both repos). Why: one build path, no copied logic. The uncommitted zstd/xz/lz4 install of the lib moved into the VE kernel-pve entry; its fail-loud on zero patches was not ported because the shared kernel_apply_patches legitimately returns for an empty class. ..

## nvidia module build, proven causes (no prompt of its own, standing goal)

Run 41246555169: auto.conf missing (tree never configured; fixed with olddefconfig + modules_prepare, reproduced locally). Run 41249914654: NVIDIA conftest module_symvers_sanity_check needs Module.symvers with vmlinux exports in the kernel output tree (conftest.sh), fixed by copying the vmlinux-only file there rather than setting IGNORE_MISSING_MODULE_SYMVERS (that would bypass the check). The failed-units diag also gets ld.so.cache evidence for the dc-gpu-apply ldconfig failure (cause not proven yet; a concurrent-ldconfig race reproduces the same message locally but is not shown to be the cause on the image).

## nvidia build: two more proven causes (run 41250424265)

1. `make -C kernel-open modules` fails with "No rule to make target nvidia/nv-kernel.o_binary" (job 124683083634). Proof: the repository root Makefile (lines 36-58) builds src/nvidia and links kernel-open/nvidia/nv-kernel.o_binary before descending; reproduced locally with the root make (link created, then the expected Module.symvers check that CI supplies). Fix: build and install from the repository root (b20e6d4).
2. Image nvidia: `nvidia-persistenced has no installation candidate`. Proof: deb.debian.org dists/trixie Packages index lists it only in contrib (550.163.01-1), our debian.sources has main/non-free-firmware/non-free. Fix: add contrib to src/debianpreinstall debian.sources (applies to all images; contrib is a small component).

## NVIDIA image: user-space and module from NVIDIA's own repository (initiative, 2026-11-01)

Owner answer to the question I asked during the goal: "tu es en /goal, tu n'as pas le droit de poser de question, tu dois etre autonome, prends des initiatives et note-les dans ton .md, on pourra toujours revenir dessus plus tard". Rule: while a /goal is active, no AskUserQuestion; decide, record here, owner can reverse.

Proofs: kernel 7.2.14 has no EXTRA_CFLAGS handling (grep of scripts/ empty) and tag 550.163.01 fails with hundreds of API errors; tag 615.78.08 compiles every nvidia object on the 7.2.14 tree and only stops at modpost with my approximate local Module.symvers (CI supplies the real one); NVIDIA's Debian 13 repository (developer.download.nvidia.com/compute/cuda/repos/debian13/x86_64) ships libcuda1, nvidia-driver-libs, nvidia-opencl-icd, nvidia-vulkan-icd, nvidia-smi, nvidia-persistenced and firmware-nvidia-gsp up to 615.71.10, matching an upstream tag; its InRelease verifies with the key inside cuda-keyring (fingerprint 02182E60104FCDC26EAE1B8597A5D4CB8793F200).
Decision (option 1): user-space and GSP firmware from that repository, module built from the tag equal to the libcuda1 candidate. Script `src/nvidiapreinstall/usr/sbin/nvidia-apt-repo` (derives distro and architecture, installs cuda-keyring over TLS, no fixed fingerprint pin so key rotation does not break builds: security compromise = trust in NVIDIA's TLS + shipped key, same as NVIDIA's documented install) is used by both the module build and Containerfile.nvidia; the existing check module release == libcuda1 release stays. `contrib` (earlier commit 3b6bf9a) is reverted: nvidia-persistenced now comes from NVIDIA's repository. Not yet proven in CI; 615.71.10 itself not built locally (615.78.08 was).

## implemented (kernel lane), 2026-11-01

Removed `patches.lock.json`, `patch-guard-refresh.yml` (CI) and `kernel-patch-refresh.yml` (debian-bootc); `kernel_apply_patches` no longer guards by hash and runs `patch --fuzz="${KERNEL_PATCH_FUZZ:-0}"` on the dry-run and the apply. Why fuzz 0: default fuzz 2 applies a hunk whose context moved (proved with `patch --dry-run`: "succeeded at 1 with fuzz 2" vs FAILED with --fuzz=0). The override variable exists for third-party patch sets (VE XanMod) that may need tolerance: VE behaviour with fuzz 0 is UNPROVEN, its kernel-pve entry HELPERS_VER bumped to 7 so the next VE run shows it. HELPERS_VER bumped on the two kernel entries (7) and the nvidia entry (8). The overlay `*-src` locks and patch_guard.py stay (separate mechanism). Cache note: the lock was a cache-bust; the tracked KERNEL_VER now drives it. Drift warning NOT done.

## VE pipeline startup_failure (2026-11-01)

Runs 41250321169 and 41267485270 (VE, push) end in `startup_failure` with the same permissions as debian-bootc, whose caller works. Cause PROVEN by comparison: `DaemonCores-VE/.github/workflows/pipeline.yml` passed `gpu_driver_images` to `full-pipeline.yml`, whose input list (lines 14-69) has no such input (`gpu_driver` since commit 2bb3b58 "Drop the GPU usage twins"). A reusable workflow called with an undeclared input fails at startup. Fix: remove the checkbox and the pass-through in the VE caller (debian-bootc's caller passes none). Validation: the next VE push run must leave startup_failure.

## Lead answers of the first decision batch (2026-11-01)

- RAM idle gate: the 15 MiB budget is deliberately unreachable to keep pushing optimization; the point is validated as it stands, no change to the gate, others will propose other ideas later.
- Wiki pushes: allowed, after checking that no insult or disrespectful wording is copied; if any is found the history is rewritten to correct it, then pushed.
- Branch `ci/kernel-patch-references`: delete.
- GitHub setting "Allow Actions to create PRs": no change.

## Lead answers of the second decision batch (2026-11-01)

- History rewrite: a pushed rowforce-push authorized whenever needed: no disrespectful wording stays in the wiki git; neutralized across the whole history, then force-push.
- Goal: kept; work toward a green full run then close rows with proofs only.

## Restart of the caller workflow passes only declared inputs (2026-11-01)

Workflow dispatch rejects undeclared inputs (HTTP 422, VE run 41267556092). Callers declare different sets, so the shared workflow reads the caller's `workflow_dispatch` inputs and forwards only those (CI 1c9a535). Proven locally against the real VE and debian-bootc workflows.

## : idle-RAM gate is report-only (2026-11-01)

Lead decision: the 15 MiB idle-RAM budget is not enforced; it blocked every image run for an unreachable target. The gate keeps measuring and prints the breakdown, but a figure above the budget is a warning and a line of the run summary, never a failure. Enforcement stays available through RAM_IDLE_ENFORCE=1. Next: measure every image and explain why the minimal ones weigh about as much as the standard ones.

## Proxmox apt source before build-dep, module deb versioned by NVIDIA release (2026-11-01)

build-dep ran on an apt state with no lists and no Proxmox source: the helper now configures the source (suite from os-release, arch left to apt) and refreshes lists, failing loudly. The nvidia module deb is versioned `<NVIDIA release>+<kernel deb version>` so the image-side release comparison holds while Depends still pins the kernel deb. The arm64 networking timeout is recorded in DEBUG.md as a hypothesis only; no change before a local reproduction.

## Minimal image discontinued (2026-11-01, )

Lead decision: the RAM-cut proposals are dropped because the services are required by bootc or any server; the minimal build brings nothing over latest, so it is discontinued and removed from the repos. is superseded by this decision.

## Minimal image wiki cleanup (2026-11-01, /)

Two tech-debt pages (minimal-bootstrap-tools-retained, containerfile-phase-duplication) are deleted because their subject no longer exists (the duplication was between two Containerfiles); their content stays in git history. Citations of the deleted `Containerfile.minimal` in the debian-bootc ledgers now point to commit cd65120, the last commit that contained it.

## Kernel with no eligible release is a skip (2026-11-01, )

Lead decision: an upstream kernel that is not ready (patches or checksum unpublished, or only older than the published one) is a legitimate skip, not a failure: the last-good deb is kept and the job stays green. Other resolution errors still fail.

## 2026-11-01 - heredoc refactor merged by cherry-pick 

The worker's branch was not a fast-forward of main, so its single commit was cherry-picked onto main (2afc120) and the full suite was run in the real repo (the worktree under /tmp breaks a parents[2] sibling-repo lookup, so a worktree run is not representative). `build-img.sh` sfdisk stdin heredocs are kept: they feed a command, they do not generate files.

## 2026-11-01 - Deletion markers for overlay drift across Proxmox arch indexes 

The arm64 Proxmox index ships proxmox-kernel-helper 9.2.0 while amd64 ships 9.2.1; their hooks differ, so a content-pinned deletion patch cannot match both. Chosen: an empty `<path>.delete` marker in the overlay removes the upstream file regardless of its content; a marker on a missing file still fails as drift (the guard is not weakened). Reason: deletion needs no upstream content, so pinning it to a version was the defect.

## 2026-11-01 - kernel version resolved without early awk exit 

A `| awk '{...; exit}'` inside a `-e -o pipefail` step is a latent silent abort (SIGPIPE on the producer). Chosen: let awk read the whole input with a first-match guard instead of disabling pipefail, so real pipeline failures stay fatal.

## 2026-11-01 - nvidia-persistenced skipped without NVIDIA hardware 

The NVIDIA image serves machines of any GPU vendor, so the persistence daemon must not run (and fail) where no NVIDIA PCI device exists. Chosen: a unit drop-in with `ExecCondition` testing the PCI vendor ids in sysfs, not a module-loaded check, because PCI enumeration precedes userspace and avoids a race with module autoload. `make test` now calls the shared manifest checker instead of a name/diag count that also counted the categories block.

## 2026-11-01 — PVE packaging clone walks back to fetchable submodule pins 
- Choice: `kernel_pve_clone_packaging` clones pve-kernel, then tries each commit touching `submodules/` newest first (default 20) until `submodule update --init --depth 1` succeeds; a WARN names the commit used.
- Why: pve-kernel master pins zfsonlinux 1330a64, absent from the mirror (proven: not our ref; absent from a full bare clone). Waiting on upstream leaves kernel-pve-x64v1/2/3 red for an unknown time. Decided under /goal (no questions), may be revisited.

## 2026-11-01 — Derived images never fall back to the published parent 
- Choice: when the parent of a derived image was rebuilt in the run, the child build uses `--pull=never` and fails with a message if the local parent is absent.
- Why: run 41325802614 built iso/nvidia on the stale published `latest_amd64` (pull at 17:37:55) and pushed that stale image back under `latest_amd64`. The reason the local tag is missing is not proven yet; a loud failure replaces a silent stale build. Decided under /goal (no questions), may be revisited.

## 2026-11-01 — mkbootimg fetched from AOSP, commit-verified, gallium only 
- Choice: img-builder no longer installs `android-tools-mkbootimg` (absent from AlmaLinux 10 and EPEL 10); a gallium-only step clones AOSP `system/tools/mkbootimg` at tag android-15.0.0_r1 and fails if the commit is not the pinned one.
- Why: the rpi job failed on a tool only gallium uses. A tarball hash is unstable (gitiles archives differ per download), a commit check is stable. The pin is deliberate (no distro package); bump tag and commit together. Decided under /goal, may be revisited.

- 2026-11-01 : stop reporting the impasse; triage all OPEN/IN-PROGRESS/DEFORMED rows (CI + debian-bootc) with 4 read-only scouts against the live repos, then close each row that has a verified proof. Why: close with a proof per row or not at all.

- 2026-11-01 : fix the RAM diag zone-size conversion to use the guest page size (getconf PAGESIZE) instead of a hardcoded 4 KiB; do NOT change min_free_kbytes/THP (THP decision still open). Why: arm uses 16 KiB pages, the hardcoded x4 understated arm zone watermarks 4x.

- 2026-11-01 : arm64 default stays 16k (already so); the RAM report compares arm 16k to amd 4k, so a fair arm figure needs latest-4k booted in the RAM report. Proposed, not implemented.

- 2026-11-01 (arm64 networking.service, ): the image keeps its 30 s TimeoutStartSec (real hardware); the CI test harness scales every plain-seconds TimeoutStartSec of the image by TCG_TIMEOUT_SCALE when the guest runs without KVM, through /etc drop-ins written by install-fs.sh. Why: the arm64 log shows the unit killed at 30 s while ifupdown2 had used 24 s CPU and DHCP was already bound; the test still requires the unit to succeed. Verified locally on the drop-in generation only; the real check is the next arm64 run.

- 2026-11-01 (hostile wording, ): history of debian-bootc, DaemonCores-CI and DaemonCores-VE rewritten with git filter-repo (message callback), main and all release tags force-pushed; wikis cleaned of backup branches and refs/original, then gc. Why: explicit owner order after a 4th occurrence. Global hooks (outside every repo) reject hostile wording at pre-commit, commit-msg and pre-push. Pre-rewrite bundles are kept outside the repos only.

- 2026-11-01 (graphical image idea, ): no code written. Opinion only: worth doing as a thin image on the existing base; a child Containerfile may install any package it wants (no restriction exists or will exist); awaits arbitration and the libostree fix to be proven on ghcr.

- 2026-11-01 : correction of my wording. The stored rule is that the base must integrate itself (native triggers) so a child never has to run base fix-up steps; it never forbade a child adding packages, and no such rule exists (owner, : a child Containerfile may add packages, always). Desktop idea: thin repo on top of the debian-bootc base image through the shared full-pipeline, like DaemonCores-VE (pipeline.yml 72 lines, FROM ghcr.io/daemoncores/debian-bootc:latest at Containerfile.base:20). No repo created.

- 2026-11-01 : single secret named PIPELINE_PAT (classic token: scopes repo and write:packages, because GHCR does not accept fine-grained tokens per GitHub docs); the image pull/push keeps its github.token fallback. Product APT repository made implicit through the template Containerfile.base consuming the build-args the CI already derives (apt_url, key hash), skipped when they are empty. The CI rename stays uncommitted until the PIPELINE_PAT secret is confirmed to exist, because a push would break the dispatch and secret generation until then. TCG drop-in renamed zz-ci-tcg-timeout.conf (systemd orders drop-ins by file name across directories).

- 2026-11-01 : hold the PIPELINE_PAT commit until the official docs say whether GHCR push/pull works with GITHUB_TOKEN + `packages: write`
- 2026-11-01 : GHCR login/push/pull use github.token only (env var GHCR_TOKEN); PIPELINE_PAT becomes a fine-grained PAT (Secrets RW, Actions RW) used only to write secrets and dispatch; why: docs say GITHUB_TOKEN publishes packages of the workflow repo and both packages are already linked to their repos; classic repo+write:packages no longer needed. Caveat: a new product repo's first push creates the package linked to it; a package first pushed by hand elsewhere would need Manage Actions access.
- 2026-11-01 : answer = fine-grained PIPELINE_PAT, Secrets RW + Actions RW (+ Metadata read implicit); why: decision, no question needing a change.
- 2026-11-01 : image_test now reads /dev/null; why: reproduced that the harness drained the tags of the test loop, so iso_arm64 was never pushed (DEBUG.md Tick 28).
- 2026-11-02 : committed the PIPELINE_PAT rename + GHCR on github.token (owner stored the token); ISO size probe switched to skopeo inspect --raw (podman manifest inspect prints manifests:null on a single image, reproduced).

- 2026-11-02 : the Pages/APT URL keeps the repository name case in the path (only the host part is lowercased, as GitHub Pages hosts are case-insensitive but paths are not); `hash.sh` already did, `full-pipeline.yml` did not.

- 2026-11-02 : the bootc-image-builder payload flag is `--installer-payload-ref` (renamed upstream, proven against the image the runner pulls); the builder stays on `:latest` as before, so a future rename will surface as a CI failure of the ISO job.

- 2026-11-02 : PyYAML is installed by the shared lint workflow because the shared gate scripts (`check_tests_manifest.py`, `check_build_context.py`) import it and the runner's Python has none.
- 2026-11-02 : the pending work is audited in parallel with the pipeline debugging, through a point registry (one agent per point, max 4 running); no waiting on a run to start the audit.

- 2026-11-02 : the ISO build needs a default root filesystem declared by the image itself; run 41367152611 failed on its absence (DEBUG.md Tick 31).
- 2026-11-02 : the default resolvers live in the ifupdown2 deb of the debian-bootc image, not in any CI workflow — one DNS_DEFAULT_V4/DNS_DEFAULT_V6 declaration atop ifupdown2-autoconf, emitted as dns-nameservers into the DHCP-answered stanzas; value Cloudflare primary, Google secondary (Mullvad closed). CI carries no resolver setting (grep proven), so / resolve with the single debian-bootc change.

- 2026-11-02 PROPOSAL, unconfirmed: the `apt2ostree` premise is closed with verifiable sources: the tool bootstraps images from package lists (debootstrap-like, aptly lockfile + ninja, input never an existing OCI image) [src: url: https://github.com/stb-tester/apt2ostree]; the bootc docs name `apt`/`dnf` at container build time as the default package-manager usage [src: url: https://raw.githubusercontent.com/containers/bootc/main/docs/src/bootc-package-managers.7.md]; the ISO payload flag is `--installer-payload-ref` ("bootc installer payload ref") in the upstream CLI source [src: url: https://raw.githubusercontent.com/osbuild/image-builder/main/cmd/image-builder/bib_cmd.go] and embeds a second clean container into the squashfs for offline installs [src: url: https://osbuild.org/docs/developer-guide/projects/image-builder/advanced/bootc/isos/]. Full page: debian-bootc wiki `iso-installer-design`. The ISO workflow is already on that model (`iso-builder.yml:157`, `:160`).
- 2026-11-02 (, ; registry /): the installer caption assets live only in debian-bootc — `assets/installer/` — DaemonCores-CI holds no SVG copy and `scripts/inject-iso.sh` has no svg reference at all (grep proven), so these two [CI] corrections resolve to the debian-bootc asset work. The theme part (black text light, white dark) is BLOCKED pending a project decision, with the proof recorded in the debian-bootc wiki: librsvg drops every CSS `@media` block ("FIXME: at the moment we ignore media queries", `rsvg/src/css.rs` on main [src: url: https://gitlab.gnome.org/GNOME/librsvg/-/raw/main/rsvg/src/css.rs]; local librsvg 2.63.3 render of a media-query test SVG kept the base black rule only, red 0 px / green 0 px), so an in-SVG prefers-color-scheme is a silent no-op and base-black text would be unreadable on the dark ground (1.26:1). The sound fix is `-dark.svg` companions selected at runtime by bootc-installer (`views/tour.py` overlay patch) — recorded as the decision needed in the debian-bootc wiki. Asset items verified: no grid/pattern in the 4 SVGs, transparent background, title underlined in carmine `#d70a53` (`complete.svg:25`, `ready.svg:25`, `containerized.svg:26`), `xmllint --noout` clean.

- 2026-11-02: a re-arming CI monitor loop reads the issues and resumes the registry; a durable unattended monitor would be a scheduled workflow, not yet started.
: the image content hash includes the local files the Containerfile copies (`scripts/context_hash.py`, used by `ci_image_hash`): without it a change under `src/` was never built, which is also why jobs "skipped as unchanged" despite a rebuilt expectation. One rebuild of every image follows, by design. A Containerfile copying nothing local keeps the former formula, so the parity test with the former workflow step stays valid. Files matched by `.dockerignore` inside a copied directory are still hashed (over-invalidation only, never a missed rebuild).
- 2026-11-02: the apt2ostree premise is closed by sources (bootstraps from package lists, never from an existing OCI image); dark/light SVG needs `-dark.svg` variants plus a `tour.py` overlay patch (librsvg ignores `@media`, proven), verifiable only in a real installer run.
- 2026-11-02 (/, registry P020/P021/P181/P182): the only live issue writers are the broken-build tracker — build-one-deb.yml `Flag broken build` / `Close broken-build issue on success` and the single-job twin build-deb/build-all.sh `issue()`; already English (commit 3bcdecd) and auto-closed on recovery (build-one-deb.yml:259). The suspicious-pipeline image-guard issue write was already gone with dd6eae1 (content-hash skip), so the stale `issues: write` grant in bootc-build.yml:205 was removed (least privilege). Noise fixed: a repeat failure no longer appends a comment per run — the issue body is PATCHed with the latest failing run link; first failure still creates one English issue; recovery keeps its single closing comment. Proof: tests/issues_api.py (fake GitHub Issues API), tests/test_builder_workflow.py, tests/test_build_all.py; suite 242 passed. Outward state (read-only gh, 2026-11-02): no open CI issue needs translation or closing — debian-bootc #43 is a human feature request, not CI output; every CI-written issue (#13-#57) is closed and English-titled; the only French leftovers are closed #7, #8, #9, translation is a pending arbitration and CI can no longer produce French.
- 2026-11-02: a re-arming CI monitor loop reads the issues and resumes the registry; a durable unattended monitor would be a scheduled workflow, not yet started.
- 2026-11-02: a re-arming CI monitor loop reads the issues and resumes the registry; a durable unattended monitor would be a scheduled workflow, not yet started.
- 2026-11-02 : the sign/nosign split becomes ONE common image per variant; the signature-enforcement mode is chosen at install by the bootc-installer step (kernel argument), the same install-time model as the GPU profile. Scope kept from /: nosign only turns module signature enforcement off, Secure Boot and EFI signatures stay for everyone, never a hardcoded SECURE_BOOT=1. Work is OPEN (lever L1), scheduled right after the ISO fix; design to be written in OPTIMIZATION.md before code.
- 2026-11-02: one batched pkexec is reserved for the final rootful bootc-image-builder proof run of the ISO. Why: minimize privilege prompts.

- 2026-11-02: contradiction rule: when two decisions conflict, the most recent one wins, and no validated fix may be undone. DNS defaults were first re-reverted (56a74c1) then superseded by the final decision (1efaf96): user DNS is never forced, DHCP provides them.
- 2026-11-02 : debian-bootc is finished before DaemonCores-VE work resumes.
- 2026-11-02 : owner rules: never force user DNS (DHCP only); 4k and 16k images both carry all packages, U-Boot vs GRUB is chosen at install / `.img` creation; adding packages on an established install (apt2ostree need) remains required; GPU closed as is. Handoff entries are kept minimal from now on.

## 2026-11-11 — Installer ISO model: container-live, never Anaconda (owner, standing)
The installer ISO boots the bootc container itself as the live environment (dracut live squashfs of the ISO container, container kernel/initrd, live kargs) and runs the bootc-installer wizard. The upstream `--type iso` anaconda payload pipeline is structurally unusable on Debian (no anaconda package/repo exists there) and is NOT a model; the comment in iso-builder ("no Anaconda, no kickstart") is the standing decision. Any manifest evidence of org.osbuild.anaconda stages in an ISO build = an implementation bug to remove, not a design direction.
