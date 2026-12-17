# Standalone validation — MewdyFX 1.0.1041

Developer-reported acceptance, 17 December 2026.

| Device | Target firmware / test plan | Result |
| --- | --- | --- |
| Akai Force | 3.11.0 | PASS — no problems reported |
| MPC One (Gen2) | 3.11.0 | PASS — no problems reported |

FMooP confirmed that the new version runs without problems on both devices. Firmware 3.11.0 is the previously specified test configuration; the final confirmation did not separately restate the firmware number. No item-by-item results, measured CPU figures, automation-specific results or test duration were supplied with that confirmation.

The tested version is the published unified maintenance release [1.0.1041](https://github.com/Fmoop/MewdyFX/releases/tag/v1.0.1041). Its standalone archive was prepared from 1.0.1040 with only two version metadata files changed; internal DSP binaries remain Build 1040. See [checksums](SHA256SUMS.txt) and [device reports](tested.json).

Windows functional acceptance is documented separately in [TESTING-WINDOWS.md](TESTING-WINDOWS.md). Official SDK and OpenMPC catalog validation of 1.0.1041 remain unconfirmed at the time of this report; catalog latest is 1.0.1040.
