# StayTuned Firmware Releases

Precompiled firmware binaries for **StayTuned**, an ESP32-based automatic
balanced antenna tuner controller, and for the **RF Board**, which measures
power, SWR and frequency for it. This repository publishes ready-to-flash
builds; project source code is maintained separately.

| Folder | Firmware for |
|---|---|
| [`releases/staytuned/`](releases/staytuned/) | StayTuned on the ESP32 hardware |
| [`releases/controller/`](releases/controller/) | StayTuned on the StayTuned Controller board (ESP32-S3) |
| [`releases/rf-board/`](releases/rf-board/) | [RF Board](https://www.hastruptech.dk/projects/rf-board/) (PIC18F27Q43), see [below](#rf-board) |

## Downloading

Each version lives in its own folder, named after its tag. For StayTuned on the
ESP32 hardware, for example, [`releases/staytuned/v1.1.36/`](releases/staytuned/v1.1.36/)
contains:

- `firmware-X.Y.Z.bin` — the firmware binary
- `USER_GUIDE.md` — the user guide matching that version
- `RELEASE_NOTES.md` — what changed in that version

The newest folder (highest version number) is the latest release.

## Installing

1. Copy the downloaded `.bin` file onto the root of the device's SD card.
2. On the device, open the gear menu → **About** → **Update Firmware from SD**.
3. Select the file from the list and confirm — the device flashes it and
   reboots automatically. No USB cable or WiFi connection is required.

## RF Board

Each version folder under [`releases/rf-board/`](releases/rf-board/) contains:

- `rf_board-X.Y.hex` — update file, for a board that already has firmware
- `rf_board-X.Y-pickit.hex` — bootloader and firmware, for programming a new
  board with a PICkit
- `USER_GUIDE.md` — the user guide matching that version
- `RELEASE_NOTES.md` — what changed in that version

To update the RF Board from StayTuned:

1. Copy `rf_board-X.Y.hex` onto the root of the SD card.
2. Open the gear menu → **About** → **RF Meter FW** and select the file.
3. When the update has finished, check that the RF Board shows the new version.

This needs a StayTuned version **newer than v1.1.35**, or **newer than v2.0.14**
on the StayTuned Controller board. With older versions the update can fail, or
report success while the old firmware keeps running.

Programming with a PICkit can erase a calibration saved on the board, so note
the values first.

## License

These firmware binaries are licensed under **CC BY-NC-ND 4.0**
(Attribution-NonCommercial-NoDerivatives 4.0 International) — see
[LICENSE](LICENSE).

In short: free to download and use for personal, non-commercial purposes.
Modifying, reverse engineering, repackaging, or redistributing altered
versions of the binaries is not permitted, and commercial use requires
separate permission from the author.
