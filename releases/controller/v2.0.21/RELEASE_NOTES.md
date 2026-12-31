## StayTuned Controller v2.0.21

### New
- **SWR Curve**: after a tune, the tuner can show how far you can move the dial before you have to tune again. It steps the radio up and down through the band over CAT, measures the SWR on each frequency and draws a graph. The range where the SWR is good is shown in green, and you can save it in the active preset or a new one.
- You find it in the gear menu, on the tune screen after a tune where the tuner keyed the radio, and on the web page (Motors, **SWR Curve**).
- It needs the RF Board and a radio on CAT, with **CAT Tune Carrier** set. RTTY is the best choice.
- The radio transmits only after you have tapped **Start**, and always inside the band. **ABORT** stops it at once.
- New settings under **SWR**: the SWR limit for the range, how high the curve goes, and your IARU region. Set the region if you are outside Europe and Africa.

The SWR Curve has been tested with a Yaesu FTDX10. It should also work with the other radios the tuner supports; tell us if yours behaves differently.

### Changed
- The progress bar flickers less during downloads and firmware updates.

### User guide
- New section "SWR Curve", with how to read the graph and what to do for each message.

Are you updating from a version older than 2.0.16? Install this version before you update the RF Board.

