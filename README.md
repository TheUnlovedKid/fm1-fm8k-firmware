# FM-8K firmware for m-VAVE FM1

Created by Marc Nelson.

## Current package: revision 45

[Download the revision 45 source package](fm1-fm8k-standalone-v45.zip).
Open the file and select **Download raw file** to save the ZIP.

This ZIP contains the firmware sources and the unchanged FM1 SDK. It is
**not a compiled installable firmware image**. Extract it into a fresh folder
and build on Windows before installing.

### Revision 45: faster numerical knobs, based on revision 42

Numerical K1–K4 edits and SELECT tempo now advance by two units per detent
in both directions, with existing limits. Presets, tracks, pages, memory slots,
MIDI channels and named choices remain single-step so every option is accessible.
Arp rate/octave/gate choices, sequence length, CLICK and COUNT IN keep their steps.

This uses revision 42, not revision 43 or 44. The rejected 1/6 and 1/64 arp
rates and Feedback oscillator are **not included**. Original revision 42 and
later historical packages remain available. The saved-data format is unchanged.

**Backup safety:** revision 45 uses the revision-42 save format and cannot load
version-6 or version-7 records from revisions 43/44. Keep those backups and use
compatible revision-42 backups. Installation does not convert those records.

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

The existing host regression suite passed, together with **96 new production
raw-detent checks** covering every sound parameter in both directions, endpoints,
tempo, mixer, optional effects and sequencer edits. In total, **8,691 checks passed**.
The 66 SDK files are byte-identical to revision 42. Windows fit, target timing,
and physical FM1 checks remain unconfirmed. Green PLAY/red STOP still requires
verified second-colour wiring.

## Package integrity

File: `fm1-fm8k-standalone-v45.zip`

SHA-256:

```text
481018ec9ca9156652a926f335d28687d5fcfeafe338a65aa1446ccd48d7abd7
```

## Licensing and credits

The source package retains LICENSE.md and THIRD_PARTY.md. Consult these
files for upstream licensing and attribution; this repository does not
replace or relicense those terms. This is a community firmware project,
not an official Roland or m-VAVE release.
