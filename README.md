# Kepler Orbit for Windows

**Satellite tracking, Doppler CAT control, SDR support and rotator automation for Windows**  
Current development version: **v0.1.99**  
Author: **UA1CFM**

Kepler Orbit for Windows is a WPF/.NET 8 application for amateur-radio satellite work. It combines orbit visualization, pass prediction, Doppler correction, transceiver CAT control, SDR frequency control, rotator tracking and automatic pass handling in one desktop program.

The program is designed both for normal manual operation and for unattended template-style monitoring: selected passes can be marked in advance, and at AOS the program can automatically make the satellite current, activate its previously selected frequency profile and start Doppler/CAT tracking.

---

## Screenshots

### 2D map — multiple satellites, true ground tracks and radio-visibility footprints

![2D map](docs/screenshots/orbit-2d.png)

### 3D globe — true orbital scale

![3D globe](docs/screenshots/orbit-3d.png)

### IC-9700 LAN CAT — working network connection

![IC-9700 LAN CAT](docs/screenshots/icom-lan.png)

### QTH / Observer

![QTH observer](docs/screenshots/qth-observer.png)

### GS-232B / Yaesu rotator control example

![GS-232B rotator](docs/screenshots/rotator-gs232b.png)

> Screenshots were taken during development. Minor visual details may differ between intermediate builds, while the functions described below correspond to v0.1.99.

---

## Main features

- SGP4/SDP4 satellite propagation using **SGP.NET 1.6.2**.
- 2D world map based on **Natural Earth 1:50m**.
- 3D globe with true orbital radius `Earth radius + satellite altitude`.
- Multiple satellites displayed simultaneously.
- Current satellite selection from the satellite list, 2D map, 3D globe or PASSES table.
- Radio-visibility footprints for each displayed satellite.
- Satellite labels and active-satellite highlighting.
- TRACK / QTH / SUN / MOON map centering.
- Mouse rotation and wheel zoom in 3D.
- Pass calculation with AOS / MAX / LOS, maximum elevation and azimuths.
- UTC / local-time display switch.
- AOS / LOS audio notifications.
- Per-pass **AUTO** selection for unattended operation.
- Frequency profiles from **SatPC32 Doppler.SQF**.
- Online or local JSON transmitter profiles from **SatNOGS DB**.
- Separate profile memory for each satellite.
- RX-only profile support when uplink is absent.
- Doppler correction for downlink and uplink.
- NOR / REV tracking.
- Manual TX frequency offset with symmetric slider and configurable range.
- Direct Icom CI-V via serial COM.
- Icom LAN control, tested with **IC-9700**.
- OmniRig support, including the IC-9700PST satellite profile.
- Separate RX-only output to SDR software.
- GS-232B / Yaesu rotator control via TCP or COM.
- Hamlib `rotctld` backend for additional rotator models.
- SAT / SUN / MOON automatic rotator tracking.
- PARK and PARK AFTER LOS.
- Human-editable `settings.ini` in the user's AppData directory.
- LAN password storage protected with Windows DPAPI for the current Windows user.

---

## System requirements

- Windows 10/11 x64.
- .NET 8 Desktop Runtime for running a published binary, or .NET 8 SDK for building from source.
- Visual Studio 2022 with **.NET desktop development** workload if building the project.
- Network access is required only for features such as TLE/SatNOGS downloads or LAN-controlled equipment.

Project technologies:

- C#
- WPF
- .NET 8 (`net8.0-windows`)
- SGP.NET 1.6.2
- System.IO.Ports 8.0.0

---

## Building from source

1. Unpack the source archive or clone the repository.
2. Open `KeplerOrbit.Windows.sln` in Visual Studio 2022.
3. Make sure the **.NET desktop development** workload and .NET 8 SDK are installed.
4. Allow Visual Studio to restore NuGet packages.
5. Select `Release` or `Debug`.
6. Use **Build → Build Solution**.
7. Run with `F5` or start `KeplerOrbit.Windows.exe` from the output directory.

The main project file is:

```text
KeplerOrbit.Windows/KeplerOrbit.Windows.csproj
```

---

# User guide

## 1. ORBIT / MAP

The first tab contains observer/QTH settings, TLE controls, satellite selection and the 2D/3D orbit display.

### QTH / OBSERVER

You can enter either:

- Maidenhead locator, or
- latitude / longitude / altitude.

Typical workflow:

1. Enter a locator such as `KO69AK`.
2. Press **APPLY QTH**.
3. The program converts the locator to coordinates.

Or enter LAT/LON manually and use **LOCATOR ← COORDS**.

The observer location is used for:

- AZ / EL;
- pass calculation;
- range and range-rate calculation;
- Doppler correction;
- radio-horizon crossing;
- rotator tracking.

### TLE

TLE data can be loaded or downloaded through the program. The current TLE set is saved automatically to:

```text
%APPDATA%\UA1CFM\KeplerOrbit.Windows\satellites.tle
```

At the next startup it is restored automatically. The internal ISS sample is used only if no valid saved TLE is available.

### ONE SATELLITE / ALL SELECTED

- **ONE SATELLITE** — display only the current satellite.
- **ALL SELECTED** — display the current satellite plus satellites marked in the display list.

The current satellite is highlighted more strongly than the others.

### Selecting a satellite on the map

Double-click a satellite marker, orbit or visibility footprint on the 2D/3D view to make that satellite current.

Selection is synchronized with the rest of the interface, including PASSES.

### 2D / 3D

The application supports:

- **2D MAP** — equirectangular world map;
- **3D GLOBE** — Earth globe with true orbital altitude.

In 3D:

- mouse wheel — zoom;
- left-drag — rotate;
- selecting TRACK / QTH / SUN / MOON resets manual rotation and returns to the selected reference view.

### Display options

- **SAT LABELS** — satellite names near markers.
- **ROTATOR HUD** — current/target AZ and EL overlay.
- **AOS / LOS SOUND** — audio notification when a displayed satellite crosses the radio horizon.
- **UTC/LOC** — unchecked = UTC, checked = local Windows time.

Orbit and visibility-line thickness can be adjusted in the ORBIT/MAP controls and is used in both 2D and 3D views.

---

## 2. PASSES

The PASSES tab calculates future satellite passes for the observer location.

For each pass the table can show:

- satellite name;
- AOS;
- MAX;
- LOS;
- maximum elevation;
- AOS / MAX / LOS azimuths;
- live/finished pass status;
- progress for a currently active pass.

### Double-clicking a pass

Double-clicking a row:

- makes its satellite current;
- keeps the PASSES tab open;
- keeps exactly the clicked row selected;
- pins that exact pass to the radar display;
- uses that row's AOS / MAX / LOS values on the left side of the radar.

The **AZ / EL values on the right side of the radar always remain LIVE/NOW**. They are the current real position of the satellite and are not moved to AOS/MAX/LOS time.

The radar path itself corresponds to the selected pass.

### AUTO PASS

v0.1.99 adds an **AUTO** column.

Mark any calculated pass that should be handled automatically.

At the pass AOS the program:

1. makes the satellite current;
2. selects and pins the exact checked pass;
3. restores the previously selected frequency/transponder profile for that satellite;
4. resets the one-time mode state;
5. sends the initial frequency and modulation to connected CAT/SDR targets;
6. continues Doppler frequency tracking during the pass.

At LOS the current satellite remains selected until another checked AUTO pass reaches AOS.

If selected passes overlap, the currently active AUTO pass keeps priority until its LOS, preventing one-second oscillation between satellites.

After recalculating passes, AUTO marks are preserved when the pass can still be matched by NORAD + AOS.

This mode is intended for unattended or template-style monitoring.

---

## 3. TRANSCEIVER / DOPPLER

This tab combines satellite frequency profiles, Doppler calculation, transceiver CAT and SDR output.

## Frequency profiles

Enable:

```text
USE PROFILE (Doppler.SQF / SatNOGS DB)
```

when frequencies and modes should come from the selected satellite profile.

Disable it to use manually entered RX/TX frequencies.

### Doppler.SQF

Use:

- **IMPORT Doppler.SQF** — choose an external SatPC32 `Doppler.sqf` file;
- **RELOAD Doppler.SQF** — re-read the currently selected file.

The SQF file is treated as **read-only**. Kepler Orbit does not modify it.

The application supports satellites with multiple rows/transponders and attempts to match profile names to the TLE satellite/NORAD entry.

### SatNOGS DB

Two methods are available:

- **SatNOGS DB ONLINE** — download the transmitter database;
- **IMPORT SatNOGS JSON** — load previously saved SatNOGS transmitter JSON.

A local copy is cached in:

```text
%APPDATA%\UA1CFM\KeplerOrbit.Windows\satnogs_transmitters.json
```

SatNOGS and SQF profiles can coexist in the same profile selector.

### Remembered profile per satellite

The program remembers the last selected profile separately for each satellite/NORAD, so an automatic return to that satellite uses its previously selected transponder/profile.

### RX-only profiles

If a profile contains a valid RX/downlink frequency but no uplink:

- RX is still considered valid;
- Doppler is calculated for RX;
- only RX is sent;
- TX is not sent as `0 Hz`;
- the display shows an RX-only state.

Equal non-zero RX and TX frequencies are valid and are not treated as an error.

---

## Doppler logic

For downlink RX the program follows the frequency received at the station after Doppler shift.

For uplink TX the correction is applied in the opposite direction so that the nominal uplink frequency arrives at the satellite.

Controls include:

- **NOR / REV** — direction used when transferring manual tuning offset between RX and TX;
- **AUTO DOPPLER** — periodically send updated frequencies;
- **FOLLOW RADIO DIAL** — preserve a manual tuning offset read from the transceiver;
- **CAT UPDATE** — CAT update interval;
- **TX FREQUENCY OFFSET** — independent manual TX-only correction.

### TX FREQUENCY OFFSET

The slider is centered at `0 Hz` and has a compact symmetric scale:

```text
-MAX   -MAX/2   0   +MAX/2   +MAX
```

`MAX ± Hz` sets both negative and positive limits. For example, `10000` gives a range from `-10 kHz` to `+10 kHz`.

The correction is applied only to TX and does not change RX.

---

# Transceiver CAT

## ICOM CI-V / COM

Use this backend for direct serial CI-V.

Configure:

- COM port;
- baud rate;
- CI-V address.

Right-click the **CI-V ADDR** field to open presets for common Icom radios, including IC-9700, IC-905, IC-705, IC-7610, IC-7300, IC-9100 and others.

For IC-9700 the default CI-V address is:

```text
A2
```

For native IC-9700 satellite operation the intended mapping is:

```text
MAIN = RX / downlink
SUB  = TX / uplink
```

The program does not control PTT.

## ICOM LAN

Kepler Orbit includes native Icom network control and has been tested with IC-9700.

Typical IC-9700 network parameters:

```text
Control UDP : 50001
Serial/CI-V : 50002
CI-V address: A2
```

In Kepler Orbit select **ICOM LAN** and enter:

- radio IP address;
- port `50001`;
- Network User ID;
- Network User password;
- CI-V address.

The LAN connection performs Icom discovery/ready/authentication and opens the CI-V stream on UDP 50002.

The connection code tolerates repeated I-AM-HERE packets during READY negotiation, which some IC-9700 sessions produce.

The network password is saved using Windows DPAPI and is encrypted for the current Windows user.

## OmniRig

Select **OMNIRIG**, choose `RIG 1` or `RIG 2`, then use **OMNIRIG SETUP** to configure the installed OmniRig instance.

**RELEASE OMNIRIG** explicitly releases OmniRig COM objects so a physical COM port can be used again by direct CI-V or another application.

For IC-9700 satellite work, the special `IC-9700PST` profile is supported. RX and TX are handled through the profile's VFOA/VFOB satellite sequence rather than ordinary split operation.

Frequency and mode initialization are separated so that modulation is sent once for the newly selected satellite/profile and normal Doppler updates continue with frequency only.

---

# SDR receiver output

The **SDR RECEIVER • RX ONLY** block sends only the Doppler-corrected downlink frequency.

Supported output methods in v0.1.99:

### KENWOOD CAT / COM

Intended for software such as HDSDR through a virtual serial pair or compatible CAT interface.

Configure:

- COM port;
- baud rate.

### RIGCTL / TCP

Intended for SDR software/plugins exposing a rigctl-compatible TCP server, for example SDR++ Rigctl Server or an SDR# rigctl/Gpredict-compatible plugin.

Configure:

- host;
- TCP port.

### SDR modulation behavior

When the satellite or profile changes, the RX modulation from the active **Doppler.SQF or SatNOGS profile** is sent once with the first tuning operation.

After that, Kepler Orbit updates **frequency only**.

This intentionally allows the operator to change USB/FM/CW/LSB etc. manually in SDR software without Kepler Orbit forcing the modulation back every Doppler update.

---

## 4. ROTATOR

Kepler Orbit supports both direct GS-232B/Yaesu control and Hamlib `rotctld`.

### GS-232B / Yaesu

Connection methods:

- Wi-Fi / TCP;
- COM / USB serial;
- Bluetooth Classic through a Windows virtual COM port.

Supported controls include:

- connect/disconnect;
- position readback;
- STOP;
- P36 / P45 range modes;
- manual target;
- PARK;
- automatic tracking.

### Hamlib / rotctld

Choose:

```text
HAMLIB / rotctld
```

Kepler Orbit then communicates with the standard rotctld network service instead of implementing every physical rotator protocol itself.

Default rotctld TCP port:

```text
4533
```

Typical local configuration:

```text
HOST: 127.0.0.1
PORT: 4533
```

The actual rotator model, COM/USB connection and protocol are configured in Hamlib/rotctld.

Kepler Orbit uses the high-level operations needed for:

- AZ/EL readback;
- position commands;
- STOP;
- SAT tracking;
- SUN tracking;
- MOON tracking;
- PARK.

### Automatic tracking

The ROTATOR tab can track:

- current satellite;
- Sun;
- Moon.

`PARK AFTER LOS` returns the antenna system to the configured park position after loss of signal when enabled.

---

# AOS / LOS sound

When **AOS / LOS SOUND** is enabled, Kepler Orbit plays a generated PCM cue through the standard Windows audio output when a displayed satellite crosses the radio horizon.

The current sound design uses short tones followed by a longer final tone, with different final pitch direction for AOS and LOS.

No external WAV/MP3 files or special audio device are required.

---

# Settings and persistent files

User data is stored under:

```text
%APPDATA%\UA1CFM\KeplerOrbit.Windows\
```

Important files:

```text
settings.ini               program settings
satellites.tle             last saved TLE data
satnogs_transmitters.json  local SatNOGS cache, when used
```

`settings.ini` is a human-readable INI file and includes sections such as:

- WINDOW
- OBSERVER
- SATELLITES
- MAP
- PASSES
- ROTATOR
- TRANSCEIVER

The program stores window geometry, QTH, selected satellites, active satellite, display mode, map options, time display mode, rotator parameters, CAT settings, SDR settings and frequency-profile selections.

The Icom LAN password is stored as a DPAPI-protected value rather than plain text.

---

# Recommended first setup

A practical first-start sequence is:

1. Enter your **QTH / Observer** coordinates or Maidenhead locator.
2. Load or download a current TLE set.
3. Select satellites to display.
4. Calculate PASSES.
5. Import `Doppler.sqf` and/or load SatNOGS DB.
6. For each important satellite, select the desired transponder/profile once.
7. Configure transceiver CAT:
   - Icom COM, or
   - Icom LAN, or
   - OmniRig.
8. Optionally configure SDR output.
9. Optionally configure the rotator.
10. Enable AUTO DOPPLER.
11. Mark required passes in the PASSES **AUTO** column for unattended operation.

---

# Example unattended pass workflow

Assume several future passes are marked AUTO.

Before AOS:

- Kepler Orbit leaves the current equipment state unchanged.

At AOS:

- the marked satellite becomes current;
- the exact pass is selected;
- its saved profile is restored;
- transceiver RX/TX mode is initialized once;
- SDR RX mode is initialized once;
- initial Doppler-corrected frequency is sent;
- rotator tracking follows the current satellite if AUTO TRACK is enabled.

During the pass:

- Doppler frequencies continue to update;
- modulation is not repeatedly forced;
- the radar displays the selected pass;
- live AZ/EL remain current real-time values.

At LOS:

- Doppler operation for that pass ends naturally;
- optional PARK AFTER LOS can park the rotator;
- the satellite remains current until the next marked pass reaches AOS.

---

# Troubleshooting

## IC-9700 LAN: radio does not answer

Check:

- the radio answers `ping` at the configured IP;
- Network Control is enabled in the IC-9700;
- UDP 50001/50002 are configured as expected;
- Windows Firewall allows Kepler Orbit on the private network;
- another Icom network client is not interfering with the session;
- login and password match Network User settings.

## COM port is busy after OmniRig

Use **RELEASE OMNIRIG** before switching to direct CI-V. The program releases its OmniRig COM objects, but another external OmniRig client may still hold the physical serial port.

## Doppler profile shows TX missing

This is valid for an RX-only transmitter/profile. v0.1.99 sends RX normally and does not transmit a fake `0 Hz` TX value.

## SDR modulation changes back unexpectedly

For v0.1.99 mode is sent only once after satellite/profile selection. Afterwards the program should send frequency only. Manual mode changes in SDR software are therefore allowed.

## Satellite selected from PASSES shows another pass on radar

In v0.1.99 a double-click pins the exact clicked pass. AOS/MAX/LOS and the radar path belong to that pass, while AZ/EL remain live.

---

# Data sources and third-party components

- **SGP.NET 1.6.2** — SGP4/SDP4 orbit propagation.
- **Natural Earth 1:50m** — geographic map data, public domain.
- **SatNOGS DB** — optional transmitter data source.
- **SatPC32 Doppler.SQF** — optional user-selected read-only profile source.
- **OmniRig** — optional external CAT automation layer.
- **Hamlib rotctld** — optional external rotator-control backend.

See `THIRD_PARTY_NOTICES.txt` in the project for bundled notices and attribution information.

---

# Current v0.1.99 highlight — AUTO PASS

The key addition in v0.1.99 is the **AUTO** column in PASSES.

It turns the pass list into a simple unattended observation schedule: select the exact passes you want, leave the station running, and Kepler Orbit can promote each selected satellite to current at AOS, restore its profile and begin the already configured CAT/SDR/rotator workflow.

---

# Project status

Kepler Orbit for Windows is an actively developed amateur-radio project. Hardware behavior can depend on transceiver firmware, CAT profile, Windows serial/network configuration, SDR plugin and rotator controller implementation.

For station use, verify frequency direction, mode and rotator limits with your own equipment before leaving the station unattended.

---

## Author

**UA1CFM**

Copyright © UA1CFM
