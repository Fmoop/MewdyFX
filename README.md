# MewdyFX by FMooP

Eight stereo pedals in a single insert. Arrange 46 models on a touch-friendly board and use eight Q-Links per effect. MewdyFX is free to use and the DSP source is private.

**Version 1.0.1041 — Unified Maintenance Edition** was published on 17 December 2026 for standalone MPC, Akai Force (ARM32 and ARM64), and MPC Desktop on Windows x64. It targets firmware **3.11.0** and is packaged on the [Akai MPC Plugin Builder SDK 1.2](https://github.com/inmusic-software/mpc-plugin-builder-sdk) basis. This is a package-only maintenance release: internal DSP binaries remain Build 1040. The standalone SDK archive differs from 1040 only in its two version metadata files; Windows contains the tested GLOBAL rendering fix.

| Platform | Version | Download |
| --- | --- | --- |
| Standalone MPC and Force, ARM32 / ARM64 | 1.0.1041 | [Hardware SDK ZIP](https://github.com/Fmoop/MewdyFX/releases/download/v1.0.1041/MewdyFX-1.0.1041-mpc-sdk.zip) |
| MPC Desktop on Windows x64 | 1.0.1041 | [Windows ZIP](https://github.com/Fmoop/MewdyFX/releases/download/v1.0.1041/MewdyFX-1.0.1041-windows-x64.zip) |
| Both platforms — rollback | 1.0.1040 | [Previous release](https://github.com/Fmoop/MewdyFX/releases/tag/v1.0.1040) |

**Validation status:** Windows 1.0.1041 is byte-identical to the RC1 archive that passed all ten native functional checks on Windows 11 with MPC Desktop 3.11.0. On 17 December 2026, FMooP also confirmed that standalone 1.0.1041 runs without problems on Akai Force and MPC One (Gen2). See [standalone test report](TESTING-STANDALONE.md). GitHub lists 1041 as a regular release. The earlier [catalog validation issue #1699](https://github.com/open-mpc/mpc-vst-plugins/issues/1699) is closed as of 21 December 2026; the currently displayed catalog version has not been independently confirmed. See [validation](#validation) for details.

[Release notes](https://github.com/Fmoop/MewdyFX/releases/tag/v1.0.1041) · [SHA-256 checksums](https://github.com/Fmoop/MewdyFX/releases/download/v1.0.1041/SHA256SUMS.txt) · [Checksum reference](SHA256SUMS.txt) · [Windows test report](TESTING-WINDOWS.md) · [Standalone test report](TESTING-STANDALONE.md) · [OpenMPC listing](https://open-mpc.github.io/#p=mewdyfx) · [Changes](CHANGELOG.md) · [Release policy](RELEASE_POLICY.md) · [Support](https://github.com/Fmoop/MewdyFX/issues)

![Build 1040 TIME page, standalone SDK preview](media/mewdyfx.png)

## Upgrade from 1035

1. Save a copy of each project and back up your plugin folder and presets. Close the host or shut down the device before removing storage.
2. Build 1035 was called **MewdyFX Force**. If installed by Plugin Manager, remove that installation in the manager after backing it up. For a manual installation, move the complete folder `MewdyFX - VST - MewdyFX Force` outside all plugin search paths. Check every mounted plugin drive.
3. Install the selected release once. It appears as **MewdyFX** by **FMooP** in `FMooP - VST - MewdyFX`. Both builds use UID `MwF2`. Leaving both folders installed can cause duplicates. The new folder may require manual cleanup of the old one.
4. Load a copy of your old project at low monitor volume. Check pedal order, parameter values and automation. Save under a new name and reopen it. To roll back to the original 1035 installation, remove the new version using the same method you installed it with and restore your original project and [1035](https://github.com/Fmoop/MewdyFX/releases/tag/v1.0.1035).

## Upgrade from 1040 / 1041 RC1

Back up projects, presets and the complete existing plugin folder. Close the host or shut down the device, remove the old folder from all plugin search paths and install only the package for your platform. Reopen a copy of a project, verify the state and save under a new name. The UID stays `MwF2`. Restore the backed-up folder and projects or use [1.0.1040](https://github.com/Fmoop/MewdyFX/releases/tag/v1.0.1040) if rollback is needed. Windows RC1 users already have the identical Windows payload.

## Standalone installation

Enable External Plugin Support under Preferences → Enhancements (Beta) and restart as prompted. With OpenMPC Plugin Manager, enable closed-source listings and check the offered version. Version 1.0.1041 is available directly on GitHub; if the manager still lists 1040, retain that hardware-tested release until 1041 is accepted by the catalog, or install the developer-tested 1041 SDK archive manually.

For a manual install, extract the hardware ZIP on your computer. Place its complete folder on your SD card or USB drive so that `VST2 Plugins/FMooP - VST - MewdyFX/plugin.json` exists. Keep the drive mounted during use. Choose MewdyFX as an insert and enable a pedal. Use only one installation method.

![Build 1040 pedalboard, SDK preview](media/board.png)

## MPC Desktop on Windows x64

Close MPC Desktop (target version 3.10.2 or later on Intel or AMD). Back up your projects, presets and current plugin folder. Download the unified release's Windows 1.0.1041 ZIP above for the GLOBAL rendering fix. Its contents are identical to the accepted RC1 archive. The separate [MewdyFX-Windows repository](https://github.com/Fmoop/MewdyFX-Windows) retains earlier Windows release history; use the unified release for the current package. Move the old plugin folder outside the search path and extract the Windows ZIP into `Documents\MPC 3\VST2 Plugins\` under the actual Windows Documents folder. Keep the entire plugin folder together, including the shared ARM files. Reopen MPC and use **Tools → Rescan 'External' Plugins** if needed. The DLL is unsigned. This package is designed for MPC Desktop and does not include VST3. Keep only one version installed (UID `MwF2`). If 1.0.1041 causes problems, close MPC Desktop and restore the backed-up 1040 installation. Use a copy of your project for testing.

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

| Check | Result as of 17 December 2026 |
| --- | --- |
| GitHub 1.0.1041 release and expected three assets | Published / confirmed |
| Archive and version metadata checks | Local preflight passed, as recorded in release notes |
| Windows 1.0.1041 SHA-256 | Matches the tested RC1 exactly |
| Native Windows 11 / MPC Desktop 3.11.0 | 10/10 functional checks passed on 16 December (identical RC1 payload) |
| Standalone 1.0.1040 on Force and MPC One (Gen2) / firmware 3.11.0 | Developer-reported PASS on 16 December |
| Standalone 1.0.1041 on Force and MPC One (Gen2) | Developer-reported PASS on 17 December; no issues reported |
| Official SDK validation of final 1.0.1041 | Not yet confirmed |
| OpenMPC catalog 1.0.1041 | Earlier validation issue #1699 closed; live listing not independently confirmed (21 December 2026) |
| CPU benchmark, automation-specific and long-duration stress testing | Not confirmed for 1.0.1041 |

The Windows functional report is [here](TESTING-WINDOWS.md). Historical 1040 SDK checks, Wine host tests at 44.1/48/96 kHz and ARM emulation preset compatibility checks apply to that build. In emulation a modified 1035 state loaded in 1040 with 322 matching parameter values and a byte-identical 14,272-byte chunk. A previous local CPU stress test on Linux x86-64 included a missed block deadline; no real MPC CPU figure is claimed. The 1040 catalog records a missing max_glibc declaration as a warning. [Device reports](tested.json) refer to the exact versions listed, not later packages. Back up your projects before upgrading.

## Support and terms

[Report a problem](https://github.com/Fmoop/MewdyFX/issues/new) with your device, firmware, version, installation method, active models, pedal order and steps to reproduce. Please exclude serial numbers and private project material.

[Freeware terms](LICENSE.txt) · [Third-party notices](NOTICES.md). MewdyFX is an independent plugin.

For bug reports, feature requests and troubleshooting, see [FMooP support guidelines](SUPPORT.md) and [GitHub Issues](https://github.com/Fmoop/MewdyFX/issues).
