# changedetection.io 0.71.1 — ReadyStack release `0.71.1-CE-ubuntu24.04-r3`

Generated 2026-12-09 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/changedetection:0.71.1-CE-ubuntu24.04-r3` (linux/amd64). Index digest `sha256:709bcaa7a32531a9410b66180a3a33e4f7b6c568c8ecb4906c6919b996802f00` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:2b99c2b9dd22eebdead2f2bdd06b7c59d0f322c5eb8bbd0919623a809d95666a` [`TARGET_DIGEST.txt`].
- **Upstream:** changedetection.io 0.71.1 built from source at `0.71.1` of https://github.com/dgtlmoon/changedetection.io — upstream notes: https://github.com/dgtlmoon/changedetection.io/releases/tag/0.71.1 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `ubuntu:24.04`; runtime user `changedetection`.
- **Build:** `source-rebuild-python`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `0.71.1-CE-ubuntu24.04-r2`.

## What changed in this release

- Upstream version unchanged (0.71.1); ReadyStack rebuild.
- changedetection.io 0.71.1 is unchanged from the release this supersedes (0.71.1-CE-ubuntu24.04-r2); this release rebuilds it. Changes: locales moves from 2.39-0ubuntu8.12 to 2.39-0ubuntu8.13 (CVE-2026-136270); libc-bin moves from 2.39-0ubuntu8.12 to 2.39-0ubuntu8.13 (UBUNTU-CVE-2026-100290, UBUNTU-CVE-2026-115819, UBUNTU-CVE-2026-121758, UBUNTU-CVE-2026-124024, ...); libexpat1 moves from 2.6.1-2ubuntu0.8 to 2.6.1-2ubuntu0.9 (CVE-2026-139881, CVE-2026-141595, CVE-2026-141596, UBUNTU-CVE-2026-139881, ...); libicu74 moves from 74.2-1ubuntu3.2 to 74.2-1ubuntu3.3 (CVE-2025-5222, UBUNTU-CVE-2025-5222, USN-9584-1). Settings, ports and data volumes are those of 0.71.1-CE-ubuntu24.04-r2: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-09)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `changedetection` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/changedetection:0.71.1-CE-ubuntu24.04-r3` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** The web UI has no password by default. Set one under Settings before the port is reachable by anyone else: a user of the UI can make the container fetch URLs and read the results.
- **Before exposing this service:** Keep ALLOW_IANA_RESTRICTED_ADDRESSES unset unless you need to watch internal services; enabling it lets UI users probe your private network through the container.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:2b99c2b9dd22eebdead2f2bdd06b7c59d0f322c5eb8bbd0919623a809d95666a`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 3 of 3 use cases passed (3 authored) against the running image [`docs/validation/test-results.json`].
- The cases are `GET /` (200), `GET /queue-status` (200), `GET /worker-health` (200); the suite checks nothing else.

## Known issues

- **high** (upstream): Unauthenticated access by default [`RSD-changedetection-d3aad2ef9a`]
- **low** (ReadyStack package): The image sets LC_ALL=en_US.UTF-8 but contains no en_US.UTF-8 locale (only C, C.utf8 and POSIX), so the setting has no effect and every start logs a locale warning [`RSD-changedetection-c9e343024f`] (carried from `0.60.9-CE-ubuntu24.04-r1`, recorded there as `RSD-changedetection-8f2c10b649`)
- **low** (ReadyStack package): The Fetch Method choice offers WebDriver Chrome/Javascript, but the image lacks the Python imaging library (PIL) that fetcher needs: a watch set to it fails every check with `No module named 'PIL'` [`RSD-changedetection-971e084388`] (carried from `0.60.9-CE-ubuntu24.04-r1`, recorded there as `RSD-changedetection-8f2c10b649`)

## Defects fixed

- 3 problems found before release and fixed before it shipped (3 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/changedetection:0.71.1-CE-ubuntu24.04-r3
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

