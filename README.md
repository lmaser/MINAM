# MINAM · NUX Mini Studio NSS-3

Unofficial firmware with **24 mono presets in three banks**. Edit and audition sounds over USB with MINAM Manager for Windows x64. The pedal runs standalone at 48 kHz.

**[Download T26 + MINAM Manager 1.7b](https://github.com/lmaser/MINAM/releases/download/t26/MINAM-T26-Manager-1.7b-win64.zip)** · [Install](GUIDE.md#install-t26) · [First sound](GUIDE.md#first-sound) · [Release notes and SHA-256](https://github.com/lmaser/MINAM/releases/tag/t26)

**Check compatibility first.** MINAM USB requires the tested bootloader identity, including its DFU serial. Installation erases all presets and settings. Supply your own NUX 2.8 firmware file and sound files. The public image starts on Bank B with 24 empty slots.

## Playing

- Turn the selector to choose 01–08. Tap the footswitch for bypass.
- Hold for about two seconds to cycle A → B → C → A. The slot stays the same. The pedal remembers the bank after power-off.
- [Assign up to two targets per knob](GUIDE.md#knob-assignments) with independent ranges, directions and curves. T26 adds compressor, drive, booster, gate and EQ controls.
- [Recall LEVEL and SIZE](GUIDE.md#preset-recall) at saved values. Choose **Instant** for control on movement or **Pickup** to match the saved value first. **Physical** follows the knobs immediately.

## Editing

Choose **Bank A**, **Bank B** or **Bank C** in Manager. Use **Live** to preview edits and **Save to pedal** to write the selected bank. [Export all banks](GUIDE.md#save-and-share) saves all three local banks as one `.mnrig` file.

## Signal chain

Reorder up to 11 blocks per preset.

| Block | Options |
| --- | --- |
| Dynamics | Gate and Tight or Bloom compressor |
| Drive | Green, Golden, Blue, Germanium or JFET |
| Models and EQ | [Two A2-Lite NAM models in series](GUIDE.md#two-nam-models), two five-band parametric EQs and one cabinet IR |
| Modulation | Chorus, vibrato, harmonic tremolo, phaser or frequency shifter |
| Delay and reverb | Delay up to 500 ms and Room, Hall, Plate or Spring reverb |

## Previous releases

| Firmware | Manager | Guide |
| --- | --- | --- |
| T25 · Previous stable | [1.6b](https://github.com/lmaser/MINAM/releases/tag/t25) | [T25](https://github.com/lmaser/MINAM/blob/t25/GUIDE.md) |
| T24 | [1.5b](https://github.com/lmaser/MINAM/releases/tag/t24) | [T24](https://github.com/lmaser/MINAM/blob/t24/GUIDE.md) |
| T23 | [1.4b](https://github.com/lmaser/MINAM/releases/tag/t23) | [T23](https://github.com/lmaser/MINAM/blob/t23/GUIDE.md) |
| T22 | [1.3b](https://github.com/lmaser/MINAM/releases/tag/t22) | [T22](https://github.com/lmaser/MINAM/blob/t22/GUIDE.md) |
| T21 P2R5 · Pre-release | [1.2b RC1](https://github.com/lmaser/MINAM/releases/tag/t21-p2r5-rc1) | [T21](https://github.com/lmaser/MINAM/blob/t21-p2r5-rc1/GUIDE.md) |
| T12 · 19 slots | [1.4.0](https://github.com/lmaser/MINAM/releases/tag/v1.4.0) | [T12](https://github.com/lmaser/MINAM/blob/v1.4.0/GUIDE.md) |

[Restore NUX 2.8](GUIDE.md#restore-nux-28) · [Credits](CREDITS.md) · [Notices](NOTICE.txt)
