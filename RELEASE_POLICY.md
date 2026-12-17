# FMooP release policy — MewdyFX

Effective 17 December 2026. Applies to future MewdyFX releases. The same conventions may be adopted independently by other FMooP projects.

## Versioning

Use numeric MAJOR.MINOR.PATCH public versions (X.Y.Z), with no leading zeroes, following the [Semantic Versioning](https://semver.org/) principles: MAJOR for incompatible changes to the documented plugin interface/state contract, MINOR for backward-compatible features, PATCH for backward-compatible fixes. Keep the internal development build counter separate from the public product version.

The legacy patch sequence already includes 1.0.1035, 1.0.1040 and 1.0.1041. Do not renumber or overwrite historical packages. Continue with 1.0.1042 for a future compatible maintenance release; move to 1.1.0 when a compatible feature release warrants it. This is a migration policy, not a commitment to publish those versions.

OpenMPC's converted package manifest validator requires numeric X.Y.Z and param_compat equal to the major version. Do not assume a SemVer prerelease suffix is accepted as a catalog package version. Keep experimental builds private or in GitHub drafts until validated. If a public beta is required, use a unique numeric package version with the GitHub pre-release flag, document the channel, and satisfy the complete catalog package requirements. Never replace a published beta's binaries with different bytes under the same version; allocate a new version for changed payloads. Prefer private RC testing followed by a single public stable release.

## Naming and identity

- Developer/manufacturer: FMooP; product: MewdyFX; catalog ID: mewdyfx; plugin UID: MwF2 (4d774632).
- GitHub tag: vX.Y.Z; title: MewdyFX X.Y.Z by FMooP.
- SDK archive: MewdyFX-X.Y.Z-mpc-sdk.zip; Windows archive: MewdyFX-X.Y.Z-windows-x64.zip; checksum file: SHA256SUMS.txt.
- Align package version, GitHub tag, archive filenames, documentation and catalog-converted manifest. Where the SDK requires a four-component version.xml, use its documented mapping to the same release; do not blindly force all fields to identical string formats.
- Preserve UID, parameter order, reserved parameter IDs and preset/project state compatibility for compatible updates. A change to these requires deliberate migration planning.
- A package-only maintenance update may reuse existing DSP binaries. Record the internal DSP build separately and do not claim a recompilation. 1.0.1041 is an example, with internal DSP build 1040.

## GitHub and OpenMPC

The canonical combined release repository is [Fmoop/MewdyFX](https://github.com/Fmoop/MewdyFX). Every public release in this catalog-linked closed-source repository, including GitHub pre-releases, must include exactly one valid *-mpc-sdk.zip. The SDK archive contains one correctly named plugin folder with plugin.json, the SDK-required skin and binary files, and no custom install/uninstall scripts. When Windows is supported, attach its separate ZIP to the same release, plus SHA256SUMS.txt. Never upload the outer release kit, source archives or private keys. Do not create a Windows-only public release in the catalog-linked repository. A dedicated Windows repository, if used, must remain outside the standalone catalog release stream and be documented clearly.

The catalog converts SDK archives and validates the resulting packages. Its numeric version, architecture, checksums, plugin identity and other checks must pass. See [catalog specification](https://github.com/open-mpc/mpc-vst-plugins/blob/main/docs/CATALOG_SPEC.md) and [closed-source distribution](https://github.com/open-mpc/mpc-vst-plugins/blob/main/docs/CLOSED_SOURCE.md). Issue [#1699](https://github.com/open-mpc/mpc-vst-plugins/issues/1699) documents why the missing SDK ZIP in the previous Windows-only release failed validation.

## Release quality gate

Before public stable publication:

1. Freeze the candidate; preserve private source and build inputs (or document a package-only exception and its exact binary provenance). Archive them securely with a second backup.
2. Check versions, safe archive paths, inventory, referenced files, architecture, exported entry points, plugin identity, parameter/state compatibility and package differences.
3. Run official SDK validation and local OpenMPC conversion/validation on the final SDK archive where supported; record tool versions, results and any warnings. Do not substitute informal layout checks for an official validator.
4. Test supported platforms using the exact candidate bytes: detection, all pages, controls, effects, INIT, preset save/recall, project reopen, compatibility and relevant regression checks. Record device/OS/host version, date, results and limitations. Byte-identical payloads may inherit precisely scoped functional evidence with their matching checksum documented.
5. Record performance, automation, long-duration testing and ABI/GLIBC results where applicable; distinguish missing measurements from failures. Do not claim unrun tests.
6. Generate SHA-256 digests for every release asset ZIP and independently verify the upload. Prepare README, CHANGELOG, test reports and release notes; add tested.json entries only for the exact standalone versions/devices actually tested.
7. Save a draft and inspect the tag, three expected assets for a unified release, single SDK ZIP and stable/pre-release flags. Keep the prior verified release available. Publish only once the quality gate is met; document any explicit exception, including its scope and risk.
8. After publishing, verify the release assets and catalog build separately. Confirm the actual catalog entry's latest version and channel, architecture assets and test status. Monitor validation issues; a successful GitHub upload does not prove catalog acceptance.

## Immutability and correction

Do not replace a published version's package with different bytes or move its tag. Use a new version for changed artifacts, keep checksums and test history, and document corrections. Metadata-only documentation corrections are allowed. If a release must be withdrawn, preserve the rollback version and coordinate with catalog maintainers rather than silently replacing binaries.

## Current release exception

1.0.1041 was already published as a regular GitHub release on 17 December 2026 before final standalone hardware acceptance and official SDK/catalog validation were confirmed. The Windows payload has confirmed functional acceptance by digest identity. The standalone package reuses the 1040 binaries and UI with version metadata changes. FMooP subsequently confirmed standalone 1.0.1041 on both Akai Force and MPC One (Gen2) on 17 December 2026. Official SDK and catalog validation are not yet confirmed. The original publication exception remains documented and does not waive the gate for future releases.
