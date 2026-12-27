# MINAM Manager

**NUX MINI STUDIO NAM PLAYER** · 1.2.2 stable · T11 · Windows x64 · by NMSTR

Play one mono Neural Amp Modeler A2-Lite model or WAV cabinet IR at a time on a NUX Mini Studio NSS-3. Edit 19 slots over USB and preview changes before saving.

[Download the Windows package](dist/MINAM-Manager-1.2.2-T11-win64.zip) · [Installation and controls](GUIDE.md) · [Checksums](SHA256SUMS.txt) · [Credits](CREDITS.md)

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

**UNITY** is the default. Fully clockwise, LEVEL and SIZE add 0 dB to the saved input and output trims. Use **Auto level** on an imported sound to calculate its trim. There is no automatic volume control during playback.

## Before installing

This is an unofficial firmware modification. Installation overwrites the pedal’s presets and settings. A failed update can leave the pedal unusable. Recovery requires a working USB bootloader and your own original 2.8 firmware. Read the [compatibility checks](GUIDE.md) first.

The public installer builds the image locally from your verified NUX 2.8 file. It accepts only the DFU identity tested for this build. Compatibility with other production runs is unknown. The editor works offline without a connected pedal.

## Test coverage

- On one physical NSS-3, T11 booted in UNITY and played all 19 populated slots through USB Live with no reported audio processing errors. Both controls reached their maximum reading.
- The capture-free starter bank was tested in ARM emulation, including a C3 write, reboot, restore and second reboot. The public installer was tested offline. This starter bank has not been flashed to the test pedal.
- The player confirmed normal playback at the default settings on the test pedal. Full physical knob travel was not measured. The renamed editor and installer passed offline tests.

## Project

NMSTR distributes this binary release free of charge as a noncommercial project. Independent of NUX, Zoom and the upstream developers. See [third-party notices](NOTICE.txt). No manufacturer firmware, factory updater, user projects, commercial models or cabinet recordings are included.
