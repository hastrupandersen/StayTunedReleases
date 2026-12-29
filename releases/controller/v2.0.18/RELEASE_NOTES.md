## StayTuned Controller v2.0.18

**Install this version before you update the RF Board, if your controller has a version older than 2.0.16.**

### Changed
- The board that measures power, SWR and frequency is now called **RF Board** everywhere: on the touch screen, on the web pages and in the guides. It was also called "RF meter" before. It works as before, and your settings and calibration are kept.
- After the update, reload any tuner page that is still open in your browser (Ctrl+F5). An old page shows the RF Board as not connected.
- REST API: the field `rfMeter` is now `rfBoard`, and `rfMeterSeen` is now `rfBoardSeen`. Change your own scripts if they read these fields.

### User guide
- New chapter "Which Setup Do You Have?": a table of what you can do with the tuner only, with the RF Board, and with the RF Board and a CAT cable to the radio, and how you operate the tuner in each case.
- Functions that need the RF Board or CAT now say so at the start of their section.
- Corrected default and range of the L Sweep setting in the Auto-Tune chapter.

