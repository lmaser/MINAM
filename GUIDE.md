# MINAM Manager 1.3b · T22

NUX Mini Studio NSS-3 · Windows x64 · .NET Framework 4.8

[Download ZIP](https://github.com/lmaser/MINAM/releases/download/t22/MINAM-T22-Manager-1.3b-win64.zip) · [Install T22](#install-t22) · [First sound](#first-sound) · [Link models](#two-nam-models) · [Restore NUX 2.8](#restore-nux-28)

## Before you start

- Extract the entire ZIP to a writable folder such as `C:\MINAM`. Keep both unsigned applications, the analyzer DLL and the subfolders together.
- **Already on T22?** Open your matching setup in Manager. Reinstalling erases the pedal.
- **Upgrading from T21?** Keep Manager 1.2b and a copy of your setup. Install T22 before using Phaser or Frequency Shift. Manager 1.3b blocks those writes on T21 even if **Save to pedal** appears enabled.

## Install T22

**Installation erases all presets and settings.** This unofficial firmware supports only the tested bootloader identity. An interrupted update can leave the pedal unusable. Recovery requires a working bootloader. The public package starts with eight flat presets. The hardware tests used a populated bank.

1. Save your setup and original sound files. Close all editors. Mute downstream audio and use a stable 9 V supply.
2. Put your original `ministudio_2.8.bin` in the `Recovery 2.8` folder. Use a matching [NUX Mini Studio](https://nuxaudio.com/product/ministudio/) download or your own backup. The required SHA-256 is `3062f235d8cb3638ea8d2a347dc9830ecafe79f2d64931f321b6cc4b80f3ecec`.
3. Disconnect USB and 9 V for 10 seconds. Connect USB, hold the footswitch while connecting 9 V and release it after a few seconds.
4. In Windows Device Manager, find the USB parent device with `VID_9527` and `PID_C157`. Under **Properties → Details → Device instance path**, copy the last ten digits into a single line in `device.txt` beside `MINAM USB.exe`. Keep that file private. If the ID is different or the installer rejects it, stop.
5. Open **MINAM USB**. Choose **MINAM T22** and **Check USB**. Check **Replace firmware, presets and settings**, select **Install MINAM T22** and confirm. Leave power and USB connected until the transfer finishes. Never send the payload directly to the pedal.
6. Close the installer. Disconnect both cables for 10 seconds. Connect 9 V without pressing the footswitch. Wait five seconds and connect USB. Open **MINAM Manager**.

## First sound

1. Open `Projects/Empty.mnsetup` or your saved setup. Select a slot and click **Load file**. Use a mono A2-Lite NAM model at 48 kHz or a cabinet WAV. Manager converts cabinet IRs to 1,024 mono taps at 48 kHz.
2. Open **Chain** to arrange blocks and adjust settings. Click the reverb name to cycle through Room, Hall, Plate and Spring. Delay reaches 500 ms. Run **Auto level** after editing.
3. Connect the pedal in normal mode. Start at low volume. Choose **Live** to preview the sound over USB. **End Live** returns to the physical selector.
4. Choose **Save** for a local setup. Choose **Save to pedal** to write the listed changes to hardware. Keep power and USB connected until verification finishes.

## Pedal controls

Turn the selector to choose 01–08. Tap the footswitch for bypass. Empty slots pass a flat signal about 12 dB below unity. Bypass can be louder.

In UNITY, fully clockwise LEVEL and SIZE add 0 dB input and output gain. Assignments under **Chain → Knobs** override these defaults per preset.

## Modulation and drive

Choose **Chain → Mod**. Use one modulation effect per preset. Drag the MOD block to change its position.

| Mode | Range | Default |
|---|---|---|
| Phaser | Rate 0.10–5.00 Hz, depth and mix 0–100% | 0.55 Hz, 62%, 50% |
| Frequency shift | −200.00 to +200.00 Hz, mix 0–100% | +2.50 Hz, 35% |

Frequency shift moves every component by the same number of hertz. Start with a small offset. Set 0 Hz for bypass. Chorus, vibrato and harmonic tremolo remain available in the same slot.

Choose one drive per preset. Green, Golden and Blue now oversample at 2×. Run **Auto level** again after changing a drive. In a linked chain, drive changes can reload the temporary preview. MOD edits keep the models loaded.

## Two NAM models

1. Save separate NAM models to two slots on the pedal. For example, put a drive in 01 and an amp in 02.
2. Restart as in installation step 6. The startup check enables eligible model pairs.
3. In the chain for 01, set **NAM B** to 02 and place it after **NAM A**. The link uses only the model from 02. Replacing that model changes the sound of 01.

## Save and share

Save a linked sound as a bank or setup so its source travels with it. A single preset cannot carry the link. Keep a separate copy before saving Phaser or Frequency Shift. Files using either mode require Manager 1.3b and T22.

| File | Contents |
| --- | --- |
| `.mnpreset` | One unlinked sound |
| `.mnbank` | Eight slots with their links |
| `.mnsetup` | Eight slots, selected position and calibration |

**Include original files** adds available source files. Playable data remains embedded even when this option is off. Share only sounds you have permission to distribute.

## Restore NUX 2.8

Restoring erases MINAM settings and presets. Repeat steps 1–4 with the matching original file. In **MINAM USB**, choose **NUX 2.8**, **Check USB**, **Replace firmware, presets and settings** and **Restore NUX 2.8**. Confirm and wait for completion. Restart as in step 6 with Manager closed. If the bootloader is unavailable, contact NUX support.
