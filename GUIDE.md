# MINAM Manager 1.7b · T26

NUX Mini Studio NSS-3 · Windows x64 · .NET Framework 4.8

[Download ZIP](https://github.com/lmaser/MINAM/releases/download/t26/MINAM-T26-Manager-1.7b-win64.zip) · [Install](#install-t26) · [First sound](#first-sound) · [Banks](#banks) · [Knobs](#knob-assignments) · [Recall](#preset-recall) · [Save a rig](#save-and-share) · [Restore NUX 2.8](#restore-nux-28)

## Before you start

- Extract the ZIP to a new writable folder such as `C:\MINAM`. Keep both unsigned applications, the analyzer DLL and the subfolders together.
- Already running T26? Skip installation. Open your matching local rig before connecting.
- Upgrading from T25? Keep [T25 and Manager 1.6b](https://github.com/lmaser/MINAM/releases/tag/t25) and your original rig for rollback. **Export all banks** saves the local project. It cannot retrieve missing models from the pedal.
- Manager 1.7b opens T25 rigs with their saved defaults and T24 rigs in **Physical** mode. New dynamics, drive and EQ assignments require T26 for Live and hardware writes. Banks using them save as v13. Manager 1.6b cannot open v13 banks.
- To restore a rig after installation, follow [Save and share](#save-and-share).

## Install T26

**Installation erases all presets and settings.** MINAM USB checks the tested bootloader identity, including the ten-digit serial. A matching model name and USB ID alone do not guarantee compatibility. An interrupted update can leave the pedal unusable. Recovery requires a working bootloader.

1. Save your setup and original sound files. Close all editors. Mute downstream audio and use a stable 9 V supply.
2. Put your original `ministudio_2.8.bin` in the `Recovery 2.8` folder. Use your own backup or obtain Mini Studio firmware 2.8 directly from NUX. Verify the file before installing. The required SHA-256 is `3062f235d8cb3638ea8d2a347dc9830ecafe79f2d64931f321b6cc4b80f3ecec`.
3. Disconnect USB and 9 V for 10 seconds. Connect USB, hold the footswitch while connecting 9 V and release it after a few seconds.
4. In Windows Device Manager, find the USB parent device with `VID_9527` and `PID_C157`. Under **Properties → Details → Device instance path**, copy the last ten digits into a single line in `device.txt` beside `MINAM USB.exe`. Keep that file private. If the ID is different or the installer rejects it, stop.
5. Open **MINAM USB**. Choose **MINAM T26** and **Check USB**. Check **Replace firmware, presets and settings**, select **Install MINAM T26** and confirm. Leave power and USB connected until the transfer finishes. Never send the payload directly to the pedal.
6. Close the installer. Disconnect both cables for 10 seconds. Connect 9 V without pressing the footswitch. Wait five seconds and connect USB. Open **MINAM Manager**.

## First sound

1. Choose **Open** (Ctrl+O) and load `Projects/Empty.mnrig` for a fresh installation. Click **Connect USB**. The public firmware starts on Bank B in UNITY.
2. Select a slot and click **Load file**. Use a mono 48 kHz A2-Lite NAM model or a cabinet WAV. Manager converts cabinet IRs to 1,024 mono taps at 48 kHz.
3. Open **Chain** to arrange blocks. Click the reverb name to cycle through Room, Hall, Plate and Spring. Delay reaches 500 ms. Run **Auto level** after editing.
4. Start with the monitor volume low. A preset can recall full output even with the knobs turned down. Choose **Live** to preview edits on the pedal. **End Live** returns to the physical selector.
5. Choose **Save setup** to save the current bank locally. **Save to pedal** writes the listed changes to hardware. Keep power and USB connected until verification finishes.

## Banks

| Control | Action |
| --- | --- |
| Selector | Choose 01–08 in the active bank |
| Short press | Toggle bypass |
| Hold for about two seconds | Advance A → B → C → A at the same slot. Release before advancing again |
| Bank A, B or C in Manager | Switch the local view offline or select that bank on a connected T26 |

End Live and finish any transfer before changing banks. The LED indicates the bank when the effect is on. Wait five seconds after switching before powering off. The pedal recalls the last bank. The physical selector sets the slot.

Empty slots pass a flat signal about 12 dB below unity. Bypass can be louder. Calibration applies to all banks. In UNITY with inherited controls, LEVEL and SIZE at 100% add 0 dB input and output gain. [Preset recall](#preset-recall) can override the physical positions.

## Knob assignments

1. Enable the effect in **Chain → FX**. For EQ, enable the block and set band 3 to an active bell in **Route/EQ**.
2. Open **Chain → Knobs → Custom**. Select **LEVEL 1**, **LEVEL 2**, **SIZE 1** or **SIZE 2**. Assign each target once. **Fixed** clears a row. **Inherit** restores the global controls.
3. Set the range, direction and curve per row. Halfway through the travel, Linear covers 50%, Square 25% and Fast 75%. Reverse flips the position before the curve. Input and Output interpolate in amplitude.
4. Preview in **Live** at low volume. Run **Auto level**, check the full range and choose **Save to pedal**. Changing an assignment may reload the preview.

| T26 target | Range | Applies to |
| --- | --- | --- |
| Comp or Bloom | 0–100% | Tight compression or Bloom amount |
| Comp Mix | 0–100% | Tight parallel mix |
| Drive or Boost | 0–100% or −18 to +18 dB | Overdrive or booster gain |
| OD Level or Level | −12 to +12 dB or 0–200% | Overdrive or booster output |
| Gate | −80 to −20 dBFS | Gate threshold |
| EQ A Bell | −18 to +18 dB | EQ A band 3 gain |
| EQ B Bell | −18 to +18 dB | EQ B band 3 gain |

**FX** marks assigned controls with an asterisk. **Route/EQ** shows which knob owns the bell gain. Frequency and Q stay editable. Edit mapped values in **Knobs**. Clear the row before disabling its effect or changing the bell type. Zero drive keeps the effect active. NAM model settings stay fixed.

Other targets include Input, Output, Delay, Reverb, Ambience, Decay, MOD Mix and MOD Depth. Ambience scales both stored wet levels and reserves Delay and Reverb.

For a rhythm preset with Tight, set SIZE 1 to Comp Mix, 0–70%, Linear. Set SIZE 2 to Comp, 20–60%, Square. Halfway gives 35% parallel mix and 30% compression.

## Preset recall

Open **Chain → Knobs → Recall**. Choose one mode per preset. Each knob takes control independently. Selecting **Physical** clears both defaults.

| Mode | On preset load | When you move a knob |
| --- | --- | --- |
| Physical | Use both knob positions immediately | Follow the knob |
| Instant | Start at the saved pair | Take control on the first deliberate move. The value can jump |
| Pickup | Start at the saved pair | Take control on reaching or crossing the saved position |

1. Select **Instant** or **Pickup**. Set **Default** for LEVEL and SIZE from 0 to 100%. These positions apply before the assignment curves. Select **Targets** to return to assignments.
2. Select the active preset or start **Live**. **Current** shows the effective value and **Physical** shows the knob position. Offline, the editor uses the saved defaults.
3. **Set as default** copies both effective values into the local preset. From **Physical**, this enables **Instant**. During Live, **Reset Live** reloads the local defaults.
4. Run **Auto level** if needed. It uses the saved pair as the level reference and samples several positions for peaks. Check the result with your guitar. Choose **Save setup** for the local bank and **Save to pedal** for hardware.

Bypass retains temporary changes. Changing presets recalls the next preset's settings. Turning a knob never saves a preset.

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

1. Save separate NAM models to two slots in the same bank. For example, put a drive in 01 and an amp in 02.
2. Restart as in installation step 6. The startup check enables eligible model pairs.
3. In the chain for 01, set **NAM B** to 02 and place it after **NAM A**. The link uses only the model from 02. Replacing that model changes the sound of 01.

## Save and share

| File | Contents |
| --- | --- |
| `.mnpreset` | One unlinked sound |
| `.mnbank` | Eight slots with their links |
| `.mnsetup` | One bank, selected slot and calibration |
| `.mnrig` | All three banks, their selected slots, active bank and shared calibration |

**Export all banks** saves the three local banks. Open or edit each bank first. Keep a linked preset and its source in the same bank. **Include original files** adds available sources. Playable data stays embedded even with this option off. Share only sounds you have permission to distribute.

To restore a rig, open its `.mnrig` file. Opening it replaces the three local banks. Write each bank separately with **Save to pedal**, then select the bank you want to recall at startup. Keep your local files as backups.

## Restore NUX 2.8

Restoring erases MINAM settings and presets. Repeat [installation steps 1–4](#install-t26) with the matching original file. In **MINAM USB**, choose **NUX 2.8**, **Check USB**, **Replace firmware, presets and settings** and **Restore NUX 2.8**. Confirm and wait for completion. Restart as in step 6 with Manager closed. If the bootloader is unavailable, contact NUX support.
