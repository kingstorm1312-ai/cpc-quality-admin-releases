# CPC Branch Planning — CN Release Contract

The existing repository hosts two independent update channels. CN serves branch planning for all eligible external branches, initially the five Chau Thanh branches. Do not bind its identifiers to a particular location.

## Channel identity

| Field | ADMIN (unchanged) | CN |
|---|---|---|
| Manifest on main | update.json | cn-manifest.json |
| Manifest appId | cpc-quality-admin | cpc-branch-planning |
| Release tag | vMAJOR.MINOR.PATCH | cn-vMAJOR.MINOR.PATCH |
| ZIP asset | CPC-Quality-Admin.zip | CPC.Branch.Planning-MAJOR.MINOR.PATCH.zip |
| Main executable | CPC Quality Admin.exe | CPC Branch Planning.exe |
| Latest Release | Existing ADMIN behavior | Never mark as Latest |

CN manifest URL:
https://raw.githubusercontent.com/kingstorm1312-ai/cpc-quality-admin-releases/main/cn-manifest.json

ADMIN continues to use its existing manifest and RELEASE_CONTRACT.md unchanged. Do not migrate, rename, or overwrite ADMIN assets, manifests, tags, or local state.

## CN manifest

Reuse manifest schema version 1: schemaVersion, appId, version, releaseTag, assetName, sha256, mandatory, notes. The appId is cpc-branch-planning. The releaseTag and assetName must match the exact CN version and the published asset. SHA-256 must match the exact ZIP.

Version 0.0.0 with empty releaseTag, assetName and sha256 is an intentionally inactive channel, not an installable update. CN starts normally and does not attempt a download while inactive. The first genuine CN release is planned as cn-v1.0.0.

## Release sequence

1. Reuse the existing local build/release skill and workflow, with an explicit CN target. Keep the ADMIN target unchanged.
2. Build the standalone CN application, package only its release-managed files, and calculate the SHA-256 of the final ZIP. Never publish source or local secrets.
3. Publish the CN tag and ZIP on GitHub with make_latest=false. Do not alter existing ADMIN releases or their Latest designation.
4. Verify the actual tag, asset and digest before publishing cn-manifest.json on main. Never update update.json during a CN-only release.
5. CN reads its own manifest directly, checks appId, newer semantic version, exact CN tag/asset, and SHA-256. It must never discover an update via releases/latest or fall back to ADMIN. ADMIN must not consume CN manifests or packages.
6. Reuse the existing external updater logic but target only the CN installation directory, executable, process and release-managed files. Keep CN local state, cache, configuration and update staging separate from ADMIN; preserve .secrets/, Cache/, Logs/ and Backups/ wherever applicable. Use separate installation directories. Retain the existing credential mechanism without exposing local secrets in this public repository.
7. If the manifest is inactive, malformed, unavailable, the identity or package is wrong, or download/hash verification fails, do not install the package. Keep the current application usable.

## Acceptance before first CN release

Confirm the existing ADMIN client remains compatible; publishing CN must not trigger an ADMIN update and publishing ADMIN must not trigger a CN update. Verify CN can install its own update without modifying ADMIN binaries or local state. The local source and release workflow still require implementation; this document does not authorize a fake release or claim that the updater is implemented.
