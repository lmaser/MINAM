# MINAM Manager 1.4.0

NUX Mini Studio NSS-3 · T12 · Windows x64

## Start here

1. Extract the [editor ZIP](https://github.com/lmaser/MINAM/releases/download/v1.4.0/MINAM-Manager-1.4.0-win64.zip) to a new writable folder on drive C. Keep `MonoDSP11.dll` beside `MINAM Manager.exe`.
2. Run `MINAM Manager.exe`. You can edit offline. To use USB, connect one NSS-3 running T12 in normal mode. **Keep T12 installed when upgrading from Manager 1.3.0.**
3. Choose **File → Open** to load an existing setup or `.a2set` project. For a stock pedal, see [Install T12](#install-t12).

## Load and edit sounds

Drop a `.nam`, `.namb` or `.wav` file onto a slot, or select the slot and click **Load file**. NAM requires mono A2-Lite at 48 kHz. Manager converts cabinet WAVs to 1,024 mono taps at 48 kHz.

- Press **F2** or double-click to rename. Drag one slot onto another to swap them.
- Right-click to copy, paste or clear a slot. Press **Ctrl+Z** to undo.
- Choose **Auto level** to calculate fixed gain trims, or adjust **IN** and **OUT** manually.
- With the monitor low, click **Live** to preview over USB. **End Live** returns control to the physical selector. End Live before opening a package.

## Presets, banks and setups

Use **File → Open** (**Ctrl+O**) or drop a package on its destination. Opening a file changes the editor only.

| Format | Save | Load |
| --- | --- | --- |
| Preset `.mnpreset` | Right-click a slot → **Save preset** | Right-click the destination → **Load preset**. The sound, name, type and gain trims move together. |
| Bank `.mnbank` | Click the bank header → **Export bank** | Click the destination header → **Import bank**. Global calibration stays unchanged. |
| Setup `.mnsetup` | **File → Save setup** (**Ctrl+S**) | Restores all 19 slots in order, including empty slots, the editor selection and global calibration. Physical knob positions and bypass are excluded. |
| Legacy `.a2set` | **File → Export legacy .a2set** | Opens projects from 1.3.0. Names and trims are preserved. Global calibration and original files are omitted. |

Banks A and B each hold eight sounds. When importing eight sounds into C, choose three for C1–C3. A three-sound bank replaces only the first three slots in A or B. You can use NAM or WAV in any sound slot.

**Ctrl+N** starts an empty setup. **Ctrl+Shift+S** saves a new copy. At startup, the last automatic session takes priority. If there is no previous session and `Projects` contains a single `.mnsetup`, Manager opens it.

### Include original files

All three new formats work without access to the source files. **Include original files** adds the available `.nam`, `.namb` and `.wav` files. The checkbox shows how many are available. It starts unchecked for a new copy. **Save** keeps the current setup's choice.

Right-click a slot and choose **Attach original** to add a matching source without changing the sound. Use **Save original** to extract it. Each original can be up to 8 MiB. The package limit is 160 MiB.

Even with the checkbox off, the package contains playable sound data. Check redistribution rights before sharing.

## Save to the pedal

1. Save a local `.mnsetup` first. USB reads slot identifiers and cannot recover the stored sounds or their names.
2. Connect USB and check the pending slots. Click the selected slot's **Include** or **Exclude** label to change the selection.
3. Lower the monitor. Click **Save to pedal** and review the confirmation. Audio pauses while Manager writes and verifies the changes. Keep power and USB connected.
4. If the setup has a pending calibration change, Manager applies it after the sounds. When no change is pending, clicking a calibration control while connected saves it immediately.

## Play

Tap the footswitch for bypass. Hold for about a second to cycle A, B and C. Release between bank changes. Only one sound plays at a time. Lower the monitor before switching between NAM and WAV.

| Sound | LEVEL | SPACE |
| --- | --- | --- |
| NAM in UNITY (default) | −12 to 0 dB input | Output volume |
| NAM in AUTO | 0 dB at midpoint, up to +6 dB | Output volume |
| WAV cabinet IR | Output volume, mute to 0 dB | Dry fully clockwise. Turn left for more room and a longer decay. |

In **UNITY**, both knobs fully clockwise add 0 dB to the saved NAM trims. A speaker model in NAM format still uses the NAM controls. **AUTO** changes the input range. **Auto level** sets trims for one sound.

### Calibration

Lower the monitor and center LEVEL before leaving UNITY. Hold the selector on a setting for about one second to save it on the pedal.

| Position | Setting |
| --- | --- |
| C4 | Direct input |
| C5 | Calibrated input |
| C6 | Raw output |
| C7 | Normalized output. Volume may increase. |
| C8 | Calibrated output |

Missing calibration references fall back to project levels. Select **UNITY** or **AUTO** below bank C to reset these overrides.

## Install T12

**Only for an NSS-3 that needs T12.** This unofficial firmware replaces all presets and settings. A failed update can leave the pedal unusable. Recovery requires a working USB bootloader. Back up your projects and original files, use stable power and mute downstream equipment.

1. Extract the [T12 installer package from v1.3.0](https://github.com/lmaser/MINAM/releases/download/v1.3.0/MINAM-Manager-1.3.0-T12-win64.zip) to a separate folder. Use `MINAM USB.exe` from that folder for installation and recovery. Keep using Manager 1.4.0 for editing.
2. Place your original `ministudio_2.8.bin` from [NUX support](https://nuxaudio.com/product/ministudio/) or your backup beside `MINAM USB.exe`. The installer verifies the file before use.

   Required SHA-256 `3062f235d8cb3638ea8d2a347dc9830ecafe79f2d64931f321b6cc4b80f3ecec`

3. Close all editors. Disconnect USB and 9 V for 10 seconds. Connect USB, hold the footswitch while connecting 9 V, then release it.
4. In Windows Device Manager, select the USB parent device. Open **Properties → Details → Device instance path**. Check for `VID_9527` and `PID_C157`.
5. Save the final ten digits of that path as one line in `device.txt` beside `MINAM USB.exe`. Keep this file private. The installer accepts only the tested bootloader identity.
6. Open **MINAM USB**, choose **MINAM T12** and click **Check USB**. Stop if verification fails. Confirm the installation and keep both cables connected until the transfer finishes.
7. Disconnect both cables for 10 seconds. Connect 9 V without pressing the footswitch, then USB. Open Manager 1.4.0 and check **UNITY**. A fresh T12 installation has 19 empty slots. At maximum knob settings, empty slots pass a flat signal around −12 dB. Bypass can be louder.

### Restore NUX 2.8

If the bootloader responds, repeat the update procedure with **NUX 2.8** selected in MINAM USB. Recovery overwrites presets and settings. If the bootloader is unavailable, contact NUX support.

## Verification

Manager 1.4.0 passed offline file and session tests. Calibration transfers were simulated. T12 was previously tested on one NSS-3 with 19 populated slots. The empty bank was tested in emulation.
