# Native Windows x64 validation

Developer-reported functional tests by FMooP, 16 December 2026. Host: MPC 3 Desktop on Windows x64. Exact versions were not recorded for the initial 1040 and hotfix tests; the final RC1 test used Windows 11 and MPC Desktop 3.11.0.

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

The published [Windows maintenance package](https://github.com/Fmoop/MewdyFX/releases/download/v1.0.1040/MewdyFX-1041-Windows-x64-RC1.zip) packages the confirmed skin correction with updated package metadata. The final versioned package was separately confirmed by FMooP in native MPC Desktop on 16 December 2026 (Windows 11 x64, MPC Desktop 3.11.0): 10/10 checks passed, no additional issues reported. The same ZIP is now also distributed through the v1.0.1040 release; GitHub reports the identical SHA-256 digest for both copies. The DSP binaries still report Build 1040. Standalone MPC and Force remain on 1.0.1040; no ARM test of the RC1 package is claimed.

| Final RC1 functional check | Result |
| --- | --- |
| Plugin detection and loading | PASS |
| All 11 UI pages | PASS |
| DELAY L DIV operation and visibility | PASS |
| DELAY R DIV operation and visibility | PASS |
| MOD DIV operation and visibility | PASS |
| All three controls remain visible after changing pages | PASS |
| All eight DSP engines | PASS |
| INIT Board recall | PASS |
| Preset save and reload | PASS |
| MPC project state retention | PASS |

**Result: 10/10 PASS.** No additional notes were reported. The report confirms functional operation, not a separately measured CPU benchmark, automation-specific test, exhaustive division-by-division test or long-duration stress test. These remain outside the scope of this acceptance.

## Unified 1.0.1041 Windows release

Published 17 December 2026: [Windows x64 ZIP](https://github.com/Fmoop/MewdyFX/releases/download/v1.0.1041/MewdyFX-1.0.1041-windows-x64.zip). GitHub reports the SHA-256 digest `134c7cc040a52dc388e1b76ce66420e1696b38ce3b4a4cf438f5c21456ab9cf1`, matching the tested RC1 archive and the historical checksum file exactly. Therefore the ten recorded functional checks apply to the identical Windows payload; this is not a new independent test on 17 December. No new CPU, automation, exhaustive division-by-division or long-duration test has been claimed. The DLL remains unsigned and the internal DSP build is 1040.

The unified release also contains a standalone SDK archive. Standalone 1.0.1041 hardware acceptance is pending. The OpenMPC standalone device records remain in [tested.json](tested.json), unchanged until tests of the exact version are confirmed.
