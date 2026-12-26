# RF Board — User Documentation

**Firmware:** v2.7  
**Bootloader:** v3.0  
**MCU:** Microchip PIC18F27Q43  
**Supply voltage:** 6–14 V DC on the RF Board v1.0 (3.3 V regulated on the board)  
**Date:** 2026-12-25

---

**Copyright (c) 2026 OZ9KHA**

*This work is licensed under the Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License. To view a copy of this license, visit: http://creativecommons.org/licenses/by-nc-sa/4.0/*

*Free to use, copy, and modify for non-commercial purposes with attribution. Commercial use or sale is not permitted.*

---

## Table of Contents

1. [Overview](#1-overview)
2. [Hardware Interface](#2-hardware-interface)
3. [I²C Interface](#3-i2c-interface)
4. [Reading Frequency](#4-reading-frequency)
5. [Reading Forward and Reflected Power](#5-reading-forward-and-reflected-power)
6. [Reading All Data in One Transaction](#6-reading-all-data-in-one-transaction)
7. [SWR Alarm](#7-swr-alarm)
8. [Measurement Method and Accuracy](#8-measurement-method-and-accuracy)
9. [Startup, Timing and Bootloader](#9-startup-timing-and-bootloader)
10. [Identification Registers](#10-identification-registers)
11. [Example Code (ESP32 / Arduino-style)](#11-example-code-esp32--arduino-style)
12. [Debug UART Output](#12-debug-uart-output)
13. [Calibration](#13-calibration)
14. [Peak Envelope Power (PEP) Detection](#14-peak-envelope-power-pep-detection)
15. [Changes Since v2.2](#15-changes-since-v22)

---

## 1. Overview

The RF Board is a dedicated measurement helper that offloads RF frequency and power measurement from the main system controller (e.g. an ESP32). It runs autonomously: no commands are needed to start measuring, and the host reads results at any time via I²C.

**What the RF Board measures:**

| Measurement | Range | Resolution | Notes |
|---|---|---|---|
| RF frequency | 1.0 – 54 MHz | ~20 Hz | New result every 50 ms |
| Forward / reflected power | 0 – 1000 W | 1 W | Average and peak (PEP) |
| Forward / reflected level | −15 dBm and up | 0.1 dB | Use this below a few watts |
| SWR | 1.0:1 – 9.9:1 | 0.1 | Evaluated from 1 W forward |

**Key characteristics:**
- Every I²C read returns a consistent snapshot; multi-byte values are never torn by a measurement update
- Confidence bit: tells a steady carrier (CW-like) from a modulated signal (SSB)
- RF-present detection from forward power, down to about −10 dBm on the line
- SWR alarm: latching output (RA3, active-low), default threshold 2.0:1, adjustable via I²C
- Alarm reset: hardware button (RA4) or I²C command
- Power, frequency and alarm calibration via I²C, stored in EEPROM
- Firmware update via I²C with two image slots

---

## 2. Hardware Interface

### 2.1 Pin Assignments

PIC18F27Q43, 28-pin package.

| Pin # | Name | Direction | Function | Notes |
|---|---|---|---|---|
| 1 | MCLR/VPP | Input | Master Clear reset / VPP | Active-low. 10 kΩ pull-up to 3.3 V. |
| 2 | RA0 | Input | **RF square-wave input** | Logic-level square wave from the external comparator, 0–3.3 V. Clocks Timer1 directly. |
| 3 | RA1 | Input | **Forward power (analog)** | AD8310 log detector output, ~24 mV/dB (§5.3). |
| 4 | RA2 | Input | **Reflected power (analog)** | AD8310 log detector output, ~24 mV/dB (§5.3). |
| 5 | RA3 | Output | **SWR alarm** | Active-low: HIGH = OK, LOW = alarm latched. |
| 6 | RA4 | Input | **SWR alarm reset button** | Active-low, internal weak pull-up. Switch to GND. |
| 7 | RA5 | Output | **Status LED** | Active-high. 1 kΩ + LED to GND. See §9.2. |
| 8 | VSS | — | Ground | |
| 9–13 | RA7, RA6, RC0–RC2 | Output | Not used | Driven low. Do not connect. |
| 14 | RC3 | Bidirectional | **I²C SCL** | Open-drain. External pull-up (4.7 kΩ typical to 3.3 V). |
| 15 | RC4 | Bidirectional | **I²C SDA** | Open-drain. External pull-up (4.7 kΩ typical to 3.3 V). |
| 16 | RC5 | Output | **Debug UART TX** | Optional, 19200 baud 8N1. Used by both application and bootloader (§12). Idles high. |
| 17–18 | RC6, RC7 | Output | Not used | Driven low. Do not connect. |
| 19 | VSS | — | Ground | |
| 20 | VDD | — | 3.3 V supply | 100 nF ceramic close to the pin. Also the ADC reference. |
| 21–25 | RB0–RB4 | Output | Not used | Driven low. Do not connect. |
| 26 | RB5 | Input | **I²C address select (JP1)** | Open = 0x30, connected to GND = 0x31. |
| 27 | RB6 | Input | **ICSPCLK** | Programming clock. No external load. |
| 28 | RB7 | Input | **ICSPDAT** | Programming data. No external load. |

### 2.2 Electrical Requirements

| Parameter | Min | Typical | Max | Unit |
|---|---|---|---|---|
| Supply voltage (VDD) | — | 3.3 | — | V |
| RF input voltage (RA0) | 0 | — | VDD | V |
| RF input frequency | 1.0 | — | 54 | MHz |
| Analog input voltage (RA1, RA2) | 0 | — | VDD | V |
| I²C pull-up resistance | 2.2 | 4.7 | 10 | kΩ |
| I²C bus capacitance | — | — | 400 | pF |

> **Warning:** Do not apply more than VDD (3.3 V) to any pin.

> **Supply accuracy matters.** VDD is the ADC reference, and the detectors are logarithmic. At 100 W a 1 % supply error shifts the reading by about 0.85 dB, or roughly 20 % in watts. Use a stable, well-regulated 3.3 V supply, and calibrate with the supply you will use.

### 2.3 Typical Wiring

The signals around the PIC, for building your own version. On the RF Board v1.0 the detectors, attenuators, comparator, pull-ups and regulator are already on the board; use the connectors in §2.4. Component values there differ slightly.

```
Comparator output ─── 470 Ω ─── RA0 (Pin 2)

Forward:   line ─ 30 dB coupler ─ 30 dB attenuator ─ AD8310 ─── RA1 (Pin 3)
Reflected: line ─ 30 dB coupler ─ 30 dB attenuator ─ AD8310 ─── RA2 (Pin 4)

Reset button ───── RA4 (Pin 6) to GND          (pull-up is internal)

Status LED ─────── RA5 (Pin 7) ─── 1 kΩ ─── LED ─── GND

SWR alarm ──────── RA3 (Pin 5) ─── host GPIO or relay driver
                                   HIGH = OK, LOW = ALARM

Debug UART (opt.) ─ RC5 (Pin 16) ─── USB-serial adapter RX

Host SCL ─── RC3 (Pin 14) ─── 4.7 kΩ to 3.3 V
Host SDA ─── RC4 (Pin 15) ─── 4.7 kΩ to 3.3 V

3.3 V ─── 100 nF ─── GND   (at VDD pin 20)
```

To light an LED on alarm, connect it from 3.3 V through 1 kΩ to RA3, because the output is active-low.

**ICSP header:**

```
PICkit / ICD connector     PIC18F27Q43 pin
Pin 1: VPP / MCLR      ─── Pin 1  (MCLR/VPP), 10 kΩ to 3.3 V
Pin 2: VDD target      ─── Pin 20 (VDD)
Pin 3: GND             ─── Pin 8 or 19 (VSS)
Pin 4: ICSPDAT (PGD)   ─── Pin 28 (RB7)
Pin 5: ICSPCLK (PGC)   ─── Pin 27 (RB6)
```

> **ICSP design rules:**
> - Do **not** place a capacitor on MCLR; it prevents the programmer from asserting VPP cleanly.
> - Do **not** place pull-ups or loads on RB6 or RB7.
> - Low-voltage programming is enabled (`LVP = ON`), so a PICkit 5 can program the device at 3.3 V.

### 2.4 RF Board v1.0 Connectors

The board measures 90 × 85 mm. Pin 1 is the square pad.

| Connector | Marking | Pins | Use |
|---|---|---|---|
| J1 (BNC) | FWD | — | Forward port of an external 30 dB directional coupler (tandem match). Also feeds the frequency counter |
| J2 (BNC) | REF | — | Reflected port of the same coupler |
| J3 (screw terminal) | + / − | 1 = −, 2 = + | Supply, 6–14 V DC. A series diode protects against reversed polarity |
| J5 | I2C | 1 = not connected, 2 = SDA, 3 = SCL, 4 = GND | Host connection, 3.3 V logic. 4.7 kΩ pull-ups are on the board |
| J7 | SWR Alarm | 1 = 3.3 V, 2 = alarm, 3 = GND | Alarm output, LOW = alarm (§7.1) |
| SW1 | SW1 | 1 = GND, 2 = RA4 | Alarm reset button (§7.3) |
| J4 | Utility Port | 1 = 3.3 V, 2 = RA7, 3 = RA6, 4 = RC0, 5 = RC1, 6 = RC2, 7 = RC5, 8 = GND | Pin 7 is the debug UART (§12). Pins 2–6 are driven low; do not connect them |
| J6 | ICSP | 1 = MCLR, 2 = 3.3 V, 3 = GND, 4 = ICSPDAT, 5 = ICSPCLK, 6 = not connected | PICkit programming |

LED **D2** is the status LED (§9.2). LED **D3** lights while the SWR alarm is latched.

> **Warning:** Never connect the transmitter directly to J1 or J2. The 30 dB attenuators on the board only handle the signal from the coupler.

**JP1** is a solder jumper that selects the I²C address: open = 0x30, closed = 0x31. Two boards can therefore share one bus.

---

## 3. I²C Interface

### 3.1 Bus Parameters

| Parameter | Value |
|---|---|
| I²C address (7-bit) | **0x30** with JP1 open (default), **0x31** with JP1 closed (§2.4). The examples in this guide use 0x30 |
| Recommended speed | Standard-mode (100 kHz) |
| Register pointer | 1 byte, auto-increments on reads and writes |
| Register map | 71 registers (0x00 – 0x46), wraps from 0x46 to 0x00 |
| Clock stretching | Used; the host must support it |

I²C becomes available in the application about 2 seconds after power-on (§9.1).

This section describes the running application. In update mode the bootloader answers at the same address but behaves differently (no auto-increment); see §9.4.

### 3.2 Read and Write Protocol

**Read** (write the register address, then repeated start and read):

```
START
  → [0x30 W] ACK
  → [reg_addr] ACK         ← set register pointer
REPEATED START
  → [0x30 R] ACK
  ← [byte0] ACK
  ...
  ← [byteN] NACK           ← master NACKs the last byte
STOP
```

Always set the register pointer before a read. The RF Board prefetches the next byte, so the pointer position after a read is not something to rely on.

**Write:**

```
START
  → [0x30 W] ACK
  → [reg_addr] ACK
  → [data0] ACK            ← written to reg_addr
  → [data1] ACK            ← written to reg_addr + 1
STOP
```

- Writes to read-only registers are acknowledged but ignored.
- Writes are queued and applied by the main loop, normally within about 3 ms. Wait briefly before reading a value back.
- The queue holds 7 register bytes. Further bytes are dropped if the queue is full, so do not send long write bursts. An EEPROM save takes longer; wait 50 ms after one.

**Snapshot:** the whole register map is refreshed on every main-loop pass (about every 2.7 ms) and frozen for the duration of a read transaction. All bytes in one read therefore belong together. Values read in separate transactions may not.

### 3.3 Register Map

All multi-byte values are big-endian (high byte first).

| Address | Name | Access | Description |
|---|---|---|---|
| 0x00 | STATUS | R | Status flags (§3.4) |
| 0x01–0x04 | FREQ | R | Frequency in Hz, **32-bit unsigned** |
| 0x05 | — | R | Reserved, reads 0 |
| 0x06 | DEVICE_ID | R | `0xA1` |
| 0x07 | FW_VERSION | R | `0x27` = v2.7 |
| 0x08–0x09 | FWD_PWR | R | Forward power, W |
| 0x0A–0x0B | REF_PWR | R | Reflected power, W |
| 0x0C | SWR | R | SWR × 10 (10 = 1.0:1, 99 = 9.9:1 or more, 0 = not measured) |
| 0x0D | COMMAND | W | Command register (§3.5). Reads 0. |
| 0x0E–0x0F | FWD_PEP | R | Forward PEP, W |
| 0x10–0x11 | REF_PEP | R | Reflected PEP, W |
| 0x12 | CAL_BAND_SELECT | R/W | Band for calibration (0 = 160 m … 10 = 6 m) |
| 0x13–0x14 | CAL_FWD | R/W | Forward factor × 1000 for the selected band |
| 0x15–0x16 | CAL_REF | R/W | Reflected factor × 1000 for the selected band |
| 0x17 | CAL_COMMIT | R/W | Write `0xAA` to save the selected band to EEPROM |
| 0x18 | CAL_STATUS | R | `0x00` = idle/pending, `0x02` = saved, `0xFF` = error |
| 0x19 | SWR_THRESHOLD | R/W | Alarm threshold × 10 (15–50, default 20) |
| 0x1A–0x40 | Bootloader | — | Firmware update registers. **Read 0 in the application**; active only in update mode (§9.4). |
| 0x41–0x42 | FWD_DBM | R | Forward level, signed 16-bit, dBm × 10 |
| 0x43–0x44 | REF_DBM | R | Reflected level, signed 16-bit, dBm × 10 |
| 0x45–0x46 | FREQ_CORR | R/W | Frequency correction, signed 16-bit, ppm (§13.1) |

### 3.4 STATUS Register

| Bit | Mask | Name | Meaning when set (1) |
|---|---|---|---|
| 0 | 0x01 | RF_PRESENT | Forward RF detected: set when the averaged forward level rises above −10 dBm (0.1 mW), cleared when it falls below −13 dBm. Derived from power, not frequency, so it can be set while FREQ_VALID is 0 |
| 1 | 0x02 | FREQ_VALID | The frequency registers hold a measurement. Cleared 50 ms after the last RF edge |
| 2 | 0x04 | OUT_OF_RANGE | The measured frequency is outside 1.0–54 MHz |
| 3 | 0x08 | — | Not used by the current firmware, reads 0 |
| 4 | 0x10 | NEW_DATA_READY | A frequency window has just completed. Present for one snapshot only (~2.7 ms), so do not wait for it by polling |
| 5 | 0x20 | MEAS_CONFIDENCE | 1 = steady frequency (CW-like), 0 = not steady (e.g. SSB) |
| 6 | 0x40 | SWR_ALARM | The SWR alarm is latched |
| 7 | — | Reserved | Always 0 |

> **Tip:** Use the frequency only when FREQ_VALID is set and OUT_OF_RANGE is clear.

**Confidence bit.** It is set when two consecutive 50 ms windows agree within 2 %. The first window after RF appears is always low confidence. A typical use is to select a preset automatically when the bit is set, and ask the user when it is not:

```cpp
if (freq_valid && !out_of_range) {
    if (status & STATUS_MEAS_CONFIDENCE) {
        selectPresetForFrequency(frequency_hz);   // steady carrier
    } else {
        askUserBeforeChangingPreset(frequency_hz);
    }
}
```

### 3.5 Commands

Write one of these to COMMAND (0x0D):

| Value | Command |
|---|---|
| `0x01` | Clear the latched SWR alarm |
| `0x02` | Factory reset of all calibration and the SWR threshold (takes effect at the next reset, §13.6) |
| `0x03` | Save the current frequency correction to EEPROM |
| `0x10` | Enter firmware update mode: **the RF Board resets into the bootloader and stops measuring** (§9.4) |

---

## 4. Reading Frequency

Read STATUS and the four frequency bytes (0x00–0x04) in **one** transaction, so that they belong to the same snapshot.

```c
uint32_t freq_hz = ((uint32_t)buf[1] << 24)
                 | ((uint32_t)buf[2] << 16)
                 | ((uint32_t)buf[3] <<  8)
                 |  (uint32_t)buf[4];
```

**Example — 14.225 MHz:** 14 225 000 = `0x00D90E68`

| Register | 0x01 | 0x02 | 0x03 | 0x04 |
|---|---|---|---|---|
| Value | 0x00 | 0xD9 | 0x0E | 0x68 |

> **Upgrading from v2.3 or older:** the frequency used to be a 24-bit value in 0x01–0x03. Old host code reads a frequency 256 times too low from v2.4 firmware.

---

## 5. Reading Forward and Reflected Power

### 5.1 Power in Watts

Registers 0x08–0x0B hold forward and reflected power as unsigned 16-bit values in whole watts, limited to 1000 W:

```c
uint16_t fwd_power_w = ((uint16_t)buf[0x08] << 8) | buf[0x09];
uint16_t ref_power_w = ((uint16_t)buf[0x0A] << 8) | buf[0x0B];
```

Below 0.5 W these read 0. Use the dBm registers for low levels.

### 5.2 Level in dBm

Registers 0x41–0x44 hold the levels on the line as **signed** 16-bit values, dBm × 10:

```c
int16_t fwd_dbm_x10 = (int16_t)(((uint16_t)hi << 8) | lo);   // 500 = +50.0 dBm = 100 W
```

$$P_{W} = 10^{(dBm - 30)/10}$$

A reading of −150 (−15.0 dBm) means no signal: it is the lowest value reported.

### 5.3 Signal Chain

Each channel is: line → 30 dB directional coupler → 30 dB attenuator → AD8310 log detector → ADC. The detector voltage is linear in dB, **not** in watts:

$$P_{dBm} = \frac{V_{out}}{24\ \text{mV/dB}} - 95 + 60$$

Nominal values:

| Line power | Level | Voltage at RA1/RA2 |
|---|---|---|
| 1 kW | +60 dBm | 2.28 V |
| 100 W | +50 dBm | 2.04 V |
| 10 W | +40 dBm | 1.80 V |
| 1 W | +30 dBm | 1.56 V |
| 1 mW | 0 dBm | 0.84 V |

Slope, intercept and attenuation are set per channel in `firmware/config.h` (§13.3).

---

## 6. Reading All Data in One Transaction

Set the pointer to 0x00 and read 18 bytes (0x00–0x11) to get all measurements except the dBm levels. To include the levels in the same snapshot, read all 71 bytes (0x00–0x46), or read the levels in a separate transaction if exact alignment does not matter.

---

## 7. SWR Alarm

### 7.1 Alarm Output (RA3)

| State | RA3 level | Meaning |
|---|---|---|
| No alarm | HIGH (3.3 V) | No alarm has latched since the last reset |
| Alarm latched | LOW (0 V) | SWR reached the threshold; waiting for reset |

The alarm latches when all of these hold:
- forward power is at least **1 W** (+30 dBm)
- SWR is at or above the threshold (**default 2.0:1**, adjustable from 1.5:1 to 5.0:1, §13.5)
- the condition persists for 5 evaluations (about 13 ms), so key-down transients do not trip it

It stays latched after the SWR improves or the RF stops, until it is reset.

### 7.2 SWR Calculation

SWR is computed from the return loss, the difference between the forward and reflected levels:

$$RL = P_{fwd,dBm} - P_{ref,dBm} \qquad \Gamma = 10^{-RL/20} \qquad SWR = \frac{1 + \Gamma}{1 - \Gamma}$$

**Example:** 100 W forward (+50 dBm) and 25 W reflected (+44 dBm) gives RL = 6 dB, Γ = 0.5 and SWR = 3.0:1.

| SWR register (0x0C) | Meaning |
|---|---|
| 0 | Not measured (forward below 1 W) |
| 10 | 1.0:1 |
| 20 | 2.0:1 (default alarm threshold) |
| 30 | 3.0:1 |
| 99 | 9.9:1 or more, or reflected ≥ forward (open/short) |

### 7.3 Resetting the Alarm

**Button:** connect a momentary switch between RA4 (pin 6) and GND. Hold it for about 0.1 s; it is debounced in software.

**I²C:** write `0x01` to COMMAND:

```c
Wire.beginTransmission(0x30);
Wire.write(0x0D);   // COMMAND
Wire.write(0x01);   // reset SWR alarm
Wire.endTransmission();
```

If the high SWR is still there, the alarm latches again.

---

## 8. Measurement Method and Accuracy

### 8.1 Frequency

The RF signal clocks a hardware counter directly, and the firmware samples the count over a 50 ms window:

$$f = \frac{\text{edges counted}}{\text{window time}}$$

- **Resolution:** about 20 Hz (one edge in 50 ms), the same on all bands
- **Update rate:** a new result about every 50 ms
- **Absolute accuracy:** set by the PIC's internal oscillator, typically within 1–2 % before calibration. The error is the same ratio on every band, so one ppm correction fixes all of them (§13.1). Oscillator drift with temperature and supply remains.
- **SSB:** there is no steady carrier, so the reading follows the voice content and gaps. Treat a low-confidence reading as an indication of the band, not an exact frequency.

### 8.2 Power

- **ADC step:** 12 bits over 3.3 V = 0.81 mV, or 0.034 dB (about 0.8 % of the power)
- **Averaging:** 16 samples per channel, forward and reflected interleaved, refreshed about every 2.7 ms
- **Absolute accuracy:** set by the couplers, attenuators, detectors, the 3.3 V supply (§2.2) and your calibration (§13)
- **Modulated signals:** averaging a log detector averages dB, which reads below the true average power of a modulated signal. Use PEP (§14) for SSB.

---

## 9. Startup, Timing and Bootloader

### 9.1 Timing

| Event | Time |
|---|---|
| Power-on to I²C available in the application | About 2 s, plus image validation |
| Frequency update | 50 ms |
| Power, SWR and register refresh | ~2.7 ms |
| Frequency cleared after RF loss | 50 ms |
| PEP hold | ~2 s |
| Update mode exit without commands | 15 s (§9.4) |

The 2-second delay before I²C starts lets an ESP32 finish booting. During that time, retry failed or all-zero reads. Check DEVICE_ID (0x06) = `0xA1` to know the application is running.

The watchdog timer is **not** running in the current firmware. If the firmware should ever hang, reset the RF Board with MCLR or a power cycle.

### 9.2 Status LED (RA5)

| LED | Meaning |
|---|---|
| Solid ON | Application running |
| Off or irregular | Application starting (about 2 s) |
| Slow blink (0.5 s on, 0.5 s off) | Bootloader in update mode |
| Six quick flashes at start | The bootloader rolled back to the other image |

### 9.3 Bootloader and Recovery

| Region | Address |
|---|---|
| Bootloader | 0x0000–0x4FFF |
| Application Image A | 0x5000–0xFFFF |
| Application Image B | 0x10000–0x1AFFF |

- The bootloader checks the CRC-32 of the active image before starting it. If the check fails, it tries the rollback image.
- An image programmed with a PICkit is detected at the next reset and becomes the active image.
- Each start is counted. The count is cleared once the application has run for about 13 seconds. After 3 starts without reaching that point, the bootloader switches to the rollback image. With the watchdog off, a firmware that hangs does not restart by itself; rollback then needs three resets or power cycles.
- If neither the active nor the rollback image is valid, the bootloader stays in update mode.

### 9.4 Firmware Update via I²C

Writing `0x10` to COMMAND resets the RF Board into update mode. The host then erases the inactive image, writes the new one in 32-byte blocks, verifies it and commits it. The running image is not touched until the commit. The complete sequence is in I2C_PROTOCOL.md, and an ESP32 library is in esp32_client.

**The update file holds two builds of the same firmware**, because each slot needs its own. To make it:

1. Build `ImageA.X` and `ImageB.X` in MPLAB X.
2. Run `python firmware/merge_images.py`. It checks both images and writes `firmware/rf_board-<version>.hex`.
3. Update with that file. The library sends the image for the slot that is not in use, and checks afterwards that the new version is running.

> **Earlier versions of the library** always sent Image A. When the update went to slot B, it reported success but the old firmware kept running. If a board has been updated that way, slot B only works together with the old firmware in slot A, and the next update erases slot A. Program the new bootloader with a PICkit before the next update; it ignores the unusable slot B. With an old bootloader, an interruption during that one update can leave the board without working firmware.

**Update mode ends by itself.** If no command arrives for **15 seconds** and Image A or B is valid, the RF Board leaves update mode and restarts. This recovers from an upload that never started or was cut off. Only writes to COMMAND count as activity; reading registers does not. With no valid image it stays in update mode.

> **Bootloaders built before 2026-12-25** can mistake a partly uploaded image for a new one. After an interrupted upload they may return to update mode (slow blink) instead of starting the good image, and the next upload then replaces the good image. Update the bootloader with a PICkit to avoid this. A board already in that state recovers by completing a new upload.

---

## 10. Identification Registers

| Register | Address | Expected value |
|---|---|---|
| DEVICE_ID | 0x06 | `0xA1` |
| FW_VERSION | 0x07 | `0x27` (= v2.7) |

---

## 11. Example Code (ESP32 / Arduino-style)

```cpp
#include <Wire.h>

#define RF_BOARD_ADDR           0x30

// Status bits
#define STATUS_RF_PRESENT       0x01
#define STATUS_FREQ_VALID       0x02
#define STATUS_OUT_OF_RANGE     0x04
#define STATUS_MEAS_CONFIDENCE  0x20   // 1 = steady (CW-like), 0 = not steady
#define STATUS_SWR_ALARM        0x40

// Registers and commands
#define REG_DEVICE_ID           0x06
#define REG_COMMAND             0x0D
#define REG_FWD_DBM             0x41
#define CMD_RESET_SWR_ALARM     0x01

struct RFBoardData {
    uint8_t  status;
    uint32_t frequency_hz;    // 0 if not valid
    uint16_t fwd_power_w;     // 0–1000
    uint16_t ref_power_w;     // 0–1000
    uint8_t  swr_x10;         // SWR*10 (0 = not measured)
    uint16_t fwd_pep_w;       // 0–1000
    uint16_t ref_pep_w;       // 0–1000
};

bool rf_board_read(uint8_t reg, uint8_t *buf, uint8_t len) {
    Wire.beginTransmission(RF_BOARD_ADDR);
    Wire.write(reg);
    if (Wire.endTransmission(false) != 0) return false;   // no ACK
    if (Wire.requestFrom((uint8_t)RF_BOARD_ADDR, len) != len) return false;
    for (uint8_t i = 0; i < len; i++) buf[i] = Wire.read();
    return true;
}

// Read all measurements (0x00-0x11) as one snapshot
bool rf_board_read_all(RFBoardData &data) {
    uint8_t buf[18];
    if (!rf_board_read(0x00, buf, sizeof(buf))) return false;
    if (buf[REG_DEVICE_ID] != 0xA1) return false;         // not running yet

    data.status       = buf[0x00];
    data.frequency_hz = ((uint32_t)buf[0x01] << 24)
                      | ((uint32_t)buf[0x02] << 16)
                      | ((uint32_t)buf[0x03] <<  8)
                      |  (uint32_t)buf[0x04];
    data.fwd_power_w  = ((uint16_t)buf[0x08] << 8) | buf[0x09];
    data.ref_power_w  = ((uint16_t)buf[0x0A] << 8) | buf[0x0B];
    data.swr_x10      = buf[0x0C];
    data.fwd_pep_w    = ((uint16_t)buf[0x0E] << 8) | buf[0x0F];
    data.ref_pep_w    = ((uint16_t)buf[0x10] << 8) | buf[0x11];
    return true;
}

// Forward and reflected level in dBm
bool rf_board_read_dbm(float &fwd_dbm, float &ref_dbm) {
    uint8_t b[4];
    if (!rf_board_read(REG_FWD_DBM, b, sizeof(b))) return false;
    fwd_dbm = (int16_t)(((uint16_t)b[0] << 8) | b[1]) / 10.0f;
    ref_dbm = (int16_t)(((uint16_t)b[2] << 8) | b[3]) / 10.0f;
    return true;
}

void rf_board_reset_alarm() {
    Wire.beginTransmission(RF_BOARD_ADDR);
    Wire.write(REG_COMMAND);
    Wire.write(CMD_RESET_SWR_ALARM);
    Wire.endTransmission();
}

void setup() {
    Serial.begin(115200);
    Wire.begin();          // SDA = GPIO21, SCL = GPIO22 on ESP32
    Wire.setClock(100000); // 100 kHz

    // Wait for the RF Board application to start
    uint8_t id[2] = {0, 0};
    while (!rf_board_read(REG_DEVICE_ID, id, 2) || id[0] != 0xA1) {
        delay(100);
    }
    Serial.printf("RF Board found, firmware 0x%02X\n", id[1]);
}

void loop() {
    RFBoardData d;

    if (!rf_board_read_all(d)) {
        Serial.println("RF Board read failed");
        delay(100);
        return;
    }

    if (!(d.status & STATUS_RF_PRESENT)) {
        Serial.println("No RF");
    } else if (d.status & STATUS_OUT_OF_RANGE) {
        Serial.println("Frequency out of range (1.0-54 MHz)");
    } else if (d.status & STATUS_FREQ_VALID) {
        Serial.printf("%.5f MHz | FWD %u W | REF %u W | PEP %u W | SWR %.1f | %s%s\n",
                      d.frequency_hz / 1e6, d.fwd_power_w, d.ref_power_w,
                      d.fwd_pep_w, d.swr_x10 / 10.0f,
                      (d.status & STATUS_MEAS_CONFIDENCE) ? "steady" : "modulated",
                      (d.status & STATUS_SWR_ALARM) ? " [ALARM]" : "");
    }

    // Call rf_board_reset_alarm() after the operator has acknowledged an alarm

    delay(100);
}
```

---

## 12. Debug UART Output

Builds with `DEBUG_UART_ENABLED` defined print diagnostics on **RC5 (pin 16)**. The bootloader uses the same pin, so one adapter shows both.

### 12.1 Connection and Settings

```
USB-serial adapter          PIC18F27Q43
    RX    ───────────────→  RC5 (pin 16)
    GND   ───────────────→  VSS (pin 8 or 19)
```

Use a 3.3 V adapter, and leave its VCC disconnected. Settings: **19200 baud, 8 data bits, no parity, 1 stop bit, no flow control.**

### 12.2 Output Format

The application prints `= BOOT Image =` at startup, then three lines about every 5 seconds:

```
=I2C= AR:120 AW:121 WR:1 RD:2160 ST:120 NK:120 BCL:0 BTO:0 OVF:0 LW:0x0D=0x01 LR:0x11
Freq: 14250020 ST:0x23 Corr:5025 FwdW:100 RefW:4 SWRx10:15
Pwr: FwdmV:2040 FwdcdBm:50.00 RefmV:1704 RefcdBm:36.00
```

| Field | Description |
|---|---|
| AR / AW | I²C address matches, read / write |
| WR / RD | Bytes written / read |
| ST / NK | STOP conditions / NACKs (a NACK normally ends each read) |
| BCL / BTO | Bus collisions / bus timeouts |
| OVF | Times the write queue overflowed (§3.2) |
| LW / LR | Last register written with its value / last register read |
| Freq, Corr | Frequency in Hz, correction in ppm |
| ST (second line) | Frequency status bits only. RF_PRESENT here comes from the frequency counter, and the SWR alarm bit is not included |
| FwdW, RefW, SWRx10 | As in the registers |
| FwdmV, RefmV | Detector voltages in mV, used for detector calibration (§13.3) |
| FwdcdBm, RefcdBm | Line levels in dBm (despite the name) |

Extra EEPROM messages appear at startup and when settings are saved.

### 12.3 Effect on Measurements

Printing is blocking: each report pauses the main loop for roughly 0.1 s. Frequency counting continues in hardware, but power, SWR and alarm updates wait. Use a build without debug output in normal operation.

### 12.4 Disabling Debug Output

1. Open the project in MPLAB X IDE (`ImageA.X`, `ImageB.X` or `Q43BootLoader.X`)
2. Right-click the project → **Properties**
3. **XC8 Compiler → Preprocessing and Messages**
4. Remove `DEBUG_UART_ENABLED` from the macros
5. **Production → Clean and Build Main Project**

RC5 then stays high.

---

## 13. Calibration

Calibrate in this order:

1. **Frequency** (§13.1): one value for all bands, via I²C
2. **Detectors** (§13.3): once per board, requires a rebuild. Optional if the per-band factors give good enough results at your power levels
3. **Per-band power** (§13.4): corrects the coupler's frequency response, via I²C
4. **SWR alarm threshold** (§13.5): to taste

I²C calibration is stored in EEPROM. It survives power cycles, and firmware updates as long as the EEPROM layout is unchanged.

### 13.1 Frequency Correction

The correction is in ppm, from −30000 to +30000 (±3 %).

1. Transmit a steady carrier at a known frequency. A higher band gives a finer result.
2. Read the frequency and the current correction (0x45–0x46).
3. Calculate the new correction:

$$ppm_{new} = (10^6 + ppm_{old}) \times \frac{f_{true}}{f_{read}} - 10^6$$

4. Write it to 0x45 (high byte) and 0x46 (low byte). It takes effect at once, but only in RAM.
5. Check the reading after 100 ms or more. If it is right, write `0x03` to COMMAND to save it. An unsaved value is lost at reset.

**Example:** 28.000 MHz reads as 27.860 MHz with correction 0 → 28.000 / 27.860 × 10⁶ − 10⁶ = **+5025 ppm**.

```cpp
void setFrequencyCorrection(int16_t ppm, bool save) {
    Wire.beginTransmission(0x30);
    Wire.write(0x45);                              // FREQ_CORR high byte
    Wire.write((uint8_t)((uint16_t)ppm >> 8));
    Wire.write((uint8_t)ppm);                      // low byte applies the value
    Wire.endTransmission();

    if (save) {
        delay(10);
        Wire.beginTransmission(0x30);
        Wire.write(0x0D);                          // COMMAND
        Wire.write(0x03);                          // save correction
        Wire.endTransmission();
        delay(50);                                 // EEPROM write
    }
}
```

A value outside the range is ignored, and the registers keep the old one.

### 13.2 Bands and Boundaries

Power factors are stored for 11 bands. The RF Board uses the band whose centre is nearest, so every frequency has a factor:

| Band | Center (MHz) | Typical Legal Range | Midpoint Boundaries (approx) |
|------|--------------|---------------------|-----------------------------|
| 160m | 1.900 | 1.8–2.0 MHz | 0 Hz – 2.825 MHz |
| 80m | 3.750 | 3.5–4.0 MHz | 2.825 – 4.558 MHz |
| 60m | 5.367 | 5.33–5.40 MHz | 4.558 – 6.258 MHz |
| 40m | 7.150 | 7.0–7.3 MHz | 6.258 – 8.637 MHz |
| 30m | 10.125 | 10.1–10.15 MHz | 8.637 – 12.150 MHz |
| 20m | 14.175 | 14.0–14.35 MHz | 12.150 – 16.146 MHz |
| 17m | 18.118 | 18.068–18.168 MHz | 16.146 – 19.671 MHz |
| 15m | 21.225 | 21.0–21.45 MHz | 19.671 – 23.082 MHz |
| 12m | 24.940 | 24.89–24.99 MHz | 23.082 – 26.895 MHz |
| 10m | 28.850 | 28.0–29.7 MHz | 26.895 – 38.395 MHz |
| 6m | 52.000 | 50.0–54.0 MHz | 38.395 MHz – ∞ |

No band factor is applied while the frequency is not valid.

### 13.3 Detector Calibration (once per board)

The slope and intercept of the AD8310 vary from part to part. The defaults in `firmware/config.h` are typical values (24 mV/dB, −95 dBm). To trim them, with a build that has debug output enabled:

1. Set the band factors to 1000 for the band you use.
2. Transmit two known levels into a dummy load, for example 5 W (36.99 dBm) and 100 W (50.00 dBm). Note `FwdmV` for each as V1 and V2.
3. Calculate:

$$\text{SLOPE\_UV\_PER\_DB} = \frac{(V_2 - V_1) \times 1000}{dBm_2 - dBm_1}$$

$$\text{INTERCEPT\_CDBM} = dBm_1 \times 100 - \text{ATTEN\_CDB} - \frac{V_1 \times 100000}{\text{SLOPE\_UV\_PER\_DB}}$$

4. Enter the results in `FWD_SLOPE_UV_PER_DB` and `FWD_INTERCEPT_CDBM`.
5. Repeat for the reflected channel (`REF_*`): swap the coupler ports, or use an open or shorted load so that reflected equals forward. Only do this if your transmitter tolerates it, and at low power.
6. Rebuild both images, and program them or update with the merged file (§9.4).

### 13.4 Per-Band Power Calibration

You need a calibrated reference wattmeter, a transmitter and a dummy load. For each band you use:

1. Transmit a steady carrier and note the reference power.
2. Read the forward power from the RF Board. Use at least 50 W, or the dBm registers, because the watt registers are whole numbers.
3. Calculate the factor, taking the current factor into account:

$$\text{new factor} = \text{current factor} \times \frac{\text{reference power}}{\text{measured power}}$$

4. Write the factor. It takes effect at once in RAM, so you can watch the reading change.
5. Commit it to save it in EEPROM.

**Example:** 100 W reads as 92 W with factor 1000 → 1000 × 100 / 92 = **1087**.

For the reflected channel, use a known mismatch and do the same with the reflected factor.

> Editing the band table in the firmware source (`band_cal_table` in `power_measure.c`) has no lasting effect: the factors in EEPROM replace it at startup.

#### Register Sequence

1. Write the band (0–10) to `0x12`: 0 = 160m, 1 = 80m, 2 = 60m, 3 = 40m, 4 = 30m, 5 = 20m, 6 = 17m, 7 = 15m, 8 = 12m, 9 = 10m, 10 = 6m.
2. Write the forward factor to `0x13`–`0x14` and the reflected factor to `0x15`–`0x16`, high byte first. Writing a **low byte** applies the values (live preview).
3. Write `0xAA` to `0x17` to save. Without this, the preview is lost at reset.
4. Read `0x18`: `0x02` = saved, `0x00` = not saved yet, `0xFF` = rejected.

Factors must be between 100 and 10000 (0.1× to 10×). Others are rejected.

#### Example ESP32/Arduino Code

**Complete calibration function:**

```cpp
bool calibrateBand(uint8_t band_id, uint16_t fwd_cal, uint16_t ref_cal) {
    const uint8_t I2C_ADDR = 0x30;
    
    // Validate parameters locally before sending to PIC
    if (band_id > 10 || fwd_cal < 100 || fwd_cal > 10000 || 
        ref_cal < 100 || ref_cal > 10000) {
        Serial.println("ERROR: Invalid calibration parameters");
        return false;
    }
    
    // Step 1: Select band
    Wire.beginTransmission(I2C_ADDR);
    Wire.write(0x12);  // CAL_BAND_SELECT
    Wire.write(band_id);
    if (Wire.endTransmission() != 0) {
        Serial.println("ERROR: I2C write failed");
        return false;
    }
    
    // Step 2: Write new calibration factors
    Wire.beginTransmission(I2C_ADDR);
    Wire.write(0x13);  // CAL_FWD_MSB
    Wire.write((uint8_t)(fwd_cal >> 8));    // Forward MSB
    Wire.write((uint8_t)(fwd_cal & 0xFF));  // Forward LSB
    Wire.write((uint8_t)(ref_cal >> 8));    // Reflected MSB
    Wire.write((uint8_t)(ref_cal & 0xFF));  // Reflected LSB
    if (Wire.endTransmission() != 0) {
        Serial.println("ERROR: Failed to write cal factors");
        return false;
    }
    
    // Step 3: Commit to EEPROM
    Wire.beginTransmission(I2C_ADDR);
    Wire.write(0x17);  // CAL_COMMIT
    Wire.write(0xAA);  // Commit magic value
    Wire.endTransmission();
    
    delay(50);  // Wait for EEPROM write to complete (~20 ms typical)
    
    // Step 4: Verify commit status
    Wire.beginTransmission(I2C_ADDR);
    Wire.write(0x18);  // CAL_STATUS
    Wire.endTransmission(false);
    Wire.requestFrom(I2C_ADDR, 1);
    
    if (Wire.available()) {
        uint8_t status = Wire.read();
        if (status == 0x02) {
            Serial.printf("✓ Calibration saved: Band %d, FWD=%u, REF=%u\n", 
                         band_id, fwd_cal, ref_cal);
            return true;
        } else if (status == 0xFF) {
            Serial.println("ERROR: PIC rejected calibration (out of range)");
            return false;
        }
    }
    
    Serial.println("ERROR: Could not verify commit status");
    return false;
}

// Usage example: Calibrate 20m band (band_id=5) with 1087 forward, 1000 reflected
void setup() {
    Wire.begin();
    Serial.begin(115200);
    
    // 20m reads 92 W when transmitting 100 W, current factor 1000
    uint16_t correction = (100 * 1000) / 92;  // = 1087
    if (calibrateBand(5, correction, 1000)) {
        Serial.println("20m calibration complete!");
    }
}
```

**Read current calibration factors:**

```cpp
bool readBandCalibration(uint8_t band_id, uint16_t *fwd_cal, uint16_t *ref_cal) {
    const uint8_t I2C_ADDR = 0x30;
    
    if (band_id > 10) return false;
    
    // Select band
    Wire.beginTransmission(I2C_ADDR);
    Wire.write(0x12);  // CAL_BAND_SELECT
    Wire.write(band_id);
    Wire.endTransmission();
    
    delay(1);  // Brief delay for PIC to update shadow buffer
    
    // Read cal factors
    Wire.beginTransmission(I2C_ADDR);
    Wire.write(0x13);  // CAL_FWD_MSB
    Wire.endTransmission(false);
    Wire.requestFrom(I2C_ADDR, 4);
    
    if (Wire.available() >= 4) {
        *fwd_cal = ((uint16_t)Wire.read() << 8) | Wire.read();
        *ref_cal = ((uint16_t)Wire.read() << 8) | Wire.read();
        return true;
    }
    
    return false;
}

// Display all band calibrations
void dumpCalibration() {
    const char* bands[] = {"160m", "80m", "60m", "40m", "30m", "20m", 
                           "17m", "15m", "12m", "10m", "6m"};
    
    Serial.println("Band Calibration Dump:");
    for (uint8_t i = 0; i < 11; i++) {
        uint16_t fwd, ref;
        if (readBandCalibration(i, &fwd, &ref)) {
            Serial.printf("%4s: FWD=%u (%.1f%%), REF=%u (%.1f%%)\n", 
                         bands[i], fwd, (fwd - 1000) / 10.0, 
                         ref, (ref - 1000) / 10.0);
        }
    }
}
```

### 13.5 SWR Alarm Threshold

The SWR alarm threshold determines when the alarm output (RA3) triggers. Default is 2.0:1, but different scenarios may benefit from adjustment:

- **Tight tolerance (1.5:1 – 2.0:1):** Catch minor detuning on well-matched antennas; alert on subtle changes
- **Standard tolerance (2.0:1 – 2.5:1):** Balance between protection and false alarms; suitable for most installations
- **Loose tolerance (2.5:1 – 5.0:1):** Accommodate compromised antennas or transceivers with higher SWR tolerance

**Important:** The measured SWR is **before** the antenna tuner. This threshold detects when the user forgets to tune after a band change, NOT tuner component arcing. Even with low measured SWR (e.g., 1.3:1), the tuner may be transforming a high antenna mismatch and experiencing voltage stress.

#### Configuration Workflow

1. **Read current threshold:** Read register `0x19` (SWR_THRESHOLD)
   - Returns threshold × 10 (e.g., 20 = 2.0:1)

2. **Write new threshold:** Write new value to register `0x19`
   - Range: 15–50 (1.5:1 to 5.0:1)
   - Values outside range are silently ignored
   - New threshold takes effect immediately
   - It is saved to EEPROM automatically (no commit needed)

3. **Verify:** Read register `0x19` again to confirm new value

#### Example ESP32/Arduino Code

```cpp
#define I2C_ADDR 0x30

/**
 * Set SWR alarm threshold
 * @param threshold_x10  SWR × 10 (e.g., 20 = 2.0:1, 35 = 3.5:1)
 * @return true if successful, false on error
 */
bool setSwrThreshold(uint8_t threshold_x10) {
    // Validate range locally (optional, firmware also validates)
    if (threshold_x10 < 15 || threshold_x10 > 50) {
        Serial.printf("ERROR: Threshold %u out of range (15-50)\n", threshold_x10);
        return false;
    }
    
    // Write new threshold
    Wire.beginTransmission(I2C_ADDR);
    Wire.write(0x19);  // SWR_THRESHOLD register
    Wire.write(threshold_x10);
    if (Wire.endTransmission() != 0) {
        Serial.println("ERROR: Failed to write SWR threshold");
        return false;
    }
    
    delay(10);  // Wait for EEPROM write (~5 ms typical)
    
    // Verify
    Wire.beginTransmission(I2C_ADDR);
    Wire.write(0x19);
    Wire.endTransmission(false);
    Wire.requestFrom(I2C_ADDR, 1);
    
    if (Wire.available()) {
        uint8_t readback = Wire.read();
        if (readback == threshold_x10) {
            Serial.printf("✓ SWR threshold set to %.1f:1\n", threshold_x10 / 10.0);
            return true;
        } else {
            Serial.printf("ERROR: Readback mismatch (wrote %u, read %u)\n", 
                         threshold_x10, readback);
            return false;
        }
    }
    
    Serial.println("ERROR: Could not read back threshold");
    return false;
}

/**
 * Read current SWR alarm threshold
 * @return Threshold × 10 (e.g., 20 = 2.0:1), or 0 on error
 */
uint8_t getSwrThreshold() {
    Wire.beginTransmission(I2C_ADDR);
    Wire.write(0x19);  // SWR_THRESHOLD register
    Wire.endTransmission(false);
    Wire.requestFrom(I2C_ADDR, 1);
    
    if (Wire.available()) {
        return Wire.read();
    }
    return 0;  // Error
}

// Usage examples
void setup() {
    Wire.begin();
    Serial.begin(115200);
    
    // Read current threshold
    uint8_t current = getSwrThreshold();
    Serial.printf("Current SWR threshold: %.1f:1\n", current / 10.0);
    
    // Example: Set to 2.5:1 for higher tolerance
    setSwrThreshold(25);
    
    // Example: Set to 1.5:1 for tight tolerance on beam antenna
    // setSwrThreshold(15);
}
```

#### Typical Settings

| Use Case | Threshold | Rationale |
|----------|-----------|-----------|
| **Beam antenna (1.2:1 typical)** | 1.5:1 – 2.0:1 | Tight tolerance catches detuning early |
| **Dipole/vertical (1.5:1 typical)** | 2.0:1 – 2.5:1 | Standard protection without false alarms |
| **Compromised antenna (2.5:1 acceptable)** | 3.0:1 – 3.5:1 | Allow known mismatch, catch major problems |
| **QRP operation (<10W)** | 3.5:1 – 5.0:1 | Higher tolerance for experimental setups |
| **High power (>100W)** | 1.5:1 – 2.0:1 | Conservative limit to protect transceiver finals |

### 13.6 Factory Reset

Write `0x02` to COMMAND (0x0D), wait 50 ms, then **reset or power-cycle the RF Board**. At the next start these return to their defaults:

- all band factors (1000)
- the frequency correction (0 ppm)
- the SWR alarm threshold (2.0:1)

Until that restart the RF Board keeps using the old values. Do not save new settings between the command and the restart, because they would be erased.

---

## 14. Peak Envelope Power (PEP) Detection

### 14.1 What is PEP?

**Peak Envelope Power (PEP)** is the maximum instantaneous power observed during transmission. It's the standard measurement for SSB (single sideband) voice transmissions, where average power is much lower than peak power.

| Mode | Average Power | PEP | Difference |
|------|--------------|-----|------------|
| SSB voice | 20 W | 100 W | 7 dB (5× ratio) |
| CW (continuous carrier) | 100 W | 100 W | 0 dB (equal) |
| FT8 / WSPR / PSK31 | 100 W | ~100 W | <1 dB (nearly equal) |

### 14.2 How the Firmware Tracks PEP

1. **Sampling:** each main-loop pass (about 2.7 ms) takes 16 samples per channel. PEP uses the **largest single sample**, not the average.
2. **Peak detection:** a sample above the stored PEP replaces it and restarts the hold time.
3. **Hold:** the value is held for about 2 seconds after the last new peak. Forward and reflected share one hold timer.
4. **Release:** after the hold time, PEP follows the current peak samples until a new peak starts the hold again.

Because PEP is a maximum, it reads slightly above the average even on a steady carrier.

### 14.3 PEP Register Map

| Address | Name | Description |
|---------|------|-------------|
| 0x0E | FWD_PEP_MSB | Forward PEP high byte (W) |
| 0x0F | FWD_PEP_LSB | Forward PEP low byte (W) |
| 0x10 | REF_PEP_MSB | Reflected PEP high byte (W) |
| 0x11 | REF_PEP_LSB | Reflected PEP low byte (W) |

PEP values are 16-bit unsigned integers (0–1000 W), same format as average power registers.

### 14.4 Example Usage

**Display both average and PEP for SSB operation:**

```cpp
RFBoardData data;
if (rf_board_read_all(data)) {
    Serial.printf("Avg: %d W  |  PEP: %d W\n", 
                  data.fwd_power_w, data.fwd_pep_w);
}
```

**Typical output during SSB voice transmission:**
```
Avg: 25 W  |  PEP: 100 W
Avg: 18 W  |  PEP: 100 W   ← PEP held during speech pauses
Avg: 30 W  |  PEP: 105 W   ← new peak detected
Avg: 0 W   |  PEP: 0 W     ← 2 seconds after transmission stopped
```

**Typical output during CW transmission:**
```
Avg: 100 W  |  PEP: 101 W  ← PEP close to average for a constant carrier
```

### 14.5 Mode-Agnostic Operation

The PEP algorithm requires **no knowledge of modulation type**. It works correctly for:

- **SSB/AM:** Tracks speech envelope peaks
- **CW:** PEP ≈ carrier power
- **Digital modes (FT8, FT4, WSPR, PSK31):** PEP ≈ average power
- **FM:** PEP ≈ average power (constant amplitude)

The host software can display both average and PEP values simultaneously, allowing the operator to interpret the readings based on their operating mode.

### 14.6 Calibration Note

PEP values receive the same **frequency-dependent calibration** (§13.4) as average power values. Both forward and reflected PEP are corrected for directional coupler frequency response.

---

## 15. Changes Since v2.2

| Version | Change |
|---|---|
| v2.7 | Updates over I²C work in both image slots, with one file that holds both images (§9.4). I²C address selected with JP1 (§2.4). No debug output in released firmware (§12). |
| v2.4 | **Frequency register is 32-bit in 0x01–0x04; the raw period registers are gone.** Frequency correction in ppm (0x45–0x46, command `0x03`). Live preview of band factors. |
| v2.3 | Power from AD8310 log detectors, dBm registers (0x41–0x44). SWR evaluated from 1 W, with persistence before the alarm latches. |
| — | PIC18F27Q43 instead of PIC18F27Q10. Frequency measured by a hardware counter over 50 ms, range up to 54 MHz. Debug output moved to RC5. |
| — | RF_PRESENT derived from forward power (on at −10 dBm, off at −13 dBm). |
| — | Bootloader leaves update mode after 15 s without a command. |

---

*End of User Documentation — RF Board v2.7*
