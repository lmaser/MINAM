# MINAM Manager 1.4b · T23

NUX Mini Studio NSS-3 · Windows x64 · .NET Framework 4.8

[Download ZIP](https://github.com/lmaser/MINAM/releases/download/t23/MINAM-T23-Manager-1.4b-win64.zip) · [First sound](#first-sound) · [Knobs](#knob-assignments) · [Link models](#two-nam-models) · [Restore NUX 2.8](#restore-nux-28)

## Before you start

- Extract the ZIP to a writable folder on drive C, such as `C:\MINAM`. Keep both unsigned applications, the analyzer DLL and the subfolders together.
- **Already on T23?** Open your matching setup in Manager and skip installation.
- **Upgrading from T22?** Keep [Manager 1.3b](https://github.com/lmaser/MINAM/releases/tag/t22) and your original setup for rollback. Manager 1.4b opens T22 projects. Save edits under a new name. The older editor cannot open files using T23 features.
- **Connected to T22?** Manager disables **Save to pedal** if any included preset needs T23. Exclude that preset or remove its T23 settings. Live depends on the selected preset.

## Install T23

**Installation erases all presets and settings.** MINAM USB checks the tested bootloader identity, including the ten-digit serial. A matching model name and USB ID alone do not guarantee compatibility. An interrupted update can leave the pedal unusable. Recovery requires a working bootloader.

1. Save your setup and original sound files. Close all editors. Mute downstream audio and use a stable 9 V supply.
2. Put your original `ministudio_2.8.bin` in the `Recovery 2.8` folder. Use a matching [NUX Mini Studio](https://nuxaudio.com/product/ministudio/) download or your own backup. The required SHA-256 is `3062f235d8cb3638ea8d2a347dc9830ecafe79f2d64931f321b6cc4b80f3ecec`.
3. Disconnect USB and 9 V for 10 seconds. Connect USB, hold the footswitch while connecting 9 V and release it after a few seconds.
4. In Windows Device Manager, find the USB parent device with `VID_9527` and `PID_C157`. Under **Properties → Details → Device instance path**, copy the last ten digits into a single line in `device.txt` beside `MINAM USB.exe`. Keep that file private. If the ID is different or the installer rejects it, stop.
5. Open **MINAM USB**. Choose **MINAM T23** and **Check USB**. Check **Replace firmware, presets and settings**, select **Install MINAM T23** and confirm. Leave power and USB connected until the transfer finishes. Never send the payload directly to the pedal.
6. Close the installer. Disconnect both cables for 10 seconds. Connect 9 V without pressing the footswitch. Wait five seconds and connect USB. Open **MINAM Manager**.

## First sound

1. Open `Projects/Empty.mnsetup` or your saved setup. Select a slot and click **Load file**. Use a mono A2-Lite NAM model at 48 kHz or a cabinet WAV. Manager converts cabinet IRs to 1,024 mono taps at 48 kHz.
2. Open **Chain** to arrange blocks and adjust settings. Click the reverb name to cycle through Room, Hall, Plate and Spring. Delay reaches 500 ms. Run **Auto level** after editing.
3. Connect the pedal in normal mode. Start at low volume. Choose **Live** to preview the sound over USB. **End Live** returns to the physical selector.
4. Choose **Save** for a local setup. Choose **Save to pedal** to write the listed changes to hardware. Keep power and USB connected until verification finishes.

## Pedal controls

Turn the selector to choose 01–08. Tap the footswitch for bypass. Empty slots pass a flat signal about 12 dB below unity. Bypass can be louder.

In UNITY, fully clockwise LEVEL and SIZE add 0 dB input and output gain. Assignments under **Chain → Knobs** override these defaults per preset.

## Knob assignments

1. Enable the effects you want to control. Open **Chain → Knobs → Custom**.
2. Select **LEVEL 1**, **LEVEL 2**, **SIZE 1** or **SIZE 2**. Choose Input, Output, Delay, Reverb, Ambience, Decay, MOD Mix or MOD Depth. Choose **Fixed** to free a row. Each parameter can have one owner. Ambience controls both stored wet levels and reserves Delay and Reverb.
3. Set the endpoints, direction and curve for each row. At halfway, Linear covers 50% of the range, Square 25% and Fast 75%. Reverse flips the knob before applying the curve. Gain uses amplitude interpolation.
4. Run **Auto level**, audition with **Live** and choose **Save to pedal**. Changing an assignment can reload the preview. Choose **Inherit** to restore the global controls.

For a gradual echo swell, enable reverb and delay. Set SIZE 1 to Reverb, 0–26%, Linear. Set SIZE 2 to Delay, 0–25%, Square. Halfway gives 13% reverb and 6.25% delay.

## Drive

Open **Chain → FX** and choose one overdrive or booster. Green, Golden and Blue use 2× oversampling. Germanium and JFET are mono adaptations of BOOS-TR with a 2× drive stage.

| Booster control | Range |
| --- | --- |
| Boost | −18 to +18 dB |
| Low cut | Flat at zero, up to about 1.8 kHz |
| Level | Unity at 50 |

Run **Auto level** after changing the drive. A linked preset can reload during Live edits.

## Modulation

Choose **Chain → Mod** and drag the MOD block to change its position. Select one effect per preset.

| Mode | Range | Default |
|---|---|---|
| Phaser | Rate 0.10–5.00 Hz, depth and mix 0–100% | 0.55 Hz, 62%, 50% |
| Frequency shift | −200.00 to +200.00 Hz, mix 0–100% | +2.50 Hz, 35% |

Frequency shift moves every component by the same number of hertz. Start with a small offset. Set 0 Hz for bypass. Chorus, vibrato and harmonic tremolo remain available in the same slot.

MOD Mix controls chorus, phaser or frequency shift. MOD Depth controls chorus, vibrato, harmonic tremolo or phaser.

## Two NAM models

1. Save separate NAM models to two slots on the pedal. For example, put a drive in 01 and an amp in 02.
2. Restart as in installation step 6. The startup check enables eligible model pairs.
3. In the chain for 01, set **NAM B** to 02 and place it after **NAM A**. The link uses only the model from 02. Replacing that model changes the sound of 01.

## Save and share

Save a linked sound as a bank or setup so its source travels with it. A single preset cannot carry the link.

| File | Contents |
| --- | --- |
| `.mnpreset` | One unlinked sound |
| `.mnbank` | Eight slots with their links |
| `.mnsetup` | Eight slots, selected position and calibration |

**Include original files** adds available source files. Playable data remains embedded even when this option is off. Share only sounds you have permission to distribute.

## Restore NUX 2.8

Restoring erases MINAM settings and presets. Repeat steps 1–4 with the matching original file. In **MINAM USB**, choose **NUX 2.8**, **Check USB**, **Replace firmware, presets and settings** and **Restore NUX 2.8**. Confirm and wait for completion. Restart as in step 6 with Manager closed. If the bootloader is unavailable, contact NUX support.
