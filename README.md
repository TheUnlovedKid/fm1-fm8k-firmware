# FM-8K firmware for m-VAVE FM1

Created by Marc Nelson.

## Latest package: revision 42

[Download the revision 42 source package](fm1-fm8k-standalone-v42.zip).
Open the file and select **Download raw file** to save the ZIP.

This ZIP contains the firmware sources and the unchanged FM1 SDK. It is
**not a compiled installable firmware image**. Extract it into a fresh folder
and build on Windows before installing.

### Revision 42 change

The animated startup description reads **90's Virtual Analog Synth**,
replacing TWO PARTS. FM-8K, Super Saw Synth, the creator credit and the
remaining interface and sound settings are unchanged.

### Instrument

- JP-8000-inspired virtual-analog sound with Super Saw synthesis.
- Two parts A–B, arpeggiators and sequencer.
- 64 factory presets and INIT SAW choices 65–100.
- Stereo voices and effects; optional reverb, phaser and flanger.
- Four on-screen knobs in one horizontal row.
- Separate sound and setup saving through the existing 16 MEMORY slots.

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

Revision 42 passed 8,595 host checks. Three startup-animation frames were
inspected; all 66 SDK files are unchanged from revision 41. Windows firmware
fit and physical FM1 checks for this revision still require confirmation.
Green PLAY/red STOP remains pending verified second-colour wiring.

## Package integrity

File: `fm1-fm8k-standalone-v42.zip`

SHA-256:

```text
f623a883d45fbc96d3cdaf22a223981510a42762c1846a0ceb81e29f867dd197
```

## Licensing and credits

The source package retains LICENSE.md and THIRD_PARTY.md. Consult these
files for upstream licensing and attribution; this repository does not
replace or relicense those terms. This is a community firmware project,
not an official Roland or m-VAVE release.
