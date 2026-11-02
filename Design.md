# Design — DaemonCores-CI

## Pipeline

```
full-pipeline.yml (change planning)
 ├─ upstream base rebuild (optional)
 ├─ package-builder images per architecture
 ├─ deb wave: bootc-debs-start → build-deb (×dependency waves)
 │ └─ build-deb sources scripts/deb_helpers.sh, exports CI_SCRIPTS,
 │ runs the product BUILD block (strict shell)
 │ └─ bootc-debs-end → signed APT repository (reprepro)
 ├─ Containerfile* variant discovery → bootc-build (registry cache)
 ├─ image-test boot validation (native amd64/arm64)
 ├─ publish → GHCR (per-arch images + multi-arch manifests)
 ├─ iso-builder (online/offline installers)
 └─ release / sign-image
```

## Shape philosophy

- Product repositories stay declarative: they declare Containerfiles
 and package manifests; every mechanical behaviour lives here once
 (helpers, builders, loops) and is reached through reusable workflows
 and exported variables (`CI_SCRIPTS`).
- Failure behaviour is explicit: overlay drift exits 3 with a summary
 annotation; a missing require-patch file fails its stage; a CI run
 that never reached a verdict is not green.
- The deb model is anchored on the manifest variants of the product
 YAML (one entry per package class); the helper library implements
 the mechanics, the manifest stays the dedup mechanism.