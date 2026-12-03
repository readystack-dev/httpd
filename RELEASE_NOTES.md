# Apache httpd 2.4.71 — ReadyStack release `2.4.71-CE-ubuntu24.04-r8`

Generated 2026-12-03 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/httpd:2.4.71-CE-ubuntu24.04-r8` (linux/amd64). Index digest `sha256:86bdababc7606aaf7a467340178649d1fd53eaca15bd7643c6c8cfac57a80f21` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:3a4c0cac73938dfeb7a20bcea2007bd7452a4026421770407c264ae507b1ae75` [`TARGET_DIGEST.txt`].
- **Upstream:** Apache httpd 2.4.71 built from source at `2.4.71` of https://github.com/apache/httpd — upstream notes: https://github.com/apache/httpd/releases/tag/2.4.71 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** none (`FROM scratch`): a chiselled Ubuntu 24.04 runtime, the files Canonical's chisel cut from Ubuntu's own packages (`vendored/chisel/slices.txt`, `vendored/chisel/packages.tsv`); runtime user `httpd`.
- **Build:** `source-rebuild-c`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `2.4.71-CE-ubuntu24.04-r7`.

## What changed in this release

- Upstream version unchanged (2.4.71); ReadyStack rebuild.
- Apache httpd 2.4.71 is unchanged from the release this supersedes (2.4.71-CE-ubuntu24.04-r7); this release rebuilds it. Changes: libssl3t64 moves from 3.0.13-0ubuntu3.17 to 3.0.13-0ubuntu3.18 (USN-9466-1); libuuid1 moves from 2.39.3-9ubuntu6.6 to 2.39.3-9ubuntu6.7 (USN-9444-1); openssl moves from 3.0.13-0ubuntu3.17 to 3.0.13-0ubuntu3.18 (USN-9466-1). Settings, ports and data volumes are those of 2.4.71-CE-ubuntu24.04-r7: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-03)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `httpd` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/httpd:2.4.71-CE-ubuntu24.04-r8` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** httpd runs as a non-root user on port 8080; it serves upstream's default page until you mount your own site.
- **Before exposing this service:** mod_ssl is built but not loaded: the shipped configuration serves plain HTTP only.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:3a4c0cac73938dfeb7a20bcea2007bd7452a4026421770407c264ae507b1ae75`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 2 of 2 use cases passed (2 authored) against the running image [`docs/validation/test-results.json`].
- The cases are `GET /` (200), `GET /index.html` (200); the suite checks nothing else.

## Known issues

- None found (reviewed by held semantic review (Claude) on 2026-12-03).

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/httpd:2.4.71-CE-ubuntu24.04-r8
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

