## StayTuned Controller v2.0.19

**Install this version before you update the RF Board, if your controller has a version older than 2.0.16.**

### Fixed
- No more false SWR alarms during a fine tune or an auto-tune. The tuner passes through points with a high SWR while it searches, and the alarm went on at some of them. If the SWR is still too high when the tune has ended, the alarm starts as usual.
- The web page **Presets** no longer flickers during a tune. It shows "Fine tune: ..." or "Auto-tune: ..." until the tune ends, also when you start it on the touch screen.

After the update, reload any tuner page that is still open in your browser (Ctrl+F5).

### User guide
These were already in the guide for version 2.0.18, but not in its release notes:
- How to make presets with an antenna analyzer if you don't have the RF Board, and how auto mode uses the frequency range of a preset.
- Only the MIN (home) limit switches are required. The MAX switches are optional.
- New warning: check the motor direction the first time you start the tuner.

