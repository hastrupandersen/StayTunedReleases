## What's new

- **RF Board updates work in both firmware slots.** Before, an update could report success while the old firmware kept running. StayTuned now checks that the new version is running.
- **RF Board updates need a file named `rf_board-<version>.hex`** from [releases/rf-board](https://github.com/hastrupandersen/StayTunedReleases/tree/main/releases/rf-board). A file with only one of the two images is refused, and the RF Board is left untouched.

## Files

- `staytuned-controller-firmware-2.0.15.bin`: firmware for the StayTuned Controller board (ESP32-S3). Not for the older ESP32 hardware
- `user-guide-2.0.15.pdf`: user guide
- `rest-api-2.0.15.pdf` and `rest-api-2.0.15.zip`: API reference, and the same with a Bruno collection
