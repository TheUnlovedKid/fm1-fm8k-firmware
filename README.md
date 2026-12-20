# FM-8K firmware for m-VAVE FM1

Created by Marc Nelson.

## Latest package: revision 43

[Download the revision 43 source package](fm1-fm8k-standalone-v43.zip).
Open the file and select **Download raw file** to save the ZIP.

This ZIP contains the firmware sources and the unchanged FM1 SDK. It is
**not a compiled installable firmware image**. Extract it into a fresh folder
and build on Windows before installing.

### Revision 43 change

ARP K2 RATE adds **1/6** and **1/64** for both parts, alongside the existing
1/4, 1/8, 1/16 and 1/32 choices. Existing rate IDs and native SDK scheduling
are unchanged. The new rates support MODE, OCTAVES, GATE, SWING and HOLD,
internal tempo and incoming MIDI clock. With 24-PPQN MIDI clock, 1/64 uses
alternating two/one-pulse spacing to retain its average speed.

Complete setup saves using either new rate use version 6 within the existing
memory header; older setups remain readable. No Flash partition changes.
Older firmware cannot load a version-6 setup, so keep backups for rollback.
Sound-only loading does not replace arp settings. See FM8K.md in the package.

### Instrument

- JP-8000-inspired virtual-analog sound with Super Saw synthesis.
- Two parts A–B, arpeggiators and sequencer.
- 64 factory presets and INIT SAW choices 65–100.
- Stereo voices and effects; optional reverb, phaser and flanger.
- Four on-screen knobs in one horizontal row.
- Separate sound and setup saving through the existing 16 MEMORY slots.
- Animated startup description: **90's Virtual Analog Synth**.

## Windows build

Requires the JieLi pi32 2.5.3 toolchain. From the extracted firmware folder,
run your usual command (adjust the toolchain path if installed elsewhere):

```powershell
powershell -ExecutionPolicy Bypass -File .\sdk\Build.ps1 -FirmwareOnly -Toolchain 'C:\JL\pi32'
```

Back up the FM1 before installing. Do not flash unless the Windows build
passes all firmware-size, SRAM, Bluetooth and USB safety checks. Do not
bypass these checks. See FM8K.md and README.md inside the package for
controls, operation and installation details.

## Verification and remaining checks

Revision 43 passed 8,685 host checks, including both new rates at
30/120/300 BPM, MIDI-clock timing, transport, every direction and gate,
HOLD, queue recovery and real setup save/reboot/import checks. Both new
rate displays were inspected. All 66 SDK files remain byte-identical to
revision 42. Windows firmware fit and physical FM1 checks for this revision
still require confirmation. Green PLAY/red STOP remains pending verified
second-colour wiring.

## Package integrity

File: `fm1-fm8k-standalone-v43.zip`

SHA-256:

```text
5f7c4334592b0ea250bf1618387b9605f4f48c48cb5483f9f492afb907368d56
```

## Licensing and credits

The source package retains LICENSE.md and THIRD_PARTY.md. Consult these
files for upstream licensing and attribution; this repository does not
replace or relicense those terms. This is a community firmware project,
not an official Roland or m-VAVE release.
