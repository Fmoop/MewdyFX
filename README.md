# MewdyFX by FMooP

Eight stereo pedals in a single insert. Arrange 46 models on a touch-friendly board and use eight Q-Links per effect. MewdyFX is free to use and the DSP source is private.

**Build 1040 · Version 1.0.1040** targets **MPC and Force firmware 3.11** and uses the [Akai MPC Plugin Builder SDK 1.2](https://github.com/inmusic-software/mpc-plugin-builder-sdk). The SDK's standalone minimum is MPC OS 3.10.1. FMooP tested this build on **MPC One (Gen2)** and **Akai Force**, both running **firmware 3.11.0**, on 16 December 2026. See [validation](#validation) for current test coverage.

**Windows maintenance update: 1.0.1041 RC1** (16 December 2026). Fixes disappearing GLOBAL division controls in MPC Desktop. Standalone hardware remains on 1.0.1040. The current Windows release is now published in the dedicated [MewdyFX-Windows repository](https://github.com/Fmoop/MewdyFX-Windows). This repository remains the standalone MPC/Force release channel. The RC1 is a package-only skin update; its DSP binaries remain Build 1040. FMooP confirmed all 10 final functional checks on Windows 11 with MPC Desktop 3.11.0 on 16 December 2026.

| Platform | Version | Download |
| --- | --- | --- |
| Standalone MPC and Force, ARM32 and ARM64 | 1.0.1040 (stable) | [Hardware SDK ZIP](https://github.com/Fmoop/MewdyFX/releases/download/v1.0.1040/MewdyFX-1.0.1040-mpc-sdk.zip) |
| MPC Desktop on Windows x64 | 1.0.1041 RC1 (Windows maintenance package) | [Windows maintenance ZIP](https://github.com/Fmoop/MewdyFX-Windows/releases/download/v1.0.1041-rc1/MewdyFX-1041-Windows-x64-RC1.zip) |
| MPC Desktop on Windows x64 | 1.0.1040 (legacy rollback, retained temporarily) | [Windows rollback ZIP](https://github.com/Fmoop/MewdyFX/releases/download/v1.0.1040/MewdyFX-1040-Windows-x64.zip) |

[Release downloads](https://github.com/Fmoop/MewdyFX/releases/tag/v1.0.1040) · [Windows releases](https://github.com/Fmoop/MewdyFX-Windows/releases) · [RC1 SHA-256](https://github.com/Fmoop/MewdyFX-Windows/blob/main/SHA256SUMS.txt) · [Native Windows test report](https://github.com/Fmoop/MewdyFX-Windows/blob/main/TESTING-WINDOWS.md)

[OpenMPC listing](https://open-mpc.github.io/#p=mewdyfx) · [Release and checksums](https://github.com/Fmoop/MewdyFX/releases/tag/v1.0.1040) · [Changes](CHANGELOG.md) · [Support](https://github.com/Fmoop/MewdyFX/issues)

![Build 1040 TIME page, standalone SDK preview](media/mewdyfx.png)

## Upgrade from 1035

1. Save a copy of each project and back up your plugin folder and presets. Close the host or shut down the device before removing storage.
2. Build 1035 was called **MewdyFX Force**. If installed by Plugin Manager, remove that installation in the manager after backing it up. For a manual installation, move the complete folder `MewdyFX - VST - MewdyFX Force` outside all plugin search paths. Check every mounted plugin drive.
3. Install 1040 once. It appears as **MewdyFX** by **FMooP** in `FMooP - VST - MewdyFX`. Both builds use UID `MwF2`. Leaving both folders installed can cause duplicates. The new folder may require manual cleanup of the old one.
4. Load a copy of your old project at low monitor volume. Check pedal order, parameter values and automation. Save under a new name and reopen it. To roll back, remove 1040 using the same method you installed it with and restore your original project and [1035](https://github.com/Fmoop/MewdyFX/releases/tag/v1.0.1035).

## Standalone installation

Enable External Plugin Support under Preferences → Enhancements (Beta) and restart as prompted. With OpenMPC Plugin Manager, enable closed-source listings and check that MewdyFX shows **1.0.1040** before installing. If it still lists 1035, use the hardware ZIP or wait for the next catalog refresh.

For a manual install, extract the hardware ZIP on your computer. Place its complete folder on your SD card or USB drive so that `VST2 Plugins/FMooP - VST - MewdyFX/plugin.json` exists. Keep the drive mounted during use. Choose MewdyFX as an insert and enable a pedal. Use only one installation method.

![Build 1040 pedalboard, SDK preview](media/board.png)

## MPC Desktop on Windows x64

Close MPC Desktop (target version 3.10.2 or later on Intel or AMD). Back up your projects, presets and current plugin folder. Download the Windows maintenance ZIP above for the GLOBAL rendering fix. It is the tested RC1 package, now published separately in [MewdyFX-Windows](https://github.com/Fmoop/MewdyFX-Windows/releases/tag/v1.0.1041-rc1). Move the old plugin folder outside the search path and extract the Windows ZIP into `Documents\MPC 3\VST2 Plugins\` under the actual Windows Documents folder. Keep the entire plugin folder together, including the shared ARM files. Reopen MPC and use **Tools → Rescan 'External' Plugins** if needed. The DLL is unsigned. This package is designed for MPC Desktop and does not include VST3. Keep only one version installed (UID `MwF2`). If the RC1 causes problems, close MPC Desktop and restore the backed-up 1040 installation. Use a copy of your project for testing.

![Build 1040 SPACE page, MPC Desktop SDK preview](media/windows.png)

## 46 models across eight blocks

| Block | Models | Examples |
| --- | ---: | --- |
| COMP | 6 | Studio, Optical, Multiband, Gate / Expander |
| PITCH | 6 | Dual, Detune, Double Tracker, Intelligent Harmony |
| BOOST | 3 | Clean, Treble, Mid |
| DRIVE | 4 | Soft, Tube, Warm, Transparent |
| DIST | 4 | Hard, Fuzz, Fold |
| MOD | 7 | Chorus, Flanger, Phaser, Rotary |
| TIME | 8 | Stereo, Tape, Reverse, Multihead |
| SPACE | 8 | Hall, Plate, Shimmer, Ambient |

Use **INIT** to restore the current model's starting values. **GLOBAL** sets input and output gain, master mix, limiter, bypass, manual tempo and divisions. TIME and SPACE have separate trails switches.

![Routing page, SDK preview](media/route.png)

## Hear the effect order

The [archived 1035 demo](https://github.com/Fmoop/MewdyFX/blob/v1.0.1035/media/MewdyFX-Demo.mp4) and [audio comparison](https://raw.githubusercontent.com/Fmoop/MewdyFX/v1.0.1035/media/MewdyFX-AB.mp3) demonstrate a dry loop, Tube → Tape → Plate, then Tape → Tube → Plate. Each section lasts six seconds.

## Validation

- Build 1040 hardware and Windows packages passed the SDK layout checks. The Windows DLL passed host tests under Wine at 44.1, 48 and 96 kHz. On 16 December 2026, FMooP reported 10/10 successful native Windows x64 MPC Desktop functional checks, then identified a rendering issue affecting three GLOBAL controls. The Windows skin hotfix was subsequently confirmed to work without problems. The final versioned 1041 RC1 package subsequently passed all 10 developer-reported native functional checks on Windows 11 with MPC Desktop 3.11.0 on 16 December 2026, including the three corrected GLOBAL controls, preset recall and project state retention. See [Windows test details](https://github.com/Fmoop/MewdyFX-Windows/blob/main/TESTING-WINDOWS.md).
- A modified 1035 state loaded in 1040 with 322 matching parameter values and a byte-identical 14,272-byte chunk in ARM32 and ARM64 emulation. FMooP reports successful hardware tests on MPC One (Gen2) and Akai Force running firmware 3.11.0 on 16 December 2026. Back up your own projects before migrating.
- Local CPU stress tests on Linux x86-64 included a missed block deadline. No CPU figure for real MPC hardware is claimed. [Device reports](tested.json) apply to the exact versions listed there.

## Support and terms

[Report a problem](https://github.com/Fmoop/MewdyFX/issues/new) with your device, firmware, version, installation method, active models, pedal order and steps to reproduce. Please exclude serial numbers and private project material.

[Freeware terms](LICENSE.txt) · [Third-party notices](NOTICES.md). MewdyFX is an independent plugin.
