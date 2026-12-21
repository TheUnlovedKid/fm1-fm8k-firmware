# FM-8K firmware for m-VAVE FM1

Created by Marc Nelson.

## Current package: revision 49

[Download the revision 49 source package](fm1-fm8k-standalone-v49.zip).
Open the file and select **Download raw file** to save the ZIP.

This ZIP contains the firmware sources and the unchanged FM1 SDK. It is
not itself an installable firmware image. The published browser installer is still
revision 46 and does not include the revision 47, 48 and 49 changes described below.

### Revision 49: 8, 16, 32, 64 and 128 sequence steps

The LENGTH knobs on SEQUENCER TRACKS and SEQUENCE SETUP now choose **8, 16,
32, 64 or 128** steps, one choice per detent in either direction. New sequences
still start at 64. Playback, step editing, live recording, copy/paste, clear,
repeat and undo support all 128 steps. Shortening keeps hidden steps; a running
length change takes effect at that track's next loop start.

SAVE SOUND stores all 128 steps and the requested length; LOAD SOUND recalls
them onto its target part. SAVE SETUP stores both parts. Version-10 lossless
payloads stay inside the original 4064-byte project bodies, the same project
sectors and the existing staging protocol. There are no SDK or Flash partition
changes. A setup too complex to fit is rejected without replacing the old save.

Older setups and sounds remain readable. Revision-48 sounds retain their 64
stored cells and original length, including 48-step loops; their new upper half
starts empty. Earlier sounds without sequences still keep the target's sequence.
48 is no longer offered by either length knob, but old 48-step loops remain
playable until you choose a new length. Older firmware cannot read newly saved
version-10 sounds or setups: back up before flashing or downgrading.

The Windows build, firmware size/SRAM checks, physical FM1 test and replacement
browser installer remain required. The published installer is still revision 46.

### Revision 48: sequences saved with sounds (historical)

SAVE SOUND now stores the selected track's sequence with the sound: all 64 steps
(note, velocity, gate, tie and chord choices) and the sequence length. LOAD SOUND
recalls that sequence onto the target track only, replacing the steps already
there, so a sound saved with an empty sequence clears the target track's steps.
A sound loaded from a complete setup brings the source part's sequence too. The
other track, tempo, sequencer swing, mixer, shared effects and global choices
are untouched. Sounds saved by earlier revisions contain no sequence and leave
the target track's current sequence in place.

New individual sound saves use version 9 in the existing fixed-size header and
project sectors. Revisions 46–47 and older cannot read these new sound saves;
keep compatible backups before downgrading. Complete setup saves remain
version 5, and old sounds and setups remain readable. No Flash partition or SDK
changes.

### Revision 47 retained: exact sequencer and arpeggiator knob values

Every knob value on the sequencer and ARP pages now advances by one step per
detent, in either direction. Sequencer notes no longer skip semitones. This
includes note, velocity, gate, swing, length, overview cutoff and level, and
SELECT tempo on the sequencer overview. Arp mode, rate, octave, gate, swing and
hold are also single-step. Other numerical sound, mixer, effect and global
controls retain their faster two-step behaviour.

### Revision 46 retained: preset-specific arp recall, based on revision 42

Factory presets 1–64 and INIT choices 65–100 now switch the addressed part’s arp
OFF instead of inheriting the outgoing sound’s state. This also applies to MIDI
Program Change; the other part is unchanged. Individual SAVE SOUND slots include
arp enable and settings. LOAD SOUND restores them, including explicit OFF;
a sound loaded from a setup uses the source part’s saved arp state. Older
individual sounds without arp metadata default to OFF.

Revision 46 and 47 sound saves (version 8) remain readable in revision 49.

### Revision 45 retained outside ARP and sequencer: faster numerical knobs

Outside the ARP and sequencer pages, numerical K1–K4 edits and SELECT tempo
advance by two units per detent in both directions, with existing limits. Presets, tracks, pages, memory slots,
MIDI channels and named choices remain single-step so every option is accessible.
Every ARP and sequencer value is single-step as described above.

This uses revision 42, not revision 43 or 44. The rejected 1/6 and 1/64 arp
rates and Feedback oscillator are **not included**. Original revision 42 and
later historical packages remain available. Revision 46 preset arp recall and
individual-sound metadata are retained.

**Backup safety:** revision 49 reads revision-42-compatible records and cannot load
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

## Browser installer (one-page install)

The source kit can produce a single web page containing the FM-8K firmware, the
original M-VAVE V15 recovery firmware and a sound preview. Opened in Chrome or
Edge on a computer, it installs through the browser's MIDI connection to the FM1, with no other software. It is made on
Windows after the firmware compiles, from a fresh extraction of revision 49:

```powershell
$env:FM1_PI32_TOOLCHAIN = 'C:\JL\pi32'
$env:FM1_SOURCE_URL = 'https://github.com/TheUnlovedKid/fm1-fm8k-firmware/raw/v49/fm1-fm8k-standalone-v49.zip'
.\build.bat --package
```

The first run downloads the WASI SDK 27 compiler (about 518 MB) for the sound
preview. When every firmware-size, SRAM, Bluetooth and USB check passes, the
installer is `build\official-web\FM1-Official-Open-Source.html`, with its
checksum in `SHA256SUMS.txt` beside it. The page labels the firmware with the
kit's internal version, V14; that is revision 49 after this build.

### Open the installer

**[Open the FM-8K revision 46 installer](https://theunlovedkid.github.io/fm1-fm8k-firmware/)**
in Chrome or Edge on a computer, then use **Connect device** and the
**Device update** tab. The same page can restore the original M-VAVE V15 firmware.

The currently published installer was built on Windows from the revision 46 source and passed the
build's firmware-size and safety checks. **It has not yet been confirmed on an
FM1.** Back up projects, samples and DX7 banks first, and install at your own risk.
The page is the standard FM1 workbench, so its preview and labels describe the
original FM1 rather than FM-8K, and it shows the firmware as V14. It does not
contain the revision 47 sequencer/ARP knob correction, revision 48 sequences
in sounds or revision 49 extended lengths; build a new installer from revision 49 above for those changes.

Installer SHA-256 ([docs/SHA256SUMS.txt](docs/SHA256SUMS.txt)):

```text
4d5f18e0e5f166a994fec9622b61b10a523c1b5ca49bae645c657fa0be1465a5
```

Firmware inside it: 471,604 bytes, SHA-256
`e771fbef822ccebf929c1b106d59ef945a45023fc6e7460d1d19f34b7f1d9a88`.

## Verification and remaining checks

All **9,896 host checks passed**, also with AddressSanitizer and UndefinedBehaviorSanitizer, including every length choice in both directions, 128-step playback and loop wrap, hidden-step preservation, extended copy/paste/clear, new sound/setup length recall and legacy 48-step sound loading. These include sequences saved with sounds (recall
after a power cycle, length, empty sequences, loading during playback, loading
from setups, older sounds and corrupt-data rejection), one-step sequencer and ARP edits in
both directions, general two-step numerical controls, all 100 presets on both
parts, MIDI preset changes, enabled/disabled saved sounds, power-cycle recall,
source arp recall from setups, legacy sound loading and corrupt-data rejection.
Sound, stereo, effect, lighting, interrupted-save and runtime-retention checks
also passed. The 66 SDK files remain unchanged, with all 65 manifest hashes
verified. Windows fit, target timing and physical FM1 checks remain unconfirmed.
Green PLAY/red STOP still requires verified second-colour wiring.

## Package integrity

File: `fm1-fm8k-standalone-v49.zip`

SHA-256:

```text
fe8c9644c47a92ea4762fac1fb169950378d19439416a3c444910845fdf2f765
```

## Licensing and credits

The source package retains LICENSE.md and THIRD_PARTY.md. Consult these
files for upstream licensing and attribution; this repository does not
replace or relicense those terms. This is a community firmware project,
not an official Roland or m-VAVE release.
