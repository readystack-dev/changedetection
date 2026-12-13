# changedetection.io 0.71.1 — ReadyStack release `0.71.1-CE-ubuntu24.04-r4`

Generated 2026-12-13 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/changedetection:0.71.1-CE-ubuntu24.04-r4` (linux/amd64). Index digest `sha256:90b5b620465aa6460c2cb1c852a519d8afad4548cad68072340cc34d64568461` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:4c0cce73c01725998198ee056aad7ad690129d50a9f1498c3000d59d43d93040` [`TARGET_DIGEST.txt`].
- **Upstream:** changedetection.io 0.71.1 built from source at `0.71.1` of https://github.com/dgtlmoon/changedetection.io — upstream notes: https://github.com/dgtlmoon/changedetection.io/releases/tag/0.71.1 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `ubuntu:24.04`; runtime user `changedetection`.
- **Build:** `source-rebuild-python`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `0.71.1-CE-ubuntu24.04-r3`.

## What changed in this release

- Upstream version unchanged (0.71.1); ReadyStack rebuild.
- changedetection.io 0.71.1 is unchanged from the release this supersedes (0.71.1-CE-ubuntu24.04-r3); this release rebuilds it. Changes: gcc-14-base moves from 14.2.0-4ubuntu2~24.04.1 to 14.2.0-4ubuntu2~24.04.2 (CVE-2026-102010, UBUNTU-CVE-2026-102010). Settings, ports and data volumes are those of 0.71.1-CE-ubuntu24.04-r3: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-13)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `changedetection` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/changedetection:0.71.1-CE-ubuntu24.04-r4` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** The web UI has no password by default. Set one under Settings before the port is reachable by anyone else: a user of the UI can make the container fetch URLs and read the results.
- **Before exposing this service:** Keep ALLOW_IANA_RESTRICTED_ADDRESSES unset unless you need to watch internal services; enabling it lets UI users probe your private network through the container.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:4c0cce73c01725998198ee056aad7ad690129d50a9f1498c3000d59d43d93040`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 3 of 3 use cases passed (3 authored) against the running image [`docs/validation/test-results.json`].
- The cases are `GET /` (200), `GET /queue-status` (200), `GET /worker-health` (200); the suite checks nothing else.

## Known issues

- **high** (upstream): Unauthenticated access by default [`RSD-changedetection-9946db65d2`]
- **low** (ReadyStack package): The image sets LC_ALL=en_US.UTF-8 but contains no en_US.UTF-8 locale (only C, C.utf8 and POSIX), so the setting has no effect and every start logs a locale warning [`RSD-changedetection-0ddcd25c27`] (carried from `0.60.9-CE-ubuntu24.04-r1`, recorded there as `RSD-changedetection-8f2c10b649`)
- **low** (ReadyStack package): The Fetch Method choice offers WebDriver Chrome/Javascript, but the image lacks the Python imaging library (PIL) that fetcher needs: a watch set to it fails every check with `No module named 'PIL'` [`RSD-changedetection-1dc4802105`] (carried from `0.60.9-CE-ubuntu24.04-r1`, recorded there as `RSD-changedetection-8f2c10b649`)

## Defects fixed

- 3 problems found before release and fixed before it shipped (3 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/changedetection:0.71.1-CE-ubuntu24.04-r4
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

