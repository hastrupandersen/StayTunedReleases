## What's new

- **RF Board updates work in both firmware slots.** Before, an update could report success while the old firmware kept running. StayTuned now checks that the new version is running.
- **RF Board updates need a file named `rf_board-<version>.hex`** from [releases/rf-board](https://github.com/hastrupandersen/StayTunedReleases/tree/main/releases/rf-board). A file with only one of the two images is refused, and the RF Board is left untouched.
- **Quicker access to presets:** hold the SWR box on the main screen to open the preset list.
- **Steadier menu:** the menu opens or closes once per touch, also when the finger rests on the screen.

## Files

- `firmware-1.1.36.bin`: firmware for StayTuned on the ESP32 hardware. Not for the StayTuned Controller board
- `user-guide-1.1.36.zip`: user guide with pictures
- `rest-api-1.1.36.zip`: API reference and Bruno collection
