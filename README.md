# FM-8K firmware for m-VAVE FM1

Created by Marc Nelson.

## Current package: revision 59

[Download the revision 59 source package](fm1-fm8k-standalone-v59.zip).
Open the file and select **Download raw file** to save the ZIP.

This ZIP contains the firmware sources and the unchanged FM1 SDK. It is
not itself an installable firmware image. The published browser installer is still
revision 46 and does not include the revision 47–59 changes described below.

**Revision 49 is withdrawn: it does not build.** Use revision 59 instead.

### Revision 59 — independent A/B chorus and delay

**CHORUS / DELAY now belongs to the selected part.** ALGORITHM chooses A or B;
FX opens that part's chorus amount, delay time, feedback and level. Editing A
never changes B's four controls (and vice versa), including USB/MIDI CCs.
Both parts keep their own stereo chorus/delay processing in Single, Dual and
Split modes; the global six-voice budget is unchanged.

Factory changes on the panel or via MIDI Program Change recall all four
chorus/delay values from the selected sound, instead of inheriting the outgoing
FX. The original 64 preset definitions remain unchanged. The new 64 presets
have sound-specific chorus/delay choices: restrained/dry basses, wider pads,
and appropriate echoes on leads, plucks and effects. Some sounds deliberately
share settings; every sound stores its own values. INIT 01–16 all start with
chorus and delay OFF. No reverb/phaser/flanger preset programming is added.

**SAVE SOUND** retains the source part's chorus/delay along with its patch,
arp and sequence. **LOAD SOUND** recalls those effects onto the target only,
leaving the other patch/effects and global controls untouched. **SAVE SETUP**
retains both independent effect sets. Setup load, import and reboot restore
both, along with keyboard mode/split, Dual octaves, shared tone and sequence
lengths. Existing saved sounds/setups remain readable and keep their stored
parameter values; loading an older sound now recalls its stored chorus/delay.
Older shared-FX setups start both parts with their previously shared values,
which can then be edited independently. Separate delay feedback processing
can sound different from the older shared bus when both parts play together.

The saved patch stays **41 bytes** and the header stays **208 bytes**. Setups
with differing effect values use version **15**, including four bounded
keyboard-octave/tone metadata bytes; equal-effect setups retain the existing
compatible formats. New sound records use version **16** with the same 257-byte
sequence payload and packed arp settings as version 9. Older firmware rejects
these new versions: **back up your MEMORY before installing or rolling back.**
No project-sector layout, sample/DX7 bank, SDK or sealed simulator changes.

Reverb, phaser, flanger and Bass/Treble remain **shared**, applied once after
summing the two independent chorus/delay outputs. A preset change does not
replace those shared settings. This is not a complete JP-8000 effects replica.

Both parts retain the original chorus and delay buffer lengths (maximum delay
approximately 369 ms); no audio-time allocation or full-buffer clearing was
added. The additional fixed effect state and mixing buffers need approximately
**37 KiB of SRAM**. The unchanged Windows packager must still confirm Flash fit,
internal SRAM placement and at least 48 KiB of runtime heap. Real FM1 timing,
maximum-load listening, USB/BLE and Flash-write safety remain unverified.
All **44,789 host checks passed** with address/undefined-behaviour sanitizers,
including stereo audio isolation, six-voice maximum-FX stress, all 144 preset
choices, MIDI/panel controls, saved sounds/setups, import/reboot, corrupted-record
rejection and legacy compatibility. **229 APP link references** resolve against
the sealed SDK libraries. A/B chorus/delay firmware displays were inspected.
See TEST-RESULTS.md for the verification limits and fixed memory increase.

**This is a source package, not an installable .fwsc.** Browser emulator and
installer remain at their earlier revisions.

### Revision 58: 128 sounds and 16 INIT starting points

The PRESETS encoder now selects **1–128 ready-made FM-8K sounds**, followed by
**129–144: INIT 01–16**, one named starting point per existing MEMORY slot.
Sounds 1–64 retain their original definitions. The 64 new sounds include
Super Saw stacks, Triangle Mod, cross modulation, pads, leads, basses, keys,
plucks and synthesised sound effects. These are original FM-8K patches, not
imported Roland banks. The source package includes PRESETS.md with all sound names.

All 16 INIT choices start with the same plain saw patch. Edit one, then use
**SAVE SOUND** and explicitly choose the MEMORY slot to overwrite; selecting
an INIT does not automatically write to its matching slot. MEMORY remains
**16 shared sound/setup save slots**. Setup saves retain both parts' edited
sounds and sequences; single-sound saves retain that part's sequence.

Older saved sounds 1–64 keep their numbers and values. Older edited INIT
65–100 remain edited INIT sounds, folded onto INIT 01–16 (the old 36 choices
never had independent storage). Their parameters are preserved; nothing is
written to Flash just by loading them. Retired parts' saved records remain
lossless. The saved 41-byte patch and 208-byte header sizes, project sectors,
samples, user DX7 banks, SDK and sealed simulator are unchanged.

Standard MIDI Program Change still selects ready-made sounds **1–128**;
INIT 01–16 is selected with the panel encoder or by recalling MEMORY. No MIDI
bank-select scheme is added. The display correctly accommodates all three
sound-number digits without changing the knob layout.

The added parameter table is **2,304 bytes**, plus names and selection logic.
All **44,277 host checks passed**, including audibility/non-clipping chords,
both parts, dry stereo, all 16 INIT saves, save/load/import/reboot and older
INIT compatibility. **229 APP references** resolve against the sealed device
libraries. A second run checks the whole simulator with address/undefined
behaviour sanitizers.

**This is a source package, not an installable .fwsc.** Windows device
packaging, Flash/SRAM fit and physical FM1 timing/listening tests remain
required. The browser emulator remains revision 42 and the installer 46.
Back up MEMORY before installing or rolling back: older firmware rejects
saved new factory sounds; original sounds and INIT remain compatible.

### Revision 57: oscillator cross modulation

EDIT → OSCILLATOR 2, K4: OFF → SYNC → RING → XMOD 0, then cross depth up to
127 in two-unit steps. OSC 2 drives OSC 1 at audio rate, including all seven
Super Saw waves and Triangle Mod. BALANCE can keep OSC 2 inaudible while it
still changes the timbre. Change OSC 2 waveform, range and fine tune to shape
it. Noise has no periodic phase and is not reshaped. XMOD, SYNC and RING are
exclusive modes.

This is an integer phase-modulation approximation, not an exact Roland
cross-modulation emulation. XMOD 0 is bit-exact OFF. Saved sounds, complete
setups, import and reboot retain independent A/B depths in the existing patch
byte; patch/header sizes and Flash layout are unchanged. Existing sounds load
here; older firmware rejects saved XMOD settings, so keep rollback backups.
MIDI CC19 sets cross depth; CC27 retains its original OFF/SYNC/RING mapping.
Factory presets and INIT remain unchanged.

All 24,108 host checks passed; 228 APP references resolve against the sealed device libraries.

Windows packaging, Flash/SRAM checks and physical FM1 tests remain required;
browser emulator stays revision 42 and installer 46.

### Revision 56: physical keyboard and split-point correction

Panel keys and playback lights now use the FM-1 SDK's F3–G5 range (MIDI
53–79), replacing the assumed C3 starting note. At the C4 split, B3 plays
Lower B and C4 is the first Upper A key. This intentionally raises physical
keyboard pitches by five semitones to match their positions.

All 24,035 host checks passed; 228 required APP references resolve against the sealed device libraries.

Dedicated MIDI input, stored sequences, setup split values and storage formats
are unchanged. Shared octave buttons and independent Dual A/B octave offsets
are retained. Windows packaging, Flash/SRAM fit and physical FM1 checks remain
required; the browser emulator is still revision 42 and installer revision 46.

### Revision 55: Bass/Treble tone and Triangle Mod

FX now includes a shared stereo TONE page: K1 BASS and K2 TREBLE each cover
-12 to +12, with 0 as an exact bypass. Complete setups remember both controls;
LOAD SOUND leaves them alone. OSCILLATOR 1 also adds TRIMOD, whose OFFSET
control shifts the triangle peak to add harmonics. Offset 64 is the ordinary
triangle. Existing factory presets, INIT patches and waveform numbers are
unchanged.

Non-centred tone uses CRC-protected setup version 14; older setups load with
both controls centred. The 208-byte header, four-slot state ABI, Flash layout,
SDK and simulator remain unchanged. Keep older backups for rollback.

All 24,029 host checks passed normally and with memory/arithmetic sanitizers,
and all 228 required device-library references resolve. The TONE and TRIMOD
screens were rendered from the firmware and inspected. Windows packaging,
Flash/SRAM fit and physical FM1 checks remain required. Browser emulator is
still revision 42; installer is 46.

### Revision 54: independent A/B octave settings in Dual mode

On GLO → KEYBOARD MODE, K1 selects DUAL; K3 A OCTAVE and K4 B OCTAVE
independently choose -2, -1, 0, +1 or +2 octaves, one choice per detent.
Physical OCT buttons keep shifting the shared keyboard. SAVE SETUP remembers
both layer offsets; LOAD SETUP, import and reboot restore them. Older setups
default both to zero, and LOAD SOUND leaves them alone.
Layer offsets apply only in Dual to physical keys and performance MIDI channel
16, feeding both existing arps. Dedicated A/B MIDI inputs and sequencers remain
independent. Keep A/B INPUT channels different when using layered arps/recording.
Out-of-range layer notes are omitted. Changing an octave releases held panel
keys and clears latched arps; release/repress to play the new octave. MIDI offs
retain original played pitches after edits.

Nonzero offsets use CRC-protected version 13 with two extra payload bytes;
the 208-byte header, four-slot state ABI and Flash/staging layout are unchanged.
Keep older backups before downgrading: older firmware cannot read version 13.
Zero offsets retain the prior setup formats. The SDK and simulator are unchanged.
All 23,970 host checks passed, covering independent notes and setup recall.
Windows packaging, Flash/SRAM fit and physical FM1 checks remain unconfirmed.
The published browser emulator stays revision 42 and the installer revision 46.

### Revision 53: Single / Dual / Split performances

GLO now cycles GLOBAL → OUTPUT → KEY / SCALE → MIDI CHANNELS → KEYBOARD MODE.
K1 chooses SINGLE, DUAL or SPLIT; K2 chooses the split point in semitone steps.
SINGLE plays the selected part, DUAL layers A and B, and SPLIT plays Lower B
below the split point and Upper A at or above it. Default split is C4 (MIDI 60).
Part editing, mixer levels/pan and the two independent sequences remain intact.
SAVE SETUP stores the keyboard mode and split; LOAD SOUND stays part-local.
Changing mode/split releases held panel keys and clears latched arps without
changing their settings. Release and repress held keys to play the new mode.
Channel 16 follows key mode unless assigned as a dedicated A/B input; dedicated
inputs keep their existing behavior. Keep A/B input channels different for
split arp/recording. Both layers share the existing six-voice adaptive budget.

New performances use CRC-protected version 12 in the existing 208-byte header;
old setups default to SINGLE/C4. Keep older backups before downgrading: earlier
firmware cannot read version 12. Flash sectors, SDK and simulator are unchanged.
All 10,978 host checks passed; Windows packaging and physical FM1 checks remain.
The published browser emulator stays revision 42 and the installer revision 46.

### Revision 52 retained: unique Firmware Hub identity

The firmware identifies itself as **FM-1_8080051**, not M-VAVE’s generic number.
This identity is retained in revision 55. A Windows-built .fwsc, physical FM1
testing and Firmware Hub verification are still needed before a Hub listing.

### Revision 51: JP-8000 title screen

Revision 51 is revision 50 with a new switch-on title screen; nothing else
changes. Green **FM-8K** and the white "Super Saw Synth" line sit at the top
between thin panel lines. Seven saw waves cross the middle of the screen and
drift apart at different speeds, six in panel blue and the centre one in
orange. Below them a ribbon-controller strip carries a white marker that
glides left to right as start-up proceeds, followed by "90's Virtual Analog
Synth" and "created by Marc Nelson". The stars, purple grid and loading bar of
the earlier screen are gone.

The title still lasts 2.3 seconds and any key, button or knob dismisses it at
once. Sounds, setups, the sequencer and the save formats are those of
revision 50. All 10,104 host checks passed, also with AddressSanitizer and
UndefinedBehaviorSanitizer, and the title was rendered in the simulator and
inspected. SHA-256:
`9b888ae44c9e6e1c1ce575099fb0759df3006e91731040fcb0f2dd50ba36c1db`.

### Revision 50 retained: 8, 16, 32 and 64 sequence steps

The LENGTH knobs on SEQUENCER TRACKS and SEQUENCE SETUP choose **8, 16, 32 or
64** steps, one choice per detent in either direction. 128 steps is not
available: the FM1's sequencer is part of the sealed device library, which
holds 64 steps. Revision 49 changed only the simulator's copy of that
sequencer, so it passed its tests but could not be linked for the device.

An 8-step loop runs as a 16-step loop whose steps 9–16 copy steps 1–8. The
steps that the copy covers are kept and return when you lengthen the loop, and
sounds and setups save them with the 8-step choice. A 48-step loop from an
older save still plays; turning LENGTH moves it to 32 or 64.

Setups containing an 8-step part use record version 11, and sounds mark it in
their length byte; revision 48 and older cannot read those saves, so back up
before flashing or downgrading. Other setups keep the earlier format. There are
no SDK or Flash layout changes.

The test suite now first checks that every function the firmware calls exists
in the device libraries and that the simulator sources are unmodified. All
10,104 host checks passed, also with AddressSanitizer and
UndefinedBehaviorSanitizer.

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

Revision 46 and 47 sound saves (version 8) remain readable in revision 51.

### Revision 45 retained outside ARP and sequencer: faster numerical knobs

Outside the ARP and sequencer pages, numerical K1–K4 edits and SELECT tempo
advance by two units per detent in both directions, with existing limits. Presets, tracks, pages, memory slots,
MIDI channels and named choices remain single-step so every option is accessible.
Every ARP and sequencer value is single-step as described above.

This uses revision 42, not revision 43 or 44. The rejected 1/6 and 1/64 arp
rates and Feedback oscillator are **not included**. Original revision 42 and
later historical packages remain available. Revision 46 preset arp recall and
individual-sound metadata are retained.

**Backup safety:** revision 51 reads revision-42-compatible records and cannot load
version-6 or version-7 records from revisions 43/44. Keep those backups and use
compatible revision-42 backups. Installation does not convert those records.

### Instrument

- JP-8000-inspired virtual-analog sound with Super Saw synthesis.
- Two parts A–B, arpeggiators and sequencer.
- 64 factory presets and INIT SAW choices 65–100.
- Stereo voices and effects; optional reverb, phaser and flanger.
- Four on-screen knobs in one horizontal row.
- Separate sound and setup saving through the existing 16 MEMORY slots.
- Animated JP-8000-style title screen with seven drifting saw waves and the
  description **90's Virtual Analog Synth**.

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
Windows after the firmware compiles, from a fresh extraction of revision 55:

```powershell
$env:FM1_PI32_TOOLCHAIN = 'C:\JL\pi32'
$env:FM1_SOURCE_URL = 'https://github.com/TheUnlovedKid/fm1-fm8k-firmware/raw/v55/fm1-fm8k-standalone-v55.zip'
.\build.bat --package
```

The first run downloads the WASI SDK 27 compiler (about 518 MB) for the sound
preview. When every firmware-size, SRAM, Bluetooth and USB check passes, the
installer is `build\official-web\FM1-Official-Open-Source.html`, with its
checksum in `SHA256SUMS.txt` beside it. The page labels the firmware with the
kit's internal version, V14; that is revision 55 after this build.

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
in sounds, revision 50 8-step lengths or the revision 51 title screen; build a new installer from revision 55 above for those changes.

Installer SHA-256 ([docs/SHA256SUMS.txt](docs/SHA256SUMS.txt)):

```text
4d5f18e0e5f166a994fec9622b61b10a523c1b5ca49bae645c657fa0be1465a5
```

Firmware inside it: 471,604 bytes, SHA-256
`e771fbef822ccebf929c1b106d59ef945a45023fc6e7460d1d19f34b7f1d9a88`.

## Verification and remaining checks

All **24,029 host checks passed**, also with AddressSanitizer and UndefinedBehaviorSanitizer, after a check that all 228 functions the firmware needs exist in the device libraries. Revision 55 adds tone response, TRIMOD pitch/spectrum and version-14 setup recall coverage. They include every length choice in both directions, 8-step playback and loop wrap, covered-step preservation, sound/setup length recall after a power cycle and legacy 48-step sound loading. These include sequences saved with sounds (recall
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

File: `fm1-fm8k-standalone-v55.zip`

SHA-256:

```text
8944d0661e8b41ebc2d1292dd39b0e4dac5455183364e6803afb58b60ea9864f
```

## Licensing and credits

The source package retains LICENSE.md and THIRD_PARTY.md. Consult these
files for upstream licensing and attribution; this repository does not
replace or relicense those terms. This is a community firmware project,
not an official Roland or m-VAVE release.
