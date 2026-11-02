# DaemonCores-CI

DaemonCores-CI holds the reusable GitHub Actions workflows, composite actions and shell tooling used to build the DaemonCores bootc operating-system images. Product repositories keep their own Containerfiles, package manifests, tests and release triggers; this repository centralises the pipeline implementation, including the shared deb packaging helpers (`scripts/deb_helpers.sh`, `scripts/apply_overlays.sh`) consumed by `DaemonCores-VE`.

## Documentation
* [Pipeline](Pipeline) — stages, image variants, package waves, upstream tracking, release channels
* [Caller-Guide](Caller-Guide) — repository contract, minimal caller workflow, secrets
* [Workflows-Reference](Workflows-Reference) — inputs, secrets and outputs of every reusable workflow
* [Actions-Reference](Actions-Reference) — inputs and outputs of every composite action
* [Shared-Checks](Shared-Checks) — the generic lint and test scripts shared by the callers
* [Reference-Python](reference/Reference-Python) / [Reference-Shell](reference/Reference-Shell) — generated from the sources

## Handoff
* [Handoff-Current-State](Handoff-Current-State)
* [Handoff-Changes](Handoff-Changes)
* [Handoff-Dev-Flow](Handoff-Dev-Flow)
* [Handoff-Features](Handoff-Features)
* [Handoff-File-Map](Handoff-File-Map)
* [Handoff-Known-Issues](Handoff-Known-Issues)
* [Handoff-Configuration](Handoff-Configuration)
* [Handoff-Decisions](Handoff-Decisions)

## Design
* [Design](Design)
