# FM-8K firmware for m-VAVE FM1

Created by Marc Nelson.

## Latest package: revision 44

[Download the revision 44 source package](fm1-fm8k-standalone-v44.zip).
Open the file and select **Download raw file** to save the ZIP.

This ZIP contains the firmware sources and the unchanged FM1 SDK. It is
**not a compiled installable firmware image**. Extract it into a fresh folder
and build on Windows before installing.

### Revision 44 change

OSCILLATOR 1 adds **FEEDBACK** after NOISE. K2 **FB AMOUNT** and K3
**HARMONICS** reuse the existing two controls; K4 remains BALANCE.
This is a JP-8000-inspired approximation, not Roland's proprietary algorithm
or a claim of identical sound. Start from INIT SAW 65–100, choose FEEDBACK,
and try feedback amount 40–80. Existing POLY/MONO/LEGATO selection remains
available for solo leads or chords. Existing waveforms and presets are unchanged.

Feedback uses bounded integer voice-local processing and the existing stereo
voice path. Its extra harmonic and feedback are softened at high pitches to
reduce aliasing; it is not alias-free. Target CPU timing still needs hardware testing.

Feedback sounds and setups use version 7 within the existing memory header.
Older versions 1–6 remain readable; no header size or Flash partition changes.
The 1/6 and 1/64 arp rates remain supported and survive Feedback setup saving.
Older firmware cannot load Feedback records, so keep backups for rollback.
Use the existing 16 MEMORY slots to save edited sounds. See FM8K.md in the package.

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

Revision 44 passed **8,913 host checks**, including feedback controls, tuning,
high/low-note bounds, release, stereo balance, setup save/reboot, sound loading
on B, export/import and legacy schema validation. All 64 factory presets
matched revision 43 audio fingerprints exactly on both parts across three notes.
The Feedback page was visually inspected. All 66 SDK files remain byte-identical
to revision 43, and all 65 protected manifest hashes passed.
Windows firmware fit and physical FM1 checks for this revision still require
confirmation. Green PLAY/red STOP remains pending verified second-colour wiring.

## Package integrity

File: `fm1-fm8k-standalone-v44.zip`

SHA-256:

```text
34f0955deeefc0d44a803f86d1fd5bac5fbf794850b06d3d3ed99f795a49d1d5
```

## Licensing and credits

The source package retains LICENSE.md and THIRD_PARTY.md. Consult these
files for upstream licensing and attribution; this repository does not
replace or relicense those terms. This is a community firmware project,
not an official Roland or m-VAVE release.
