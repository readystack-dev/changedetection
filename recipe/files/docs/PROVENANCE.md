# Provenance — changedetection.io (`0.71.1-CE-ubuntu24.04-r2`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/dgtlmoon/changedetection.io
- Revision built: `0.71.1` (commit `e193e7d75c28651065bac40070994009e6d26f0e`)
- Source tree: `a40ea35f097ad402b7277b54fb10967bd46dd0fc1faed5f2b29d1a20ce663dcd` over 1366 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-python`; base image `ubuntu:24.04`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1796335237` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/changedetection:0.71.1-CE-ubuntu24.04-r2` — index digest `sha256:3a55d9c5d69bd205e7371012350ebb13a81fe8443ede9a7c46b1c62e19995729` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:8c2891942a7792b61f1f888a966eda12def0251fabdeaad52a84fa4284a23012` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/changedetection:0.71.1-CE-ubuntu24.04-r2`

## Pinned inputs, and why

- 33 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 2, image digests 1, language runtimes and toolchains 1, dependency versions readystack sets 20, pins in the kit's dockerfiles 3, readystack's build engine 2, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-changedetection-0.71.1-CE-ubuntu24.04-r2.trail.json`, published beside this archive and signed with the release key (`ReadyStack-changedetection-0.71.1-CE-ubuntu24.04-r2.trail.json.sigstore`), and readable at https://readystack.dev/products/changedetection/trail/0.71.1-CE-ubuntu24.04-r2.

