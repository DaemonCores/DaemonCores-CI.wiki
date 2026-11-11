# Handoff — known issues

- **make-check lint drift (2026-11-11)**: `make admission` `pip install
  --upgrade` pulls fresh ruff/yapf; the upgraded versions flag 250 ruff
  findings and 5 yapf reformats on sources untouched since the last green
  run (same finding count on the pre-change tree) — the local `make check`
  gate is red WITHOUT a code regression. The yapf part is realigned
  (formatter-only commit); the ruff findings are owed a triage (rules
  drift vs genuine debt) before the next push that runs Lint.
- **manifest-expand variant gap**: the `{variant}` placeholder is not
 substituted inside the `deb-glob` template — harmless while DEB_GLOB
 is not used for artefact listing/waiting, owed when it is.
- **content-hash gap**: the build-deb content hash does not span
 `apply_overlays.sh` — a helper change is invisible to the hash; bump
 HELPERS_VER manually when the helper changes.
- **reprepro Limit field**: newer reprepro rejects the Limit field —
 the end-stage wraps publishes with `--ignore=unknownfield`
 (keeps working, but the wrapping matters if the invocation is copied
 elsewhere).
- **SSH diagnostics noise**: ci-ssh-debug stages exist from the
 boot-contract era (`c046b4d`, `1ef3504`, `e0d7420`); they are verbose
 and stay available on demand, not for routine runs.
- **OVMF varstore**: image-test excludes the snakeoil OVMF varstore and
 refreshes OVMF_DIR after install_deps — copying the test harness
 elsewhere needs the same care with the ovmf install order.
- **aardvark-dns**: hosts running the smoke tests keep stale aardvark
 instances holding :53 — `pkill aardvark-dns` before a test cycle.- **corrupt published bootc-installer deb (2026-10-31)**: the `.deb` served by the APT repo for `bootc-installer_3.0.0+git0290d4f+bootc8_all.deb` fails `gzip -t` on `data.tar.gz`; the artifact built in the same run is sound (different sha256), so the corruption happens between artifact and publish (`bootc-debs-end` / apt-repo-action cache). Origin not yet proven; see `DaemonCores-CI/DEBUG.md` Tick 8.
