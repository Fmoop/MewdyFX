# MewdyFX

**Eight stereo pedals in one insert.** Pick a model for each block, turn pedals on and off, and swap their order on the touchscreen. Each effect page puts eight parameters on the Q-Links. Each block keeps its colour wherever it goes in the chain.

[Download MewdyFX 1.0.1035](https://github.com/Fmoop/MewdyFX/releases/download/v1.0.1035/MewdyFX-1.0.1035-mpc-sdk.zip) · [Watch the 18-second demo](media/MewdyFX-Demo.mp4) · [Listen to the comparison](https://raw.githubusercontent.com/Fmoop/MewdyFX/v1.0.1035/media/MewdyFX-AB.mp3) · [Report a problem](https://github.com/Fmoop/MewdyFX/issues)

![MewdyFX Tape delay with eight Q-Link controls and the pedal switches](media/mewdyfx.png)

## Hear what the order changes

Listen to the repeats at the end of the phrase. With drive first, Tape echoes the driven sound. With Tape first, each repeat hits the drive stage alongside the next note.

| Time | Active signal path |
| --- | --- |
| 0–6 s | Dry loop, all pedals off |
| 6–12 s | Tube → Tape → Plate |
| 12–18 s | Tape → Tube → Plate |

The same 100 BPM loop plays at matched loudness in all three sections. The audio was rendered offline with the ARM32 plugin under emulation. The images show the Build 1035 skin in a browser preview.

To try it, enable **DRIVE**, **TIME** and **SPACE** on PEDAL. Choose Tube with 49% drive and 70% mix, Tape at 300 and 450 ms with 40% feedback and 35% mix, and Plate at 17% mix. Open ROUTE and put TIME in slot 4 to swap it with DRIVE in the default order. Leave SPACE last.

![Pedalboard with three effects active](media/board.png)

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

![Routing view with TIME in slot four and DRIVE in slot seven](media/route.png)

## Install on standalone hardware

MewdyFX is a free, closed-source stereo insert for **MPC OS 3.10.1 or later** with External Plugin Support enabled. Build 1035 appears on the device as **MewdyFX Force**. This name and the folder are retained for existing projects.

1. Back up your projects and previous plugin folder. Close any project using the effect. Under Preferences → Enhancements, enable Enhancements and External Plugin Support. Accept the device prompt and restart if required.
2. Download the file ending in `-mpc-sdk.zip` from [the release](https://github.com/Fmoop/MewdyFX/releases/tag/v1.0.1035). GitHub's automatic source archives contain the documentation.
3. Extract the single folder into `VST2 Plugins` on your SD card or USB drive. The path should be `VST2 Plugins/MewdyFX - VST - MewdyFX Force/plugin.json`. Keep just one copy installed.
4. Insert the drive and keep it mounted. Open an insert, find **MewdyFX Force** under External Plugins and enable a pedal. A fresh board starts dry.

Once listed, you can also use an [OpenMPC Plugin Manager](https://open-mpc.github.io/install.html) version that supports closed-source entries. Read the closed-source warning before installing. Use one installation method at a time.

## Test coverage

The developer reports that Build 1035 ran for 24 hours on an Akai Force with firmware 3.10.1 without problems. The SDK release uses the same audio binaries, skin and mappings as that build. The package layout and catalog version field changed for distribution. A Gen2 binary is included. Gen2 hardware and installation through the live catalog have yet to be verified.

## Support and terms

[Open an issue](https://github.com/Fmoop/MewdyFX/issues/new) with your device, firmware, plugin version, install method, active models, pedal order, steps, expected result and what happened. Please omit serial numbers and private project material.

See [usage terms](LICENSE.txt), [third-party notices](NOTICES.md) and [release notes](CHANGELOG.md). This is an independent plugin. Device names identify the tested hardware.
