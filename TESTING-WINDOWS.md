# Native Windows x64 validation

Developer-reported functional tests by FMooP, 16 December 2026. Host: MPC 3 Desktop on Windows x64. Exact Windows and MPC Desktop versions were not recorded.

## Build 1.0.1040

| Test | Result |
| --- | --- |
| Plugin detection | PASS |
| Insert loading | PASS |
| All 11 UI pages | PASS |
| All 8 DSP engines | PASS |
| ROUTE | PASS |
| GLOBAL functional operation | PASS |
| INIT Board | PASS |
| Preset save | PASS |
| Preset reload | PASS |
| MPC project state retention | PASS |

The developer initially reported 10/10 passing checks, then identified a visual defect: DELAY L DIV, DELAY R DIV and MOD DIV on GLOBAL could disappear or fail to render. This does not invalidate the other reported functional checks.

## Build 1040 GLOBAL hotfix

The developer subsequently confirmed that the patched Windows package worked without problems. The fix changes the desktop skin only; DSP binaries and all 61 animation frames are retained. The test did not include a separately recorded CPU benchmark, long-duration stress test or automation-specific test.

## 1.0.1041 RC1

The published [Windows maintenance pre-release](https://github.com/Fmoop/MewdyFX/releases/tag/v1.0.1041-rc1) packages the confirmed skin correction with updated package metadata. It has not been separately confirmed in native MPC Desktop after versioning. The DSP binaries still report Build 1040. Standalone MPC and Force remain on 1.0.1040; no ARM test of the RC1 package is claimed.

Next validation: install the published RC1 on Windows x64, record the exact host and OS versions, check all three GLOBAL controls across their twelve divisions, switch pages, save/reload presets and a project copy, and record automation and CPU results separately.

The OpenMPC standalone device records remain in [tested.json](tested.json).
