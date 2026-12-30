# MINAM Manager 1.2b RC1

NUX Mini Studio NSS-3 · T21 P2R5 · Windows x64 · .NET Framework 4.8

[Download T21 P2R5 and Manager](https://github.com/lmaser/MINAM/releases/download/t21-p2r5-rc1/MINAM-T21-P2R5-Manager-1.2b-RC1-win64.zip) · [Installation](#install-t21) · [Restore NUX 2.8](#restore-nux-28) · [T12 stable guide](https://github.com/lmaser/MINAM/blob/v1.4.0/GUIDE.md)

Extract the ZIP to a writable folder on drive C, such as `C:\MINAM`. Keep both applications, the analyzer DLL and the subfolders together. Manager works offline.

**Already running P2R5?** Open your saved setup in Manager. Reinstalling would erase the sounds on your pedal. Several T21 builds report USB 0132, so the USB version alone cannot identify P2R5.

## First sound

1. Open `Projects/Empty.mnsetup` or your saved setup. The eight positions correspond to the pedal selector.
2. Select a position and click **Load file**. Choose a mono A2-Lite NAM model at 48 kHz or a cabinet WAV. Manager converts cabinet IRs to 1,024 mono taps at 48 kHz.
3. Edit the block order and settings in **Chain**. Click the reverb name to cycle through Room, Hall, Plate and Spring. Run **Auto level** after changing the chain.
4. With the monitor low, connect the pedal in normal mode. Click **Live** to preview. **End Live** returns to the physical selector.
5. Click **Save** for a local setup. Choose **Save to pedal** to write the listed changes to hardware. Keep power and USB connected until verification finishes.

## Two NAM models

Save two separate NAM models to different positions on the pedal. Disconnect USB and 9 V for 10 seconds, then connect 9 V without pressing the footswitch. Wait five seconds before connecting USB. The startup check enables eligible pairs.

In the first preset’s chain, select the second slot as **NAM B**. For example, put a drive model in 01 and an amp model in 02. Set NAM B in 01 to use 02 and place it after NAM A. Only the model from 02 is used. Replacing it changes the sound of 01.

## Pedal controls

Turn the selector to choose 01–08. Tap the footswitch for bypass. Empty slots pass a flat signal about 12 dB below unity. Bypass can be louder.

With **UNITY**, fully clockwise LEVEL and SIZE add 0 dB input and output gain. A custom assignment under **Chain → Knobs** overrides the default for that preset.

## Save and share

| File | Contents |
| --- | --- |
| `.mnpreset` | One unlinked sound |
| `.mnbank` | Eight slots and their NAM links |
| `.mnsetup` | The bank, selected position and calibration |

Use a bank or setup for linked presets. **Include original files** adds available sources. Playable data remains embedded even with this option off. Share only sounds you have permission to distribute.

## Install T21

**This unofficial firmware replaces all presets and settings.** Back up your projects and original files. A failed transfer can leave the pedal unusable. Recovery requires a working USB bootloader.

1. Close all editors. Mute downstream audio and use a stable 9 V supply.
2. Put your original `ministudio_2.8.bin` in the `Recovery 2.8` folder. Use a matching [NUX Mini Studio](https://nuxaudio.com/product/ministudio/) download or your backup. The required SHA-256 is `3062f235d8cb3638ea8d2a347dc9830ecafe79f2d64931f321b6cc4b80f3ecec`.
3. Disconnect USB and 9 V for 10 seconds. Connect USB, hold the footswitch while connecting 9 V, then release it after a few seconds.
4. In Windows Device Manager, find the USB parent device with `VID_9527` and `PID_C157`. Under **Properties → Details → Device instance path**, copy the last ten digits into a single line in `device.txt` beside `MINAM USB.exe`. Keep this file private. The installer accepts only the tested bootloader identity. Stop if the check fails.
5. Open **MINAM USB**. Select **MINAM T21 P2R5** and click **Check USB**. Tick **Replace firmware, presets and settings**, select **Install MINAM T21 P2R5** and confirm. Leave both cables connected until the transfer finishes.
6. Close the installer. Disconnect both cables for 10 seconds. Connect 9 V without pressing the footswitch. Wait five seconds, connect USB and open Manager.

## Restore NUX 2.8

Restoring erases MINAM settings and presets. Repeat installation steps 1–4. In **MINAM USB**, choose **NUX 2.8** and click **Check USB**. Tick **Replace firmware, presets and settings** and choose **Restore NUX 2.8**. Confirm and wait for completion. Restart as in step 6 with Manager closed. If the bootloader is unavailable, contact NUX support.
