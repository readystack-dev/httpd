# Provenance — Apache httpd (`2.4.71-CE-ubuntu24.04-r6`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/apache/httpd
- Revision built: `2.4.71` (commit `4554c7436049b6a68bfee7fbae32fc5ced666355`)
- Source tree: `d036c14b10e548c79c0adfc66eb5b5601b7a1b94b3e70de58cb7620e784cb2eb` over 5548 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-c`; base image `scratch + a chiselled Ubuntu 24.04 runtime (vendored/chisel/slices.txt, packages.tsv)`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1796178215` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/httpd:2.4.71-CE-ubuntu24.04-r6` — index digest `sha256:2d81adccea8136dc607edc18e61f9433089938d8728c4d1137893f24888d5817` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:a48d9e9563bc4e0addde633d074450703c357ad1dfb365cc69a716488dac6553` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/httpd:2.4.71-CE-ubuntu24.04-r6`

## Pinned inputs, and why

- 22 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 3, image digests 2, dependency versions readystack sets 2, pins in the kit's dockerfiles 5, readystack's build engine 6, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-httpd-2.4.71-CE-ubuntu24.04-r6.trail.json`, published beside this archive and signed with the release key (`ReadyStack-httpd-2.4.71-CE-ubuntu24.04-r6.trail.json.sigstore`), and readable at https://readystack.dev/products/httpd/trail/2.4.71-CE-ubuntu24.04-r6.

