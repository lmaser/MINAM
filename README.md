# MINAM Manager

**NUX MINI STUDIO NAM PLAYER** · Firmware T12 · by NMSTR

Play one mono Neural Amp Modeler (NAM) A2-Lite model or WAV cabinet IR at a time on the NUX Mini Studio NSS-3. Edit banks offline or preview changes on the pedal over USB.

**[Download MINAM Manager 1.3.0 for Windows x64 (ZIP)](https://github.com/lmaser/MINAM/releases/download/v1.3.0/MINAM-Manager-1.3.0-T12-win64.zip)** · [Installation guide](GUIDE.md) · [Release notes and ZIP checksum](https://github.com/lmaser/MINAM/releases/tag/v1.3.0)

## Before installing

**Flashing erases presets and settings. A failed update can leave the pedal unusable.** The installer requires your original NUX 2.8 firmware and accepts only the tested USB bootloader ID. Recovery depends on a working bootloader.

## Banks and controls

All 19 slots start empty. Load a 48 kHz A2-Lite model or a WAV cabinet IR into any slot. Names shown below are examples.

![MINAM Manager bank editor](images/minam-manager.png)

Tap the footswitch for bypass. Hold for one second to cycle through banks A (A1–A8), B (B1–B8) and C (C1–C3). Positions C4–C8 select global calibration settings.

| File type | LEVEL | SPACE |
| --- | --- | --- |
| NAM | Input gain | Output volume |
| WAV cabinet IR | Output volume | Fully clockwise is dry. Turn left to add room ambience. |

**UNITY** is the default. Start with both knobs fully clockwise and the monitor low. **Auto level** calculates fixed trims for each sound before playback.

## Testing

On one NSS-3, T12 booted in UNITY and previewed all 19 populated slots over USB. All slot IDs matched afterward. Audio counters showed no errors across 80 readings.

The installer passed offline checks. Bypass and knob response passed ARM emulation. Testing of the empty bank was limited to emulation. The room effect has not been evaluated by ear.

MINAM is a free, noncommercial project independent of NUX, Zoom and the upstream developers. [Credits](CREDITS.md) · [Third-party notices](NOTICE.txt) · [Repository checksums](SHA256SUMS.txt)
