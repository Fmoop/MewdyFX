# MewdyFX release history

## 1.0.1041 · FMooP

Unified Maintenance Edition — published on 17 December 2026.

- One public package version for standalone MPC, Akai Force and MPC Desktop Windows x64.
- Standalone archive derived from the original 1.0.1040 SDK package; only plugin.json and version.xml changed. Existing ARM32 and ARM64 DSP binaries and standalone UI are retained.
- Windows package includes the GLOBAL DELAY L DIV, DELAY R DIV and MOD DIV rendering fix. Its SHA-256 matches the accepted Windows RC1 archive exactly.
- Preserved eight stereo effect engines, 46 models, 322 parameter positions, 61-frame rotary animations, UID `MwF2` and V8 state format. No DSP recompilation; internal DSP build remains 1040.
- Windows functional acceptance: 10/10 on Windows 11 and MPC Desktop 3.11.0, 16 December 2026. On 17 December 2026 FMooP confirmed that standalone 1.0.1041 runs without problems on Akai Force and MPC One (Gen2). Official SDK validation and catalog validation remain unconfirmed. The catalog still lists 1040 as latest on 17 December.
- Both platform downloads are attached to a single regular GitHub release containing exactly one SDK ZIP. The previous 1040 release remains available for rollback.

[Release and download](https://github.com/Fmoop/MewdyFX/releases/tag/v1.0.1041) · [Checksums](SHA256SUMS.txt) · [Windows test report](TESTING-WINDOWS.md) · [Release policy](RELEASE_POLICY.md)


## 1.0.1041 RC1 · FMooP

Historical Windows-only maintenance package, 16 December 2026. The separately published RC1 was removed from the catalog repository after validation rejected its missing SDK ZIP. The Windows archive was retained in the v1.0.1040 release and is now superseded by the identical Windows payload in the unified v1.0.1041 release.

- Fixed disappearing DELAY L DIV, DELAY R DIV and MOD DIV rotary controls on the GLOBAL page in MPC Desktop.
- Retained all 61 animation frames per rotary control, all 46 effect algorithms, all 322 parameter positions, UID `MwF2` and V8 preset state format.
- Package metadata updated to 1.0.1041; DSP binaries remain byte-identical to Build 1040 and retain their internal version. No DSP rebuild or Standalone skin change.
- FMooP confirmed the underlying Windows hotfix and subsequently the final versioned RC1 package: 10/10 functional checks passed on Windows 11 with MPC Desktop 3.11.0 on 16 December 2026. See [Windows test report](TESTING-WINDOWS.md).
- At the RC1 stage, standalone MPC and Force remained on 1.0.1040. The private source generator still needs to incorporate the fix before a full source-based rebuild.

[Release and download](https://github.com/Fmoop/MewdyFX/releases/tag/v1.0.1040) · [SHA-256](SHA256SUMS-1041-RC1.txt)

## 1.0.1040 · FMooP

FMooP tested this build on MPC One (Gen2) and Akai Force with firmware 3.11.0 on 16 December 2026.

Changes from the public 1.0.1035 release

- Updated packaging and validation with the Akai MPC Plugin Builder SDK 1.2, targeting firmware 3.11 for MPC and Force.
- New Windows x64 package for MPC Desktop. The hardware package still contains ARM32 and ARM64.
- Renamed the plugin from MewdyFX Force to MewdyFX and set the manufacturer to FMooP. The catalog ID `mewdyfx`, UID `MwF2` and 322 parameter positions are retained. [Read the folder migration steps](README.md#upgrade-from-1035) before upgrading.
- Right-sized delay and reverb buffers. At 44.1 kHz the ARM64 emulator recorded 2,226,496 bytes for 1035 and 1,111,552 bytes for 1040 at initialization, with allocations rounded to 16 bytes. Graphics, host memory, code and stack are excluded.
- Reduced repeated calculations for pitch and filter processing. Inactive effects skip processing once fades and tails finish.
- Added stereo-linked output protection for peaks above full scale. It works even with the optional limiter off. Overloaded audio may sound different. This is sample protection, not true-peak limiting.
- Preserved eight blocks, 46 models and the 61-frame animated controls.

## 1.0.1035

Build 1035 is packaged for distribution through OpenMPC. It includes 46 models across eight reorderable stereo blocks. All 11 pages use the same typeface and size. Colour-coded pedal switches, separate value and unit fields, and 61-frame paw controls make it easier to follow a parameter while turning a Q-Link.

The package uses the catalog version 1.0.1035. The on-device name remains MewdyFX Force, the UID remains MwF2, and the skin metadata remains 1.0.0.1035. If you have Build 1035 installed already, the audio and skin are the same.
