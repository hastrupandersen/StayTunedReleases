# StayTuned - User Guide

![StayTuned main screen in Preset mode](docs/images/main-preset.svg)

**StayTuned** is an ESP32-based automatic antenna tuner with a 3.2" touchscreen (320×240 pixels). Two stepper motors drive the variable capacitor and the roller inductor. On its own the tuner recalls saved positions and is tuned by hand. With the **RF Board**, which measures power, SWR and frequency, it can find a match by itself, remember it per frequency and move straight back to it the next time you transmit there. With a **CAT** cable to the radio it also follows the radio's dial.

> **What you need**
> - The StayTuned controller with the 3.2" touch display
> - A tuner with a variable capacitor and a roller inductor, each driven by a stepper motor with a home (MIN) limit switch, on the StayTuned Controller board (ESP32-S3, TMC5160 drivers)
> - Recommended: the **RF Board**, which measures SWR, power and frequency. FINE TUNE, AUTO-TUNE, auto mode and the SWR alarm need it
> - Optional: a **CAT** cable to a Yaesu or Kenwood radio, an SD card (backups and firmware updates), up to 14 hardware preset buttons on J7 and a WiFi network (web page, REST API, OTA updates)
>
> What the tuner can do depends on whether you have the RF Board and CAT: see [Which Setup Do You Have?](#which-setup-do-you-have)

## Table of Contents
1. [Overview](#overview)
2. [Which Setup Do You Have?](#which-setup-do-you-have)
3. [Hardware Overview](#hardware-overview)
4. [Getting Started](#getting-started)
5. [Typical Workflow](#typical-workflow)
6. [Main Screen](#main-screen)
7. [Operating Modes](#operating-modes)
8. [Button Reference](#button-reference)
9. [Menu System](#menu-system)
10. [Preset Management](#preset-management)
11. [Settings & Configuration](#settings--configuration)
12. [Calibration](#calibration)
13. [Auto-Tune](#auto-tune) (including [Frequency Memory](#frequency-memory-fine-tune) and [Auto Mode](#auto-mode)) and [SWR Curve](#swr-curve)
14. [SD Card Operations](#sd-card-operations)
15. [About Screen](#about-screen) and [Usage Screen](#usage-screen)
16. [Firmware Update from SD Card](#firmware-update-from-sd-card) (including [Check Updates](#check-updates))
17. [SWR Alarms](#swr-alarms)
18. [WiFi & OTA Updates](#wifi--ota-updates)
19. [Web Interface](#web-interface)
20. Appendices: [A Hardware Connections](#appendix-a-hardware-connections) (including [Connector Pinouts](#connector-pinouts) and [CAT / RS-232 to the radio](#cat--rs-232-to-the-transceiver-j10)) · [B Quick Reference](#appendix-b-quick-reference-card) · [C Troubleshooting](#appendix-c-troubleshooting) · [D Specifications](#appendix-d-specifications) · [E Firmware](#appendix-e-firmware-information)

---

## Overview

### Key Features
- **Dual Stepper Motor Control**: Independent control of capacitor and inductor positions
- **Two Operating Modes**: Preset Mode (quick recall) and Manual Mode (fine tuning)
- **Real-time SWR Monitoring** (RF Board): Forward/reflected power + forward PEP display with color-coded alerts
- **Fine tune and auto-tune** (RF Board): FINE TUNE refines the active preset at your transmit frequency; AUTO-TUNE finds a match from scratch
- **Frequency memory and auto mode** (RF Board): up to 1000 tuned frequencies are remembered; in auto mode the tuner follows your transmit frequency by itself
- **CAT control of the radio** (RF Board and CAT): an RS-232 port follows the radio's frequency and can key it for tuning (see [CAT / RS-232](#cat--rs-232-to-the-transceiver-j10))
- **SWR curve** (RF Board and CAT): the tuner steps the radio through the band and shows how far your tune is good, and saves that range in a preset
- **Preset System**: Save up to 50 tuning positions with 12 quick-access touch buttons and up to 14 physical buttons
- **Visual & Audio Alarms** (RF Board): High SWR warnings with user acknowledgment
- **Dual Storage**: Internal flash + optional SD card for backup/restore
- **Physical Button Support**: up to 14 hardware buttons on the KEY I/O connector J7, each assignable to any preset
- **WiFi Support**: OTA firmware updates and remote serial debugging
- **Check updates**: looks for new firmware for the tuner and the RF Board and downloads it to the SD card
- **SD Card Firmware Updates**: Browse and flash tuner firmware (`.bin`) or RF Board PIC firmware (`.hex`) from a scrollable, version-sorted list on the About screen — no USB or WiFi required

---

## Which Setup Do You Have?

The tuner works in three setups. Each one adds to the one before it:

- **Tuner only**: the controller, the display and the motors. You tune by hand and recall presets.
- **With RF Board**: the RF Board is connected to J2. The tuner measures power, SWR and frequency, and can tune by itself.
- **With RF Board and CAT**: the radio is also connected to J10, and CAT is switched on. The tuner knows the radio's frequency while you receive, and can key the radio for a tune.

| What you can do | Tuner only | With RF Board | With RF Board and CAT |
|---|:--:|:--:|:--:|
| Move the motors by hand ([Manual Mode](#manual-mode)) | Yes | Yes | Yes |
| Save and load [presets](#preset-management), on the screen, the web page or hardware buttons | Yes | Yes | Yes |
| [Web pages](#web-interface), [SD card](#sd-card-operations), settings, firmware updates of the tuner | Yes | Yes | Yes |
| See [SWR](#swr-display) and [power](#power-display) | – | Yes | Yes |
| [SWR alarm](#swr-alarms) | – | Yes | Yes |
| Preset changes are blocked while you transmit | – | Yes | Yes |
| [FINE TUNE](#frequency-memory-fine-tune) and [AUTO-TUNE](#auto-tune) | – | Yes, you key the radio | Yes, you or [the tuner](#the-tuner-keys-the-radio-for-tuning) keys the radio |
| [Frequency memory](#frequency-memory-fine-tune) | – | Yes, with the measured frequency | Yes, with the radio's own frequency |
| [Auto mode](#auto-mode) | – | Yes, moves when you transmit | Yes, also follows the dial while you receive |
| [SWR curve](#swr-curve): how far a tune is good | – | – | Yes |
| [TX per band](#tx-per-band) counters | – | Yes | Yes |

In the rest of the guide, a line like this under a heading shows what a function needs. Without such a line it works in every setup:

> **Needs:** RF Board

### Tuner only

The best tool for this setup is an **antenna analyzer**. It measures much better than the SWR meter in a radio, its curve shows where the resonance is and which way to move, and you don't have to transmit while you tune.

1. Connect the analyzer to the tuner's input, in place of the radio.
2. In [Manual Mode](#manual-mode), move the capacitor and the inductor until the analyzer shows the lowest SWR on the frequency you want.
3. Save the position as a [preset](#saving-a-new-preset), with the lowest and highest frequency it is good for (**Min kHz / Max kHz**). The analyzer's curve shows how far that is. Make one or more presets for every band you use.
4. Connect the radio again. When you change band, tap the preset's button.

> **Important**: Never transmit into the analyzer; it would be destroyed. Disconnect the radio from the tuner before you connect the analyzer.

Without an analyzer, the next best way is to transmit with low power and watch the SWR meter in the radio while you move the motors.

The SWR and Power boxes are crossed out in red, and **FINE TUNE** and **AUTO-TUNE** are grey. With the tuner only, you choose the preset yourself, because the tuner doesn't know your frequency. Enter the frequency range anyway: as soon as you add an RF Board, with or without CAT, [auto mode](#auto-mode) uses it to choose the preset for you.

> **Important**: Without the RF Board the tuner can't tell that you are transmitting, so it doesn't stop you from loading a preset under power, which can damage the tuner. Always unkey before you load a preset, and tune by hand with low power only.

### With RF Board

1. Load the band's preset, key a low-power carrier and tap **FINE TUNE**; or let **AUTO-TUNE** find a match from scratch.
2. The result of a good fine tune is stored in the frequency memory.
3. Hold **FINE TUNE** to switch to auto mode. When you key the radio on a new frequency, the RF Board measures the frequency, and the tuner finds the position for it:
   - **A fine-tuned frequency** in the frequency memory that matches is preferred.
   - Otherwise it takes **the preset** whose frequency range (**Min kHz / Max kHz**) covers the frequency.

The tuner only knows your frequency while you transmit, so in auto mode the first transmission on a new frequency starts before the motors have moved. Start it with low power.

### With RF Board and CAT

Everything works as with the RF Board alone, and in addition:

- **Auto mode follows the dial while you receive**: when the radio changes frequency, the tuner finds the position in the same way (a fine-tuned frequency first, otherwise the preset whose range covers it), and the motors have normally moved before you key. It also follows the A/B key and split.
- **The tuner can key the radio for a tune**: with **CAT Tune Carrier** set, FINE TUNE and AUTO-TUNE choose the mode and power, key the radio and put everything back afterwards. It is off by default; until you set it, you key the radio yourself.
- **[SWR curve](#swr-curve)**: the tuner steps the radio up and down through the band and shows the SWR in a graph, with the range where the tune is good.
- **The frequency memory uses the radio's own frequency**, which is more accurate than the measured one on the high bands.

CAT is off by default. See [CAT / RS-232](#cat--rs-232-to-the-transceiver-j10) for the cable, the settings and the radios it works with.

**CAT without the RF Board** adds very little: the web interface shows the radio's status, but FINE TUNE and AUTO-TUNE stay unavailable, and auto mode can't be switched on or off. If auto mode was on when the RF Board was removed, it keeps following the radio. To stop that, switch **CAT Radio (J10)** off in Settings → **Connections**.

---

## Hardware Overview

The StayTuned Controller board holds everything except the parts that are connected to it: the display, the two motors, the limit switches and the RF Board. It measures 150 × 100 mm and has four M3 mounting holes.

![The StayTuned Controller board from above, with every connector marked](docs/images/board-overview.jpg)

**Needed for a working tuner**

| Connector | Marking | What it is for |
|---|---|---|
| **J1** | − / + | 12-18 V DC supply for the motors and the electronics; an ordinary 13.8 V radio power supply is ideal. This guide and the screens call it the *12 V supply*. Protected against reversed polarity; voltage and current are monitored |
| **J6** | TFT/Touch | 3.2" display with touchscreen (14-pin ribbon cable) |
| **J11**, **J12** | C Stepper | Stepper motor of the variable capacitor: coil A on J11, coil B on J12 |
| **J13**, **J14** | L Stepper | Stepper motor of the roller inductor: coil A on J13, coil B on J14 |
| **J3** | Limit Switches | One MIN (home) switch per motor is **required** for homing. A MAX switch at the other end is optional; normally the [end position](#setting-motor-end-positions) stops the motor there. Each switch closes to GND |

**Optional**

| Connector | Marking | What it is for |
|---|---|---|
| **J2** | EXT I2C | RF Board, which measures power, SWR and frequency (recommended). Without it there is no fine tune, auto-tune, auto mode or SWR alarm |
| **J10** | RS232 | CAT control of the radio, through a 9-pin sub-D connector (see [CAT / RS-232](#cat--rs-232-to-the-transceiver-j10)) |
| **J7** | Keys Connector | Up to 14 preset buttons, and two outputs that show *transmitting* and *motor moving* |
| **J15** | Alarm | Sounder for the SWR alarm |
| **J9** | SD Card | SD card module, for backups and firmware updates |
| **U10** | | Wi-Fi antenna: the small U.FL connector on the ESP32 module. The module has no antenna of its own, so Wi-Fi needs one here |

**Service**

| Part | Marking | What it is for |
|---|---|---|
| **J4** | | USB-C: programming and the serial console. It also powers the electronics when the 12 V is off, but not the motors |
| **SW2** | Reset | Restarts the controller |
| **SW1** | BOOT | Hold it while pressing Reset to start the ESP32 in programming mode. Only needed if programming over USB doesn't start by itself |
| **J8** | Debug | Serial port of the ESP32 (3.3 V logic). Not needed in normal use |
| **J5** | AUX | Spare inputs, not used by the firmware |

The solder jumpers JP1-JP11 set the I2C addresses of the chips on the board. Leave them as they are.

> **Important**: Switch off the 12 V **and** unplug USB before you connect or disconnect anything. Disconnecting a motor while its driver is on can destroy the driver.

The pins of each connector are listed in [Connector Pinouts](#connector-pinouts).

---

## Getting Started

### Initial Power-Up Sequence

1. **Hardware check**: every module the tuner can detect by itself is tested and listed with **PASS** (green), **FAIL** (red) or **not found** (orange, for the parts that are optional: the SD card and the RF Board on J2). The list covers PSRAM, flash, both I/O expanders, the 12 V monitor and the 12 V supply itself, the FRAM, both stepper drivers (they only answer with 12 V on J1), the touch controller, the SD card and the RF Board. When all is OK the screen stays for 3 s; when something failed it waits until you touch the screen or 15 s have passed, then the start-up carries on. The display itself can't be tested (it can't be read back): if you can read the list, it works. The result is also in the log, and the `h` command on the USB serial/Telnet CLI shows it again later

   ![Hardware check](docs/images/hw-check.svg)

2. **Startup screen**: the StayTuned picture with the firmware version in the bottom-right corner. It stays while WiFi connects and during homing. WiFi and time sync progress shows in a slim strip along the bottom

   ![Startup picture](docs/images/splash.svg)

3. **Touch Calibration** (first boot only):
   - Follow on-screen prompts to tap calibration targets
   - Calibration data is saved and reused on subsequent boots

4. **WiFi Configuration** (if enabled):
   - If no saved WiFi credentials, device creates access point: **"StayTuned"**
   - Password: the password shown on the touchscreen (8 characters, new every time the access point starts)
   - Connect and configure WiFi via captive portal
   - On successful connection, the web page and OTA updates are available at `staytuned.local`

5. **Automatic Homing**:

   > **Warning: check the motor direction at the first start.** If a motor turns the wrong way, it runs away from its MIN switch. Without the optional MAX switch nothing stops it at the other end until homing gives up after 60 seconds, which is up to 150 motor turns at the default speed. That can damage the capacitor, the inductor or the drive.
   >
   > - Uncouple the motors from the mechanics for the first start if you can. Otherwise place both well away from the ends by hand, with the power off.
   > - Watch the motors, the capacitor motor runs first, and be ready to tap **ABORT** or switch the 12 V off.
   > - If a motor runs the wrong way, switch the power off and swap the two wires of **one** of its coils: pins 1 and 2 on J11 (capacitor) or on J13 (inductor). Then start again.
   >
   > The **Homing Dir** setting does the same as swapping the wires, but you can't open Settings until both motors have homed.

   ![Homing screen at start-up](docs/images/homing.svg)

   - Each motor runs to its limit switch. The startup picture stays, with a strip at the bottom showing "Waiting..." → "Homing..." → "Complete" or "FAILED" per motor (Cap, Ind)
   - **ABORT** stops homing (the tuner then shows the failure screen with **Reboot**)
   - Sequence per motor:
     - If the limit switch is already active, the motor first backs off until the switch clears
     - It runs fast to the switch, backs off, and approaches it again slowly; the point where the switch triggers is position 0
     - The **Home Offset** setting (default 0) is applied after that
   - If homing fails, check:
     - Limit switch wiring (J3: capacitor MIN on pin 2, inductor MIN on pin 3, GND on pin 1)
     - Switches must deactivate after backing off (not stuck/shorted)
     - The 12 V supply on J1
     - No mechanical obstructions
     - The motor direction: a motor that runs away from its switch needs the two wires of one coil swapped (see the warning above)

   ![Homing failed screen](docs/images/homing-failed.svg)

   The failure screen lists which motor failed and what to check; tap **Reboot** to try again.

6. **Ready to Use**: System displays the Main Screen

---

## Typical Workflow

The first time you set up the tuner, and whenever you add an antenna or band, work through these steps. After that, day-to-day operation is step 5 only.

> Steps 4 and 5 need the **RF Board**. Without it, do steps 1-3, preferably with an antenna analyzer (see [Tuner only](#tuner-only)), and then operate by tapping the preset buttons. See [Which Setup Do You Have?](#which-setup-do-you-have).

**1. Set the travel limits** (once). In Manual mode, move each motor to the end of its useful range, then ⚙ → Settings → **System** → **Travel Limits** → **Set at Current** for that motor. Every move is limited to 0 … end position. See [Hardware Calibration](#hardware-calibration).

**2. Make a preset per band.** In Manual mode, tune for a low SWR (or use **AUTO-TUNE**, with the RF Board), open ⚙ → **Presets** → **Save**, type a name and enter the band's **Min kHz / Max kHz**. The frequency range is what lets auto mode pick the preset by itself.

![Edit Preset keyboard](docs/images/keyboard.svg)

**3. Put the presets on buttons.** In the preset list tap **Assign** on a row and choose one of the 12 on-screen buttons (and/or a hardware button).

![Assign dialog](docs/images/assign.svg)

**4. Build the frequency memory** (RF Board). In Preset mode load the band's preset, key the radio at low power (inside the auto-tune power window, default 1-20 W) on a frequency you use, and tap **FINE TUNE**. The tuner refines C and L, and stores the result for that frequency. Repeat for the frequencies you use most; each one takes a few seconds the first time and none after that.

![Fine tune running](docs/images/finetune.svg)

**5. Operate** (RF Board). Hold **FINE TUNE** for about 0.6 s to switch to auto mode (the button now reads **AUTO / MEM**). Now just transmit: on each new frequency the tuner moves to the stored memory point, or to the preset whose range covers the frequency. With CAT it does this while you receive, as soon as you stop turning the dial.

![Auto mode moving to a stored frequency](docs/images/auto-popup.svg)

> **Tip**: Key the radio at low power when you change frequency. Above the auto-tune maximum power the tuner does not move the motors while you transmit; it shows **Release key** and moves as soon as you unkey.

---

## Main Screen

The Main Screen is the primary interface and has two layouts depending on the operating mode.

### Screen Layout - Preset Mode

![Main screen in Preset mode](docs/images/main-preset.svg)

| Area | Where | What it shows / does |
|------|-------|----------------------|
| **Clock** | Header, left | UTC time once WiFi has synced it (NTP) |
| **Gear ⚙** | Header, right | Opens the menu; yellow while the menu is open |
| **SWR** | Top left box | SWR as a number: green ≤ SWR Good (1.5), yellow ≤ SWR Caution (2.0), red above or while the alarm is active. A thin red cross over the box: the RF Board doesn't answer, the value isn't a measurement |
| **FINE TUNE** | Top centre | Tap: fine tune from the active preset. Hold ~0.6 s: auto mode on/off. Red **TX** while you transmit |
| **Power** | Top right box | Forward, reflected and forward PEP power in watts. Crossed out in red like the SWR box when the RF Board doesn't answer |
| **Preset buttons 1-12** | Grid | Dark slate with a silver rim and the preset name when assigned, almost black with the number when free. The bar at the bottom of the active preset is sky blue while the motors move and copper-orange once they are there |

The FINE TUNE button changes with the state of the tuner:

| Fine tune mode | Auto mode | Transmitting |
|:--:|:--:|:--:|
| ![FINE TUNE](docs/images/main-preset.svg) | ![AUTO MEM](docs/images/main-auto.svg) | ![TX](docs/images/main-tx.svg) |
| Steel-blue **FINE TUNE**: tap to refine the active preset | **AUTO / MEM** (copper rim): the tuner follows your transmit frequency | Red **TX** while RF is detected |

Without the RF Board the button is grey and does nothing.

### Screen Layout - Manual Mode

![Main screen in Manual mode](docs/images/main-manual.svg)

| Area | What it does |
|------|--------------|
| **Cap: − / +** | Move the capacitor by the selected step; hold for continuous movement |
| **Ind: − / +** | Move the inductor by the selected step; hold for continuous movement |
| **Positions** (sky blue, right) | Current capacitor and inductor positions in steps |
| **AUTO-TUNE** | Starts an automatic tune from scratch (see [Auto-Tune](#auto-tune)); grey without the RF Board |
| **STOP** | Stops both motors at once (also ends continuous movement) |
| **Fine / Small / Med / Large** | Step size, different for each motor (see [Manual Mode](#manual-mode)); the selected one is steel blue with a copper rim. In continuous movement it also sets the speed |

There is no manual Home button: homing runs automatically at boot. To re-home, reboot (About → Reboot) or power-cycle the tuner.

### Header Elements

- **Clock**: UTC time (`HH:MM`), main screen only, shown once the time has been synced over WiFi
- **Title**: the StayTuned heading on the main screen, the name of the screen elsewhere
- **Gear Icon (⚙)**: opens the menu (main screen only)

### SWR Display

> **Needs:** RF Board. See [Which Setup Do You Have?](#which-setup-do-you-have)

- **Numeric Value**: large ratio, e.g. "1.3:1"
- **Color Coding** (thresholds set in Settings):
  - 🟢 **Green**: SWR ≤ SWR Good (default 1.5)
  - 🟡 **Yellow**: up to SWR Caution (default 2.0)
  - 🔴 **Red**: above SWR Caution, or while the SWR alarm is active

### Power Display

> **Needs:** RF Board. See [Which Setup Do You Have?](#which-setup-do-you-have)

- **Fwd**: forward (transmitted) power in watts
- **Ref**: reflected power in watts
- **PEP**: forward peak envelope power in watts
- Values update about every 50 ms

---

## Operating Modes

StayTuned has two distinct operating modes that change the Main Screen layout:

### Preset Mode (Default)

**Purpose**: Quick recall of saved antenna tuning positions

**Features**:
- 12 quick-access buttons in 3×4 grid
- Each button can be assigned to a saved preset
- One-touch preset loading
- SWR alarms are **ACTIVE** in this mode (RF Board)
- Status indicators show active preset and motor status
- Up to 14 physical hardware buttons on J7 can also activate presets independently of the touchscreen mode

**Use Case**: Operating with known frequencies/bands where presets have been saved

**Switching**: Tap ⚙ → tap the **Preset | Manual** switch (top row) → Switches to Manual Mode. Shortcut: hold the **Power** box for about half a second

### Manual Mode

**Purpose**: Fine-tuning antenna positions and saving new presets

**Features**:
- Independent +/- control for capacitor and inductor
- Variable step size (Fine, Small, Med, Large), sized for each motor
- **Continuous mode**: Hold any motor button to run continuously
- **Variable speed control**: Speed scales with step size selection
- **Real-time speed adjustment**: Change speed while motor running
- Real-time position display
- AUTO-TUNE and Stop buttons (no manual Home button — homing runs automatically at boot)
- SWR alarms are **DISABLED** in this mode (high SWR expected during tuning)

**Use Case**: 
- Tuning for new frequencies
- Fine-tuning existing presets
- Exploring optimal positions

**Switching**: Tap ⚙ → tap the **Preset | Manual** switch (top row) → Switches to Preset Mode. Shortcut: hold the **Power** box for about half a second

**Step size**: each button is a part of the motor's own travel, from 0 to its end position. The parts differ, because the inductor turns much further than the capacitor and reacts to much smaller parts of its travel. For example, with end positions of 27,264 (capacitor) and 3,215,823 (inductor):

| Step | Capacitor | Inductor | Use |
|------|-----------|----------|-----|
| **Fine** | 0.5 %: 136 steps | 0.025 %: 804 steps | Finding the exact SWR minimum |
| **Small** | 1.5 %: 409 steps | 0.2 %: 6,432 steps | Tuning by hand |
| **Med** | 4 %: 1,091 steps | 1.5 %: 48,237 steps | Moving to another part of the band |
| **Large** | 10 %: 2,726 steps | 10 %: 321,582 steps | Moving to another band |

Until a motor's end position is set (**Set at Current** in Travel Limits), its real travel isn't known. The steps are then taken of half a turn (capacitor) or 10 turns (inductor), so Large is at most one turn.

Other capacitors and inductors may need other sizes: set your own under [Manual Step Sizes](#manual-step-sizes).

---

### Continuous Mode (Manual Mode Feature)

**Purpose**: Run motors continuously for fast positioning without repeated button taps

**Activation**:
1. Select desired step size (Fine, Small, Med or Large)
2. **Press and hold** any motor button (Cap+, Cap-, Ind+, or Ind-)
3. After **400ms**, motor enters continuous mode and runs at controlled speed towards the end position (+) or 0 (−)
4. You can lift your finger: the motor keeps going until:
   - **STOP** is pressed
   - it reaches the end position (or 0)
   - 10 minutes have passed (safety limit: the motor is stopped)

> **No MAX limit switches fitted?** Then the **End Position** setting is the only thing that stops a motor at the top. Set it as soon as you have found the real maximum, and use STOP when you move towards an end that isn't set yet.

**Speed Control**:
Motor speed is scaled from the motor's Speed setting (MC Speed / ML Speed) by the selected step size:

| Step | Speed | Use |
|------|-------|-----|
| **Fine** | 25 % | Very precise, slow movement |
| **Small** | 50 % | Fine adjustments |
| **Med** | 75 % | Fast positioning |
| **Large** | 100 % | Coarse movements |

**Real-Time Speed Adjustment**:
While motor is running in continuous mode (after lifting your finger):
1. Simply **tap any step size button** (Fine, Small, Med, Large)
2. Motor speed smoothly transitions to the new speed
3. The driver's acceleration ramp ensures smooth changes
4. No need to stop and restart - speed changes on-the-fly

**Example Workflow**:
1. Hold **Cap+** with step **Fine** selected → Motor starts slowly (25% speed); lift your finger, it keeps going
2. Tap the **Med** button → Speed smoothly ramps up to 75%
3. Tap the **Large** button → Accelerates to 100% maximum speed
4. Tap the **Small** button → Smoothly decelerates to 50% speed
5. Tap **STOP** → Motor stops, original speed and step size restored

**Technical Details**:
- **Hold threshold**: 400ms (optimized for resistive touchscreen)
- **Drift tolerance**: 30 pixels (allows natural finger movement during hold)
- **Touch polling**: 50ms interval (minimal overhead ~10-20µs per check)
- **Speed restoration**: Original max speed restored once the motor has stopped (never during a move)
- **Safety limit**: a continuous move is stopped after 10 minutes (`MANUAL_CONTINUOUS_MAX_MS`)
- **Smooth transitions**: the TMC5160 ramp generator handles acceleration/deceleration

**Tips**:
- Continuous mode works with all four motor buttons independently
- Step size button highlighting updates when speed changes
- Stop button provides emergency halt during continuous operation
- Original motor speed configuration preserved - settings not affected
- Ideal for initial positioning (fast with Large), then switch to precise adjustments (slow with Fine)

---

## Button Reference

### Main Screen - Preset Mode

| Button | Location | Function |
|--------|----------|----------|
| **1-12** | Center grid | Quick-access preset buttons. Tap to load assigned preset. |
| **FINE TUNE / AUTO MEM** | Top center, between the SWR and power boxes | **Tap**: fine tune from the active preset (see [Frequency Memory](#frequency-memory-fine-tune)). **Hold ~0.6 s**: switch between fine tune and auto mode (**AUTO / MEM**, see [Auto Mode](#auto-mode)). Shows a red **TX** while transmitting; grey and inactive without the RF Board |
| **Clock** | Top-left of the header | Time in UTC (`HH:MM`), shown once WiFi has synced the time (NTP). Main screen only |
| **⚙ (Gear)** | Top-right | Opens the menu (Preset/Manual switch, Presets, SD Card, Settings, Usage, About); turns yellow while the menu is open |
| **Power box** | Top-right | **Hold ~0.6 s**: switch to Manual mode (refused while transmitting) |
| **SWR box** | Top-left | **Hold ~0.6 s**: open the Presets screen (refused while transmitting) |
| **Assigned Preset** | Varies | Shows preset name. Tap to load. Status bar shows movement. |
| **Unassigned** | Varies | Shows number only. Assign via Preset List screen. |

### Main Screen - Manual Mode

| Button | Location | Function |
|--------|----------|----------|
| **Cap -** | Left, Row 1 | **Tap**: Decrease capacitor by step size<br>**Hold 400ms**: Continuous backward movement at variable speed |
| **Cap +** | Right, Row 1 | **Tap**: Increase capacitor by step size<br>**Hold 400ms**: Continuous forward movement at variable speed |
| **Ind -** | Left, Row 2 | **Tap**: Decrease inductor by step size<br>**Hold 400ms**: Continuous backward movement at variable speed |
| **Ind +** | Right, Row 2 | **Tap**: Increase inductor by step size<br>**Hold 400ms**: Continuous forward movement at variable speed |
| **AUTO-TUNE** | Left half, Row 3 | Launch automatic tuning (see [Auto-Tune](#auto-tune)) |
| **STOP** | Right half, Row 3 | Emergency stop - halt all motor movement (also stops continuous mode) |
| **Fine** | Row 4, Col 1 | Smallest step size (fine adjustment, 25% speed in continuous mode) |
| **Small** | Row 4, Col 2 | Small step size (50% speed in continuous mode) |
| **Med** | Row 4, Col 3 | Medium step size (75% speed in continuous mode) |
| **Large** | Row 4, Col 4 | Largest step size (coarse adjustment, 100% speed in continuous mode) |
| **⚙ (Gear)** | Top-right | Opens the menu (Preset/Manual switch, Presets, SD Card, Settings, Usage, About) |
| **Power box** | Top-right | **Hold ~0.6 s**: switch to Preset mode (refused while transmitting) |
| **SWR box** | Top-left | **Hold ~0.6 s**: open the Presets screen (refused while transmitting) |

**Note**: Step size buttons can be tapped **during continuous mode** to change speed in real-time without releasing the motor button.

### Preset List Screen

| Element | Location | Function |
|---------|----------|----------|
| **Preset Row** | Center | Shows preset name, positions, SWR. Tap to load preset; hold ~0.6 s to edit it. |
| **[Assign]** | Middle | Tap to assign preset to on-screen quick-access buttons (1-12) and/or physical hardware buttons |
| **Waste bin** | Right | Delete preset (confirmation not required) |
| **Save** | Bottom row, 1st | Save current motor positions as new preset |
| **Back** | Bottom row, 2nd | Return to Main Screen |
| **▲ / ▼** | Bottom row, 3rd and 4th | Scroll the list one row up or down (grey at the top or bottom of the list). With more than 6 presets the title shows which are visible, e.g. `Presets 7-12/15` |

### Settings Screen

Settings opens a page of nine tiles, one per group; tap a tile to open that group's screen. Nothing scrolls. **Back** goes from a group to the tiles, and from the tiles to the Main Screen. All settings, their ranges and defaults are in [Settings & Configuration](#settings--configuration).

| Element | Function |
|---------|----------|
| **Tile** | Opens the group: Display, SWR, C Motor, L Motor, Homing, Auto-tune, Freq Memory, Connections, System |
| **− / +** | Change the value by one step |
| **Toggle** (on/off and direction rows) | Tap to switch |
| **Wide buttons** (Touch Calibration, Forget WiFi Credentials, Clear Freq Memory) | Open the touch calibration or do the action after a confirmation |
| **Back** | Back to the tiles, or from the tiles to the Main Screen |

### Calibration Screens

Travel Limits, C Steps, L Steps, RF Power and RF Frequency, opened from the System tiles.

| Button | Function |
|--------|----------|
| **Set at Current** (Cap / Ind) | Use the motor's current position as its end position |
| **Reset to Defaults** | Reset both end positions to the defaults |
| **x1 … x10000**, **− / +** (C Steps, L Steps) | Change the size of a manual step button; the steel blue button sets how much **− / +** change it |
| **Reset to Automatic** | Back to the automatic step sizes for this motor |
| **< / >** | Select the band for the RF Board power calibration |
| **− / +** (Forward, Reflected) | Change the band's calibration factor; the steel blue button sets the step (x1, x10, x100) |
| **Save To RF Board** | Write the calibration to the RF Board |
| **− / +** (PPM) and **Save PPM To RF Board** | Frequency correction of the RF Board |
| **Back** | Back to the System tiles |

### Auto-Tune Screen

| Button | Function |
|--------|----------|
| **ABORT** | Shown while tuning is in progress (maroon) — stops the motors immediately |
| **DONE** | Shown once tuning has ended (green); the status line above says whether it converged. Returns to the Main Screen |

### SD Card Screen

| Button | Function |
|--------|----------|
| **Save Settings** | Save display, motor and SWR configuration to a new dated (or sequentially-numbered) file — never overwrites a previous save |
| **Load Settings** | Shows a scrollable list of saved settings files (newest first) — tap one to load it |
| **Save Presets** | Save all presets (including on-screen and physical button assignments) to a new dated file |
| **Load Presets** | Shows a scrollable list of saved preset files (newest first) — tap one to load it |
| **Back** | Return to the Main Screen |

### On-Screen Keyboard

| Area | Function |
|------|----------|
| **QWERTY Layout** | Full keyboard with numbers, letters, space |
| **Shift** | Toggle uppercase/lowercase |
| **Del** | Delete last character (bottom row for the name; on the keypad for kHz) |
| **Back** | Leave without saving and return to the preset list |
| **Update C/L** | Edit only: sets this preset's C/L to the current motor positions (and SWR) after a warning showing stored vs. current C/L. Saved with OK, discarded with Back |
| **OK** | Confirm text entry and save |

---

## Menu System

### Accessing the Menu

Tap the **⚙ (Gear Icon)** in the top-right corner of the Main Screen.

### Menu Options

![Gear menu open](docs/images/menu.svg)

| Item | Opens / does |
|------|--------------|
| **Preset \| Manual** | Mode switch: the current mode is lit green; tap to switch between Preset and Manual mode |
| **Presets** | Preset List Screen (blocked while transmitting) |
| **SD Card** | SD Card Screen |
| **Settings** | Settings Screen |
| **Usage** | Usage Screen (lifetime counters: power-ons, hours, supply, motors, tuning, TX per band) |
| **SWR Curve** | [SWR Curve](#swr-curve): measures how far the present tune is good. The radio transmits only after you tap **Start** |
| **About** | About Screen (versions, RF Board, firmware updates, reboot) |

**Button colours** are the same on every screen (all buttons have a silver rim): green = OK / Done / Save / Yes, dark slate = Back / Cancel / No, maroon = delete, clear, reset or abort, orange with black text = caution (Overwrite, Skip), steel blue = opens a screen or runs a feature. A selected option (step size, Shift, Preset / Manual) is steel blue with a copper rim; an unavailable button is dim. Labels are copper and values sky blue.

**To close menu**: Tap anywhere outside the menu box or select an option.

---

## Preset Management

### What is a Preset?

A preset stores:
- Motor 1 position (Capacitor)
- Motor 2 position (Inductor)
- Preset name (up to 20 characters)
- Frequency range, **Min kHz / Max kHz** (optional): the lowest and highest frequency the preset is good for. [Auto mode](#auto-mode) uses it to choose the preset by itself: with CAT when the radio changes frequency, with the RF Board alone when you key the radio and the frequency is measured. A fine-tuned frequency in the [frequency memory](#frequency-memory-fine-tune) that matches is preferred over the preset. A preset without a range is never chosen automatically
- Last measured SWR (measured in use)

### Saving a New Preset

1. **Switch to Manual Mode** (if not already): ⚙ → **Preset | Manual** switch
2. **Adjust motors** to desired position using +/- buttons
3. **Verify SWR** is acceptable
4. **Open Presets**: ⚙ → "Presets"
5. **Tap "Save"** button
6. **Enter name** using on-screen keyboard (e.g., "20m CW", "40m Phone")
7. Tap **Min kHz** / **Max kHz** and type the lowest and highest frequency the preset is good for. Optional, but auto mode needs it to choose the preset. With CAT, the [SWR Curve](#swr-curve) can find these frequencies for you
8. **Tap "OK"** to save

![New preset: frequency range on the keypad](docs/images/keypad.svg)

### Loading a Preset

![Preset list](docs/images/preset-list.svg)

**Method 1: From Preset List**
1. ⚙ → "Presets"
2. Tap preset row
3. Motors move to saved positions
4. Returns to Main Screen

**Method 2: Quick-Access Button (Preset Mode only)**
1. Ensure preset is assigned to a button (see below)
2. From Main Screen, tap assigned button (1-12)
3. Motors move immediately to saved positions
4. Button shows status:
   - **Blue bar**: Motors moving
   - **Copper-orange bar**: Motors at position

**Method 3: Physical Hardware Button (J7)**
1. Ensure the physical button is assigned to a preset (see *Assigning Presets* below)
2. Press the physical button at any time (system must not be transmitting)
3. Motors move to the assigned preset positions
4. The corresponding on-screen preset button lights up (if also assigned)

### Assigning Presets to Quick-Access Buttons

1. ⚙ → "Presets"
2. Find preset in list
3. Tap **[Assign]** area (middle of row)
4. The assignment dialog opens, showing two sections:

![Assign dialog](docs/images/assign.svg)

**Virtual Buttons (1–12)**:
- Shows the 12 on-screen quick-access buttons in a 3×4 grid
- **Steel blue with a copper rim** = already assigned to this preset
- **Slate with a silver rim** = assigned to a different preset
- **Dim** = unassigned
- Tap a button number to toggle its assignment

**Physical Buttons** (only shown if the J7 button expander answers):
- Shows currently assigned hardware button numbers (e.g. "3,7") or "[none]"
- Tap **[Press btn]** to enter listen mode — the button turns red and shows "Cancel"
- Press any physical hardware button on your panel; its assignment to this preset is toggled immediately
- Tap **[Cancel]** to exit listen mode without making a change

5. Tap **Done** to close the dialog
6. All assignments are saved automatically

**Notes**:
- One preset can be assigned to multiple on-screen or physical buttons
- Assignments persist across power cycles (stored in NVS flash)
- If the button expander does not answer, the Physical Buttons section does not appear

### Deleting a Preset

1. ⚙ → "Presets"
2. Find preset in list
3. Tap the red **waste bin** on the right side
4. Preset deleted immediately (no confirmation)
5. Any on-screen and physical button assignments for this preset are automatically cleared; all other assignments are shifted to remain consistent

### Editing a Preset

1. ⚙ → "Presets"
2. **Tap and hold** the preset row for about 0.6 s (a short tap loads it instead)
3. The keyboard opens as **Edit Preset** with the current name and frequency range filled in
4. Change the name and/or the **Min kHz** / **Max kHz** fields
5. Optional: tap **Update C/L** to take the current motor positions (and SWR), e.g. after
   re-tuning the band in Manual Mode. A warning shows the stored and current C/L; tap
   **Overwrite** to accept or **Cancel**. The button then shows the new C/L, which is saved
   only when you press **OK**

   ![Overwrite C/L warning](docs/images/update-cl.svg)
6. Tap **OK** to save, or **Back** to leave without changes

The preset keeps its place in the list and its button assignments. A name that another preset
already uses is rejected, and Min kHz must not be above Max kHz.

To clear a kHz value, tap the field and **Del** all digits.

### Preset List Display

Each preset row shows:
- **Name**: User-defined preset name, with the frequency range below it in sky blue
- **[Assign]**: Button assignment area: the assigned button numbers in copper, e.g. `[3]`, or `Assign`
- **SWR**: coloured like the main screen value (green / yellow / red); the last SWR measured on the preset's position. A preset saved without RF shows none. The first time you transmit after loading the preset (motors still at its position, frequency inside its range), the tuner measures the SWR (5 readings) and stores it if it differs by more than 0.1 from the stored value. It is saved once you unkey. The value is measured again on each later visit to the preset.
- **Waste bin**: Delete button

### Storage Limits

- **Maximum presets**: 50
- **Storage**: Internal flash memory (persistent)
- **Backup**: Optional SD card export/import (settings and presets saved separately)

---

## Settings & Configuration

Access via: ⚙ → **Settings**. The Settings screen shows nine tiles; each opens one group of settings on its own screen. Every change is saved at once and kept across reboots. The same settings are on the web page's **Settings** tab.

![Settings groups](docs/images/settings-grid.svg)

MC = capacitor motor (Motor 1), ML = inductor motor (Motor 2). Settings opened from the ⚙ menu always start at the tiles; coming back from a System screen returns to the System tiles.

### Display

| Display | SWR |
|:--:|:--:|
| ![Settings, Display](docs/images/settings-display.svg) | ![Settings, SWR](docs/images/settings-swr.svg) |

| Setting | Range | Default | Step | What it does |
|---------|-------|---------|------|--------------|
| **Display Brightness** | 20-255 | 200 | 20 | Backlight level, takes effect at once |
| **Screen Timeout (s)** | Off, 10-3600 | 60 | 10 | Backlight off after this long without a touch (see below). Off = always on |
| **Touch Calibration** | button | | | Recalibrate the touchscreen: follow the prompts and tap the targets (about 30 s). Use it if touches land beside the buttons |

**Screen timeout**: the countdown starts when the main screen appears after a boot. A tap wakes the screen; that tap is ignored, so it cannot press a button by accident. Transmitting keeps the screen on (the countdown restarts when you unkey), and a hardware preset button wakes it too.

### SWR

> **Needs:** RF Board. See [Which Setup Do You Have?](#which-setup-do-you-have)

| Setting | Range | Default | Step | What it does |
|---------|-------|---------|------|--------------|
| **SWR Alarm Threshold** | 1.0-10.0 | 2.0 | 0.1 | Above this SWR the alarm sounds and the popup shows (Preset mode). Also sent to the RF Board |
| **SWR Good (Green)** | 1.0-3.0 | 1.5 | 0.1 | Up to this SWR the value is green |
| **SWR Caution (Yellow)** | 1.0-5.0 | 2.0 | 0.1 | Up to this SWR the value is yellow, above it red |
| **Curve Range Limit** | 1.3-5.0 | 2.0 | 0.1 | [SWR Curve](#swr-curve): the range shown and saved goes up to this SWR |
| **Curve up to SWR** | 2.0-9.0 | 5.0 | 0.5 | [SWR Curve](#swr-curve): the curve is measured up to this SWR, or to the band edge. Also the top of the graph |
| **IARU Region** | 1-3 | 1 | 1 | Band edges for the [SWR Curve](#swr-curve): 1 = Europe, Africa, the Middle East and northern Asia, 2 = the Americas, 3 = the rest of Asia and the Pacific |

### Motors

The **C Motor** and **L Motor** groups have the same five rows, for the capacitor and the inductor motor. **12V Current Limit** is under **System** → **12V Limit**.

| C Motor | L Motor |
|:--:|:--:|
| ![Settings, C Motor](docs/images/settings-cmotor.svg) | ![Settings, L Motor](docs/images/settings-lmotor.svg) |

| Setting | Range | Default | Step | What it does |
|---------|-------|---------|------|--------------|
| **MC / ML Speed (steps/s)** | 3200-320000 | 64000 | 6400 | Maximum speed of each motor for preset moves, jogging and tuning (51200 steps = one motor turn). Lower is quieter, higher is faster |
| **MC / ML Accel (steps/s^2)** | 3200-160000 | 32000 | 3200 | How quickly each motor reaches its speed. Lower is gentler on the mechanics |
| **MC / ML Approach (steps)** | 0-32000 | 3200 | 320 | Final approach distance (see below). 0 = off |
| **MC / ML Run Current (A)** | 0.20-3.50 | 0.80 | 0.05 | Motor current while moving (RMS). More current gives more torque but more heat in the motor and the driver; raise it if a motor loses steps under load, lower it if it runs hot. **Never set it above the motor's rated current**: 3.5 A overheats a small motor within minutes. For large motors see [Using NEMA 23 Motors](#using-nema-23-motors) |
| **MC / ML Hold Current (A)** | Off (0), 0.05 up to the run current | 0.30 | 0.05 | Motor current once a motor has stood still for about 0.3 s. The driver stays on and holds the position; a lower current saves heat and power. Raise it if a motor slips at rest (up to the run current). Lowering the run current below it lowers it too. **Off** (− below 0.05) switches that motor off completely once it has stood still for 1 s, like the old controller: silent at rest (even 0.05 A makes the driver chop audibly). It switches on again before the next move and returns to exactly the same microstep, so presets stay accurate; it stays on while auto-tune runs |
| **12V Current Limit (A)** (System) | 1.0-10.0 | 3.0 | 0.1 | Safety limit on the current of the whole board from the 12 V input. Above it both drivers are switched off at once ("12 V input overcurrent", home again to clear). Raise it if you raise the run currents and the safety switch-off trips during normal moves |

**Safety switch-off**: a driver fault (short, overtemperature), the 12 V input above the **12V Current Limit** or below 10 V switches both drivers off at once. The **Motor Fault** screen then opens on its own, on any screen. It shows the cause, the 12 V reading at that moment and what to change. A running tune is stopped.

![Motor Fault screen](docs/images/motor-fault.svg)

- **Home now** homes both motors, which switches them on again and clears the fault.
- **Close** goes to the main screen. Its heading then shows a red **MOTORS OFF - tap here** bar; tap it to open the fault screen again.
- A move tried while the motors are off (a button, a preset, auto mode) opens the fault screen again.
- The web pages **Presets** and **Motors** show a red "Motors switched off" bar with a **Home** button.

Positions, speeds and distances are in **steps of 1/256 microstep**: one motor turn is 51200 steps.

**Final approach**: every move ends travelling upwards (towards higher positions). A move that would arrive going down first goes the approach distance below the target, then up to it. The play in the gears and couplings and the motor's load lag are then always taken up the same way, so a preset is reached at exactly the same point whichever side the motor came from. The displayed position is always the real driver position.

- **How to choose the value**: it must be larger than the play you can see when you reverse a motor. Jog a few times up, then down, and watch when the shaft really starts to turn; enter at least that distance, with margin. The default (3200 steps, 1/16 of a turn) suits most drives.
- Auto-tune sweeps the inductor without the final approach while it measures; it ends every tune with a normal move.

#### Using NEMA 23 Motors

The default settings suit small NEMA 17 motors of about 1 A. A larger NEMA 23 motor needs more current and a lower homing speed. These values are a starting point for a motor rated 4 A per phase (0.9 Ω, 3 mH) on a 12-13.8 V supply:

| Setting | Default | NEMA 23, 4 A |
|---------|---------|--------------|
| **Run Current** | 0.80 A | Start at 1.0 A, then 2.5 A, at most 3.5 A |
| **Hold Current** | 0.30 A | 0.90 A, or **Off** if the mechanics hold the position by themselves |
| **Speed** | 64000 steps/s | 64000; at most about 76800 (1.5 turns/s) |
| **Accel** | 32000 steps/s² | 32000; lower if steps are lost when it starts or stops |
| **Homing Speed** | 128000 steps/s | 64000 |
| **12V Current Limit** | 3.0 A | About 6 A with two of these motors; see below |

1. **Set the homing speed first**, then restart. The default (2.5 turns/s) is too fast for a large motor on 12 V: it loses torque as the speed rises.
2. **Raise the run current in steps**: 1.0 A, 2.5 A, then 3.5 A if you need it. Use the lowest current that moves the mechanics reliably. At each step, move the motor over a long way and check that the motor and the driver area of the board don't get too hot.
3. **Set the 12V Current Limit** from a measurement: **System** → **12V Limit** → **Reset Max**, move both motors, and set the limit clearly above **Max current**. Expect about 2-2.5 A from the supply per motor at 3.5 A. The supply and its cable must be able to deliver it.
4. **Check for lost steps**: home again after some long moves and look at the log (see [Troubleshooting](#appendix-c-troubleshooting)). If steps are lost, lower the speed or acceleration first, then raise the current.

Switch the power off before you connect or disconnect a motor; doing it with the power on can destroy the driver.

### Homing

![Settings, Homing](docs/images/settings-homing.svg)

| Setting | Range | Default | Step | What it does |
|---------|-------|---------|------|--------------|
| **MC / ML Homing Speed (steps/s)** | 3200-128000 | 128000 | 1600 | Speed of the first (fast) run to the limit switch at boot. The second pass is always slow (10240 steps/s, 0.2 turns per second) and sets the position |
| **MC / ML Home Offset (steps)** | -160000 to 160000 | 0 | 320 | Moves position 0 away from the switch after homing. Use it when the switch triggers before the true end of the travel |
| **MC / ML Homing Dir** | Normal / Inverted | Normal | toggle | Turns the motor direction round. Homing always runs to the MIN switch, and position 0 is always at that switch with positions growing away from it. Use **Inverted** (orange) if a motor runs away from its MIN switch when homing (with a MAX switch fitted, homing then stops with "MAX switch reached") |


> **Note**: Homing settings take effect at the next homing, that is after a reboot.

### Auto-tune and frequency memory

> **Needs:** RF Board. See [Which Setup Do You Have?](#which-setup-do-you-have)

The **Auto-tune** and **Freq Memory** groups. Their rows are dimmed and locked while a tune runs.

| Auto-tune | Freq Memory |
|:--:|:--:|
| ![Settings, Auto-tune](docs/images/settings-autotune.svg) | ![Settings, Freq Memory](docs/images/settings-freqmem.svg) |

| Setting | Range | Default | Step | What it does |
|---------|-------|---------|------|--------------|
| **Target SWR** | 1.1-3.0 | 1.5 | 0.1 | A tune stops refining once the SWR is at or below this |
| **L Sweep (steps/s)** | 3200-128000 | 32000 | 3200 | Inductor speed while AUTO-TUNE sweeps for a dip. Slower finds narrow dips more reliably |
| **Max Time (s)** | 60-1200 | 600 | 60 | A tune that has not finished by then stops |
| **Min Power (W)** | 0.1-10.0 | 1.0 | 0.5 | Below this power the tune pauses and waits for RF |
| **Max Power (W)** | 1-100 | 20 | 5 | Above this power a tune aborts, and auto mode waits for you to unkey before it moves |
| **Settle (ms)** | 100-2000 | 300 | 50 | Wait after each move before the SWR is read |
| **Freq Memory** | On / Off | On | toggle | Store the result of each fine tune per frequency, and use stored points |
| **Window (kHz)** | 1-20 | 3 | 1 | How close the transmit frequency must be to a stored frequency to use it |
| **Store up to SWR** | 1.0-3.0 | 1.5 | 0.1 | Only results at or below this SWR are stored |
| **Clear Freq Memory (n)** | button | | | Deletes all n stored frequencies after the question "Really delete all n stored frequencies?" (CLEAR / CANCEL; no answer within 10 s cancels). With an empty memory it shows "Nothing to clear" |

### Connections

![Settings, Connections](docs/images/settings-connections.svg)

| Setting | Range | Default | Step | What it does |
|---------|-------|---------|------|--------------|
| **WiFi (next boot)** | Enabled / Disabled | Enabled | toggle | Turns WiFi on or off at the next boot (a message says so). When disabled, WiFi, the web server, telnet and OTA stay off; boot is slightly faster |
| **Forget WiFi Credentials** (orange) | button | | | Clears the saved network after a YES/NO confirmation; the tuner starts its setup access point at the next boot |
| **CAT Radio (J10)** | On / Off | Off | toggle | Talks to the transceiver on the CAT port J10 (see [CAT / RS-232](#cat--rs-232-to-the-transceiver-j10)). Off: the port is closed and nothing is sent. Takes effect at once |
| **CAT Baud** | Auto, 4800-115200 | Auto | list | Baud rate of the CAT port. **Auto** tries 4800, 9600, 38400, 19200, 57600 and 115200 in turn until the radio answers, then remembers that rate and asks only at it (all rates again only after 10 minutes without an answer while the radio is on). A fixed rate (set the same in the radio) is better: nothing is ever sent at a wrong rate |
| **CAT Tune Carrier** | Off, FM, AM, RTTY | Off | list | Needs the RF Board. With a mode chosen, FINE TUNE and AUTO-TUNE set up and key the radio themselves (see [The tuner keys the radio](#the-tuner-keys-the-radio-for-tuning)). **Off**: the tuner never keys the radio; you key a carrier yourself, as without CAT |
| **CAT Tune Power (W)** | 5-100 | 10 | 5 | Needs the RF Board. Power the radio is set to for the tune. Never more than **Tune Max Power**: then the row shows both, e.g. `30>20` (set > used) |

### System

![Settings, System](docs/images/settings-system.svg)

System has tiles of its own; **Back** in the screens they open returns to them.

| Tile | What it does |
|---------|--------------|
| **12V Limit** | The 12V Current Limit (A), see [Motors](#motors), with the 12 V input as measured now and the highest current, see below |
| **Web Password** | **On** while the web pages and the REST API need a password. It is set on the web **Settings** page. Tap **On** to remove it (YES/NO), for example when it has been forgotten |
| **Travel Limits** | End positions of the motors, see [Setting Motor End Positions](#setting-motor-end-positions) |
| **C Steps**, **L Steps** | Sizes of the manual step buttons, see [Manual Step Sizes](#manual-step-sizes) |
| **RF Power** | Power calibration of the RF Board per band, see [Power Calibration](#power-calibration-rf-board) |
| **RF Frequency** | Frequency correction of the RF Board, see [Frequency Correction](#frequency-correction-rf-board) |
| **Factory Reset** (maroon) | After a RESET/CANCEL confirmation, erases **all presets** and their button assignments, the WiFi credentials, tuner name and web password, display settings and touch calibration, motor settings and calibration, the CAT settings and the RF Board calibration copy, then restarts. The auto-tune settings and the stored frequencies of the frequency memory are kept. Save presets and settings to the SD card first (this also saves the stored frequencies and the RF Board calibration) |

![12V Current Limit](docs/images/settings-12v.svg)

**12V Limit** shows the voltage and the current of the 12 V input (the whole board) live. **Max current** is the highest reading since the tuner was started, homing included, or since **Reset Max** was tapped. To choose a limit: tap **Reset Max**, move both motors over a long way (for example by loading presets), come back and set the limit clearly above **Max current**. The readings are averages over about 35 ms, so very short peaks can be higher.

The three confirmations look alike: the question, a maroon button that does it and a grey CANCEL.

![Clear Freq Memory confirmation](docs/images/clear-memory.svg)

---

## Calibration

### Touch Calibration

**Purpose**: Ensure accurate touchscreen response

**When needed**:
- First power-up
- After firmware update
- If touches are offset or unresponsive

**Process**:
1. An arrow appears in a corner of the screen
2. Tap the tip of the arrow precisely
3. Repeat for the other three corners
4. Calibration saved to flash memory
5. Returns to previous screen

**Tips**:
- Use stylus or fingernail for precision
- Tap firmly but briefly
- If calibration seems wrong, redo from Settings

### Hardware Calibration

**Purpose**: Set the motor travel limits and the manual step sizes, and calibrate the RF Board

**Access**: ⚙ → Settings → System → **Travel Limits**, **C Steps**, **L Steps**, **RF Power** or **RF Frequency**

#### Calibration Screens Layout

| System tiles | Travel Limits |
|:--:|:--:|
| ![System tiles](docs/images/settings-system.svg) | ![Travel limits](docs/images/calibration-limits.svg) |
| **C Steps / L Steps** | **RF Power** |
| ![Manual step sizes](docs/images/calibration-steps.svg) | ![RF Board power calibration](docs/images/calibration-rf.svg) |
| **RF Frequency** | |
| ![RF Board frequency correction](docs/images/calibration-freq.svg) | |

#### Setting Motor End Positions

The "End Position" defines the maximum travel distance from the home position (limit switch).

**Procedure**:
1. Move the motor to its maximum position (Manual Mode)
2. Open Settings → System → **Travel Limits** and tap **"Set at Current"** on that motor's row
3. The current position is saved as the end position
4. Every move is limited to 0 … end position, which prevents over-travel damage. The frequency memory stays in use: entries beyond a new, smaller end are marked for re-tune when used

**Default**: 16,000,000 steps (over 300 motor turns), which is effectively no limit. The end position is what normally stops a motor at the top; MAX limit switches are optional. Set both end positions before you use the tuner, so a move can never drive the mechanics into its end stop.

#### Resetting to Defaults

Tap **"Reset to Defaults"** (maroon, below the two **Set at Current** buttons) to set both end positions back to 16,000,000 steps.

#### Manual Step Sizes

**C Steps** and **L Steps** set how far one tap moves the capacitor and the inductor with each of the step buttons **Fine**, **Small**, **Med** and **Large** in [Manual Mode](#manual-mode) and on the web **Motors** page.

A size marked **auto** is a fixed part of the motor's travel and follows its end position. To set your own:
1. Tap the steel blue button (**x1 / x10 / x100 / x1000 / x10000**) to choose how much **−** / **+** change the size
2. Tap **−** / **+**. The new size is saved at once and the **auto** mark disappears
3. Try it in Manual mode

**Reset to Automatic** (maroon) sets all four sizes of that motor back to automatic. Sizes go from 1 to 1,000,000 steps. They are also on the web **Settings** page (0 = automatic) and in the SD card settings file. The speed when a button is held doesn't depend on them.

#### Power Calibration (RF Board)

> **Needs:** RF Board. See [Which Setup Do You Have?](#which-setup-do-you-have)

The **RF Power** screen sets a forward and a reflected
correction factor per band (×1000, so 1000 = no correction, 1100 = reads
10 % higher). You need a reference wattmeter in line with a dummy load.

Without the RF Board, both RF screens (power calibration and
frequency correction) show "RF Board not found" and their buttons are greyed
out and do nothing. They become usable by themselves within half a second
of the RF Board answering.

**Procedure**:
1. Key a steady carrier on the band to calibrate. While a carrier is present,
   **Band** follows the measured frequency, because the RF Board applies the
   factors of the band it measures.
2. **Meas** shows the forward and reflected power the RF Board reads, refreshed
   about twice a second.
3. Tap the step button on the Forward row (**x1 / x10 / x100**, shared by
   Forward and Reflected), then use **−** / **+**. Each tap takes effect on
   the RF Board immediately (status "Preview - not saved"), so Meas follows.
4. Repeat until Meas matches the reference wattmeter.
5. Tap **Save To RF Board** to store the band's factors in the RF Board
   ("Saved to RF Board"). An unsaved value is lost when the RF Board restarts.
6. Repeat for each band you use. Reflected is calibrated the same way, with
   a known reflected power (e.g. the coupler reversed).

Allowed range per factor: 100–10000.

#### Frequency Correction (RF Board)

> **Needs:** RF Board. See [Which Setup Do You Have?](#which-setup-do-you-have)

Open the **RF Frequency** tile. The RF Board times its frequency
measurement from an internal oscillator that can be off by 1–2 %. The
**PPM** value corrects every frequency reading by that ratio. The RF Board
stores it, so it survives power cycles.

**Procedure**:
1. Key a carrier at a known frequency. A higher band gives a finer result, e.g. 28.000 MHz.
2. **Meas** shows the frequency the RF Board reads. It refreshes by itself about twice a second.
3. Tap the step button (**x1 / x10 / x100 / x1000**) to pick the step size, then use **−** / **+** to adjust PPM. A positive PPM raises the reading.
   Each tap takes effect on the RF Board immediately (status "Preview - not saved"), so Meas follows.
4. Repeat until Meas matches the carrier.
5. Tap **Save PPM To RF Board** to store it in the RF Board. An unsaved value is lost when the RF Board restarts.

Starting from the current value, the exact correction is
`new = (1000000 + old) × f_true / f_read − 1000000`. For example, 28.000 MHz
read as 27.860 MHz at 0 ppm gives +5025. The allowed range is ±30000 ppm.

#### Verifying Limit Switches

**Homing sequence** (at every boot):
1. If the switch is already pressed, the motor first moves well clear of it: up to 1 turn past where it stops after the switch opens
2. **Fast run**: it runs to the switch at the **Homing Speed** and stops
3. **Back-off**: it runs away from the switch until the switch has opened, slows down to a stop, and moves another 1/80 turn. If the switch is still pressed, it backs off again, up to 3 times in all
4. **Slow approach**: after a pause of 0.3 seconds it approaches the switch at 0.2 turns per second. The point where the switch closes is the home point
5. The **Home Offset** (default 0) is applied. That position becomes 0, and the motor moves there

The length of the back-off depends on how long the switch stays pressed. With a switch that has a long lever, the motor can back off more than a full turn. This is normal.

**Testing**:
1. Reboot (About → **Reboot**) or power-cycle the tuner
2. Observe homing status screen
3. Both motors should show "Complete" in green
4. If "FAILED" appears:
   - Check wiring on J3 (MIN switches on pins 2 and 3)
   - Verify switches activate when pressed (LOW when pressed)
   - Verify the switch opens when the motor backs off. If it is still pressed after 3 tries, homing stops with an error
   - Check the 12 V supply and the motor cables (J11-J14)
   - If the switch never opens, it may be shorted or mechanically stuck, or the motor runs in the wrong direction (see below)

**Adjusting Homing Position**:
- Use the **MC / ML Home Offset** settings to fine-tune the final home position
- Positive offset = further from limit (safer)
- Test after adjustment by power cycling and re-homing

**Inverting Homing Direction**:
- If a motor homes in the wrong direction (moves away from its limit switch), set the corresponding **MC / ML Homing Dir** to **Inverted** in Settings → Homing
- This reverses the direction of the whole homing sequence, including the back-off
- Useful when a motor is physically mounted in reverse, or one of its coils is wired the other way round
- You can only open Settings once both motors have homed. If homing fails at start-up because of the direction, switch the power off and swap the two wires of one coil instead (pins 1 and 2 on J11 or J13)
- Setting is saved to flash and takes effect on the next homing sequence

---

## Auto-Tune

> **Needs:** RF Board. With CAT the tuner can also [key the radio for you](#the-tuner-keys-the-radio-for-tuning). See [Which Setup Do You Have?](#which-setup-do-you-have)

**Purpose**: Automatically find the capacitor and inductor positions with the lowest SWR, the same way you would tune by hand.

**Access**: Main Screen → Manual Mode → tap **AUTO-TUNE**

**Before you start**:
- Motors must have completed homing successfully, and the RF Board must be connected
- Transmit a **low-power carrier** (CW or FM) on the frequency to tune, between the min and max tune power (default 1-20 W). With CAT and **CAT Tune Carrier** set, the tuner does this itself
- The tune waits up to 60 s for the carrier to appear after you tap AUTO-TUNE

### How It Works

1. **Dip search**: the capacitor is set to 50 % capacitance and the roller inductor runs slowly across its whole travel while the SWR is sampled. As soon as a clear **dip** in SWR has been passed, the inductor stops. If no dip is seen, the capacitor is moved to 75 %, then 25 %, 100 % and 0 %, sweeping the inductor each time (alternating direction, so no time is lost returning).
2. **Refinement**: starting at the dip, one motor at a time moves slowly while the SWR is read 20 times a second. A scan stops as soon as the SWR has passed its lowest point (or rises too fast), and that point is checked at rest. C and L influence each other: the low-SWR area runs diagonally (a little more C goes with a little less L), so when neither motor alone gets any further, the tuner steps C and finds the best L for it, following that valley to the lowest SWR. The tune screen shows the scan, e.g. `Scan L up 42% SWR 1.32`. Fine tune uses the same refinement.
3. **Finish**: the motors move to the best position found and a final reading decides the result.

If the SWR at the start is already 3.0 or lower, the dip search is skipped and the tuner refines from where it is - fast when you have only moved a little in frequency.

### Auto-Tune Screen Layout

| While tuning | Finished |
|:--:|:--:|
| ![Auto-tune running](docs/images/autotune.svg) | ![Auto-tune done](docs/images/autotune-done.svg) |

- **Status** (large, top): sky blue while tuning, green when converged, red on failure or too much power
- **Detail line**: what the tuner does right now, e.g. the dip search attempt or the refinement step sizes
- **Current SWR**, **Frequency** (from the radio with CAT, otherwise measured by the RF Board), **Best SWR** so far
- **Progress** bar and **Step** count
- **ABORT** while it runs, **DONE** when it has ended. After a good tune where the tuner keyed the radio, there is also **SWR CURVE**, see [SWR Curve](#swr-curve)

A **fine tune** uses the same screen with the title **FINE TUNE**. Once the first carrier has been seen it shows "Remove RF to finish" instead of ABORT: unkey to end it.

| Fine tune | Tuner keys the radio (CAT) |
|:--:|:--:|
| ![Fine tune running](docs/images/finetune.svg) | ![CAT-keyed tune with FINISH and ABORT](docs/images/autotune-cat.svg) |

When the tuner keys the radio itself over CAT (see [The tuner keys the radio](#the-tuner-keys-the-radio-for-tuning)), you can't unkey by hand, so fine tune and auto-tune show two buttons once there is a best position:
- **FINISH** (green): ends the tune at the best position found so far. The tuner moves there, measures the SWR once more and ends: `Tuned, SWR …`, or `Best SWR … (target …)` in red when it is above the Target SWR (the position is still the best found). A fine tune's result is stored in the frequency memory as when you unkey. In an auto-tune FINISH appears once the dip has been found.
- **ABORT** (red): stops at once, the motors stay where they are.

Before there is a best position only ABORT is shown. The web pages have the same **Finish** button (`POST /api/autotune/finish`).

The second line shows what the tuner is doing right now: the dip search attempt and sweep progress, or the refinement step sizes (`Refine dC=8 dL=120 SWR 1.32`). **Step** counts dip-search attempts (of 5), then refinement evaluations.

**Results**:
| Result | Meaning |
|--------|---------|
| **Converged** (green) | Best SWR is at or below the target SWR |
| **Failed: No dip found** | None of the five capacitor settings gave a dip; motors return to where they started |
| **Failed: Best SWR x.x (target y.y)** | Motors are at the best position found, but it is above the target |
| **Failed: Timeout / RF power lost / No RF power** | The time limit was reached, or the carrier stopped for more than 10 s |
| **Aborted** | Stopped with ABORT, too much power, or the SWR ran away during refinement |

**Aborting**: Tap **ABORT** at any time. The motors stop where they are (not necessarily at the best position found).

**Saving the result**: after a successful tune, save the position as a preset as usual.

### Auto-Tune Settings

In Settings → **Auto-tune** (locked while a tune runs):

| Setting | Default | Range | Effect |
|---------|---------|-------|--------|
| Tune Target SWR | 1.5 | 1.1 - 3.0 | Result counts as Converged at or below this |
| Tune L Sweep (st/s) | 32000 | 3200 - 128000 | Inductor speed during the dip search: slower finds narrow dips more reliably, faster saves time |
| Tune Max Time (s) | 600 | 60 - 1200 | Overall time limit |
| Tune Min Power (W) | 1.0 | 0.1 - 10 | Below this the tune pauses |
| Tune Max Power (W) | 20 | 1 - 100 | Above this auto-tune aborts immediately; fine tune stops and waits until you reduce the power (see Frequency Memory for the exception) |
| Tune Settle (ms) | 300 | 100 - 2000 | Wait after each move before measuring |
| Freq Memory | On | On / Off | Use the frequency memory in fine tune (see below) |
| Mem Window (kHz) | 3 | 1 - 20 | Frequencies this close (±) count as the same |
| Mem Store SWR | 1.5 | 1.0 - 3.0 | A fine tune result is remembered only at or below this SWR |

**Also available remotely**: `POST /api/autotune/start` / `/stop` and `GET /api/autotune/status` from the web interface's Motors page or any HTTP client — see [REST_API.md](REST_API.md).

### Frequency Memory (Fine Tune)

> **Needs:** RF Board. With CAT the memory uses the radio's own frequency. See [Which Setup Do You Have?](#which-setup-do-you-have)

A preset covers a whole band segment, so on a frequency some distance from where the preset was made, its C/L can be a poor start for **FINE TUNE**. The frequency memory remembers up to 1000 frequencies with the C/L that a fine tune found for them. The frequency is the radio's own TX frequency while the radio is connected over CAT (the RF Board's reading can be a few kHz off on the high bands), otherwise the frequency the RF Board measures. Entries stored with an older firmware carry the RF Board's frequency; if they turn out a few kHz off, clear the memory or let them be re-tuned.

**What happens during a fine tune**:
1. The carrier frequency is read until it is stable (5 readings over at least 0.5 s, within the window). Nothing is measured yet, and **any power is accepted** here, also above Tune Max Power, so you can key at full power. If the frequency isn't stable within 3 s, the memory is not used for this tune (`Memory: frequency not stable`) and the normal fine tune runs.
2. **Memory hit** (a known frequency within the window): the motors move straight to the remembered position, and the fine tune is done as soon as they stop. There is no result screen: the main screen returns at once with a short popup, e.g. `Memory 14.203 MHz - 987 free` (the number of free memory places).
   - If your power is above **Tune Max Power**, the screen shows **HIGH power - release key** in red: release the key, and half a second later the motors move. The power is checked before the move only, so don't raise it while they move.
   - If there is no hit and your power is above Tune Max Power, the screen shows **HIGH power - max N W** in red: reduce the power to continue with the normal fine tune, or unkey to stop.
3. **No hit**: the normal fine tune runs (measure, refine until you unkey). If it ends at or below **Mem Store SWR**, the result is stored (`Saved to memory (n)`) or the nearby entry is updated (`Memory updated (n)`), even if its SWR is higher than before. This holds whether you unkey or let it finish by itself, also when it finishes just above the **Target SWR**. When a result isn't stored, the telnet log says why (`[FreqMem] Not stored: …`).

**SWR check while you use a memory position**: after a memory hit, the tuner watches the SWR the next time you transmit on that position (5 readings on the remembered frequency). If it is more than **0.5 above** the SWR stored with the entry, the entry is **marked for re-tune** (shown as `R` in `fm list`). The next fine tune on that frequency then ignores the entry and runs the normal fine tune from where the motors are; a good result updates the entry and removes the mark. The check is cancelled if the motors move first (for example when you select a preset). Entries are never deleted automatically.

Nothing is stored if you change the VFO by more than the window during the tune, if you unkey before refinement started, or if the tune was aborted. On a memory hit the preset point isn't measured, so the hit decides where the tuner ends. The memory never changes your presets.

**Good to know**:
- After a change of the end positions (**Travel Limits**) the memory stays in use. An entry that lies beyond the new end positions is marked for re-tune (`R` in `fm list`) when its frequency is next used; the fine tune then replaces it. The motors never go past the end positions.
- Without the RF Board, fine tune isn't available, so the memory is not used. Its settings and Clear still work.
- The memory is kept in flash. It survives a reboot and a firmware update, but uploading a filesystem image or erasing the whole flash deletes it. Each save is read back and checked; if a part of the flash is worn, the memory moves to another part automatically (shown in the log and by `fm`).
- Telnet commands (read-only): `fm` (status with free and marked entries, and the flash slots), `fm list`, `fm auto` (auto mode status, below). The memory is cleared only with Settings → Freq Memory → **Clear Freq Memory**.

### Auto Mode

> **Needs:** RF Board. With CAT the tuner also follows the dial while you receive. See [Which Setup Do You Have?](#which-setup-do-you-have)

In auto mode the tuner follows your frequency by itself and moves to the best position it knows for it:

- **With the RF Board only**: when you transmit. The tuner measures the frequency, then moves.
- **With the RF Board and CAT**: already while you receive, when you stop turning the dial.

| Auto mode on | Moving to a memory |
|:--:|:--:|
| ![Auto mode on](docs/images/main-auto.svg) | ![Auto mode popup](docs/images/auto-popup.svg) |

**Switching**: press and **hold FINE TUNE for about half a second**. The button then reads **AUTO / MEM** and gets a copper rim (FINE TUNE has a silver one). Hold it again to go back to FINE TUNE. The mode is remembered after a reboot. On the web Presets page the **Mode** button does the same, and so does `POST /api/tunemode` (see `REST_API.md`). A short tap on the button still starts a normal fine tune, in both modes.

**What happens when you transmit**:
1. The frequency is read until it is stable, as for a fine tune.
2. A small drift (within the memory window) after a lookup doesn't trigger a new one. On a **memory** entry the range is fixed around the entry: with a 3 kHz window, the entry at 3.748 MHz is used from 3.745 to 3.751 MHz, and kept until you are more than 4 kHz away (below 3.744 or above 3.752 MHz), so a frequency reading that wobbles at the edge never makes the tuner jump back and forth. Then it looks again (another memory, a preset, or nothing).
3. Otherwise the tuner looks for a **memory** entry for the frequency (only while the memory is enabled). A memory always wins, also inside the range of the preset you are on. Without a memory, the tuner stays where it is if the frequency is inside the range it is set for; otherwise it looks for a **preset** whose Freq Min–Max range covers it. If several presets cover it, the one with the **narrowest range** wins (equal width: the one whose range centre is nearest), so a preset for a favourite segment, e.g. 14070–14080 for FT8, takes priority over the band preset. Presets without a frequency range are never chosen.
4. It moves there (popup `Memory 14.205 MHz` or `Preset 20m SSB`), and the preset becomes the active one. Above **Tune Max Power** a red **Release key** popup appears first: release the key, and half a second later the motors move.
5. With neither a memory nor a preset, nothing moves (`No memory/preset for … MHz` on the web page and in the log).

**With CAT**, in addition to the RF Board (the radio connected on J10, Settings → Connections → CAT Radio on): the tuner takes the frequency from the radio instead of the RF Board, so it follows the **dial while you receive**: stop turning for half a second, and it moves to the memory or preset for the new frequency before you key. It also follows the **A/B** key (VFO-B in use) and back, and with split it follows the transmit VFO. If you key above **Tune Max Power** while the motors are still moving, they stop at once, the red **Release key** popup appears, and the move goes on after you release the key. When the radio stops answering, auto mode uses the RF Board frequency again.

**Good to know**:
- Auto mode only works while the **main screen** with the preset buttons is shown, with no menu open. On any other screen nothing moves, and a pending "Release key" move is cancelled.
- Without the RF Board the button is grey (also as AUTO / MEM) and doesn't react to touch, in both modes; the web page's Mode button is disabled too.
- When you choose a preset yourself, transmitting inside its range only moves the motors if there is a memory for that frequency; otherwise they stay on the preset. After a fine tune or auto-tune the tuner keeps the tuned position for the frequency the tune ran on; transmitting on another frequency is looked up as usual.
- A memory position is SWR-checked the next time you transmit on it, as after a fine tune memory hit.

### SWR Curve

> **Needs:** RF Board and CAT, with **CAT Tune Carrier** set. See [Which Setup Do You Have?](#which-setup-do-you-have)

After a tune, the SWR curve shows how far you can move the dial before you have to tune again. The motors stand still while the tuner keys the radio and moves it up and down through the band, and the RF Board measures the SWR on each frequency.

| Before the start | Finished |
|:--:|:--:|
| ![SWR Curve, before the start](docs/images/swr-curve-ask.svg) | ![SWR Curve, finished](docs/images/swr-curve.svg) |

**Before you start**:
- Set **CAT Tune Carrier** in Settings → **Connections**. **RTTY** is the best choice: it is a plain carrier without the microphone, so the tuner can measure closer to the band edges than with FM or AM.
- Tune first. The curve shows the match for the present motor positions.
- **Listen first**: the radio transmits on many frequencies, not only on yours. Check that you may use them. The tuner knows the IARU band edges, but not the rules of your country.

**How to do it**:
1. Tap ⚙ → **SWR Curve**, or **SWR CURVE** on the tune screen after a good tune.
2. Check the mode, the power and the frequencies on the screen, and tap **Start**.
3. The curve grows while the tuner measures: first up from your frequency, then down. **ABORT** stops at once and unkeys the radio.
4. When it is done, the tuner unkeys the radio and puts its mode, frequency and power back. Then choose:
   - **Active preset**: opens the active preset in the editor with the new frequency range filled in.
   - **New preset**: a new preset at the present motor positions, with the range filled in.
   - **Back**: saves nothing.

It normally takes 10 to 30 seconds, and never more than 90.

**The graph**:

| What you see | Meaning |
|---|---|
| Blue line with white dots | The measured SWR |
| Dashed yellow line | Estimated: the last few kHz to the band edge, see below |
| Green area | The range: the SWR is at or below **Curve Range Limit** |
| Dark red area | Outside the band |
| Dashed vertical line (copper) | Your frequency |
| Dashed horizontal line | **Curve Range Limit** |

The two lines under the graph show the range and the lowest SWR.

**How far it measures**: each way until the SWR reaches **Curve up to SWR**, or to the band edge. The carrier keeps a distance to the edge, so that the whole signal stays inside the band: 3 kHz with RTTY, 4 kHz with AM and 6 kHz with FM. The last piece is estimated from the nearest points. If your dial is closer to the edge than that, the curve starts at the nearest frequency it may use. 60 m is not included, because the band differs from country to country.

**The settings** are in Settings → **SWR**: **Curve Range Limit**, **Curve up to SWR** and **IARU Region**.

**VFO A or VFO B**: some radios don't change frequency while they transmit. The tuner notices this, and then unkeys the radio, changes frequency and keys it again for each point. The result is the same, but it takes about twice as long. A Yaesu FTDX10 does this on **VFO A**, but not on **VFO B**, so the curve is faster on VFO B.

**If it doesn't work**:

| Message | What to do |
|---|---|
| Set CAT Tune Carrier first | Choose a carrier in Settings → **Connections** |
| No radio on CAT | See [CAT Issues](#cat-issues) |
| RF Board not connected | Check the cable to J2. On the high bands, RF from the antenna can disturb this cable, see [SWR Reading Issues](#swr-reading-issues) |
| Split is on | Switch split off in the radio |
| The radio is transmitting | Unkey the radio first |
| The frequency is outside the amateur bands | Move the dial into a band, and check **IARU Region** |
| SWR x.xx at the start is above the limit | The match is not good enough for a range. Tune first |
| Radio limit | The radio doesn't transmit any further on that side. The range stops there |
| Carrier not on the frequency set | The RF Board measured another frequency than the one the radio was set to. Check that nothing else controls the radio, such as a logging program |

The web page has the curve too, see [Measure an SWR curve](#measure-an-swr-curve).

---

## SD Card Operations

**Purpose**: Backup/restore presets and settings to external storage

**Requirements**:
- SD card module connected via SPI
- SD card formatted as FAT32
- SD card on J9 (chip select GPIO 17)

**Hot-insert supported**: The SD card can be inserted at any time. The device will attempt to mount it automatically on the next SD card operation — no restart required.

**Access**: ⚙ → "SD Card"

### SD Card Screen Layout

![SD card screen](docs/images/sdcard.svg)

The two lines at the top show the card status (used / size) and how many preset and settings files are on it.

### Saving Settings

**What's saved**:
- Display settings (brightness, screen timeout, SWR good/caution limits)
- Motor settings (speed, acceleration, homing speed, homing offset/inversion,
  run and hold current, final approach, 12 V input current limit)
- Motor end positions
- Auto-tune settings (target SWR, sweep speed, time limit, power window, settle delay)
- Frequency memory settings (on/off, window, store SWR)
- **The stored frequencies** of the frequency memory, in a file of their own beside the settings file (see below)
- The calibration of the RF Board (all bands and the frequency correction), when the board is connected
- Manual step sizes
- SWR alarm threshold
- CAT settings (on/off, baud rate, tune carrier, tune power)

**What's not saved** (it stays as it is on the tuner when a file is loaded):
- WiFi network and password, WiFi on/off, tuner name, web password
- Touch calibration
- AUTO mode on/off, the Preset/Manual view and the selected step size button

**File created**: a new file every time — never overwrites a previous save. Named
`/staytuned/settings_<YYYYMMDD_HHMMSS>.json` if WiFi is connected and the
clock is NTP-synced (e.g. `settings_20260804_213045.json`), or
`/staytuned/settings_<NNNN>.json` with an auto-incrementing 4-digit counter
otherwise (e.g. `settings_0007.json`). The generated filename is shown in
the confirmation message.

**Frequency memory file**: if frequencies are stored, **Save Settings** also writes
`memory_<...>.json` with the same date or number as the settings file, and the message
shows how many frequencies it holds. Keep the two files together: the settings file is
the one you pick when loading.

### Loading Settings

Tap **Load Settings** to see a scrollable list of all saved settings files,
**newest first**. Tap a row to load that file's configuration values.

After the settings, the tuner may ask two questions. No answer within 30 s counts as **NO**, and the tuner then shows "Not loaded":

- **Load Memory?** when the settings file has a memory file beside it. It shows how many frequencies the backup holds and how many are on the tuner. **YES** replaces the whole frequency memory with the backup; **NO** keeps it as it is. The file is checked completely first: a damaged one changes nothing.
- **RF Calibration?** when the RF Board is connected and its calibration differs from the backup. **YES** writes the backup into the RF Board. Only do this with the RF Board the backup was made with, for example after its calibration was reset.

![Load Memory question](docs/images/load-memory.svg)

The stored positions only fit the mechanics they were tuned with. After work on the motors, switches or home offset, load the old memory only if the positions still are the same.

### Saving Presets

**What's saved**:
- All tuning presets (name, motor positions, SWR)
- On-screen button assignments for each preset (all of the 12 quick-access buttons it is assigned to)
- Physical button assignments for each preset (all J7 hardware buttons it is assigned to, if any)

**File created**: a new file every time, using the same date/time-or-counter
naming as Settings above — e.g. `/staytuned/presets_20260804_213045.json`
or `/staytuned/presets_0007.json`.

### Loading Presets

Tap **Load Presets** to see a scrollable list of all saved preset files,
**newest first**. Tap a row to load it — all presets replace the current
preset list, and button assignments are restored from the file and saved
to flash.

**What's loaded**:
- All presets replace the current preset list
- On-screen and physical button assignments are restored from the file and saved to flash

**Files listed**: every `presets_*.json` in the `/staytuned` folder on the card

**Note**: If the file was created on a different unit the button assignments may not match your layout — edit the `"buttons"` or `"physicalButtons"` fields in the JSON file to reassign, or use the Preset List screen to reassign after loading.

**No files found**: If no matching files exist yet, tapping Load shows "No saved files found" instead of a list.

### SD Card Not Detected

If "Card Not Found" displays:
- Check SD card is inserted (contacts up)
- Verify FAT32 formatting
- Check SD module wiring
- Check the SD card module cable on J9
- Try another SD card operation after inserting — mount is retried automatically

### JSON Format

Files are human-readable JSON and can be edited with any text editor.

**Example `/staytuned/presets_20260804_213045.json`**:
```json
[
  {
    "name": "20m CW",
    "motorCapacitor": 12500,
    "motorInductor": 8300,
    "freqMin": 14000,
    "freqMax": 14350,
    "swr": 1.2,
    "timestamp": 0,
    "buttons": [1, 5],
    "physicalButtons": [3]
  },
  {
    "name": "40m SSB",
    "motorCapacitor": 24000,
    "motorInductor": 16000,
    "freqMin": 7000,
    "freqMax": 7300,
    "swr": 1.4,
    "timestamp": 0,
    "buttons": [],
    "physicalButtons": []
  }
]
```

The `"buttons"` field lists the on-screen quick-access buttons (1–12) of the preset; `[]` if it has none.

The `"physicalButtons"` field lists the J7 hardware buttons (1–14) of the preset; `[]` if it has none. They only work with the button board connected.

Files saved by firmware 2.0.10 and older have a single `"button"` and `"physicalButton"` instead (numbered from 0, `-1` = none); they still load.

---

## About Screen

**Access**: ⚙ → About

The touchscreen About screen shows system info. From here you look for new firmware and install firmware from the SD card.

![About screen](docs/images/about.svg)

**Information Displayed**:
- **Creator**: OZ9KHA
- **Firmware Version**: Current software version
- **Compile Date/Time**: Build timestamp
- **IP Address**: Current WiFi IP address (or "Not connected" if WiFi is not joined)
- **WebSocket Clients**: List of connected web client IPs (refreshes every 2 seconds)

**Buttons**:

| Button | Colour | Condition | Action |
|--------|--------|-----------|--------|
| Tuner FW | Steel blue (active) | SD card available | Opens a scrollable list of `.bin` files found on the SD card |
| No SD card | Dim (inactive) | No SD card detected | No action |
| RF Board FW | Steel blue (active) | SD card available and RF Board hardware detected | Opens a scrollable list of `.hex` files found on the SD card |
| No RF Board | Dim (inactive) | RF Board not detected on I2C | No action |
| No SD card | Dim (inactive) | No SD card detected | No action |
| Check updates | Steel blue (active) | WiFi connected | Looks for new firmware, see [Check Updates](#check-updates) |
| No WiFi | Dim (inactive) | WiFi not connected | No action |
| Reboot | Maroon | Always | Tap, then tap again within 3 s ("Tap again to reboot"): the tuner restarts, showing the boot picture with "Reboot Restarting..." |
| Back | Dark grey | Always | Return to the main screen |

![Rebooting from the About screen](docs/images/reboot.svg)

If the SD card is available but no matching files are found, the respective list screen shows "No .bin files found on SD card" or "No .hex files found on SD card" instead of a list.

---

## Usage Screen

**Access**: ⚙ → Usage

The tuner keeps lifetime usage counters in its FRAM (IC1), a memory that keeps its data without power and doesn't wear out. They are counted from the first start of a firmware that has the Usage screen. The counters are saved once a minute (and at once after a boot, a safety trip or a reset of the min/max values), so pulling the power loses at most the last minute of the time counters.

| Controller (page 1) | TX per band (page 5) |
|:--:|:--:|
| ![Usage screen, Controller page](docs/images/usage.svg) | ![Usage screen, TX per band](docs/images/usage-tx.svg) |

**<** and **>** go through the five pages:

| Page | Shows |
|------|-------|
| **Controller** | Power-ons, split by cause: power on, restart (reboot button, firmware update), crash or brownout (orange when not 0), other (reset button, USB). Powered-on hours, this session and the longest session, screen-on hours (backlight not timed out), touches, firmware version and number of firmware updates, ESP32 chip temperature min - max, and where the counters are stored (red **RAM only** when the FRAM doesn't answer: then they start from zero at every power-on) |
| **Supply & safety** | 12 V input min - max voltage and max current (INA226; readings below 5 V and the first 2 s after power-on are left out), energy used in Wh, since when the min/max values are counted, safety trips (overcurrent, undervoltage, driver fault) and the last fault with the powered-on hour it happened at |
| **Motors** | For the capacitor and the inductor: moves, revolutions travelled, running time, homing OK / failed, limit switch stops (a limit switch reached in a normal move: position lost) |
| **Tuning** | Auto-tunes and fine tunes started; how they ended (OK / failed / aborted) and the average time; frequency memory hits; auto mode moves; preset loads from the touchscreen, the physical buttons and the web page; manual moves (+/- presses); SWR alarms |
| **TX per band** | For each band of the RF Board: key-downs, transmit time, highest forward power and highest SWR (only measured with the motors at rest, not during a tune). **All**: total key-downs and time, highest PEP and reflected power. Needs the RF Board; the title shows **TX - no RF Board** until it has been seen |

**Reset min/max** (orange): tap, then tap again within 3 s ("Tap again to reset"). This clears only the peak values: supply voltage and current, chip temperature, the highest power and SWR per band and the highest PEP and reflected power. The counters can't be reset. Supply & safety shows since when the peaks are counted.

The same values are on the web **About** page and in the serial/Telnet command `u`.

### Reading the numbers

General rules:
- **Counters** (key-downs, moves, tunes, ...) only go up and can't be reset. **Min/max values** (peaks) are cleared with Reset min/max.
- **Durations** show as minutes below one hour (`42 min`), then hours with one decimal (`12.3 h`).
- The counters reach the FRAM at most a minute late: a power cut loses at most the last minute of the time counters. Boots, safety trips, failed homings and limit switch stops are saved at once.

#### Controller

| Value | What it is | When it counts | What to look for |
|-------|-----------|----------------|------------------|
| **Power-ons** | Every start of the tuner | +1 at every boot, whatever the cause | The sum of the five causes below |
| **power on / restart** | Why it started: the power was switched on / the firmware restarted itself | power on: the 12 V (or USB) came on. restart: the reboot button, a firmware update (SD, web or OTA), a factory reset, a setting that restarts the tuner | — |
| **crash/brownout/other** | crash: the firmware stopped (error or watchdog). brownout: the 3.3 V dipped. other: the reset button, USB | +1 at the boot after it | Orange when crash or brownout is not 0. A crash: `l` on Telnet shows the last log lines before it. Brownouts: a weak or noisy 12 V supply |
| **Powered on** | Total time the tuner has run | Continuously while it runs | — |
| **This session** | Time since the last boot | Continuously; starts at 0 at every boot | — |
| **Longest session** | The longest time between two boots | Rises while this session is the longest so far | — |
| **Screen on** | Time with the backlight on | While the screen hasn't timed out | Much lower than Powered on: the screen timeout is saving the backlight |
| **Touches** | Taps on the screen | +1 per finger-down (holding a button is one touch) | — |
| **Firmware** | The firmware version of the last boot, and how often it changed | updates: +1 at a boot with a different version from the boot before | — |
| **Chip temperature** | The lowest - highest temperature of the ESP32-S3 chip (peak) | Sampled every 10 s | The chip's own sensor reads well above the room temperature; only a rise over time means something |
| **Stored in** | Where the counters are kept | — | Red **RAM only**: the FRAM doesn't answer, and all counters start from zero at every power-on |

#### Supply & safety

| Value | What it is | When it counts | What to look for |
|-------|-----------|----------------|------------------|
| **12 V supply min - max** | The lowest and highest 12 V input voltage (peak) | Sampled once a second; readings below 5 V (no 12 V, USB only) and the first 2 s after power-on are left out | A minimum near or below 10.5 V: the supply sags when the motors run (gray screen, safety trips). Use a supply that gives 2-3 A. Short dips between two samples are not seen (the log shows those: `[Supply] 12 V dip`) |
| **Current max** | The highest current drawn from the 12 V input (peak) | Sampled once a second | Should stay below the **12V Current Limit** setting |
| **Energy used** | Energy taken from the 12 V input, in watt-hours | From each 1 s sample (volts × amps × time) | Divide by Powered on for the average power |
| **Min/max since** | When the peaks were last reset, as powered-on time | Set by Reset min/max | **first use**: never reset |
| **Overcurrent trips** | Safety switch-offs because the 12 V input current went above the 12V Current Limit | +1 per switch-off (the Motor Fault screen) | Orange when not 0. A stuck mechanism, a too high run current, or a too low limit |
| **Undervoltage trips** | Safety switch-offs because the 12 V fell below 10 V | +1 per switch-off | Orange when not 0: the supply is too weak or its cable too thin |
| **Driver fault trips** | Safety switch-offs because a stepper driver reported a fault (short, overtemperature, charge pump) or stopped answering | +1 per switch-off | Orange when not 0. Check the motor cables and the driver cooling |
| **Last fault** | The text of the last switch-off, and the powered-on time it happened at | Replaced at every switch-off | Compare its time with Powered on to see how long ago it was |

#### Motors

One column for the capacitor and one for the inductor.

| Value | What it is | When it counts | What to look for |
|-------|-----------|----------------|------------------|
| **Moves** | Moves of the motor | +1 when a move starts from standstill: a preset, a manual press, auto mode, every leg of an auto-tune. A new target while the motor is already running, and the final-approach leg, add nothing. Homing doesn't count | The inductor normally has many more moves than the capacitor (auto-tune sweeps) |
| **Revolutions** | Distance travelled, in motor turns, up and down added together | From the driver's position while the motor runs. Homing's own travel is not counted | Wear: the roller inductor's contact and the capacitor's bearings |
| **Running time** | Time the motor was moving | While it moves | — |
| **Homing OK** | Homings that found the home switch | +1 per homing: at boot, from the Motors page or Homing screen, Home now after a fault, and the `test` CLI commands | Normally two per boot (one per motor) |
| **Homing failed** | Homings that didn't finish | +1 per failed or aborted homing | Not 0: check the home switch, its cable and the homing direction setting |
| **Limit switch stops** | A limit switch closed during a normal move: the motor stopped hard and its position is lost (homing needed) | +1 per stop | Not 0: the end position is set beyond the real end, or the motor lost steps. See [Motor Issues](#motor-issues) |

#### Tuning

| Value | What it is | When it counts | What to look for |
|-------|-----------|----------------|------------------|
| **Auto-tunes** | Full auto-tunes started | +1 when one starts (touch screen or web). A refused start (motors busy, a fault) doesn't count | — |
| **Fine tunes** | Fine tunes started | +1 when one starts | — |
| **ok / failed / aborted** | How the tunes (both kinds together) ended. ok: the target SWR was reached. failed: it wasn't. aborted: Stop, RF power lost, CAT lost, a motor fault | +1 when a tune ends | Many failed: the target SWR is too strict for the antenna on that band. Started minus ended = a tune running now, or one cut off by a power loss |
| **Average tune time** | The total time of all ended tunes, divided by their number | When a tune ends | — |
| **Frequency memory hits** | Fine tunes that ended on a stored frequency memory entry | +1 when such a fine tune ends | Grows as the memory fills: tuning gets faster |
| **Auto mode moves** | Moves auto mode made to a memory entry or a preset | +1 when auto mode moves to a new stable transmit frequency | — |
| **Presets touch/btn/web** | Presets loaded, per source: the touch screen, the physical preset buttons (J7), the web page | +1 per load | — |
| **Manual moves** | Presses of the +/- motor buttons | +1 per press (holding a button is one move) | — |
| **SWR alarms** | The SWR alarm sounding | +1 each time it starts (the SWR rises above the SWR Alarm Threshold) | Many alarms: an antenna or a preset to look at |

#### TX per band

> **Needs:** RF Board. See [Which Setup Do You Have?](#which-setup-do-you-have)

All values come from the RF Board. Until it has answered once the title shows **TX - no RF Board** and the values are dimmed.

| Value | What it is | When it counts | What to look for |
|-------|-----------|----------------|------------------|
| **Band** | The RF Board's 11 bands, 160m to 6m | The band follows the RF Board's frequency measurement; a frequency between two bands goes to the nearer one | — |
| **TX** | Key-downs on this band | +1 per key-down: RF present in two RF Board samples in a row (about 0.4 s); a gap shorter than 0.5 s (CW, SSB pauses) is the same key-down. A key-down that changes band also counts on the new band, so the bands can add up to slightly more than **All** | Shows which bands you use most |
| **Time** | Transmit time on this band | While keyed | — |
| **Max W** | The highest forward power on this band (average power, peak value) | While keyed | — |
| **Max SWR** | The highest SWR on this band (peak value) | While keyed, only with the motors at rest and no tune running (a tune passes through high SWR on purpose). **-** = none yet | A high value: a preset or memory entry that is off, or an antenna problem on that band |
| **All** | Total key-downs and transmit time over all bands, and the highest PEP and highest reflected power ever measured (peaks) | While keyed | Reflected power close to the forward power: transmitting into a bad match |

---

## Firmware Update from SD Card

**Purpose**: Flash new firmware directly from the SD card — no USB cable or WiFi connection required.

Two independent, symmetric update flows are available from **⚙ → About**, each browsing the SD card for matching files and letting you pick which one to flash:
- **Tuner update** — browses `.bin` files, flashes the ESP32 itself
- **RF Board PIC update** — browses `.hex` files, flashes the RF Board's PIC over I2C

**Requirements**:
- SD card inserted and readable
- One or more StayTuned Controller firmware `.bin` files (`staytuned-<version>.bin`), version 2.0.11 or newer (from the releases, or built with PlatformIO) in the root directory of the SD card, for a tuner update
- One or more RF Board `.hex` files in the root directory of the SD card, for an RF Board update. The file must hold both Image A and Image B (`rf_board-<version>.hex`). Download it from the [RF Board releases](https://github.com/hastrupandersen/StayTunedReleases/tree/main/releases/rf-board); the `-pickit.hex` file there is for a PICkit programmer, not for the SD card. A file with only one of them is refused, and the RF Board is left untouched
- Any filename with the matching extension is picked up — not a single fixed name — so you can keep multiple versions side-by-side (e.g. `firmware-1.1.16.bin`, `rf_board-2.3.hex`)

### Check Updates

> **Needs:** WiFi with internet access, and an SD card for the download

**⚙ → About → Check updates** looks for the newest released firmware for the tuner and the RF Board, and downloads it to the SD card for you. You don't need a PC.

![Check updates](docs/images/updates.svg)

1. Tap **Check updates**. After a few seconds the screen shows the installed and the latest version of both. A new version is green. Without an RF Board it shows "Not connected", and only the tuner is checked.
2. Tap **Download**. All new files are downloaded and saved in the root directory of the SD card. This takes about 15 seconds. **Cancel** stops it, and nothing unfinished is left on the card.
3. When it says **Saved on the SD card**, tap **Back** and install the file with **Tuner FW** or **RF Board FW**, as described below. If both are new, install the tuner firmware first.

- **Only when you tap it**: the tuner never looks for updates by itself, and never installs anything by itself. It reads the public [release page](https://github.com/hastrupandersen/StayTunedReleases) on GitHub, and sends none of your settings or data.
- **Checked before it is saved**: the connection is encrypted, and a file with a wrong size or checksum is refused.
- The download doesn't start while a motor moves, a tune runs or you transmit.

| Message | What to do |
|---------|------------|
| WiFi is not connected | Check the WiFi, see [WiFi & OTA Updates](#wifi--ota-updates) |
| No answer from GitHub | Check that your network has internet access, and try again |
| Insert an SD card and try again | The card is missing or can't be read. It must be FAT32 |
| Not enough free space on the SD card | Delete old files on the card |
| The SD card can't be written | The card was removed, is write-protected or is failing |
| The connection was lost, The file is damaged | Tap **Try again** |

### Tuner Firmware Procedure

1. **Copy** one or more `.bin` firmware files to the root of a FAT32-formatted SD card
2. **Insert** the SD card into the StayTuned device
3. Navigate to **⚙ → About**
4. The **"Tuner FW"** button appears active (steel blue) if the SD card is available
5. **Tap the button** — a scrollable list of every `.bin` file found on the card is shown (up to 6 at a time, scroll for more), with the version and size read from the file. A file that is not for this tuner shows the reason in red instead

   ![Firmware file list](docs/images/firmware-list.svg)

6. **Tap a file** — a confirmation dialog appears showing the new and the current version, the filename and a "This will reboot the device" warning
7. **Tap Yes** to proceed (or Cancel to return to the list without flashing) — a progress screen appears:
   - File size is displayed
   - A sky blue progress bar fills as the firmware is written
8. On success: **"Success! Rebooting..."** — device reboots into the new firmware automatically
9. On failure: an error message is shown and the device returns to the file list

---

### RF Board PIC Firmware Procedure

> **Needs:** RF Board. See [Which Setup Do You Have?](#which-setup-do-you-have)

1. **Copy** one or more `.hex` firmware files to the root of a FAT32-formatted SD card
2. **Insert** the SD card into the StayTuned device
3. Navigate to **⚙ → About**
4. The **"RF Board FW"** button appears active (steel blue) if the SD card is available and the RF Board is detected on I2C
5. **Tap the button** — a scrollable list of every `.hex` file found on the card is shown (up to 6 at a time, scroll for more), newest version first
6. **Tap a file** — a confirmation dialog appears showing the filename and a "This will update the RF Board" notice
7. **Tap Yes** to proceed (or Cancel to return to the list without flashing) — a progress screen appears, running through phases:
  - Checking
  - Preparing
  - Erasing
  - Writing
  - Verifying
  - Committing
  - Restarting: the tuner waits for the RF Board and checks that the new version is running
8. Target image is selected automatically using bootloader inactive-slot selection (`IMAGE_SELECT_AUTO`)
9. On success: success message is shown and the file list is restored
10. On failure: updater error text is shown and the file list is restored

**Canceling RF Board Update**:
- While RF Board update is running, tap **Cancel** on the update screen
- Status changes to **Cancelling...** and updater exits safely
- After a cancelled or failed update the RF Board returns to its previous firmware by itself, about 15 seconds later (its bootloader leaves update mode when no upload arrives), and the tuner finds the RF Board again

**Safety interlocks**: an RF Board flash is blocked (with an on-screen message) if the motors are currently running or an auto-tune is in progress — retry once the tuner is idle.

### Button States

| Button Text | Colour | Meaning |
|-------------|--------|---------|
| Tuner FW | Steel blue (active) | SD card available — tap to browse `.bin` files |
| No SD card | Dim (inactive) | No SD card detected |

RF Board update button states:

| Button Text | Colour | Meaning |
|-------------|--------|---------|
| RF Board FW | Steel blue (active) | SD card available and RF Board hardware detected — tap to browse `.hex` files |
| No RF Board | Dim (inactive) | RF Board not detected on I2C |
| No SD card | Dim (inactive) | No SD card detected |

### Getting a firmware.bin

**From PlatformIO**:
```
pio run -e s3
```
The compiled binary is at `.pio/build/s3/firmware.bin`.

**Via OTA build**:
```
pio run -e s3-ota
```
The binary is at `.pio/build/s3-ota/firmware.bin` — copy it to the SD card before uploading via the SD method. You can rename it or keep multiple versions side-by-side (e.g. `firmware-1.1.16.bin`) since the picker lists every `.bin` file present.

### Tips

- **Backup presets first**: Use SD Card → Save Presets/Save Settings before updating firmware — the update does not affect NVS (presets and settings are preserved)
- **Wrong files are refused**: before anything is written, the tuner checks that the file is firmware for the StayTuned Controller. Otherwise it shows **Not installed** with the reason:
  - *Not a firmware file*: some other file, or a bootloader or merged image
  - *For another processor type*: e.g. firmware of the older StayTuned with the ESP32
  - *Not for the StayTuned Controller*: firmware of another ESP32-S3 project, or StayTuned Controller firmware 2.0.10 or older, which has no ID yet. To go back to such a version, use USB or OTA
- A damaged or incomplete file is found after writing (**Update failed!**); the tuner then keeps its current firmware
- The check covers the SD card update only, not uploads over USB or OTA
- **Do not power off** during an update
- Both pickers accept any filename with the matching extension (`.bin` or `.hex`) — no fixed name is required
- After a tuner update reboot, or an RF Board update completes, verify the new version on the About screen

### Comparison of Update Methods

| Method | Requires WiFi | Requires USB | Requirements |
|--------|:---:|:---:|---|
| USB (initial flash) | No | Yes | USB cable, PlatformIO |
| OTA via WiFi | Yes | No | Same WiFi network, PlatformIO (and the web password, if set) |
| **SD Card tuner update** | **No** | **No** | **SD card with one or more `.bin` files** |
| **SD Card RF Board update** | **No** | **No** | **SD card with one or more `.hex` files** |

---

## SWR Alarms

> **Needs:** RF Board. See [Which Setup Do You Have?](#which-setup-do-you-have)

**Purpose**: Alert operator to high SWR conditions that may damage equipment

### Alarm Behavior

#### When Alarm Triggers

![SWR alarm popup](docs/images/alarm.svg)

**Condition**: SWR exceeds alarm threshold (default 2.0) **AND** system is in Preset Mode

**Visual Alert**:
- Red popup window appears (center screen)
- Text: "WARNING: HIGH SWR" / "TAP TO SILENCE"
- Popup blocks all other screen interactions

**Audio Alert**:
- Continuous 1000Hz tone from the alarm sounder on J15
- Sounds immediately when alarm triggers

**Blockage**:
- All buttons are disabled
- Menu cannot be opened
- Preset buttons do not respond
- **ONLY** the alarm popup can be touched

#### Alarm in Manual Mode

**Important**: Alarms do **NOT** trigger in Manual Mode.

**Reason**: High SWR is expected and normal during manual tuning. Operator is actively adjusting and monitoring.

**Effect**: You can tune freely without alarm interruptions.

#### Alarm During a Tune

There is no SWR alarm while a fine tune or an auto-tune runs, on the touchscreen or on the web page, because the tuner passes through points with a high SWR. If the SWR is still above the threshold when the tune has ended, the alarm starts.

#### Silencing the Alarm

1. **Tap anywhere on red popup** (or **Silence** on the web Presets page)
2. Audio tone stops immediately
3. Popup remains visible (as reminder)
4. Screen interactions remain blocked

**Note**: Alarm cannot be dismissed while SWR is still high - only silenced.

#### Alarm Clearing

**Automatic**: When SWR drops below threshold
- Popup disappears
- Screen returns to normal operation
- All buttons become responsive

**Manual**: Switch to Manual Mode
- Alarm is disabled in Manual Mode
- Popup cleared
- Allows manual adjustment to reduce SWR

### Alarm Configuration

#### Setting Alarm Threshold

1. ⚙ → Settings
2. Find "SWR Alarm Threshold"
3. Adjust with [-] [+] buttons
4. **Range**: 1.0-10.0 (the RF Board's own alarm covers 1.5-5.0)
5. **Default**: 2.0
6. **Increment**: 0.1 per tap

The tuner also writes the threshold to the RF Board, about 1 s after your last change and at boot if the board holds a different value. The board saves it, and the CLI `r` command shows it (`[0x19] SWR alarm thresh`). For a setting outside 1.5-5.0 the board keeps its nearest limit, and only the tuner's own check raises the alarm.

**Recommendations**:
- **2.0**: Standard for solid-state PAs
- **3.0**: More tolerant for tube rigs
- **1.5**: Conservative for QRP

#### Disabling Alarms

Alarms cannot be permanently disabled, but are automatically:
- **Disabled** in Manual Mode, and while a fine tune or an auto-tune runs
- **Enabled** in Preset Mode

**Workaround**: Stay in Manual Mode if alarms are unwanted.

### Troubleshooting False Alarms

If alarm triggers unexpectedly:

1. **Check SWR reading**: Is it actually high?
2. **Verify threshold**: Settings → SWR → SWR Alarm Threshold
3. **Check the RF Board calibration**: see [Power Calibration](#power-calibration-rf-board)
4. **Check RF connections**: Loose connections cause reflections
5. **Reduce power**: Test with low power first
6. **Re-tune**: Preset may have drifted, retune and save

---

## WiFi & OTA Updates

### WiFi Connection

#### First-Time Setup

1. **Power on device** with WiFi enabled
2. **Access Point created**: 
   - SSID: **"StayTuned"**
   - Password: the password shown on the touchscreen (8 characters, new every time the access point starts)
3. **Connect** from phone/computer
4. **Captive portal** opens automatically
5. **Select your WiFi network** from list
6. **Enter password**, and optionally a **Tuner name** (see [mDNS Hostname](#mdns-hostname)), then save
7. **Device connects** to your network
8. **AP shuts down** after successful connection

#### Status Indicator

- The **About** screen shows the IP address when the tuner is connected
- The **clock** in the main screen header appears once the time has been synced over WiFi

#### Reconnection

Device automatically reconnects to saved network on boot:
- **Max retries**: 20 attempts
- **Retry interval**: 30 seconds
- **Fallback**: Creates AP if all retries fail

### mDNS Hostname

The tuner is reachable as **`<name>.local`**; the default name is **`staytuned`** (`staytuned.local`). With several tuners on one network, give each its own name.

**Setting the name**:
- During WiFi setup: the **Tuner name** field on the setup page
- Later: web page → **Settings** → **Network** → **Tuner name**, then **Save**. The new `name.local` answers at once; OTA updates and the name your router shows use it after the next reboot
- Valid names: 1-31 characters, `a-z`, `0-9` and `-` (not first or last). Capitals are turned into lowercase; a trailing `.local` is ignored
- The touchscreen **About** screen and the web **About** page show the current name
- The name is not part of the SD card settings file, so restoring settings from another tuner keeps this tuner's name

**Uses**:
- OTA updates: `pio run -e s3-ota --target upload` resolves the name via mDNS (not HTTP — the espota protocol). For a renamed tuner, add `--upload-port <name>.local` or change `upload_port` in `platformio.ini`
- Web interface: `http://<name>.local`
- REST API access
- Network identification (also the hostname your router lists for the tuner)

### OTA (Over-The-Air) Updates

**Purpose**: Update firmware without a USB cable, from a PC on the same network.

**Important**: OTA updates use the `ArduinoOTA` (espota) protocol, not a browser upload page — there is no firmware-upload form at `http://staytuned.local`. Updates are pushed from a PC running PlatformIO.

**Requirements**:
- Device connected to WiFi
- PC on the same network with [PlatformIO](https://platformio.org/) installed
- This project's source checked out (or at minimum, its compiled `.bin` and `platformio.ini`)

#### Performing an OTA Update

1. On your PC, open a terminal in the project directory
2. Run:
   ```bash
   pio run -e s3-ota --target upload
   ```
3. PlatformIO builds the firmware, finds the device via mDNS (`staytuned.local`), and pushes it over WiFi
4. Progress is shown as a percentage in the terminal
5. Device reboots automatically into the new firmware once the transfer completes

If `staytuned.local` doesn't resolve, use `pio run -e s3-ota-ip --target upload` after editing `upload_port` in `platformio.ini` with the device's IP address (see the About screen or your router for the current IP).

**Tips**:
- An interrupted transfer does no harm: the new firmware is written beside the current one, which stays in use until the transfer is complete
- Backup presets/settings to SD card first (see [SD Card Operations](#sd-card-operations))
- After reboot, verify the new version on the About screen

#### OTA Security

- **Password**: the web password (see [Web Password](#web-password)). Without one, anyone on the network can push an OTA update, so set one.
- **Uploading with a password**: set the environment variable `STAYTUNED_OTA_PASSWORD` before `pio run -e s3-ota --target upload` (PowerShell: `$env:STAYTUNED_OTA_PASSWORD = "..."`, Git Bash: `export STAYTUNED_OTA_PASSWORD=...`). `platformio.ini` passes it to espota, so it never goes into the project files. Wrong or missing: the upload stops with `Authentication Failed`.
- A password set by firmware older than 2.0.11 doesn't cover OTA yet: set it again on the web Settings page.
- After the password is removed, OTA still needs the old one until the tuner restarts.

---

## Web Interface

The tuner has its own web pages. With a phone, tablet or PC on the same network you can watch the SWR and power, load and edit presets, tune by hand or automatically, and change the settings, without standing at the tuner. The touchscreen keeps working at the same time, and everything stays in step: a preset loaded in the browser shows on the touchscreen, and the other way round.

A few things are only on the touchscreen: travel limits, RF Board and touch calibration, SD card backup and restore, firmware updates, WiFi on/off, forget WiFi and factory reset.

### Opening the Web Interface

1. Make sure the tuner is connected to your WiFi (see [WiFi & OTA Updates](#wifi--ota-updates)) and that your phone or PC is on the same network.
2. Open a browser and go to **`http://staytuned.local`**. If you gave the tuner another name, use that: `http://<name>.local`.
3. If the page doesn't open, or every click takes a few seconds, use the tuner's **IP address** instead, e.g. `http://192.168.1.103`. You find it on the touchscreen under **⚙ → About** (`IP:`), or on the web **About** page. Some PCs and phones resolve `.local` names slowly or not at all; the IP address always works.

**Tip**: bookmark the page, or on a phone use **Add to Home Screen**, so the tuner opens like an app. If the address changes after a reboot, ask your router to always give the tuner the same IP address (a DHCP reservation).

The pages work in any current browser, in portrait and landscape. The tabs at the top open **Presets**, **Motors**, **Settings** and **About**; the [SWR Curve](#measure-an-swr-curve) page opens from **Motors**. The live values (SWR, power, frequency, positions) update by themselves about ten times a second.

### The Pages at a Glance

| Presets | Motors |
|:--:|:--:|
| ![Presets page](docs/images/web-presets.jpg) | ![Motors page](docs/images/web-motors.jpg) |
| **Presets** (start page): live status, the presets, fine tune and auto mode | **Motors**: move the motors by hand, go to a position, home, auto-tune, SWR curve |

| Settings | About |
|:--:|:--:|
| ![Settings page](docs/images/web-settings.jpg) | ![About page](docs/images/web-about.jpg) |
| **Settings**: all touchscreen settings plus the tuner's network name | **About**: firmware, network, uptime, hardware, 12 V supply, CAT radio, usage and connected browsers |

Below the hardware, the **About** page shows the **12 V supply** and the **CAT radio**, updated every 2 seconds:

![12 V supply and CAT radio on the About page](docs/images/web-about-live.jpg)

- **12 V supply**: voltage and current at the tuner's 12 V input (the whole board), the limits at which the motors are switched off, whether the motor drivers are on, and dips below 10.5 V since power-on. After a motor fault it shows the cause and the voltage and current at the switch-off: home the motors to clear it.
- **CAT radio**: with CAT switched off or no radio answering, what the tuner is doing (searching, or waiting while the radio is off). With a radio connected: model, baud rate, frequency (TX frequency too when split), both VFOs, mode, power setting and whether it transmits; then the tune carrier setting, a running CAT tune session, and the count of unanswered commands and refused writes (a few timeouts are normal when the radio is switched on or off). Values in orange need attention.

Further down, the **About** page shows the usage counters of the [Usage Screen](#usage-screen) (read-only, updated every 10 s):

![Usage on the About page](docs/images/web-usage.jpg)

**Status panel** (Presets and Motors pages):
- **SWR** (RF Board): green, yellow or red, using the same limits as the touchscreen
- **Frequency**: with CAT the radio's transmit frequency, also while you receive; otherwise the frequency the RF Board measures while you transmit, and `--` without RF
- **Forward / Reflected Power** and **Forward PEP** (RF Board), in watts
- On the Motors page also the **capacitor and inductor positions** (current / travel limit, e.g. `590 / 1200`) and whether the motors are **Homed**

### Web Password

Anyone on your network can open the tuner's pages and use its API unless you set a password. On the web **Settings** page, under **Web password**, type it twice (6-63 characters) and press **Set password**. This browser is logged in with it at once; every other browser gets the **Log in** page and needs the password.

- A login lasts 30 days in that browser, also across tuner restarts. **Log out** (top right, next to the tabs) ends it.
- **Change** or **Remove** it on the Settings page. A new password logs every browser out.
- **Forgotten?** On the touchscreen: **Settings → System → Web Password**, tap **On**, then **YES**. A factory reset removes it too.
- After 5 wrong passwords in a minute the tuner refuses every login for 30 s.
- The password goes over your network unencrypted (plain HTTP). It keeps out other people and devices on your network, but use the tuner on your own network only and don't forward it to the internet.
- Scripts and API clients send it as HTTP Basic auth, any user name (see `REST_API.md`, Authentication).
- OTA firmware uploads need it too (see [OTA Security](#ota-security)).

### Everyday Tasks

#### Load a preset

On the **Presets** page, click the preset's name (the orange button). The motors move to its position:
- A **blue bar** under the name while the motors move, a **copper bar** once they are there. The same bar shows on the touchscreen button.
- While the motors move, the preset buttons are disabled; wait for the copper bar.
- Presets can't be loaded while you transmit (see [When the Tuner Says No](#when-the-tuner-says-no)).

#### Fine tune and auto mode

> **Needs:** RF Board. See [Which Setup Do You Have?](#which-setup-do-you-have)

- **Fine Tune** (next to the Presets heading) starts a fine tune from the loaded preset, exactly like the FINE TUNE button on the touchscreen. Load a preset first. Then transmit a carrier (with CAT and **CAT Tune Carrier** set, the tuner does it); the progress shows under the buttons. The tune ends when you remove RF. **Abort** stops it before RF is seen.
- **Mode: Fine / Mode: Auto** switches between fine tune and auto mode (the same as holding FINE TUNE on the touchscreen). In auto mode the tuner follows your transmit frequency by itself; its status line shows what it is doing. The button is disabled without the RF Board. See [Auto Mode](#auto-mode) for how it works.

#### Save the current position as a preset

Click **Save Current Position** (Presets or Motors page), enter a name (up to 20 characters) and, if you like, the frequency range in kHz, then **Save**. A preset with the same name is overwritten.

#### Edit a preset

![Edit preset](docs/images/web-preset-edit.jpg)

Click **✎** next to the preset. The editor offers the same changes as the touchscreen preset editor and its Assign dialog:
- **Preset Name** and **Min / Max Frequency** (kHz; leave empty for no range)
- **Set C/L to the current position**: tick it to store where the motors are now (shown in brackets) as the preset's position. Use it after you have improved the tuning by hand. The current SWR is stored with it when RF is present.
- **Main screen buttons** 1-12: the buttons on the touchscreen main screen that load this preset. Highlighted (blue with a copper rim) = on this preset. White = on another preset; hold the mouse over it to see which. Grey = free. Click a number to switch it on or off. Choosing a button that is on another preset moves it to this one.
- **Physical buttons** 1-14: the same for the external push buttons; only shown when the button board is connected.

Click **Save**. The tuner applies the change a moment later; the list and the touchscreen update by themselves.

#### Delete a preset

Open the editor with **✎** and click **Delete** (red), then confirm. The preset is gone for good; its buttons become free. The other presets keep their buttons.

#### Tune by hand

On the **Motors** page:
1. Choose a **Step Size**: Fine, Small, Med or Large per click, the same sizes as in manual mode on the touchscreen.
2. Click **Cap −** / **Cap +** and **Ind −** / **Ind +** while you watch the SWR. Transmit a low-power carrier for a live SWR reading (without the RF Board, read the SWR on another meter).
3. **STOP** stops any move (the motors slow down to a stop): a manual move, a move to a position or a preset load.
4. **Go to position**: type a capacitor and/or inductor position (in steps, between 0 and the travel limit shown in the status) and click **Go**. Leave a box empty to keep that motor where it is.
5. When the SWR is good, use **Save Current Position**, or update an existing preset with **Set C/L to the current position** in its editor.

#### Run an auto-tune

> **Needs:** RF Board. See [Which Setup Do You Have?](#which-setup-do-you-have)

![Auto-tune progress](docs/images/web-autotune.jpg)

1. Transmit a low-power carrier, unless the tuner keys the radio over CAT (within the auto-tune power window, see [Auto-Tune](#auto-tune)).
2. On the **Motors** page click **Auto-Tune** and confirm.
3. A progress window shows the status, the best SWR so far, the target SWR, a progress bar and the elapsed time. The touchscreen shows the tune as well.
4. **Abort** stops the tune. When it has finished, **Close** returns to the page.

The motor controls are locked while a tune runs, and the Motors tab on the Presets page is greyed out.

#### Measure an SWR curve

> **Needs:** RF Board and CAT, with **CAT Tune Carrier** set. See [Which Setup Do You Have?](#which-setup-do-you-have)

![SWR Curve page](docs/images/web-curve.jpg)

The curve shows how far you can move the dial before you have to tune again. See [SWR Curve](#swr-curve) for how it works and how to read the graph.

1. Tune first, then click **SWR Curve** on the **Motors** page.
2. Check the mode, the power and the frequencies, click **Start** and confirm. **The radio transmits**: listen first, and stay near it.
3. The graph grows while the tuner measures. Point at it, or touch it, to read the SWR on a frequency. **ABORT** stops at once and unkeys the radio.
4. Save the range: **Update** with the name of the active preset changes the frequency range of that preset, **New preset** saves the present motor positions with the range. Both are grey if the motors have moved since the curve was measured.

The touchscreen shows the curve at the same time, and returns to the main screen 10 seconds after it has ended. A curve started on the touchscreen shows on this page too. If you close the browser, the tuner finishes the curve by itself.

#### Home the motors

On the **Motors** page click **Home Motors** and confirm. The tuner runs the same homing as at power-on: each motor drives to its limit switch and sets position 0. The touchscreen shows the progress with an **ABORT** button. The web page doesn't update until homing is finished (about 10-30 s). Homing is only needed if a motor has lost steps; it runs by itself at power-on.

#### Change settings

![Bottom of the Settings page](docs/images/web-settings-save.jpg)

The **Settings** page has the same settings as the touchscreen Settings screen, in groups: **Network**, **CAT radio (J10)**, **Display**, **SWR alarm**, **SWR curve**, **Capacitor motor**, **Inductor motor**, **Safety**, **Auto-tune** and **Frequency memory** (see [Settings & Configuration](#settings--configuration) for what each one does).
1. Change the values you want.
2. Click **Save** at the bottom. A message confirms it, and the touchscreen shows the new values.
3. **Reload** reads the current values from the tuner again and discards unsaved changes.

**Tuner name** (Network group): the name the tuner answers to on the network (`<name>.local`). Use 1-31 characters: letters, digits and `-`. The new name works at once; open the pages with the new address afterwards.

#### Silence the SWR alarm

> **Needs:** RF Board. See [Which Setup Do You Have?](#which-setup-do-you-have)

![SWR alarm banner](docs/images/web-alarm.jpg)

When the SWR goes above the alarm threshold, a red **High SWR alarm** bar appears at the top of the Presets page, together with the popup and tone on the touchscreen. Click **Silence** to stop the tone (the same as tapping the popup); the bar then disappears. The popup on the touchscreen stays until the SWR is back below the threshold. Lower the power or retune.

#### Check the tuner's state

The **About** page shows:
- **Firmware Version** and **Compiled** date
- **Network name**, **IP address and WiFi signal** (in dBm; above about -70 dBm is fine)
- **Uptime** since the last restart
- **Hardware**: the RF Board (ID and firmware) or "Not detected", whether the physical buttons are connected, and the motor travel in steps
- **Connected WebSocket Clients**: the browsers that have the pages open

It refreshes every 2 seconds.

### When the Tuner Says No

Some actions are refused for safety, or because the tuner is busy. The page shows a message with the reason:

| Message | Why | What to do |
|---------|-----|------------|
| Cannot change preset while transmitting / Cannot move the motors while transmitting | You transmit (forward power 1 W or more); changing the tuning under power can damage the tuner. Only the RF Board can detect this: without it nothing is refused | Unkey, then try again. The Motors tab is greyed out while RF is present. **Go to position** is refused the same way; the − / + buttons are not |
| Motors are still moving to the previous preset / Motors are moving | A move isn't finished yet | Wait for the copper bar or the positions to stop changing, or press **STOP** |
| Auto-tune running | An auto-tune or fine tune owns the motors, or an SWR curve is being measured | Wait for it to finish, or abort it |
| SWR curve is being measured | The motors must stand still, and the tuner controls the radio | Wait for it to finish, or abort it |
| A preset is being edited on the tuner | The preset editor is open on the touchscreen | Close it on the touchscreen, then try again |
| Previous change still pending | The tuner hasn't finished applying the previous change | Try again after a moment |
| RF Board not connected | Fine tune and auto mode need the RF Board | Check the RF Board connection (About page) |
| Position out of range | The position is below 0 or above the travel limit | Use a value within the limits shown in the status |
| Another preset has that name | Preset names must be unique | Choose another name |

### Web Pages and Touchscreen Together

- The touchscreen and any number of browsers can be used at the same time. They all show the same live values, and a change made in one place shows everywhere: a preset loaded on the touchscreen gets its copper bar in the browser, a preset edited in the browser changes on the touchscreen main screen.
- Only one action at a time reaches the motors. If something is already moving or tuning, the next action is refused with a message (see above) rather than mixed in.
- The touchscreen shows the same screens it would if you had pressed the button there (auto-tune progress, homing, alarm popup).

### Troubleshooting Web Interface

| Problem | Solution |
|---------|----------|
| Page doesn't open at `staytuned.local` | Use the IP address from ⚙ → About on the touchscreen. Check that the PC or phone is on the same WiFi, and that WiFi is enabled on the tuner (Settings) |
| Every click takes several seconds | The `.local` name is resolved slowly on this PC; use the IP address |
| Values show `--` | The page has lost its connection to the tuner; it reconnects by itself every few seconds. Check the WiFi signal (About page) |
| The page stopped updating for a while | Normal during homing; it continues when homing is done |
| Preset buttons or the Motors tab are greyed out | The motors are moving, a tune is running, or you are transmitting (see [When the Tuner Says No](#when-the-tuner-says-no)) |
| Mode and Fine Tune buttons are disabled | The RF Board isn't connected, or no preset is loaded (Fine Tune) |
| A change doesn't show at once | Changes are applied a moment after the tuner confirms them; the page refreshes by itself shortly after |
| Page looks old after a firmware update | Reload the page (Ctrl+F5 / pull down to refresh) |

### REST API

For programmatic access, StayTuned provides a REST API. See **[REST_API.md](REST_API.md)** for complete endpoint documentation with request/response examples.

**Quick Reference**:
- `GET /api/status` - Get current system status
- `GET /api/presets` - List all presets
- `POST /api/preset/load` - Load a preset
- `POST /api/preset/save` - Save current position
- `POST /api/motor` - Move motor by steps
- `POST /api/home` - Home motors
- `GET /api/settings` - Read all settings
- `POST /api/settings` - Change settings
- `POST /api/preset/update`, `POST /api/preset/delete` - Edit or delete a preset (name, range, C/L, buttons)
- `POST /api/motor/goto`, `POST /api/motor/stop` - Move to a position, stop the motors
- `POST /api/alarm/silence` - Silence the SWR alarm
- `POST /api/autotune/start`, `POST /api/finetune/start`, `POST /api/autotune/stop`, `POST /api/autotune/finish`, `GET /api/autotune/status` - Tunes
- `GET /api/curve`, `POST /api/curve/start`, `POST /api/curve/abort` - SWR curve
- `POST /api/tunemode` - Fine tune or auto mode
- `GET /api/about`, `GET /api/usage` - Firmware, network, hardware; usage statistics
- `GET /api/cat`, `GET /api/supply` - CAT radio status; 12 V supply

**Authentication**: optional web password (see [Web Password](#web-password)). Every `POST` must send `Content-Type: application/json`, and requests from web pages of other sites are refused, so a web page open in your browser can't control the tuner

**Rate Limiting**: None (use responsibly)

### Remote Serial Debugging (Advanced)

Gated by `WIFI_ENABLED` in `include/config.h` (default `true`) — the telnet debug server starts automatically once WiFi connects. Note that the RF Board repurposes the USB TX/RX pins for I2C, so telnet is the *only* way to see debug output while it's connected.

1. **Connect** to same WiFi network
2. **Open telnet**: `telnet staytuned.local 3232`
3. **View** serial output remotely
4. **Send** serial commands
5. **Multiple clients** supported (up to 4)

**Use cases**:
- Remote troubleshooting
- Embedded installation monitoring
- Development/debugging

### Disabling WiFi

**Why**: Slightly faster boot, reduced power consumption, no RF interference

**Method**:
1. ⚙ → Settings → **Connections**
2. Tap the **WiFi (next boot)** toggle
3. Message: "WiFi disabled on next boot"
4. **Reboot** device
5. WiFi startup skipped

**Re-enabling**: Repeat process (button toggles state)

### Forgetting WiFi Credentials

**Purpose**: Clear saved network to reconfigure

**Method**:
1. ⚙ → Settings → **Connections**
2. Tap **"Forget WiFi Credentials"**
3. **Confirmation dialog**: "YES" / "NO"
4. Tap **"YES"** to confirm
5. Message: "WiFi Forgotten - Reboot to reconfigure"
6. **Reboot** device
7. AP mode starts (first-time setup)

**Use cases**:
- Changing WiFi networks
- Moving device to new location
- Troubleshooting connection issues

---

## Appendix A: Hardware Connections

### Board
- **Controller**: StayTuned Controller PCB (ESP32-S3-WROOM-1U-N16R8), USB-C for programming and the serial console
- **Power**: 12-18 V DC on J1 for the motors and the logic; input voltage and current are monitored (motors are switched off on overcurrent or undervoltage)

### Connector Pinouts

Pin 1 is the square pad. On J5, J6 and J7 it is also marked with a small triangle; the odd pins are in the row nearest the board edge. The positions are shown in the [Hardware Overview](#hardware-overview).

| Connector | Pins |
|---|---|
| **J1** supply | 1 = − (GND), 2 = + (12-18 V DC). The motor drivers are switched off below 10 V |
| **J2** RF Board (I2C) | 1 = GND, 2 = SCL, 3 = SDA, 4 = 3.3 V |
| **J3** limit switches | 1 = GND, 2 = capacitor MIN, 3 = inductor MIN, 4 = capacitor MAX (optional), 5 = inductor MAX (optional), 6 = 3.3 V |
| **J5** AUX | 1 = 3.3 V, 2 = GND, 3-10 = not used |
| **J6** display and touch | 1 = 5 V, 2 = GND, 3 = display CS, 4 = display RESET, 5 = display DC, 6 = MOSI, 7 = SCK, 8 = backlight, 9 = not connected, 10 = touch SCK, 11 = touch CS, 12 = touch MOSI, 13 = touch MISO, 14 = touch IRQ |
| **J7** buttons and outputs | 1, 2 = 3.3 V, 3-9 and 11-17 = buttons, 10 = motor moving (output), 18 = transmitting (output), 19, 20 = GND |
| **J8** debug | 1 = GND, 2 = RX, 3 = TX (3.3 V logic) |
| **J9** SD card | 1 = GND, 2 = CS, 3 = MOSI, 4 = MISO, 5 = SCK, 6 = 3.3 V |
| **J10** CAT (RS-232) | 1 = GND, 2 = RXD, 3 = TXD, 4 = RTS, 5 = CTS |
| **J11** capacitor motor, coil A | 1 = A2, 2 = A1 |
| **J12** capacitor motor, coil B | 1 = B2, 2 = B1 |
| **J13** inductor motor, coil A | 1 = A2, 2 = A1 |
| **J14** inductor motor, coil B | 1 = B2, 2 = B1 |
| **J15** alarm | 1 = GND, 2 = switched to GND while the alarm sounds, 3 = +5 V while the alarm sounds |

### Display & Touch (J6)
- **Display**: ILI9341 (320×240, SPI), backlight PWM on GPIO 47
- **Touch**: XPT2046 (resistive, SPI)

### Motors
- **Drivers**: 2× TMC5160A on the board, 256 microsteps, 0.8 A RMS run / 0.3 A RMS hold current (defaults, see [Motors](#motors))
- **Capacitor motor**: J11/J12; **Inductor motor**: J13/J14
- **Limit switches (J3)**: pin 1 GND, pin 2 capacitor MIN (home), pin 3 inductor MIN (home), pin 4 capacitor MAX, pin 5 inductor MAX; switches close to GND. The MIN switches are required, the MAX switches are optional (leave the pins open)

### RF Board (Primary SWR Source)
- **Interface**: I2C address `0x30` on the external I2C connector J2
- **Cable**: connect signal to signal. The pins are in the **opposite order** on the two boards (RF Board v1.0), so a cable that joins pin 1 to pin 1 doesn't work:

| Controller J2 | Signal | RF Board J5 |
|---|---|---|
| 1 | GND | 4 |
| 2 | SCL | 3 |
| 3 | SDA | 2 |
| 4 | 3.3 V | 1 (not connected there) |

- **Supply**: the RF Board isn't powered from J2. It has its own supply input; the same 13.8 V power supply can feed both boards
- **Provides**: Forward/reflected power (W), SWR (×10), frequency (Hz) — read as an 18-byte register burst at ~20 Hz (50ms)

### Buttons and outputs (J7)
- 14 button inputs (pins 3-9 and 11-17, to GND = pressed), 3.3 V on pins 1-2, GND on 19-20
- Pin 18: high while transmitting (TX; needs the RF Board). Pin 10: high while a motor moves. 330 Ω series resistor, suitable for an LED

### Alarm (J15)
- Pin 2 is switched to GND while the alarm sounds; pin 3 carries switched +5 V for the sounder

### SD Card (Optional, J9)
- FAT32, shares the SPI bus with the display

### CAT / RS-232 to the Transceiver (J10)

> **Works together with the RF Board.** Without it CAT only shows the radio's status. See [Which Setup Do You Have?](#which-setup-do-you-have)

> Switch CAT on in Settings → **Connections** (it is off by default, so nothing is sent on J10 without a radio). The tuner then finds the radio and reads its frequency, mode, power and transmit state (Telnet `c`). [Auto mode](#auto-mode) follows the radio's frequency, also while you receive, and with **CAT Tune Carrier** set the tuner [keys the radio for tuning](#the-tuner-keys-the-radio-for-tuning).

J10 carries real RS-232 levels (from a MAX3232 on the board, with surge protection on every line). The tuner is wired like a PC (DTE), so with a 9-pin **male** sub-D connector (also called DE-9 or DB9) on the chassis, an ordinary **straight-through** serial cable fits between the tuner and the radio.

#### Wiring the sub-D connector

You need a 9-pin male sub-D chassis connector (with pins, not holes), a 5-pin 2.54 mm plug for J10 and five short wires.

![Wiring from J10 to the 9-pin male sub-D connector](docs/images/cat-wiring.svg)

| J10 pin | Signal | Sub-D male (chassis) pin |
|---|---|---|
| 1 | GND | 5 |
| 2 | RXD (in, from the radio) | 2 |
| 3 | TXD (out, to the radio) | 3 |
| 4 | RTS (out) | 7 |
| 5 | CTS (in) | 8 |

1. Switch off the tuner and the radio.
2. Solder the five wires as in the table. The drawing shows the connector from the **solder side**; seen from the front, the pins are mirrored. The numbers are normally also moulded into the connector.
3. Leave sub-D pins 1, 4, 6 and 9 open.
4. Check with a multimeter that each wire goes to the right pin, and that no pins are shorted together.
5. Plug the wires onto J10. Pin 1 (GND) is the square pad.

#### Connecting the radio

1. Use a **straight-through** serial cable, female at the tuner and male at the radio: pin 2 to 2, 3 to 3, 5 to 5, 7 to 7 and 8 to 8. A **null-modem** (crossed) cable doesn't work, because it swaps pins 2 and 3.
2. In the radio's menu, choose the CAT/RS-232 baud rate, and make sure that RTS on this port doesn't key the transmitter (see *Good to know* below).
3. On the tuner, open Settings → **Connections**, set **CAT Radio (J10)** to **On**, and set **CAT Baud** to the same rate as the radio (or leave it on **Auto**).
4. Check the connection on the web interface's **About** page: it shows the radio's model and frequency. Turn the dial, and the frequency should follow. Telnet `c` shows the same.

If the tuner doesn't find the radio, see [CAT Issues](#cat-issues).

**Yaesu FTDX10**: the radio's rear RS-232C jack is a **female** sub-D, so the straight-through cable fits:

| Tuner | | FTDX10 |
|---|---|---|
| 2 RXD | ← | 2 SERIAL OUT |
| 3 TXD | → | 3 SERIAL IN |
| 5 GND | – | 5 GND |
| 7 RTS | → | 7 RTS |
| 8 CTS | ← | 8 CTS |

**Yaesu FTDX9000 (D, Contest, MP)**: the CAT jack is also a 9-pin RS-232C sub-D, wired like the FTDX10's, so the same cable works. Set the baud rate in menu 034 (4800 by default; **Auto** finds it) and leave menu 036 CAT RTS on. The radio sets its power as a fraction of its maximum (200 W, MP 400 W) rather than in watts, so **CAT Tune Power** is rounded to the nearest step: 0.8 W on the D and Contest, 1.6 W on the MP (5 W becomes 4.7 W on the MP).

Radios the tuner knows by name: Yaesu FTDX10, FTDX101D/MP, FT-991/991A, FT-891, FT-710, FTDX3000, FTDX1200, FTDX5000, FTDX9000D/Contest/MP; Kenwood TS-2000, TS-480, TS-590S/SG, TS-890S, TS-990S; Elecraft K3/KX. Another Yaesu or Kenwood radio that answers `ID;` also works, with its power taken as watts and a 100 W maximum.

Good to know:
- J10 is RS-232, not a logic-level (TTL) serial port. Don't connect it to a 3.3 V/5 V UART such as a USB-TTL adapter.
- RTS (pin 7) is held on by the tuner from start-up, so a radio set to wait for RTS before answering CAT works with the full cable. Make sure the radio is not set to key the transmitter from RTS on this port (PTT/keying settings), or it would transmit as soon as the tuner starts.
- Most other radios with a 9-pin sub-D CAT port also have a female jack wired the same way, so the same cable works. Check the radio's manual.
- **Radio off: the tuner stays silent.** CAT traffic while an FTDX10 starts up can stop it at *Insert firmware SD card*, and a radio switched off on its front panel still listens on the CAT port. Radios differ in how they show that they are on, so the tuner learns it from your radio and assumes nothing:
  - **CTS** (pin 8, full cable): if CTS is on while the radio answers and later goes off, the tuner sends nothing while CTS is off, and waits 10 seconds after it comes on. A radio that keeps CTS on all the time (the FTDX10 does, also when switched off) is not affected and gets no wait.
  - **A sign on the radio's data line** when it is switched off or on (the FTDX10 sends a short *break*): once seen with the radio going silent, or answering right after, the tuner stays silent while the radio is off. After a switch-on sign it waits 3 seconds and then asks. After the tuner starts it asks 5 times; with no answer it waits for the switch-on sign, asking only once every 5 minutes in case it was missed.
  - **A radio that shows neither** is asked once every 3 seconds while it doesn't answer.

  Switch the radio off and on once with the tuner running, so it can learn. Telnet `c` shows what it has learned (`Line signs: switch-off learned, switch-on learned`). Switching CAT off and on, or changing CAT Baud, makes the tuner learn again (after a cable or radio change).

#### The tuner keys the radio for tuning

> **Needs:** RF Board and CAT. See [Which Setup Do You Have?](#which-setup-do-you-have)

With CAT connected and **CAT Tune Carrier** set to FM, AM or RTTY (Settings → Connections), FINE TUNE and AUTO-TUNE (touch or web) need no keying by hand. The tuner:
1. Reads the radio's mode and power and stores them in the FRAM.
2. Sets the carrier mode and **CAT Tune Power**, checking each by reading it back (about half a second each). The tune screen shows `CAT: radio to FM 10 W`, then `CAT: keying the radio`.
3. Keys the radio. The RF Board must see the carrier within 3 s.
4. Tunes as usual. The tune screen and the frequency memory use the frequency you were on before the tuner changed the mode.
5. When the tune ends (done, failed, FINISH or ABORT): unkeys, then puts the mode, the frequency and the power back (some radios move the dial a little when they switch to FM; the tuner sets it back exactly), and clears the FRAM record. **FINISH** on the tune screen ends the tune at the best position found so far (see [Auto-Tune Screen Layout](#auto-tune-screen-layout)); ABORT stops at once.

The tuner doesn't key the radio, and the tune runs as without CAT (you key yourself), when:
- the radio is already transmitting;
- split is on (the tune screen says so);
- the radio's mode or power can't be read.

Safety:
- **Unkeyed at once** when the tune ends for any reason, on a motor fault, and after the tune's **Max Time** plus 10 s.
- **No carrier at the RF Board** within 3 s (antenna switch, cable, wrong mode): unkeyed and restored, the tune ends with `No carrier from the radio`.
- **Carrier far too strong**: above 1.5 × **Tune Max Power** + 2 W at the RF Board for half a second (the radio's power knob or menu limit, an unknown radio): unkeyed and restored, the tune ends with `CAT: carrier too strong`.
- **The radio refuses a setting** (or doesn't confirm it): what was changed is put back, and the tune waits for you to key yourself (`CAT: ... - key the radio yourself`).
- **CAT lost while keyed**: the tune is stopped (`CAT lost - check the radio!`, in red: **check that the radio has stopped transmitting**). When the radio answers again, the tuner unkeys and restores it.
- **Restart while the radio is changed** (crash, power loss of the tuner): the FRAM record survives. Once the radio answers after the boot, the tuner unkeys it and puts mode and power back (log: `Unkeying and restoring the radio after the restart`). Restarts from the menu or a firmware update unkey first.
- **The [SWR Curve](#swr-curve)** keys the radio in the same way, with the same protection. It is limited to 90 seconds.
- **Turn on the radio's own TX time-out timer** (FTDX10: TX TOT). It's the only protection if the tuner loses power while the radio is keyed.
- Choose a carrier mode that is allowed on the bands you tune on; FM isn't allowed everywhere on HF. RTTY uses the radio's RTTY mode (mark tone).

Telnet `c` shows the setting, the session state, and a FRAM record waiting to be restored.

---

## Appendix B: Quick Reference Card

### Screen Navigation
- **Main**: Default screen, tuning and presets
- **Presets**: ⚙ → Presets, or hold the **SWR** box for about half a second
- **Settings**: ⚙ → Settings
- **SD Card**: ⚙ → SD Card
- **SWR Curve**: ⚙ → SWR Curve
- **About**: ⚙ → About (versions, firmware updates, Reboot)
- **Preset / Manual mode**: ⚙ → top row switch
- **Calibration**: Settings → System
- **Back**: Use "Back" button on each screen

### Emergency Actions
- **Stop Motors**: Manual Mode → [STOP] button
- **Re-Home Motors**: About → **Reboot** (tap twice), or power-cycle the device
- **Disable Alarm**: Switch to Manual Mode
- **Forget WiFi**: Settings → Connections → **Forget WiFi Credentials**
- **Factory Reset**: Settings → System → **Factory Reset** (confirmation)

### Serial / Telnet Commands (read-only)
Telnet to port 3232, or the USB serial port (any baud rate). The commands only show data; nothing can be changed from them:
- `s` - System status (positions, SWR, power, presets, backlight, WiFi)
- `r` - RF board registers and power calibration
- `p` - Preset count
- `fm` / `fm list` / `fm auto` - Frequency memory status / entries, auto mode status
- `u` - Usage statistics (as the Usage screen)
- `h` - Hardware check result from boot
- `c` - CAT radio status
- `l` - The last 30 log lines from before the last reset or power cut (kept in the FRAM; command output isn't kept), and the backtrace if the main loop got stuck and the watchdog restarted the tuner
- `?` - Help

### Default Values
- **Brightness**: 200 (range 20-255)
- **Screen Timeout**: 60 s
- **SWR Alarm**: 2.0
- **SWR Good**: 1.5 (green/yellow)
- **SWR Caution**: 2.0 (yellow/red)
- **MC / ML Speed**: 64000 steps/s (1.25 turns/s)
- **MC / ML Accel**: 32000 steps/s²
- **MC / ML Home Offset**: 0 steps
- **MC / ML Homing Dir**: Normal
- **MC / ML Approach**: 3200 steps
- **MC / ML Run Current**: 0.80 A, **Hold Current**: 0.30 A
- **12V Current Limit**: 3.0 A
- **Motor End Positions**: 16,000,000 steps (set your own in Travel Limits)
- **Auto-tune**: target SWR 1.5, power window 1-20 W, max time 600 s
- **Frequency memory**: on, window 3 kHz, store up to SWR 1.5
- **Auto mode**: off
- **CAT Radio**: off; **CAT Tune Carrier**: off
- **SWR curve**: range up to SWR 2.0, measured up to SWR 5.0, IARU region 1
- **Step Size**: Small (manual mode)

---

## Appendix C: Troubleshooting

### Display Issues

| Problem | Solution |
|---------|----------|
| Blank screen | Check the 12 V supply and the display cable on J6 |
| Screen turns gray (backlight on, nothing drawn) while the tuner keeps working | The display lost its setup: in a dip of the 12 V supply (both motors at run current on a weak supply), or, with firmware before the SPI drive-strength fix, when the screen was pressed while it was being redrawn. Tap the heading at the top of the main screen, or on any other screen hold the title bar (top strip) for 1 s: the display is set up again and redrawn, and the screen you were on comes back. The tuner also does this by itself after a 12 V dip below 10.5 V, and on wake from the screen timeout. The log shows each dip (`[Supply] 12 V dip to ...`); after a power cut, `l` on Telnet shows the last log lines from before it. Use a supply that delivers at least 2-3 A |
| Screen frozen or gray, touch does nothing, but the web page still answers | The main program got stuck. After 60 s the watchdog restarts the tuner by itself (it homes again) and saves where it was stuck: run `l` on Telnet and send the `[Watchdog] Backtrace` line along with the firmware version when reporting it |
| Dim display | Settings → Display → Brightness → Increase value |
| Touch unresponsive | Settings → Display → Touch Calibration |
| Touch offset | Redo touch calibration, use stylus for accuracy |
| Screen flickers | Check the display cable on J6 |

### Motor Issues

| Problem | Solution |
|---------|----------|
| Tuned positions drift after band changes, or the roller runs past its end | The motor or the mechanics lose steps. Home the motors (touchscreen) after some use and watch the Telnet log: every homing after the first logs how far off the count was at the switch (`Homing: Inductor count was ... steps off at the switch`; also in `s`). A few steps is the switch's repeatability; many means steps were lost. Each homing also logs where the switch closed (fast approach), opened (back-off) and closed again (slow approach): a switch with a long lever that stays pressed for part of a turn is fine (the opened value is then far above the closed one), but the slow-approach value must repeat; values that jump by most of a turn mean the switch closed at the wrong moment (a bouncing lever, contact chatter) - check the switch and its lever. A homing that starts with the switch pressed (e.g. at home) first moves clear, then does the full cycle. STEPS LOST: raise the motor's run current, lower its speed or acceleration, check the coupling to the shaft. Set the inductor's end position (Calibration) about one turn below the last winding: driven onto the end, the roller jumps back a winding and the count is off until the next homing |
| Motors don't move | Check the 12 V supply; after a motor fault ("Motor fault" in the log, `s` shows the reason) re-home the motors |
| Homing fails | Verify the limit switches on J3 (the `s` command shows their state), check wiring |
| Motors move wrong direction | Settings → Homing → MC / ML Homing Dir, then reboot to home again |
| Erratic movement | Check mechanical binding and the motor cables; lower the speed or acceleration |
| Position drift | Home motors periodically, check for missed steps |
| Preset positions differ slightly depending on where the motor came from | Raise Approach in Settings → C Motor / L Motor (see [Motors](#motors)) |

### SWR Reading Issues

| Problem | Solution |
|---------|----------|
| SWR and Power boxes crossed out in red, FINE TUNE grey | The RF Board isn't connected or doesn't answer. Normal without an RF Board; otherwise check the cable on J2 and the board's own supply |
| SWR always 1.0 / reads 0W | Verify the RF Board acknowledges on I2C (address 0x30); check the cable on J2 (external I2C) |
| SWR too high | Check the RF connections and the RF Board calibration |
| RF Board disappears, or a motor fault with 0 V, while you transmit (mostly on 6 m) | RF gets into the electronics through the cable to J2. Keep that cable short, put a clip-on or ring ferrite (type 43 or 31) on it near the controller with 3-5 turns, or use a shielded cable with the shield connected at both ends. A common-mode choke on the antenna coax helps too. To check that the cable is the cause, unplug it from J2 and transmit again (the tuner can't tune by itself meanwhile) |
| False alarms | Increase the alarm threshold; verify the RF Board calibration |

### WiFi Issues

| Problem | Solution |
|---------|----------|
| AP not appearing | Check WiFi not disabled in settings, reboot device |
| Reboots about every 30 s with WiFi disabled | Fixed in current firmware; update. Older builds tried to reconnect WiFi in the background even when disabled |
| Can't connect to AP | Use the password on the touchscreen (it is new every time the access point starts: lower-case letters and digits, no 0/o or 1/l/i), check WiFi band (2.4GHz only) |
| Loses connection | Check router signal, increase retry count in `config.h` |
| OTA not accessible | Verify `staytuned.local` resolves, try IP address directly |

### CAT Issues

The tuner doesn't find the radio, or loses it:

| Check | How |
|-------|-----|
| CAT is on | Settings → **Connections** → **CAT Radio (J10)** is **On** (it is off by default) |
| The cable is straight-through | Pin 2 to 2 and 3 to 3. A null-modem cable swaps them |
| The baud rate matches | Set the same rate in the radio and in **CAT Baud** |
| The radio uses this port for CAT | Some radios can use the RS-232 jack for something else; see the radio's manual |
| The connector is wired correctly | With the tuner on and the cable unplugged, measure against sub-D pin 5: pin 3 (TXD) is about −5 V and pin 7 (RTS) about +5 V. If not, check the wires to J10 |
| The tuner isn't waiting for the radio | After the radio has been off, the tuner may wait before it asks again. Switch **CAT Radio (J10)** off and on to start over |

If the radio transmits as soon as the tuner is switched on, the radio is set to key from RTS: change that in the radio's menu.

### Preset Issues

| Problem | Solution |
|---------|----------|
| Can't save preset | Check flash memory not full (max 50), try deleting old presets |
| Preset doesn't load | Verify motors are homed, check positions are within range |
| Button assignment lost | Re-assign in Preset List, ensure assignment saved |
| Preset loads wrong position | Delete and re-save, verify motors don't skip steps |

---

## Appendix D: Specifications

### System Specifications
- **Processor**: ESP32-S3 (240MHz dual-core)
- **Memory**: 512KB RAM + 8MB PSRAM, 16MB Flash
- **Display**: 3.2" TFT (320×240), ILI9341 driver
- **Touch**: XPT2046 resistive (4-wire)
- **Storage**: Internal flash + optional SD card (FAT32)
- **WiFi**: 802.11 b/g/n (2.4GHz)
- **OTA**: ArduinoOTA (espota protocol), pushed via PlatformIO CLI — no browser upload page

### Motor Specifications
- **Type**: Bipolar stepper motors, NEMA 17 or NEMA 23, up to 3.5 A RMS per phase
- **Drivers**: TMC5160A in motion-controller mode (ramps made by the driver), 256 microsteps
- **Steps**: 1/256 microstep, 51200 per motor turn
- **Max Speed**: 320000 steps/second (6.25 turns/s)
- **Max Acceleration**: 160000 steps/sec²
- **Position Range**: 0 to the end position (configurable)
- **Homing**: MIN limit switches (active LOW), two passes; optional MAX switches as extra safety stops

### SWR Monitor
- **Source**: RF Board, I2C address `0x30`, 100 kHz bus
- **Update Rate**: 20 Hz (every 50 ms)
- **Provides**: Forward/reflected power (0-1000 W), PEP, SWR, frequency (1-54 MHz); calibrated per band on the [Calibration](#calibration) screen

**SWR Range**: 1.0-9.9 (9.9 also stands for anything higher)

### Power Requirements
- **Supply**: 12-18 V DC on J1; an ordinary 13.8 V radio power supply is ideal. The motors are switched off below 10 V

The current the tuner needs depends mostly on your motor settings:

| Setting | Range | Default |
|---------|-------|---------|
| **Run Current**, per motor while moving (RMS). Never above the motor's rated current | 0.20-3.50 A | 0.80 A |
| **Hold Current**, per motor at rest (RMS) | Off, or 0.05 A up to the run current | 0.30 A |
| **12V Current Limit**, whole board: the motors are switched off above it | 1.0-10.0 A | 3.0 A |

The run and hold currents are set per motor under **C Motor** and **L Motor**, the limit under **System** → **12V Limit** (see [Motors](#motors)).

- **Motor current is not supply current**: the run and hold currents flow in the motor windings. The current drawn from the 12 V supply is different, and normally lower than the motor currents added together. It also depends on the motors, their speed and load, and the supply voltage.
- **Measure your own setup**: **12V Limit** shows the voltage and current live, and the highest current. Tap **Reset Max**, move both motors over a long way, then read **Max current**. Do this again after you change a motor current.
- **Choosing a supply**: it should be able to deliver at least the **12V Current Limit** you have set, without the voltage dropping. If you raise the limit, check that the supply and its cable can carry it.

### Environmental
- **Operating Temp**: 0-50°C (limited by display)
- **Storage Temp**: -20-70°C
- **Humidity**: 20-80% RH (non-condensing)

---

## Appendix E: Firmware Information

- **Version**: shown on the About screen, the startup picture and the web About page
- **Build Platform**: PlatformIO
- **Framework**: Arduino (ESP32-S3)
- **Key Libraries**:
  - TFT_eSPI (display driver)
  - TFT_eWidget (button widgets)
  - ESPAsyncWiFiManager (WiFi configuration portal)
  - ESPAsyncWebServer / AsyncTCP by ESP32Async (web UI, REST API, WebSocket)
  - ArduinoJson (preset/settings storage)
  - ArduinoOTA (OTA firmware updates — built into the ESP32 core, not a separate lib_deps entry)

### Configuration Files
- **`platformio.ini`**: Build configuration, display and touch pins
- **`include/board_pins.h`**: Pins and I2C addresses of the board
- **`include/config.h`**: Defaults, limits and debug options

Most values can be changed in Settings; `config.h` only holds their defaults and limits.

---

## Support & Additional Information

### Documentation
- **README.md**: Project overview and status
- **REQUIREMENTS.md**: Detailed feature specifications
- **REQUIREMENTS_COMPLIANCE.md**: What is implemented
- **REST_API.md**: REST API & WebSocket reference with examples
- **AUTO_TUNE_REQUIREMENTS.md**: Auto-tune algorithm strategy and constraints
- **FREQ_MEMORY_REQUIREMENTS.md**: Frequency memory and auto mode
- **QUICK_START.md**: Quick reference for common operations
- **SCREEN_MOCKUPS.md**: UI layout reference

### Development
- **Repository Structure**:
  - `src/` - Main application code
  - `include/` - Header files
  - `web/` - Web pages
  - `tools/` - Scripts for the web pages and pictures

### Known Limitations / Future Enhancements
- No graphical SWR meter, power bars or preset chart
- No history of past tunes
- No sleep mode (the backlight switches off after the screen timeout)

---

**End of User Guide**

*Last updated: December 2026, for firmware 2.0.x*
