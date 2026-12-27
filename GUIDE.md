# MINAM Manager 1.3.0  /  T12  /  Windows x64

Compatibility
-------------

Only for the NUX Mini Studio NSS-3. Use a short writable folder on C and keep the extracted files together. Do not run the programs from inside the ZIP.

For editing projects offline, open MINAM Manager.exe. Installation is optional.

Flashing erases presets and settings. Save your original files and projects first. Use stable power and mute downstream equipment. Connect only one NSS-3. Never interrupt a transfer. A working USB bootloader is required for recovery.

Before flashing
---------------

1. Obtain the original ministudio_2.8.bin for your NSS-3 from NUX or your own backup. Put it beside MINAM USB.exe. The installer checks the exact file before preparing an update or a restore.

   [NUX support](https://nuxaudio.com/product/ministudio/)

   Required SHA-256  3062f235d8cb3638ea8d2a347dc9830ecafe79f2d64931f321b6cc4b80f3ecec

2. Close all editors. Disconnect USB and 9 V for 10 seconds. Connect USB. Hold the footswitch while connecting 9 V and then release it.
3. In Windows Device Manager, find the NSS-3 USB device in update mode. In Properties > Details > Device instance path, check for VID_9527 and PID_C157. Use the USB parent device, not a HID child.
4. Save the final ten digits of that instance path as a single line in device.txt next to MINAM USB.exe. Keep this file private. The installer compares the ID against the tested bootloader and checks the connected hardware. If the check fails, stop. There is no support for unverified revisions.

Installation
------------

1. Open MINAM USB.exe. Choose MINAM T12 and click Check USB.
2. Confirm replacement and start the installation. Keep power and USB connected until the transfer is complete.
3. Unplug both cables for 10 seconds. Connect 9 V without holding the switch, then connect USB. Keep the monitor muted.
4. Open MINAM Manager.exe and connect USB. Check UNITY. The public bank shows Empty for all 19 slots. Empty slots use the IR controls. With both knobs fully clockwise, they pass a flat signal at about -12 dB. Bypass can be louder.

Load a sound
------------

BANK A and BANK B each have eight free slots. All 19 slots accept compatible NAM models or WAV cabinet IRs. The type appears on each row.

1. Select a slot. Drop a .nam, .namb or .wav file on it, or use Load file. Use mono A2-Lite at 48 kHz. Cabinet WAV files are mixed to mono and converted to 1,024 taps at 48 kHz.
2. Use Auto level for that sound or adjust IN and OUT manually. Click Live to preview. Raise the monitor slowly. End Live returns to the physical selector.
3. Save as stores a local project with the names and audio data. Double-click a name or press F2 to rename. Drag to swap. Names stay in your project.
4. Save to pedal writes included changes and verifies them. Audio pauses during the write. Keep the project for future edits. A USB slot check reads identifiers, not a backup of the stored audio data.

Playing
-------

Tap for bypass. Hold for about a second to cycle A, B and C. Release between bank changes.
- A1–A8   Suggested amp heads. Add a cabinet downstream.
- B1–B8   Suggested full rigs. Use directly into a mixer or monitors.
- C1–C3   Suggested cabinet IRs. Disable the upstream cabinet.

One slot plays at a time. Controls follow the file type across all banks. Turn down the monitor before switching between a NAM model and a WAV cabinet.

WAV cabinet IRs
---------------

LEVEL controls output volume. Fully clockwise adds 0 dB. Fully counterclockwise mutes the processed signal.
SPACE adds room reflections. Fully clockwise is dry. Turn it left for more ambience and a longer decay. This room effect is specific to MINAM. A NAM capture of a speaker still uses the NAM controls.

NAM models
----------

UNITY is the default. LEVEL adjusts input from -12 to 0 dB. SPACE controls output volume. Both knobs fully clockwise add 0 dB to the saved trims.
AUTO puts 0 dB input at the midpoint and allows up to +6 dB. SPACE at maximum adds 0 dB. Lower the monitor and center LEVEL before leaving UNITY.

Calibration
-----------

C4 Direct input, C5 Calibrated input, C6 Raw output, C7 Normalized output, C8 Calibrated output.
Click a setting in the editor or stay on its selector position for about one second. These settings exit UNITY and save immediately. Missing references fall back to project levels. C7 may raise the volume. Select UNITY or AUTO below bank C to reset these overrides.

Recovery
--------

If the USB bootloader still responds, enter update mode again. Choose NUX 2.8 in MINAM USB and repeat the transfer and power cycle. Recovery replaces all presets and settings. If the bootloader is unavailable, contact NUX support.

Credits
-------

Click the eye or BY NMSTR in the editor. See NOTICE.txt for third-party licenses.
