# Apache httpd 2.4.71 — ReadyStack release `2.4.71-CE-ubuntu24.04-r10`

Generated 2026-12-12 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/httpd:2.4.71-CE-ubuntu24.04-r10` (linux/amd64). Index digest `sha256:5c114807f87281a1fa393c577e65d708ffe8f8075442f109884709b1b9956fba` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:0255a8827d90813eba53015edcd3671997adaa2785b97502e5d4bb356c73c581` [`TARGET_DIGEST.txt`].
- **Upstream:** Apache httpd 2.4.71 built from source at `2.4.71` of https://github.com/apache/httpd — upstream notes: https://github.com/apache/httpd/releases/tag/2.4.71 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** none (`FROM scratch`): a chiselled Ubuntu 24.04 runtime, the files Canonical's chisel cut from Ubuntu's own packages (`vendored/chisel/slices.txt`, `vendored/chisel/packages.tsv`); runtime user `httpd`.
- **Build:** `source-rebuild-c`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `2.4.71-CE-ubuntu24.04-r9`.

## What changed in this release

- Upstream version unchanged (2.4.71); ReadyStack rebuild.
- Apache httpd 2.4.71 is unchanged from the release this supersedes (2.4.71-CE-ubuntu24.04-r9); this release rebuilds it. Changes: gcc-14-base moves from 14.2.0-4ubuntu2~24.04.1 to 14.2.0-4ubuntu2~24.04.2 (USN-9787-1); libgcc-s1 moves from 14.2.0-4ubuntu2~24.04.1 to 14.2.0-4ubuntu2~24.04.2 (USN-9787-1). Settings, ports and data volumes are those of 2.4.71-CE-ubuntu24.04-r9: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-12)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `httpd` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/httpd:2.4.71-CE-ubuntu24.04-r10` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** httpd runs as a non-root user on port 8080; it serves upstream's default page until you mount your own site.
- **Before exposing this service:** mod_ssl is built but not loaded: the shipped configuration serves plain HTTP only.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:0255a8827d90813eba53015edcd3671997adaa2785b97502e5d4bb356c73c581`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 2 of 2 use cases passed (2 authored) against the running image [`docs/validation/test-results.json`].
- The cases are `GET /` (200), `GET /index.html` (200); the suite checks nothing else.

## Known issues

- None found (reviewed by held semantic review (Claude) on 2026-12-12).

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/httpd:2.4.71-CE-ubuntu24.04-r10
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

