# MINAM Manager

**NUX MINI STUDIO NAM PLAYER** · 1.3.0 stable · T12 · Windows x64 · by NMSTR

Play one mono Neural Amp Modeler A2-Lite model or WAV cabinet IR at a time on a NUX Mini Studio NSS-3. Edit 19 slots over USB and preview changes before saving.

[Download the Windows package](dist/MINAM-Manager-1.3.0-T12-win64.zip) · [Installation and controls](GUIDE.md) · [Checksums](SHA256SUMS.txt) · [Credits](CREDITS.md)

![MINAM Manager editor showing fictional slot names](images/minam-manager.png)

*Illustration with fictional names. Bring your own models and cabinet IRs. All 19 slots start empty.*

## Bank layout

BANK A and BANK B each have eight free slots. All 19 slots accept compatible NAM models or WAV cabinet IRs. The type appears on each row.

| Bank | Slots | Suggested use |
| --- | --- | --- |
| A | A1–A8 | Amp heads into a separate cabinet stage |
| B | B1–B8 | Full rigs for direct monitoring |
| C | C1–C3 | Cabinet IRs after an amp model with its cab disabled |

C4–C8 select global calibration settings. Tap the footswitch for bypass. Hold it for about a second to change banks.

**UNITY** is the default. Start with both knobs fully clockwise and the monitor low. The loaded file sets the controls in any bank.

| Sound | LEVEL | SPACE |
| --- | --- | --- |
| NAM | Input gain | Output volume |
| WAV cabinet IR | Output volume | Room ambience. Fully clockwise is dry. Turn left for more room. |

Use **Auto level** to calculate stored trims. Playback does not adjust gain automatically.

## Before installing

This is an unofficial firmware modification. Installation overwrites the pedal’s presets and settings. A failed update can leave the pedal unusable. Recovery requires a working USB bootloader and your own original 2.8 firmware. Read the [compatibility checks](GUIDE.md) first.

The public installer builds the image locally from your verified NUX 2.8 file. It accepts only the DFU identity tested for this build. Compatibility with other production runs is unknown. The editor works offline without a connected pedal.

## Test coverage

On one NSS-3, T12 booted in UNITY. MINAM Manager previewed all 19 populated slots over USB Live. The audio counters reported no errors across 80 readings. All slot identifiers matched after the test.

The empty starter bank, bypass and knob curves passed ARM emulation. The public installer passed offline checks. The empty bank was not flashed to the test pedal. The room effect has not been evaluated by listening on this unit.

## Project

NMSTR distributes this binary release free of charge as a noncommercial project. Independent of NUX, Zoom and the upstream developers. See [third-party notices](NOTICE.txt). No manufacturer firmware, factory updater, user projects, commercial models or cabinet recordings are included.
