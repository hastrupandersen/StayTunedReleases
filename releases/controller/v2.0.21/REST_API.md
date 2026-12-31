# StayTuned REST API Documentation

## Overview

The StayTuned antenna tuner provides a RESTful HTTP API for programmatic control and monitoring. All `/api/...` endpoints return JSON. No CORS headers are sent: a page served from another origin can't call the API from a browser (scripts, curl and the tuner's own pages can).

**Base URL**: `http://staytuned.local` or `http://[device-ip-address]`

> **Response time with `staytuned.local`**: the name is resolved through mDNS. On Windows that lookup can take about 5 s, and API clients such as Bruno, Postman or scripts repeat it for every request, so each call seems slow (the tuner itself answers in about 0.1 s). Use the device's IP address instead: it is shown on the TFT About screen (⚙ → About, `IP:`) and in the serial/telnet log at boot. The IP can change between boots unless the router reserves it for the tuner.

**Protocol**: HTTP (no HTTPS/TLS)

**Authentication**: optional web password. Off until set on the web Settings page or with [`POST /api/password`](#set-or-remove-the-web-password); then every request needs it (pages, API, WebSocket): browsers log in on `/login` (cookie), scripts send it as HTTP Basic auth. See [Authentication](#authentication).

**Content-Type**: `application/json` for all requests and responses. Every `POST` must send the header `Content-Type: application/json`, also a `POST` without a body (`/api/home`, `/api/motor/stop`, ...); otherwise the tuner answers `415`. A `POST` whose `Origin` header names another host is refused with `403`. See [Security Considerations](#security-considerations).

---

## Authentication

With a web password set, every request needs it, except the login page `/login`, `POST /api/login` and the pictures `/img/...`. Two ways to send it:

- **Login cookie** (browsers): the login page posts the password to `POST /api/login` and gets the cookie `st_session` (HttpOnly, SameSite=Strict, 30 days). The browser then sends it with every page, request and the WebSocket. It survives a tuner reboot. `POST /api/logout` (the **Log out** button) ends it.
- **HTTP Basic auth** (scripts), any user name:
  - curl: `curl -u staytuned:PASSWORD http://staytuned.local/api/status`
  - Python: `requests.get(url, auth=('staytuned', 'PASSWORD'))`
  - Bruno: put the password in `bruno/.env` (`TUNER_PASSWORD=...`); the collection sends it on every request.

Without either:
- a page load (`Accept` contains `text/html`) is redirected to `/login?next=<page>`
- any other request gets `401 {"error":"Login required"}`; the pages then go to the login page themselves

The tuner never sends a `WWW-Authenticate` challenge (it would make browsers show their own password box, whose password Log out can't end), so a client must send Basic auth without being asked. curl `-u`, Python `requests` and Bruno do that. Basic auth from a browser (a `User-Agent` starting with `Mozilla/`) is ignored: browsers use the login page.

After 5 wrong passwords within a minute (login page or Basic auth), every login is refused with `429` for 30 s, also with the right password.

A new password logs every browser out; a logged-out cookie stays refused until the next tuner restart (after that, the browser has deleted it anyway).

The password and the cookie go over the network unencrypted (HTTP). They keep out other people and devices on your network, not someone who can read its traffic. The tuner stores only a salted SHA-256 hash of the password and a random key for the cookies. A factory reset removes both, and so does Settings > System > **Web Password** on the touchscreen (for a forgotten password).

### Log In, Log Out, Session

| Endpoint | Body | Answer |
|----------|------|--------|
| `POST /api/login` | `{"password": "..."}` | `200 {"message":"Logged in"}` with `Set-Cookie: st_session=...`; `401` wrong password; `429` locked; with no password set `200` without a cookie |
| `POST /api/logout` | none | `200`, `Set-Cookie` that deletes the cookie; the cookie is refused from then on. Open WebSockets are closed (the other browsers reconnect with their own login) |
| `GET /api/session` | | `{"password": true, "session": true}`: whether a password is set and whether this request came with a login cookie (the pages show **Log out** then) |

`GET /api/settings` shows whether one is set: `"network": {"hostname": "...", "passwordSet": true}`.

### Set or Remove the Web Password

**Endpoint**: `POST /api/password`

**Request Body**:
```json
{"password": "new password"}
```
`""` removes the password. A password is 6-63 printable ASCII characters (letters, digits, space, symbols). With a password set, the request itself needs the current one.

**Response** (`202 Accepted`): `{"message": "Password set: the pages and the API now ask for it (any user name)"}` or `{"message": "Password removed"}`. The tuner saves it a moment later; from then on requests need the new password.

**Status Codes**:
- `202 Accepted`: accepted
- `400 Bad Request`: invalid JSON, no `password`, or a password that is too short, too long or not ASCII
- `401 Unauthorized`: a password is set and the request doesn't carry it
- `409 Conflict`: the previous change has not been applied yet
- `503 Service Unavailable`: display UI not available

```bash
curl -X POST -H "Content-Type: application/json" -d '{"password":"my-secret-1"}' http://staytuned.local/api/password
curl -u staytuned:my-secret-1 -X POST -H "Content-Type: application/json" -d '{"password":""}' http://staytuned.local/api/password
```

---

## Table of Contents

0. [Authentication](#authentication)
1. [Status Endpoints](#status-endpoints)
2. [Preset Endpoints](#preset-endpoints)
3. [Motor Control Endpoints](#motor-control-endpoints)
4. [Auto-Tune Endpoints](#auto-tune-endpoints) (including the [SWR curve](#get-swr-curve))
5. [System Information](#system-information)
6. [Settings Endpoints](#settings-endpoints)
7. [WebSocket API](#websocket-api)
8. [Error Responses](#error-responses)
9. [Usage Examples](#usage-examples)

---

## Status Endpoints

### Get System Status

Retrieves current real-time status of the antenna tuner including SWR, power, and motor positions.

**Endpoint**: `GET /api/status`

**Request**: None

**Response**:
```json
{
  "swr": 1.5,
  "fwd": 50.0,
  "ref": 2.5,
  "pep": 120.0,
  "mc": 12345,
  "ml": 23456,
  "moving": false,
  "activePreset": 0,
  "rfBoard": true,
  "tuneMode": "auto",
  "autoMode": {
    "active": true,
    "state": "idle",
    "message": "Memory 14.205 MHz",
    "windowLoKHz": 14202,
    "windowHiKHz": 14208
  },
  "freqMHz": 14.205,
  "homed": true,
  "fault": "",
  "tx": true,
  "alarm": false,
  "alarmSilenced": false
}
```

**Response Fields**:
- `swr` (float): Standing Wave Ratio (1.0 to 10.0+)
- `fwd` (float): Forward power in watts
- `ref` (float): Reflected power in watts
- `pep` (float): Forward peak envelope power (PEP) in watts
- `mc` (integer): Capacitor motor position in steps
- `ml` (integer): Inductor motor position in steps
- `moving` (boolean): `true` if motors are currently moving
- `activePreset` (integer): Index of active preset (-1 if none)
- `tuneMode` (string): `"fine"` or `"auto"` (see [Set Tune Mode](#set-tune-mode))
- `autoMode` (object): auto mode state
  - `active` (boolean): auto mode on and following (the tuner shows its main screen, no tune running)
  - `state` (string): `idle`, `wait_release` (above Tune Max Power, moves when the key is released) or `moving`
  - `message` (string): last auto mode message, e.g. `Memory 14.205 MHz`, `Preset 20m SSB`, `No memory/preset for 14.300 MHz`, `HIGH power - release key`
  - `windowLoKHz` / `windowHiKHz` (integer): frequency range the tuner is set for, 0 / 0 when there is none
- `rfBoard` (boolean): RF Board present
- `freqMHz` (float): the radio's frequency over CAT while a radio is connected (also in receive), else the frequency measured by the RF Board; 0 when there is none (no CAT and no RF). During a CAT-keyed tune it is the tune's frequency
- `homed` (boolean): both motors homed (auto-tune needs this; a motor fault clears it)
- `fault` (string): latched motor safety switch-off, e.g. `"Supply: 12 V input overcurrent"`; `""` = none. While set the motor drivers are off and every move is refused; homing (`POST /api/home`) clears it
- `tx` (boolean): RF detected, the same as the "TX" shown on the touchscreen
- `alarm` (boolean): SWR alarm active (SWR above the alarm threshold, Preset mode; always `false` while a tune runs)
- `alarmSilenced` (boolean): the active alarm has been silenced (touch or [Silence SWR Alarm](#silence-swr-alarm))

**Status Codes**:
- `200 OK`: Success
- `503 Service Unavailable`: Motor control or SWR monitor not initialized

**Example**:
```bash
curl http://staytuned.local/api/status
```

Positions (`mc`, `ml`) are in steps of 1/256 microstep (51200 per motor turn), from 0 to the travel limits `mcEnd` / `mlEnd` in `GET /api/about`.

**Update Rate**: Values updated in real-time. Poll at 100ms intervals for smooth monitoring or use WebSocket API for push updates.

---

## Preset Endpoints

### List All Presets

Retrieves all saved tuning presets with names and motor positions.

**Endpoint**: `GET /api/presets`

**Request**: None

**Response**:
```json
{
  "presets": [
    {
      "id": 0,
      "name": "20m Band",
      "mc": 12345,
      "ml": 23456,
      "freqMin": 14000,
      "freqMax": 14350,
      "swr": 1.2,
      "buttons": [5],
      "physicalButtons": []
    },
    {
      "id": 1,
      "name": "40m Band",
      "mc": 15678,
      "ml": 28901,
      "freqMin": 0,
      "freqMax": 0,
      "swr": 0,
      "buttons": [3, 4],
      "physicalButtons": [2]
    }
  ],
  "physicalButtons": true
}
```

**Response Fields**:
- `presets` (array): List of all saved presets
  - `id` (integer): Preset index (0-49)
  - `name` (string): Preset name (max 20 characters)
  - `mc` (integer): Capacitor motor position
  - `ml` (integer): Inductor motor position
  - `freqMin` / `freqMax` (integer): frequency range in kHz, 0 = not set
  - `swr` (float): last SWR measured on the preset, 0 = unknown
  - `buttons` (array): main screen buttons (1-12) that recall the preset
  - `physicalButtons` (array): physical buttons (1-14) that recall the preset
- `physicalButtons` (boolean): the physical button board (MCP23017) is connected

**Status Codes**:
- `200 OK`: Success
- `503 Service Unavailable`: Preset manager not initialized

**Example**:
```bash
curl http://staytuned.local/api/presets
```

---

### Load Preset

Moves motors to a saved preset position.

**Endpoint**: `POST /api/preset/load`

**Request Body**:
```json
{
  "id": 0
}
```

**Request Fields**:
- `id` (integer, required): Preset index to load (0-49)

**Response** (Success):
```json
{
  "message": "Loading preset: 20m Band"
}
```

**Status Codes**:
- `200 OK`: Preset accepted; the tuner's main loop starts the move a moment later
- `400 Bad Request`: Invalid JSON or missing `id` field
- `403 Forbidden`: Cannot load preset while transmitting (forward power ≥1 W)
- `404 Not Found`: Preset ID does not exist
- `409 Conflict`: Auto-tune running, or the motors are still moving to the previous preset
- `503 Service Unavailable`: Motor control or preset manager not available

**Example**:
```bash
curl -X POST http://staytuned.local/api/preset/load \
  -H "Content-Type: application/json" \
  -d '{"id": 0}'
```

**Behavior**:
- Motors begin moving to preset positions immediately
- Both motors move simultaneously
- Active preset indicator updated on display and web clients
- TX lockout active: Request blocked if forward power ≥1 W

**Motor Movement**:
- Check `/api/status` field `moving` to detect when motors arrive
- Movement time depends on distance and the motor speed settings

---

### Save Preset

Saves current motor positions as a new preset or overwrites existing preset.

**Endpoint**: `POST /api/preset/save`

**Request Body**:
```json
{
  "name": "New Preset",
  "freqMin": 7000,
  "freqMax": 7100
}
```

**Request Fields**:
- `name` (string, required): Preset name, 1-20 characters: letters, digits, space, `-` and `_` (leading/trailing spaces are removed)
- `freqMin` / `freqMax` (integer): frequency range in kHz, 0 or left out = not set; `freqMin` may not be above `freqMax`
- `swr` (number, optional): SWR to store when no RF is present, e.g. `startSwr` of an [SWR curve](#get-swr-curve)

**Response** (`202 Accepted`):
```json
{
  "message": "Preset saved: New Preset"
}
```
(`"Preset overwritten: ..."` when a preset with that name existed.)

**Status Codes**:
- `202 Accepted`: checked and accepted; the tuner saves it a moment later (writes flash and redraws the touchscreen)
- `400 Bad Request`: Invalid JSON, missing or invalid name, or `freqMin` above `freqMax`
- `409 Conflict`: all 50 presets used, motors moving, auto-tune running, a preset being edited on the touchscreen, or the previous change not applied yet
- `503 Service Unavailable`: Motor control, preset manager or display not available

**Example**:
```bash
curl -X POST http://staytuned.local/api/preset/save \
  -H "Content-Type: application/json" \
  -d '{"name": "40m CW"}'
```

**Behavior**:
- Stores the current motor positions and, with RF present, the current SWR (else `swr` from the request, 0 = unknown)
- A preset with exactly the same name (case-sensitive) is overwritten; otherwise the new preset is added at the end of the list (`id` = count before)
- Maximum 50 presets
- Saved in flash (persists across reboots); re-read `GET /api/presets` a moment later to see it

---

### Update Preset

Changes a preset: name, frequency range, C/L positions and the buttons that recall it. The same changes as the touchscreen preset editor and its Assign dialog.

**Endpoint**: `POST /api/preset/update`

**Request Body** (only `id` is required; keys left out keep their value):
```json
{
  "id": 1,
  "name": "40m SSB",
  "freqMin": 7050,
  "freqMax": 7200,
  "updatePositions": true,
  "buttons": [3],
  "physicalButtons": [2]
}
```

**Request Fields**:
- `id` (integer, required): preset index from `GET /api/presets`
- `name` (string): 1-20 characters (letters, digits, space, `-` and `_`), not used by another preset
- `freqMin` / `freqMax` (integer): kHz, 0 = not set; `freqMin` may not be above `freqMax`
- `updatePositions` (boolean): `true` stores the current motor positions (and the current SWR when RF is present) in the preset
- `buttons` (array): the complete list of main screen buttons (1-12) for this preset. A listed button moves from any other preset; a button not listed is freed if it was on this preset
- `physicalButtons` (array): the same for the physical buttons (1-14); only with the button board connected

**Response** (`202 Accepted`):
```json
{
  "message": "Preset updated"
}
```

**Status Codes**:
- `202 Accepted`: checked and accepted; the tuner applies it a moment later (writes flash and redraws the touchscreen)
- `400 Bad Request`: invalid JSON, missing `id`, invalid or duplicate name, `freqMin` above `freqMax`, a button number out of range, or `physicalButtons` without the button board
- `404 Not Found`: no preset with that `id`
- `409 Conflict`: motors moving, auto-tune running, a preset being edited on the touchscreen, or the previous change not applied yet
- `503 Service Unavailable`: preset manager or display not available

**Example**:
```bash
curl -X POST http://staytuned.local/api/preset/update \
  -H "Content-Type: application/json" \
  -d '{"id": 1, "buttons": [3, 4]}'
```

### Delete Preset

**Endpoint**: `POST /api/preset/delete`

**Request Body**:
```json
{
  "id": 1
}
```

**Response** (`202 Accepted`):
```json
{
  "message": "Deleting preset: 40m SSB"
}
```

**Status Codes**:
- `202 Accepted`: accepted; the tuner deletes it a moment later
- `400 Bad Request`: invalid JSON or missing `id`
- `404 Not Found`: no preset with that `id`
- `409 Conflict`: as for Update Preset
- `503 Service Unavailable`: preset manager or display not available

**Behavior**:
- The presets after it move down one index (`id`); re-read `GET /api/presets`
- Its buttons become free, and the buttons of the following presets keep pointing to the same preset
- If it was the active preset, no preset is active afterwards

---

## Motor Control Endpoints

**Note**: The TFT touchscreen interface includes a **Continuous Mode** feature (hold motor button for 400ms to run continuously with variable speed control). This is a hardware UI feature and not available via REST API. The API uses discrete step-based movement as documented below. For continuous operation via API, send repeated `/api/motor` commands with your desired timing and step size.

---

### Move Motor

Moves a motor by relative number of steps from current position.

**Endpoint**: `POST /api/motor`

**Request Body**:
```json
{
  "motor": "MC",
  "steps": 100
}
```

**Request Fields**:
- `motor` (string, required): Motor identifier
  - `"MC"` = Capacitor motor
  - `"ML"` = Inductor motor
- `steps` (integer, required): Number of steps to move
  - Positive = increase position (move forward)
  - Negative = decrease position (move backward)
  - Units: 1/256 microstep, 51200 steps per motor turn

**Response** (Success):
```json
{
  "message": "Motor command sent"
}
```

**Status Codes**:
- `200 OK`: Motor command accepted (motor moving)
- `400 Bad Request`: Invalid JSON, missing fields, or invalid motor ID
- `409 Conflict`: Auto-tune running, or the previous move command has not been applied yet (send again)
- `503 Service Unavailable`: Motor control not available

**Example**:
```bash
# Move capacitor motor forward 1000 steps
curl -X POST http://staytuned.local/api/motor \
  -H "Content-Type: application/json" \
  -d '{"motor": "MC", "steps": 1000}'

# Move inductor motor backward 500 steps
curl -X POST http://staytuned.local/api/motor \
  -H "Content-Type: application/json" \
  -d '{"motor": "ML", "steps": -500}'
```

**Behavior**:
- Movement is relative to current position
- Motor accelerates/decelerates smoothly (TMC5160 ramp generator); every move ends travelling upwards (final approach)
- Non-blocking: Command returns immediately; the tuner's main loop starts the move
- A command sent while the motor still moves retargets it from its current position
- The target is kept within 0 and the travel limit (Settings → System → Travel Limits)
- Does not update active preset indicator
- While a motor fault is latched (`fault` in the status) the move is refused by the motor control, although the request returns 200

**Safety**:
- No TX lockout (movement allowed during transmission)
- Monitor position via `/api/status`

---

### Move To Position

Moves one or both motors to an absolute position.

**Endpoint**: `POST /api/motor/goto`

**Request Body** (`mc`, `ml` or both):
```json
{
  "mc": 800000,
  "ml": 4500000
}
```

**Response** (Success):
```json
{
  "message": "Moving"
}
```

**Status Codes**:
- `200 OK`: Move started
- `400 Bad Request`: Invalid JSON, neither `mc` nor `ml` given, or a position outside 0 and the travel limit (the message gives the limits; `GET /api/about` lists them too)
- `403 Forbidden`: Transmitting (as for a preset load)
- `409 Conflict`: Auto-tune running, or the motors are still moving
- `503 Service Unavailable`: Motor control not available

**Example**:
```bash
curl -X POST http://staytuned.local/api/motor/goto \
  -H "Content-Type: application/json" \
  -d '{"mc": 800000}'
```

### Stop Motors

Stops a manual move, a move to a position or a preset load. The motors decelerate to a stop; the position stays known.

**Endpoint**: `POST /api/motor/stop`

**Request**: None

**Response** (Success):
```json
{
  "message": "Motors stopping"
}
```

**Status Codes**:
- `200 OK`: Stop requested (also when nothing moves)
- `409 Conflict`: Auto-tune running: use `POST /api/autotune/stop`
- `503 Service Unavailable`: Motor control not available

**Note**: homing is stopped with the ABORT button on the touchscreen, not with this request.

---

### Home Motors

Moves both motors to their zero positions using limit switches.

**Endpoint**: `POST /api/home`

**Request**: None (empty body or no body)

**Response** (Success):
```json
{
  "message": "Homing started"
}
```

**Status Codes**:
- `200 OK`: Homing sequence initiated
- `409 Conflict`: Auto-tune running
- `503 Service Unavailable`: Motor control or display not available

**Example**:
```bash
curl -X POST -H "Content-Type: application/json" http://staytuned.local/api/home
```

**Behavior**:
- The request returns at once; the tuner then runs the same homing as at boot (the TFT shows the progress with an ABORT button, and the failure screen with Reboot if a switch isn't found)
- The motors home one after the other: capacitor first, then inductor
- The tuner's main loop is busy while homing runs, so the web page and WebSocket updates pause until it is done (REST requests are still answered)
- Per motor: fast move down to the MIN limit switch, back off until it opens, slow approach that latches the switch point, then position 0 is set `homingOffset` steps from the switch (setting `mCHomingOffset` / `mLHomingOffset`) and the motor moves there. A motor that starts on its switch first moves up off it, so every homing is the same full cycle
- Motors marked as "homed" after successful completion; check `homed` in `/api/status` (it stays `false` after a failed homing)

**Important**:
- Both motors end at position 0
- A latched motor fault (`fault` in the status) is cleared by homing
- Homing required after power cycle, a motor fault, a limit switch stop, or if motors skip steps

---

## Auto-Tune Endpoints

Auto-tune searches for the lowest SWR automatically (see [AUTO_TUNE_REQUIREMENTS.md](AUTO_TUNE_REQUIREMENTS.md)). Transmit a low-power carrier while it runs. While a tune is active, `POST /api/motor`, `POST /api/home` and `POST /api/preset/load` return **409** `{"error":"Auto-tune running"}`.

The tuning parameters and the frequency memory used by fine tune (see [FREQ_MEMORY_REQUIREMENTS.md](FREQ_MEMORY_REQUIREMENTS.md)) are set in the `autoTune` object of [`/api/settings`](#settings-endpoints). Memory messages (`Memory 14.203 MHz - 987 free` when a fine tune ends on a memory hit, `Memory entry needs re-tune`, `Saved to memory (12)`, ...) appear in `phaseDetail`.

### Start Auto-Tune

**Endpoint**: `POST /api/autotune/start`

Starts a tune from the current position using the stored settings. The touch screen switches to the auto-tune screen. The tuner's main loop starts the tune a moment after the response; if it refuses at that point (e.g. the motors started moving), `GET /api/autotune/status` shows `state` `error` with the reason in `status`.

**Response** (200): `{"message": "Auto-tune started"}`

**Errors**: 400 motors not homed or RF Board not connected; 409 a tune already running or the motors moving; 503 auto-tuner unavailable.

```bash
curl -X POST -H "Content-Type: application/json" http://staytuned.local/api/autotune/start
```

### Start Fine Tune

**Endpoint**: `POST /api/finetune/start`

Starts a fine tune from the active preset, the same as tapping FINE TUNE on the touch screen. It first checks the frequency memory: on a memory hit the motors move straight to the stored point; otherwise it refines from the current position while you key a carrier. The fine tune ends when you unkey. Works in fine tune and auto mode.

**Response** (200): `{"message": "Fine tune started"}`

**Errors**: 400 motors not homed or RF Board not connected; 409 a tune already running, the motors moving, or no preset selected (`Select a preset first`); 503 auto-tuner unavailable. As for auto-tune, the main loop starts it a moment after the response.

```bash
curl -X POST -H "Content-Type: application/json" http://staytuned.local/api/finetune/start
```

### Stop Auto-Tune

**Endpoint**: `POST /api/autotune/stop`

Aborts a running tune. The motors stop where they are.

**Response** (200): `{"message": "Auto-tune aborted"}`

### Finish Auto-Tune at the Best Position

**Endpoint**: `POST /api/autotune/finish`

Ends a running tune at the best position found so far: the motors move there, the SWR is measured once more, and the tune ends (`converged`, or `failed` with "Best SWR … (target …)"). Meant for a tune where the tuner keys the radio over CAT, where RF can't be removed to end a fine tune (the FINISH button on the touch screen). Without a usable best point (before the dip is found in an auto-tune) it aborts like `/api/autotune/stop`. `canFinish` in the status says whether a best point exists.

**Response** (200): `{"message": "Finishing at the best position"}`; `409` when no tune is running

### Get Auto-Tune Status

**Endpoint**: `GET /api/autotune/status`

**Response** (200):
```json
{
  "state": "searching",
  "status": "Searching for dip",
  "currentSWR": 4.3,
  "bestSWR": 3.1,
  "targetSWR": 1.5,
  "bestCapacitor": 600,
  "bestInductor": 21400,
  "currentIteration": 2,
  "totalIterations": 5,
  "progressPercent": 40,
  "elapsedTime": 48.0,
  "phase": "dip_search",
  "phaseDetail": "Dip search C=75% (2/5), L sweep 42%",
  "dipFound": false,
  "capStep": 0,
  "indStep": 0,
  "cat": "",
  "catKeyed": false,
  "canFinish": false
}
```

| Field | Meaning |
|-------|---------|
| `state` | `idle`, `initializing`, `waiting_for_power`, `searching` (dip search), `measuring`, `refining`, `converged`, `failed`, `aborted`, `error` |
| `status` | Human-readable status or result message (e.g. `"No dip found"`) |
| `phase` | `dip_search`, `refine`, `finish`, or `""` when not running |
| `phaseDetail` | What the tuner is doing right now |
| `dipFound` | `true` once the dip search has succeeded (or was skipped because the start SWR was already low) |
| `capStep` / `indStep` | Current refinement step sizes in steps (0 outside refinement) |
| `currentIteration` / `totalIterations` | Dip-search attempt of 5, then refinement evaluations of the maximum |
| `cat` | Text of the CAT tune session while it sets up or restores the radio, or an error (`""` = nothing to show) |
| `catKeyed` | `true` while the tuner holds the radio keyed over CAT for this tune |
| `canFinish` | A best point exists: `POST /api/autotune/finish` ends the tune there |

The WebSocket status message carries the same information in an `autoTune` object while a tune is not idle (see [WebSocket API](#websocket-api)).

```bash
curl http://staytuned.local/api/autotune/status
```

### Get SWR Curve

**Endpoint**: `GET /api/curve`

The SWR over the frequency for the present motor positions, measured by stepping the radio through the band over CAT (see [SWR Curve](USER_GUIDE.md#swr-curve) in the user guide). The last curve is kept until the next one or a restart. Read it about twice a second while `state` is `running`.

**Response** (200, finished curve, points shortened):
```json
{
  "state": "done",
  "message": "",
  "pending": false,
  "busy": false,
  "cat": "",
  "catError": false,
  "next": {
    "blocked": "",
    "dialHz": 7105000,
    "startHz": 7105000,
    "loHz": 7003000,
    "hiHz": 7197000,
    "carrier": "RTTY",
    "powerW": 5,
    "graph": 5.00,
    "region": 1
  },
  "curve": {
    "dialHz": 7105000,
    "startHz": 7105000,
    "startSwr": 1.02,
    "bandLoHz": 7000000,
    "bandHiHz": 7200000,
    "limit": 2.00,
    "graph": 5.00,
    "points": [[7003000, 4.70], [7063000, 1.96], [7105000, 1.02], [7152000, 1.98], [7197000, 3.75]],
    "edgeLoSwr": 4.86,
    "edgeHiSwr": 3.89,
    "radioLimitLo": false,
    "radioLimitHi": false,
    "range": { "loKHz": 7062, "hiKHz": 7152, "loAtEdge": false, "hiAtEdge": false },
    "matchUnchanged": true,
    "activePreset": { "id": 2, "name": "40m" }
  }
}
```

| Field | Meaning |
|-------|---------|
| `state` | `none` (no curve since the start), `running`, `done`, `failed`, `aborted`; `wait` = no answer ready, ask again (the first request, or the tuner is busy, e.g. homing). With `wait` there are no other fields |
| `message` | Why it failed or was aborted, or a note on a finished curve (`""` = none) |
| `pending` | A start from the API hasn't been carried out yet |
| `busy` | The tuner has changed the radio: it measures, or puts the radio back |
| `cat` / `catError` | Text of the CAT session (`""` = nothing to show), and whether it is an error |
| `next` | What a start would do now. `blocked`: why it isn't possible (`""` = possible); the other fields are only there when it is |
| `next.dialHz` / `next.startHz` | The radio's transmit frequency, and the first frequency measured (differs close to a band edge) |
| `next.loHz` / `next.hiHz` | Lowest and highest frequency that can be used: the band less the distance the carrier keeps to its edges |
| `next.carrier`, `powerW`, `graph`, `region` | Mode and power of the carrier, the SWR it measures up to, the IARU region |
| `curve` | The last curve, or the one being measured; left out with `none` |
| `curve.points` | `[frequency in Hz, SWR]`, by rising frequency |
| `curve.limit` / `curve.graph` | SWR limit of the range, and the SWR the curve is measured up to |
| `curve.edgeLoSwr` / `edgeHiSwr` | Estimated SWR at the band edge; only when that side was measured up to the edge |
| `curve.radioLimitLo` / `radioLimitHi` | The radio didn't go any further on that side |
| `curve.range` | Where the SWR is at or below `limit`, in kHz; left out when there is none. `loAtEdge` / `hiAtEdge`: it goes to the band edge |
| `curve.matchUnchanged` | The motors stand where the curve was measured. `false`: don't save the range with the present positions |
| `curve.activePreset` | The active preset; left out when there is none |

`edge…`, `radioLimit…` and `range` are only there when `state` is `done`.

```bash
curl http://staytuned.local/api/curve
```

### Start SWR Curve

**Endpoint**: `POST /api/curve/start`

Starts a curve from the radio's transmit frequency. **The radio transmits** on many frequencies in the band. The touchscreen shows the curve too. The tuner starts it a moment after the response; follow it with `GET /api/curve`.

**Response** (202): `{"message": "SWR curve started"}`

**Errors**: 409 with the reason, the same as `next.blocked`, for example `No radio on CAT`, `RF Board not connected`, `Split is on` or `The motors are moving`; also `A preset is being edited on the tuner` and `Already starting`.

```bash
curl -X POST -H "Content-Type: application/json" http://staytuned.local/api/curve/start
```

### Abort SWR Curve

**Endpoint**: `POST /api/curve/abort`

Stops a running curve. The tuner unkeys the radio and puts its mode, frequency and power back; `busy` is `false` when that is done.

**Response** (202): `{"message": "Stopping"}` (also when no curve is running)

```bash
curl -X POST -H "Content-Type: application/json" http://staytuned.local/api/curve/abort
```

### Set Tune Mode

**Endpoint**: `POST /api/tunemode`

Switches the FINE TUNE button between fine tune mode and **auto mode**, the same as holding the button on the touch screen. In auto mode the tuner follows the transmit frequency by itself: on each new stable frequency it moves to the memory entry for it, or else to the preset whose frequency range covers it. It only follows while the touch screen shows its main screen (see [FREQ_MEMORY_REQUIREMENTS.md](FREQ_MEMORY_REQUIREMENTS.md) section 3.5). The mode is kept after a reboot. `POST /api/finetune/start` works in both modes.

**Request Body**:
```json
{"mode": "auto"}
```
`mode` is `"auto"` or `"fine"`.

**Response** (200): `{"mode": "auto"}`. The change is applied by the main loop a moment later; `tuneMode` in the status shows it.

**Errors**: 400 `{"error":"mode must be auto or fine"}`, 409 `{"error":"RF Board not connected"}` (like the TFT button, the mode can only be switched with the RF Board present), 503 when auto mode isn't available.

```bash
curl -X POST -H "Content-Type: application/json" -d '{"mode":"auto"}' http://staytuned.local/api/tunemode
```

---

## System Information

### Get About Information

Retrieves firmware version, compile time, and connected WebSocket clients.

**Endpoint**: `GET /api/about`

**Request**: None

**Response**:
```json
{
  "version": "0.1.0",
  "compiled": "Feb 17 2026 14:35:42",
  "hostname": "staytuned",
  "ip": "192.168.1.95",
  "rssi": -58,
  "uptime": 86523,
  "rfBoard": {
    "present": true,
    "deviceId": 161,
    "firmware": 36
  },
  "physicalButtons": false,
  "motors": {
    "homed": true,
    "mcEnd": 1600000,
    "mlEnd": 16000000,
    "mcSteps": [8000, 24000, 64000, 160000],
    "mlSteps": [128, 1024, 7680, 51200]
  },
  "clients": [
    {
      "id": 1,
      "ip": "192.168.1.100"
    },
    {
      "id": 2,
      "ip": "192.168.1.101"
    }
  ]
}
```

**Response Fields**:
- `version` (string): Firmware version
- `compiled` (string): Build date and time
- `hostname` (string): Network name; the tuner answers at `<hostname>.local`
- `ip` (string): IP address; `rssi` (integer): WiFi signal in dBm; `uptime` (integer): seconds since boot
- `rfBoard` (object): `present`, and the board's `deviceId` and `firmware` version bytes (0 when absent), read at boot
- `physicalButtons` (boolean): physical button board (MCP23017) connected
- `motors` (object): `homed`, and the travel limits `mcEnd` / `mlEnd` in steps (positions run from 0 to these); `mcSteps` / `mlSteps`: steps of the four step size buttons of manual mode, Fine, Small, Med and Large: the sizes set by the user (see `mcStep1` in `/api/settings`), else automatic (0.5, 1.5, 4 and 10 % of the capacitor's travel, 0.025, 0.2, 1.5 and 10 % of the inductor's; with the end position still at its default of 16000000, of half a turn for the capacitor and 10 turns for the inductor)
- `clients` (array): Connected WebSocket clients
  - `id` (integer): WebSocket client ID
  - `ip` (string): Client IP address

**Status Codes**:
- `200 OK`: Success (always)

**Example**:
```bash
curl http://staytuned.local/api/about
```

**Use Cases**:
- Check installed firmware version
- Verify client connections
- Troubleshoot connectivity issues
- Monitor active users

### Get Usage Statistics

Lifetime usage counters, the same values as the touchscreen Usage screen. Read-only (the min/max values are reset on the touchscreen only).

**Endpoint**: `GET /api/usage`

**Response** (shortened: `bands` has all 11 bands of the RF Board, 160m to 6m):
```json
{
  "fram": true,
  "controller": {
    "powerOns": 142,
    "resets": {"powerOn": 118, "software": 23, "crash": 0, "brownout": 0, "other": 1},
    "onHours": 412.6, "sessionHours": 2.4, "longestSessionHours": 11.8,
    "screenOnHours": 96.3, "touches": 8421,
    "firmware": "2.0.9", "firmwareUpdates": 9,
    "chipTempMinC": 24.1, "chipTempMaxC": 48.7
  },
  "supply": {"minV": 11.72, "maxV": 12.46, "maxA": 1.84, "energyWh": 1532.4, "peaksResetAtHours": 0},
  "safety": {"overcurrent": 0, "undervoltage": 1, "driver": 0,
             "lastFault": "Supply: 12 V supply too low", "lastFaultAtHours": 57.2},
  "motors": {
    "capacitor": {"moves": 6230, "revolutions": 1843.5, "runHours": 3.1, "homingOk": 146, "homingFailed": 1, "limitStops": 0},
    "inductor": {"moves": 7012, "revolutions": 52417.2, "runHours": 9.7, "homingOk": 146, "homingFailed": 0, "limitStops": 0}
  },
  "tuning": {
    "autoTunes": 58, "fineTunes": 412, "converged": 441, "failed": 21, "aborted": 8, "avgSeconds": 7.4,
    "memoryHits": 302, "autoModeMoves": 236,
    "presetLoads": {"touch": 512, "button": 287, "web": 41},
    "manualMoves": 1290, "swrAlarms": 6
  },
  "tx": {
    "rfBoardSeen": true, "count": 1153, "hours": 47.4, "maxPepW": 118, "maxRefW": 9,
    "bands": [
      {"band": "160m", "count": 0, "hours": 0, "maxW": 0, "maxSwr": 0},
      {"band": "80m", "count": 212, "hours": 9.4, "maxW": 100, "maxSwr": 1.4}
    ]
  }
}
```

**Response Fields**:
- `fram` (boolean): false when the FRAM doesn't answer; the counters then start from zero at every power-on
- `controller`: `powerOns` and their causes (`resets`: power on, software restart, crash = panic or watchdog, brownout, other); hours powered on (all sessions, this session, longest session), screen on; `touches`; firmware version of the last boot and the number of firmware changes; ESP32 chip temperature min/max (missing until measured)
- `supply`: 12 V input min/max voltage (missing until measured), max current, energy used; `peaksResetAtHours`: powered-on hours at the last reset of the min/max values (0 = never)
- `safety`: safety trips per cause, the last fault text and the powered-on hours when it happened
- `motors`: per motor: moves, revolutions travelled, running hours, homing OK/failed, limit switch stops (position lost)
- `tuning`: tunes started, how they ended, average tune time in seconds, frequency memory hits, auto mode moves, preset loads per source, manual moves, SWR alarms
- `tx`: key-downs, transmit hours, highest PEP and reflected power; `bands`: per band key-downs, hours, highest forward power, highest SWR with the motors at rest (0 = none)
- Values are at most a second old (a copy made by the main loop); hours have 2 decimals

**Status Codes**:
- `200 OK`: Success (always)

**Example**:
```bash
curl http://staytuned.local/api/usage
```

### Get CAT Status

The radio connected to the CAT port (RS232, J10), the same as CLI `c`. Read-only; CAT is set up in the `cat` object of [`/api/settings`](#settings-endpoints).

**Endpoint**: `GET /api/cat`

**Response** (radio connected):
```json
{
  "enabled": true,
  "state": "connected",
  "connected": true,
  "baudSetting": 0,
  "baud": 38400,
  "lastBaud": 38400,
  "ctsGated": true,
  "radio": {
    "model": "Yaesu FTDX10",
    "id": "0761",
    "rxFreqHz": 14205000,
    "txFreqHz": 14205000,
    "vfoAHz": 14205000,
    "vfoBHz": 7100000,
    "rxVfo": "A",
    "txVfo": "A",
    "split": false,
    "mode": "USB",
    "powerW": 100,
    "maxPowerW": 100,
    "tx": false,
    "statusAgeMs": 180
  },
  "tune": {
    "carrier": "FM",
    "powerW": 10,
    "busy": false,
    "keyed": false,
    "status": ""
  },
  "timeouts": 3,
  "refusedWrites": 0
}
```

**Response Fields**:
- `enabled` (boolean): CAT switched on in the settings
- `state` (string): `off` (CAT switched off), `searching` (probing for a radio), `radio_quiet` (nothing is sent: CTS reads off, the radio switched on less than 10 s ago, or for 10 s after the tuner's main loop was held, e.g. by homing, since the radio may have been switched on meanwhile), `radio_off` (the radio's switch-off was seen on the line; one probe every 5 minutes until its switch-on sign), `connected`
- `baudSetting` (integer): baud rate setting, 0 = auto; `baud`: the rate the port runs at now (0 when CAT is off); `lastBaud`: with auto baud, the rate of the last radio found (the only rate probed), 0 = none
- `ctsGated` (boolean): the tuner has learned that this radio switches CTS off when it is off, and stays silent while it does
- `radio` (object, only while connected):
  - `model`, `id`: radio model and the digits of its ID answer
  - `rxFreqHz` / `txFreqHz`: receive and transmit frequency in Hz; `vfoAHz` / `vfoBHz`: both VFOs; `rxVfo` / `txVfo`: `"A"` or `"B"`; `split`: transmit on the other VFO
  - `mode`: e.g. `USB`, `CW-U`, `FM` (`?` = not read yet)
  - `powerW`: power setting in watts (`null` until read); `maxPowerW`: the model's maximum
  - `tx`: the radio is transmitting
  - `statusAgeMs`: time since the last complete poll round
- `tune` (object): the CAT tune session
  - `carrier`: carrier the tuner keys for a tune (`Off`, `FM`, `AM`, `RTTY`); `powerW`: its power
  - `busy`: a session is running (saving, keying, restoring the radio); `keyed`: the tuner holds the radio keyed
  - `status`: session text or error, `""` = nothing to show
- `timeouts` (integer): commands the radio didn't answer since boot; `refusedWrites`: writes the radio refused

**Status Codes**:
- `200 OK`: Success (always; `state` is `off` with CAT switched off)

```bash
curl http://staytuned.local/api/cat
```

### Get 12 V Supply

The 12 V input as the INA226 measures it (whole board: motors, display, RF Board), with the motor safety limits.

**Endpoint**: `GET /api/supply`

**Response**:
```json
{
  "present": true,
  "volts": 12.21,
  "amps": 0.412,
  "watts": 5.0,
  "currentLimitA": 3,
  "minVolts": 10,
  "driversEnabled": true,
  "dips": {
    "thresholdV": 10.5,
    "count": 1,
    "active": false,
    "lastMinV": 9.87
  },
  "fault": ""
}
```

**Response Fields**:
- `present` (boolean): the INA226 gives readings; `volts`, `amps`, `watts` are left out without it
- `volts` / `amps` / `watts`: last reading (taken every 50 ms)
- `currentLimitA`: the "12V Current Limit" setting (`maxInA`): above it the motors are switched off
- `minVolts`: below this the motors are switched off
- `driversEnabled`: the motor drivers are enabled (`false` after a motor fault until homing)
- `dips`: drops below `thresholdV` since boot: `count` of ended dips, `active` while one lasts, `lastMinV` its lowest voltage (left out before the first). The touchscreen is set up again after each dip
- `fault`: latched motor fault, as in `GET /api/status`; with a fault, `faultVolts` / `faultAmps` give the 12 V input at the switch-off (when the INA226 had a reading)

**Status Codes**:
- `200 OK`: Success
- `503 Service Unavailable`: Motor control not available

Lifetime min/max voltage, max current and energy are in [`GET /api/usage`](#get-usage-statistics) (`supply`).

```bash
curl http://staytuned.local/api/supply
```

### Silence SWR Alarm

Silences the alarm tone, like tapping the alarm popup on the touchscreen. The popup stays until the SWR is below the threshold again.

**Endpoint**: `POST /api/alarm/silence`

**Request**: None

**Status Codes**:
- `200 OK`: `{"message":"Alarm silenced"}`
- `409 Conflict`: No SWR alarm active
- `503 Service Unavailable`: Display not available

`alarm` and `alarmSilenced` in `GET /api/status` and the WebSocket status show the alarm state.

### Pictures

**Endpoints**: `GET /img/splash.jpg` (320x240 boot picture), `GET /img/heading.jpg` (320x25 main screen heading), `GET /img/favicon.png` (180x180 browser tab icon)

Images used by the web pages. The two JPEGs are the same pictures the touchscreen shows. All are served straight from flash with `Cache-Control: max-age=86400`.

---

## Settings Endpoints

The same settings as the touchscreen Settings page and the web Settings page. The JSON format is shared with the SD card settings file (`settings_*.json`), except for `network`, which only the API carries.

### Get Settings

**Endpoint**: `GET /api/settings`

**Request**: None

**Response** (example):
```json
{
  "version": 1,
  "display": {
    "brightness": 120,
    "screenTimeout": 0,
    "swrGood": 1.5,
    "swrCaution": 2
  },
  "motor": {
    "mcMaxSpeed": 64000,
    "mlMaxSpeed": 192000,
    "mcAccel": 25600,
    "mlAccel": 60800,
    "mcHomingSpeed": 64000,
    "mlHomingSpeed": 128000,
    "mCHomingOffset": 0,
    "mLHomingOffset": -40000,
    "mCHomingInv": true,
    "mLHomingInv": true,
    "mcBacklash": 3200,
    "mlBacklash": 3200,
    "mcStep1": 0, "mcStep2": 0, "mcStep3": 0, "mcStep4": 0,
    "mlStep1": 0, "mlStep2": 0, "mlStep3": 0, "mlStep4": 0,
    "mcRunA": 0.8,
    "mcHoldA": 0.3,
    "mlRunA": 0.8,
    "mlHoldA": 0.3,
    "maxInA": 3
  },
  "autoTune": {
    "targetSWR": 1.5,
    "indSweepSpeed": 80000,
    "maxTime": 600,
    "minPower": 1,
    "maxTunePower": 15,
    "settleDelay": 300,
    "fmEnabled": true,
    "fmWindowKHz": 3,
    "fmStoreMaxSWR": 2
  },
  "swr": {
    "alarmThreshold": 2.8
  },
  "cat": {
    "enabled": false,
    "baud": 0,
    "tuneCarrier": 0,
    "tunePower": 10,
    "curveLimit": 2,
    "curveGraph": 5,
    "iaruRegion": 1
  },
  "network": {
    "hostname": "staytuned"
  }
}
```

`motor` is left out if motor control is unavailable, `autoTune` without the auto-tuner and `swr` without the SWR monitor.

**Fields** (out-of-range values sent with `POST` are clamped to the range):

| Key | Type | Range | Meaning |
|-----|------|-------|---------|
| `version` | integer | 1 | Format version (read only) |
| **`display`** | | | |
| `brightness` | integer | 0-255 | Backlight brightness |
| `screenTimeout` | integer | seconds | Backlight off after this long without a touch; 0 = always on |
| `swrGood` | number | 1.0-3.0 | SWR shown green up to this value |
| `swrCaution` | number | 1.0-5.0 | SWR shown yellow up to this value, red above |
| **`motor`** | | | `mc…` / `mC…` = capacitor motor, `ml…` / `mL…` = inductor motor. Steps are 1/256 microsteps (51200 per turn) |
| `mcMaxSpeed`, `mlMaxSpeed` | number | 3200-320000 | Maximum speed, steps/s |
| `mcAccel`, `mlAccel` | number | 3200-160000 | Acceleration, steps/s² |
| `mcHomingSpeed`, `mlHomingSpeed` | number | 3200-128000 | Speed of the fast homing pass, steps/s |
| `mCHomingOffset`, `mLHomingOffset` | integer | -160000 to 160000 | Steps from the limit switch to position 0 after homing |
| `mCHomingInv`, `mLHomingInv` | boolean | | `true` = motor direction reversed ("Inverted" on the TFT) |
| `mcBacklash`, `mlBacklash` | integer | 0-32000 | Final approach distance: a move that would arrive going down first goes this far below the target |
| `mcStep1`-`mcStep4`, `mlStep1`-`mlStep4` | integer | 0-1000000 | Size in steps of the manual step buttons Fine, Small, Med and Large; 0 = automatic, a part of the travel (`/api/about` has the sizes in use) |
| `mcRunA`, `mlRunA` | number | 0.2-3.5 | Motor run current, A RMS. Never set it above the motor's rated current |
| `mcHoldA`, `mlHoldA` | number | 0 to the run current | Motor hold current at rest, A RMS; 0 = power stage off at rest |
| `maxInA` | number | 1.0-10.0 | 12 V input current limit, A: above it the motors are switched off (motor fault) |
| **`autoTune`** | | | |
| `targetSWR` | number | 1.1-3.0 | A tune stops when it reaches this SWR |
| `indSweepSpeed` | number | 3200-128000 | Inductor sweep speed during the dip search, steps/s |
| `maxTime` | number | 60-1200 | Maximum tune time, seconds |
| `minPower` | number | 0.1-10 | Minimum forward power for tuning, watts |
| `maxTunePower` | number | 1-100 | Maximum forward power for tuning, watts (above it the tune waits) |
| `settleDelay` | integer | 100-2000 | Wait after a move before measuring, ms |
| `fmEnabled` | boolean | | Frequency memory on/off (default `true`) |
| `fmWindowKHz` | integer | 1-20 | Memory match window, kHz (default 3) |
| `fmStoreMaxSWR` | number | 1.0-3.0 | Only tunes with an SWR up to this are stored in the memory (default 1.5) |
| **`swr`** | | | |
| `alarmThreshold` | number | 1.0-10.0 | SWR alarm popup and beep above this value |
| **`cat`** | | | Radio CAT on the RS232 port |
| `enabled` | boolean | | CAT on/off (default off; off closes the port) |
| `baud` | integer | 0, 4800, 9600, 19200, 38400, 57600, 115200 | Baud rate, 0 = auto (other values are ignored) |
| `tuneCarrier` | integer | 0-3 | Tune carrier the tuner keys over CAT for a tune: 0 off, 1 FM, 2 AM, 3 RTTY |
| `tunePower` | integer | 5-100 | Radio power for that carrier, W |
| `curveLimit` | number | 1.3-5.0 | SWR curve: the range goes up to this SWR |
| `curveGraph` | number | 2.0-9.0 | SWR curve: measured up to this SWR |
| `iaruRegion` | integer | 1-3 | SWR curve: IARU region for the band edges |
| **`network`** | | | |
| `hostname` | string | 1-31 characters | Network name, see below |

The motor end positions (travel limits) are not part of the API: they are set on the touchscreen (Settings → System → Travel Limits).

**Status Codes**:
- `200 OK`: Success
- `500 Internal Server Error`: Settings could not be read
- `503 Service Unavailable`: Display UI not available

**Example**:
```bash
curl http://staytuned.local/api/settings
```

### Save Settings

Changes one or more settings and saves them in flash.

**Endpoint**: `POST /api/settings`

**Request Body**: any subset of the `GET /api/settings` object. Only the keys you send are changed, e.g.:
```json
{
  "display": { "brightness": 200 },
  "autoTune": { "targetSWR": 1.3 }
}
```

**Response** (Success, `202 Accepted`):
```json
{
  "message": "Settings saved"
}
```

**Status Codes**:
- `202 Accepted`: Settings accepted; they are applied and saved by the tuner's main loop a moment later
- `400 Bad Request`: Invalid JSON, or an invalid network name
- `409 Conflict`: Motors moving, a preset load in progress, auto-tune running, or the previous save not applied yet; try again
- `413 Payload Too Large`: Body larger than one network packet (about 1.4 KB); send fewer keys
- `503 Service Unavailable`: Display UI not available

**Example**:
```bash
curl -X POST http://staytuned.local/api/settings \
  -H "Content-Type: application/json" \
  -d '{"swr":{"alarmThreshold":2.5}}'
```

**Behavior**:
- Saving writes flash, which briefly stalls the tuner, so it is refused while the motors move or a tune runs
- The touchscreen Settings page shows the new values at once if it is open
- Keys with the wrong type are ignored (for example a string where a number is expected)

**Network name**: `{"network":{"hostname":"tuner-2"}}` sets the tuner's network name: 1-31 characters `a-z 0-9 -`, not starting or ending with `-` (uppercase is accepted and stored lowercase; anything else returns 400). The tuner then answers at `<name>.local` at once, and the response message says so; OTA and the DHCP hostname follow at the next reboot. The name is not included in the SD card settings file.

---

## WebSocket API

For real-time bidirectional communication, use the WebSocket endpoint instead of polling REST endpoints.

**Endpoint**: `ws://staytuned.local/ws`

**Protocol**: WebSocket (RFC 6455)

**Update Rate**: 100ms (10 Hz)

### Connection

```javascript
const ws = new WebSocket('ws://staytuned.local/ws');

ws.onopen = function() {
  console.log('WebSocket connected');
};

ws.onmessage = function(event) {
  const data = JSON.parse(event.data);
  console.log('Status update:', data);
};

ws.onerror = function(error) {
  console.error('WebSocket error:', error);
};

ws.onclose = function() {
  console.log('WebSocket disconnected');
};
```

### Message Format

**Status Updates** (Server → Client):
```json
{
  "type": "status",
  "swr": 1.5,
  "fwd": 50.0,
  "ref": 2.5,
  "pep": 120.0,
  "mc": 12345,
  "ml": 23456,
  "moving": false,
  "activePreset": 0,
  "presetMoving": false,
  "rfBoard": true,
  "freqMHz": 14.205,
  "homed": true,
  "fault": "",
  "tx": true,
  "alarm": false,
  "alarmSilenced": false,
  "tuneMode": "fine",
  "autoMode": {"active": false, "state": "idle", "message": "", "windowLoKHz": 0, "windowHiKHz": 0},
  "autoTune": {
    "state": "refining",
    "status": "Refining",
    "bestSWR": 1.32,
    "targetSWR": 1.5,
    "current": 14,
    "total": 80,
    "percent": 17,
    "elapsed": 72.5,
    "phase": "refine",
    "phaseDetail": "Refine dC=256 dL=3840 SWR 1.32",
    "dipFound": true,
    "capStep": 256,
    "indStep": 3840,
    "cat": "",
    "catKeyed": false,
    "canFinish": true,
    "active": true,
    "fineTune": false,
    "powerSeen": true
  }
}
```

The fields are those of `GET /api/status`, plus `presetMoving` (the motors are moving to the active preset). `autoTune` is present only when the auto-tuner is not idle; its fields are those of `GET /api/autotune/status` under shorter names (`current`/`total`/`percent`/`elapsed`), without the best position and `currentSWR`, plus `active` (tune running), `fineTune` (fine tune rather than auto-tune) and `powerSeen` (RF has been seen during this tune).

**Ping/Pong** (Client ↔ Server):
```json
// Client sends:
{"type": "ping"}

// Server responds:
{"type": "pong"}
```

### Behavior

- **Automatic Reconnection**: Client should implement reconnection logic
- **Multiple Clients**: Up to 8 simultaneous connections (the touchscreen About screen lists them)
- **Synchronized Updates**: All clients receive same status updates
- **Homing**: no updates while the tuner homes (its main loop is busy)

### Advantages Over REST Polling

| Feature | WebSocket | REST Polling |
|---------|-----------|--------------|
| Update latency | 100ms guaranteed | Depends on poll rate |
| Network efficiency | High (push-based) | Low (repeated requests) |
| Server load | Minimal | High with fast polling |
| Client complexity | Moderate (reconnection) | Simple (just fetch) |

**Recommendation**: Use WebSocket for web interfaces, REST for scripts and integrations.

---

## Error Responses

All error responses follow a consistent JSON format:

```json
{
  "error": "Description of error"
}
```

### Common Error Codes

| Code | Meaning | Common Causes |
|------|---------|---------------|
| 400 | Bad Request | Invalid JSON, missing fields, out-of-range values |
| 403 | Forbidden | TX lockout active (preset load or move to position while transmitting), or a cross-site request (`Origin` of another host) |
| 401 | Unauthorized | Web password set and the request doesn't carry it |
| 404 | Not Found | Endpoint or preset ID does not exist |
| 409 | Conflict | Auto-tune running, motors moving, or a previous change not applied yet |
| 413 | Payload Too Large | Request body larger than one network packet (about 1.4 KB) |
| 415 | Unsupported Media Type | `POST` without `Content-Type: application/json` |
| 429 | Too Many Requests | 5 wrong passwords within a minute: every login refused for 30 s |
| 500 | Internal Server Error | Settings could not be read |
| 503 | Service Unavailable | Component not initialized (motor/SWR/preset manager) |

### Error Examples

**Invalid JSON**:
```json
{
  "error": "Invalid JSON"
}
```

**Preset Not Found**:
```json
{
  "error": "Preset not found"
}
```

**TX Lockout**:
```json
{
  "error": "Cannot change preset while transmitting"
}
```

**Service Unavailable**:
```json
{
  "error": "Motor control unavailable"
}
```

---

## Usage Examples

### Check Status and SWR

```python
import requests

response = requests.get('http://staytuned.local/api/status')
data = response.json()

print(f"SWR: {data['swr']}:1")
print(f"Forward: {data['fwd']}W")
print(f"Reflected: {data['ref']}W")
print(f"Forward PEP: {data['pep']}W")

if data['swr'] > 2.0:
    print("WARNING: High SWR!")
```

### Load Preset by Name

```python
import requests

# Get all presets
response = requests.get('http://staytuned.local/api/presets')
presets = response.json()['presets']

# Find preset by name
target_name = "40m Band"
preset_id = next((p['id'] for p in presets if p['name'] == target_name), None)

if preset_id is not None:
    # Load preset
    requests.post('http://staytuned.local/api/preset/load',
                  json={'id': preset_id})
    print(f"Loading preset: {target_name}")
else:
    print(f"Preset '{target_name}' not found")
```

### Tune for Minimum SWR

```python
import requests
import time

def get_swr():
    response = requests.get('http://staytuned.local/api/status')
    return response.json()['swr']

def move_motor(motor, steps):
    requests.post('http://staytuned.local/api/motor',
                  json={'motor': motor, 'steps': steps})

# Simple hill-climbing algorithm
best_swr = get_swr()
step_size = 1600   # 1/32 turn (51200 steps per turn)

for i in range(20):  # Max 20 iterations
    # Try moving capacitor forward
    move_motor('MC', step_size)
    time.sleep(1)  # Wait for movement and SWR to settle
    
    new_swr = get_swr()
    if new_swr < best_swr:
        best_swr = new_swr
        print(f"Improved SWR: {best_swr:.2f}")
    else:
        # Move back and try other direction
        move_motor('MC', -step_size * 2)
        time.sleep(1)
    
    if best_swr < 1.5:
        print("Good SWR achieved!")
        break
```

### Monitor WebSocket in Python

```python
import websocket
import json

def on_message(ws, message):
    data = json.loads(message)
    if data['type'] == 'status':
        print(f"SWR: {data['swr']:.2f}, "
              f"Fwd: {data['fwd']:.1f}W, "
              f"MC: {data['mc']}, "
              f"ML: {data['ml']}")

def on_error(ws, error):
    print(f"Error: {error}")

def on_close(ws, close_status_code, close_msg):
    print("WebSocket closed")

def on_open(ws):
    print("WebSocket connected")

ws = websocket.WebSocketApp(
    "ws://staytuned.local/ws",
    on_open=on_open,
    on_message=on_message,
    on_error=on_error,
    on_close=on_close
)

ws.run_forever()
```

### Save Current Position as Preset

```bash
#!/bin/bash

# Save current position
curl -X POST http://staytuned.local/api/preset/save \
  -H "Content-Type: application/json" \
  -d "{\"name\": \"${1:-AutoSaved}\"}"

# List all presets to verify
curl http://staytuned.local/api/presets | jq
```

Usage: `./save_preset.sh "My Preset Name"`

---

## Best Practices

### Rate Limiting

While no rate limiting is enforced, be respectful of device resources:

- **REST Polling**: Max 10 requests/second
- **Motor Commands**: Max 5 commands/second
- **WebSocket**: Use push updates instead of polling

### Error Handling

Always check HTTP status codes and handle errors gracefully:

```python
try:
    response = requests.post('http://staytuned.local/api/preset/load',
                             json={'id': 0}, timeout=5)
    response.raise_for_status()  # Raises exception for 4xx/5xx
    print(response.json()['message'])
except requests.exceptions.RequestException as e:
    print(f"Error: {e}")
```

### TX Lockout

Check forward power before loading presets:

```python
status = requests.get('http://staytuned.local/api/status').json()
if status['fwd'] >= 1.0:   # Same threshold as the tuner (POWER_LOCKOUT_THRESHOLD)
    print("Cannot load preset while transmitting")
else:
    requests.post('http://staytuned.local/api/preset/load', json={'id': 0})
```

### Wait for Movement Completion

Poll `/api/status` until `moving` becomes `false`:

```python
def wait_for_motors():
    while True:
        status = requests.get('http://staytuned.local/api/status').json()
        if not status['moving']:
            break
        time.sleep(0.1)

# Load preset and wait
requests.post('http://staytuned.local/api/preset/load', json={'id': 0})
wait_for_motors()
print("Motors arrived at preset position")
```

---

## Security Considerations

**Cross-site guard**: a web page from another site, open in a browser on your network, can't use the API to move the motors or key the radio:
- every `POST` needs `Content-Type: application/json`. A browser only sends that cross-site after a CORS preflight, which the tuner never allows, so form posts and `text/plain` requests from other sites are refused (`415`)
- a `POST` with an `Origin` header that isn't the tuner's own address (the `Host` the request was sent to) is refused (`403`). Scripts, curl and Bruno send no `Origin` and aren't affected
- `GET` requests and the WebSocket only read. The guard doesn't cover DNS rebinding, where another site makes its own name point to the tuner

**Web password** (optional, see [Authentication](#authentication)): with it set, nobody on your network can use the pages or the API without it, and the DNS rebinding gap above is closed too (the other site doesn't know the password). It is sent unencrypted, so it doesn't protect against someone who can read your network traffic. Without it, security relies on:

1. **Network Isolation**: Device should be on trusted network only
2. **Firewall**: Block external access to port 80
3. **Physical Security**: Unauthorized access requires physical proximity

**Recommendations**:
- Do not expose device to internet directly
- Use VPN for remote access
- Consider network segmentation
- Monitor `/api/about` for unexpected clients

**Not covered**: HTTPS (the ESP32 web server has no TLS), the OTA upload port (no password by default) and the Telnet log (port 3232, no password).

---

## Changelog

### December 2026
- New: SWR curve over CAT: `GET /api/curve`, `POST /api/curve/start`, `POST /api/curve/abort`; `curveLimit`, `curveGraph` and `iaruRegion` in the `cat` object of `/api/settings`; `swr` in `POST /api/preset/save`. Moves, tunes, preset loads and changes are refused with `409` while a curve is measured
- Renamed: `rfMeter` is now `rfBoard` (`GET /api/status`, `GET /api/about`, WebSocket status), and `rfMeterSeen` is now `rfBoardSeen` (`GET /api/usage`). The error text is `RF Board not connected`
- New: optional web password for the pages, the API and the WebSocket: login page `/login` with a cookie and **Log out** for browsers (`POST /api/login`, `POST /api/logout`, `GET /api/session`), HTTP Basic auth for scripts; `POST /api/password` sets or removes it; `network.passwordSet` in `GET /api/settings`; `401`, and `429` after 5 wrong passwords
- New: `GET /api/usage` (usage statistics from the FRAM)
- Every `POST` needs `Content-Type: application/json` (`415` otherwise, also without a body); a `POST` with an `Origin` of another host gets `403` (cross-site guard). A body larger than one packet gets `413` on every endpoint
- New: `GET /api/cat` (CAT radio status and tune session), `GET /api/supply` (12 V input, limits, dips); both shown on the web About page
- `GET /api/status` and WebSocket status: `fault` documented; `freqMHz` is the CAT frequency while a radio is connected
- `GET`/`POST /api/settings`: motor currents (`mcRunA`, `mcHoldA`, `mlRunA`, `mlHoldA`), 12 V current limit (`maxInA`) and the `cat` object documented
- `POST /api/preset/save` is applied by the main loop: `202 Accepted`, 409 when 50 presets are used, motors moving or a tune running; the name allows letters, digits, space, `-`, `_` (400 otherwise, also for `/api/preset/update`)
- `POST /api/preset/load` without `id` returns 400 (it loaded preset 0)
- `POST /api/autotune/start` and `/api/finetune/start` start the tune on the main loop; errors: 400 not homed / no RF Board, 409 tune running / motors moving
- The diagnostics endpoints `GET /api/debug/where` and `GET /api/debug/redraw` are removed (a stuck main loop is still caught by the loop watchdog: backtrace after the restart, CLI `l`)

### October 2026
- `POST /api/tunemode` (fine tune / auto mode); 409 without the RF Board
- `GET /api/status` and WebSocket status: `tuneMode` and `autoMode` (state, message, window)
- `POST /api/finetune/start`; frequency memory settings (`fmEnabled`, `fmWindowKHz`, `fmStoreMaxSWR`) in `/api/settings`
- Web pages served as UTF-8; web preset load handled on the main task (no more reboot)
- Network name: `network.hostname` in `GET`/`POST /api/settings` (1-31 characters a-z 0-9 `-`; 400 if not valid), `hostname` in `/api/about`
- `GET /img/splash.jpg`, `GET /img/heading.jpg` (pictures for the web pages)
- `GET`/`POST /api/settings` documented in full (all keys and ranges); the `POST /api/stop` section, removed from the firmware in April 2026, is gone from this document
- `POST /api/home` returns at once and homes on the main loop (no more reboot)
- New: `POST /api/preset/update`, `POST /api/preset/delete`, `POST /api/motor/goto`, `POST /api/motor/stop`, `POST /api/alarm/silence`
- `GET /api/presets`: `freqMin`/`freqMax`/`swr` documented, `buttons` and `physicalButtons` added
- `GET /api/status` and WebSocket: `freqMHz`, `homed`, `tx`, `alarm`, `alarmSilenced` (and `rfMeter` in `/api/status`)
- `GET /api/about`: `ip`, `rssi`, `uptime`, `rfMeter`, `physicalButtons`, `motors`
- `POST /api/motor` is applied by the main loop (409 if the previous command is still pending)

### Version 0.1.0 (February 2026)
- Initial REST API implementation
- WebSocket real-time updates
- All preset and motor control endpoints
- System information endpoint
- Error handling and status codes

---

**Last Updated**: December 31, 2026  
**API Version**: 1.0  
**Firmware Version**: 2.0.x

For additional support, see [USER_GUIDE.md](USER_GUIDE.md) for web interface documentation.
