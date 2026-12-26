## What's new

- **Firmware updates work in both slots.** One file now holds the firmware for both, and the bootloader refuses an image built for the other slot. Before, an update to slot B could report success while the old firmware kept running.
- **I²C address selected with jumper JP1:** 0x30 when open, 0x31 when closed. Two boards can share one bus.
- **Safer bootloader:** an interrupted upload is no longer mistaken for new firmware, and update mode ends by itself after 15 seconds without a command.
- **No debug output** on the serial pin while measuring. The bootloader still prints a few lines at start.

## Files

- `rf_board-2.7.hex`: update over I²C, for example from StayTuned's SD card
- `rf_board-2.7-pickit.hex`: bootloader and firmware, for a PICkit. Programming can erase a saved calibration, so note the values first

## Before you update

- Updating from StayTuned needs a version newer than v1.1.35, or newer than v2.0.14 on the StayTuned Controller board.
- The bootloader changes are only in the PICkit file. An update over I²C doesn't replace the bootloader.
- If an earlier update reported success but the old version kept running, program the PICkit file instead.

