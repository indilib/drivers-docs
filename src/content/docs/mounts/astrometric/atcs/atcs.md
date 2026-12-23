---
title: Astrometric ATCS
categories: ["mounts"]
description: INDI telescope driver for the Astrometric Telescope Control System (PrimeTCS-Ui and SkyWalker controllers) over USB serial or Ethernet.
thumbnail: ./atcs.webp
---

This driver controls a telescope that runs the Astrometric Telescope Control System (ATCS). It talks to a PrimeTCS-Ui controller, or the older SkyWalker, over USB serial or Ethernet. KStars/Ekos and StellarMate can then point the telescope, and change its settings, without Maestro or a Windows computer. Select **Astrometric ATCS** in the telescope section of your Ekos equipment profile.

This page describes driver version **1.18**.

In the INDI catalogue the manufacturer is **Astrometric**, the same name as DomePro2.

The driver covers the telescope only. The dome, focuser, rotator, and filter wheel that the same controller family can run are not part of it.

## Features

- GoTo, slew without tracking, Sync, and Abort, in JNow coordinates.
- A **KILL ALL MOTION** button that stops everything, including tracking.
- Manual north/south/east/west motion with five slew rates.
- Tracking on and off, with sidereal, solar, lunar, and custom rates.
- Park and Unpark. Marking the current position is **Current** on **Park Options** (Site Management). The park position is kept in the controller.
- Find Home, and alignment from home, from the last position, from a named starting position, or at a given altitude and azimuth.
- Sync as a calibration or as an align-from-target, chosen from the controller's alignment state.
- PEC on and off when **PEC Training** reads **Trained**.
- A drift trim that stages a corrected steps/rev count from a measured drift, then writes it from **Motors**.
- Soft limits, GoTo horizon, and meridian avoidance, readable and writable.
- Live status: alignment state, move mode, scope orientation, faults, limit lights, time to limit, velocities, GoTo progress, axis positions, autoguider inputs, supply voltage, and communication counters.
- Controller sites 1 to 7, the controller's own GPS, and UT1-UTC.
- The pointing model and refraction settings. **Pointing Terms** (`ATCS_POINTING_TERMS`) on the Pointing tab reads and writes the 31 pointing terms. **Refraction Source** can copy temperature and pressure from an INDI weather station. **Weather Pressure** says whether that pressure is local station pressure or sea-level pressure.
- Controller setup: motors, encoders, backlash, gearing, hard limits, and polarities, behind an arming switch. **Q Key** (`ATCS_Q_KEY`) assigns the hand-controller Q key and does not use that arm.
- The controller's Ethernet address, subnet, gateway, and ATCP passcode.
- Saving and loading settings files, either every telescope setting or the pointing parameters only.

Not supported:

- **Pulse guiding.** The controller has no timed-pulse command. Guide through the ST-4 cable into the controller's **AG** port.
- **Pier side and meridian flips.** The mount is reported as a fork. Turn meridian flips off in Ekos.
- **PEC training.** The driver can turn playback on and off. It cannot record a new PEC model.
- **Factory reset, the bootloader, and hard-limit override.** The driver never sends these.

## Requirements and installation

- INDI **2.0.9 or newer**. The driver is part of INDI Core.
- A PrimeTCS-Ui or SkyWalker controller on a USB port, or a PrimeTCS-Ui on the network.

Install INDI. The executable is `indi_atcs_telescope`, and **Astrometric ATCS** is in the Telescopes group. There is no separate driver package and no extra library.

> [!NOTE]
> Ubuntu 24.04's packaged INDI is 1.9.9, which is older than this driver. Use a current INDI build, such as StellarMate's packages or INDI built from source.

INDI does not install a udev rule for this controller. The USB id `0403:6015` is the FTDI FT-X id, and other devices use it too. The port is the usual `/dev/ttyUSB*` name. The account that runs INDI needs serial access, normally membership of the `dialout` group. A sample rule that also adds `/dev/atcs` is `99-atcs.rules` next to the driver sources. Install that rule only when no other FT-X device is on the machine.

## Connectivity

![Connection tab](./images/connection.webp)

### USB

1. Connect the controller's USB cable and power the controller.
2. On the **Connection** tab, set **Connection Mode** to **Serial** and select the port: `/dev/ttyUSB0` or `/dev/atcs` on Linux, `/dev/cu.usbserial-*` on macOS. Do not use `/dev/tty.usbserial-*` on macOS.
3. Leave the baud rate at **115200**.
4. Press **Connect** on Main Control.

### Ethernet

The controller speaks ATCP on TCP port 399. Its network settings are written over USB, so the first setup needs a USB connection:

1. Connect over USB.
2. On the Connection tab, set **IPv4 Address**, **Subnet**, **Gateway**, and **ATCP Passcode**, pressing **Set** on each. These rows can only be written while USB is the live connection. Each accepted value is also saved in the driver's configuration. The passcode is stored in plain text.
3. Power-cycle the controller. It does not answer on the new address until it restarts.
4. Set **Connection Mode** to **Network**, with **Connection Type** **TCP**. The driver copies **IPv4 Address** into **Server** and leaves the port at 399, so the address is entered only once.
5. Press **Connect** on Main Control.

The driver refuses a TCP connection when the passcode is empty or is the factory value `0xFFFF0000`. Changing **Connection Mode** closes whichever port is still open. While Ethernet is idle, the driver keeps the link alive and reconnects if the socket drops.

> [!WARNING]
> **ATCP Passcode** is stored in plain text in the INDI configuration, usually `~/.indi/Astrometric ATCS_config.xml`, and in the read-write property. The element label is **Passcode (plain text)**. Anyone who can read the config file or the property can read the passcode. The controller has no separate secret store for it. Treat the config file as sensitive.

| Row | What it does |
| --- | --- |
| Driver Info | The driver name, executable, version, and interface. |
| Connection Mode | **Serial** (USB) or **Network** (Ethernet). |
| ATCP Passcode | The passcode the controller expects on Ethernet, in hexadecimal, for example `0xFFFF0001`. The element is labelled **Passcode (plain text)** because the value is saved in plain text. |
| IPv4 Address, Subnet, Gateway | The controller's network settings. Written over USB only. |
| Server | The address and port used for a Network connection. |
| Connection Type, LAN Search | INDI's network options. Use **TCP**. |

### On connect and disconnect

On connect the driver reads the firmware version and the controller's current state. It refuses a controller whose firmware reads `0.00.000`, which means the controller has not been programmed. A connect on serial or on TCP also clears the weather tracking state used by **Auto (Weather)**, so the next valid weather reading is sent immediately.

On disconnect the driver stops manual motion and puts back the coordinate format, epoch, command timeout, and packet checking it found at connect. Tracking and a GoTo in progress carry on unless **On Disconnect** on the Options tab is set to stop motion. If the link drops, the driver keeps trying until the controller answers, then stops any manual motion that was running.

## Operation

The driver's tabs, in the order KStars shows them, are Main Control, Connection, Options, Motion Control, Site Management, ATCS, ATCS Limits, ATCS Status, Pointing, and ATCS Setup. Most rows appear when you connect.

### Main Control

![Main Control tab](./images/main_control.webp)

Enter JNow coordinates in **Eq. Coordinates** and choose **Track**, **Slew**, or **Sync** in **On Set**, as with any INDI mount. **Track** finishes the GoTo with tracking on. **Slew** leaves the mount without tracking.

> [!IMPORTANT]
> A controller that is not aligned refuses GoTo and limits manual motion to slew rates 1 and 2. **Eq. Coordinates** is then in Alert, even when the numbers are the last position the driver read. Align first, using one of the **Align** buttons or a Sync on a known star. The **Alignment** row shows the current state. Changing steps/rev clears that alignment. See [Drift trim](#drift-trim).

| Row | What it does |
| --- | --- |
| Connection | Connects to and disconnects from the controller. |
| On Set | What happens when you set **Eq. Coordinates**: GoTo then track, GoTo without tracking, or Sync. |
| Eq. Coordinates | The telescope's position, and the target for a GoTo or Sync. |
| Abort Motion | Stops a GoTo, park, home seek, and manual motion. Tracking keeps running. If the mount is still moving after two seconds, the driver stops all motion. |
| Track Mode | Sidereal, Solar, Lunar, or Custom. |
| Tracking | Turns tracking on or off. |
| Track Rates | The custom rate. The elements are **RA (arcsecs/s)** and **DE (arcsecs/s)**. The offset from sidereal is limited to ±1,000,000 arcseconds per hour. |
| Find home | Slews to the home index without aligning. The button is **Find home**. Allowed while parked, and unparks when the seek finishes. |
| Parking | **Park(ed)** slews to the park position stored in the controller. **UnPark(ed)** aligns from the last position if the alignment is not complete, then starts sidereal tracking. |
| KILL ALL MOTION | Stops all motion, tracking included. The track rate becomes Drift. |
| Move Mode | What the controller is doing, for example Track/Drift or a GoTo. |
| Scope Orientation | Primary or Secondary side, as the controller reports it. |
| Alignment | NotAligned with a yellow light, or Preliminary or Complete with a green light. |
| Fault | The controller's top active fault, or None. |
| GoTo Progress | How far the current GoTo has gone, in percent. |
| Horizontal Coords | **Alt (dd:mm:ss)** and **Az (dd:mm:ss)**. |
| Align | The four alignment buttons in the next table. |
| Starting Position | The position **Align from starting position** uses. The choices are None, Due east, Due west, At the pole on the meridian, At zenith, Due north, and Due south. |
| Align Alt/Az, Align at Alt/Az | **Alt (dd:mm:ss)** and **Az (ddd:mm:ss)**. Press **Set**, then press **Align at this Alt/Az**. This gives a complete alignment, which can be less precise than a star. |

| Align button | What it does |
| --- | --- |
| Find home and align | Seeks the home index, then aligns from home. Allowed while parked, and unparks when it succeeds. |
| Align from home (already at home) | Aligns from home without moving. Only works when the controller reports that it is at home. |
| Align from last position | Aligns from the position the controller last recorded. Use it when the telescope has not been moved since. |
| Align from starting position | Aligns from the **Starting Position**. This gives a Preliminary alignment. |

> [!NOTE]
> The Ekos Mount tab does not show the Find home button for this driver. Use Main Control in the INDI Control Panel.

### Motion Control

![Motion Control tab](./images/motion.webp)

| Row | What it does |
| --- | --- |
| Motion N/S, Motion W/E | **North** / **South** and **West** / **East**. The telescope moves while the button is held. |
| Reverse | **North/South** and **West/East** checkboxes. |
| Slew Rate | A list of **1x**, **2x**, **3x**, **4x**, and **5x**. The numeric rates for those steps are on **Velocities ("/s)**. |
| Slew Target | The last GoTo target, **RA (hh:mm:ss)** and **DEC (dd:mm:ss)**. |
| Mount Type | **ALTAZ**, **Fork (Eq)**, or **GEM**. This driver reports **Fork (Eq)**. |
| PEC Playback | **PEC OFF** or **PEC ON**. The driver refuses **PEC ON** unless **PEC Training** reads **Trained**. |
| Velocities ("/s) | Read-only. Elements **View 1 (")**, **View 2 (")**, **View 3 (")**, **View 4 (")**, **VelMax X (")**, and **VelMax Y (")**, in arcseconds per second. |
| AG Guide Rate | The ST-4 guide rate. The element is **Guide (")**. |
| View Motion | Read-only. Element **View**. One line for the handpaddle view, mirror, invert, and slew. |
| Cons Approach | **Yes** or **No**. When Yes, every GoTo finishes from the same declination direction to take up backlash. |
| Approach Dec | **North** or **South**. |
| Approach Offset | How far past the target the approach starts. The element is **Offset (arcmin)**, from 1 to 60. |
| GoTo Orientation | **Primary**, **Secondary**, **Current**, or **Fastest**. |
| GoTo Blocks AG | **Yes** or **No**. Whether the autoguider inputs are ignored during a GoTo. |
| PEC Training | Read-only. Element **Status**. **Trained** when the controller has a PEC model, **Not trained** when it does not, and a dash when the driver has not read the answer yet. |

### Options

![Options tab](./images/options.webp)

| Row | What it does |
| --- | --- |
| Polling | How often the driver reads the controller. The element is **Period (ms)**, from 200 to 5000. The default is 1000. |
| Configuration | **Load**, **Save**, **Default**, and **Purge**. The saved configuration includes the settings file paths, the network settings, the **Weather** device name, **Refraction Source**, and **Weather Pressure**. |
| Snoop devices | **GPS**, **DOME**, and **Weather** on `ACTIVE_DEVICES`. The GPS name is left blank on purpose, so an external GPS cannot change this mount's site or clock. Use the controller's own GPS, the **GPS** row on Site Management. The **DOME** name is the dome to watch, and **Dome Policy** still applies. **Weather** (`ACTIVE_WEATHER`) is the connected INDI weather driver's name, for example `WeatherFlow`. |
| Dome Policy | **Dome ignored** or **Dome locks**. |
| Time Policy | **Read controller** (default) leaves the controller clock alone. **Push to controller** sets it from the client. |
| Location Policy | **Read controller** (default) keeps the controller's site. **Push to selected site** writes the client's latitude and longitude to the selected site. |
| On Disconnect | **Keep tracking and GoTo** (default) or **Stop motion on disconnect**. |
| Joystick | **Enable** or **Disable**. |
| Snoop Joystick | The joystick device name. The element is **Device**. |

### Site Management

![Site Management tab](./images/site.webp)

Time and location are read from the controller by default, so a client cannot overwrite the observatory's configuration. Change this with **Time Policy** and **Location Policy** on the Options tab.

| Row | What it does |
| --- | --- |
| UTC | **UTC Time** and **UTC Offset**. Press **Time** to send them. They are written to the controller only when **Time Policy** is **Push to controller**. |
| Scope Location | **Lat (dd:mm:ss.s)**, **Lon (dd:mm:ss.s)**, and **Elevation (m)**. While **Location Policy** is **Read controller**, a latitude or longitude sent by a client is ignored. |
| Park Options | **Current**, **Default**, **Write Data**, and **Purge Data**. **Current** stores the current position as the park position. It sends the controller's mark-park command and needs a completed alignment. The mount must be idle or tracking. **Default** does not apply a built-in park position: this controller keeps the park position itself. |
| Controller Site | The controller's site as it reports it, with a signed longitude. Read-only. |
| Controller Time | The controller's clock and date format. Read-only. |
| GPS Time, GPS Position | Whether the controller takes its time and its position from its own GPS receiver. Shown only on controllers with GPS. On a permanent observatory, turn **GPS Position** on only for the initial setup, then leave it off, so later GPS position updates do not invalidate the controller's alignment. |
| GPS | Read-only. Elements **Status**, **Time source**, **Position source**, **GPS latitude**, **GPS longitude**, and **Elevation above sea level**. This is the controller's built-in GPS, not a snooped device. |
| Park Axial | **Park X (deg)** and **Park Y (deg)**. Marking the current position with **Current** on **Park Options** is the recommended way to set it. |
| Site | A list of the controller's seven stored sites, **Site 1** through **Site 7**. |
| Site Name, Site Place | The selected site's name, latitude, east longitude, and time zone. **Site Place** elements are **Latitude (deg)**, **Longitude east (deg)**, and **Timezone (h east)**. |
| UT1-UTC | The UT1 correction in seconds. The element is **UT1-UTC (s)**, from −1 to +1. |

INDI stores longitude as 0 to 360 degrees east, so 119° W shows as 241° in **Scope Location**. **Controller Site** and **Site Place** show the signed value. The controller has no elevation command. While GPS position is on, elevation follows the GPS height. With GPS position off, elevation can be edited.

### ATCS

![ATCS tab](./images/atcs.webp)

| Row | What it does |
| --- | --- |
| Sync Mode | **Auto** aligns from the target unless the alignment is Complete, and calibrates when it is. **Calibrate only** and **Align only** force one or the other. |
| Verify Prompt | The question the controller is asking. The element label is **Prompt from Controller**. Read-only. |
| Verify Answer | **OK** or **Cancel**. The driver never answers for you. |
| Verify Timeout | How long an unanswered question waits before the driver sends Cancel. The element label is **Send Cancel after (s)**, from 5 to 600 seconds. |
| Controller | The controller model and firmware version. |
| Link | The state of the link to the controller. |
| Controller Message | The last status message from the controller. The element is **Last message**. |
| Mount | The alignment and mount type, and whether each axis has an encoder. |
| Home | Whether the home index has been discovered, whether the mount is at home, and any home error. |
| Home Index | The home index position of each axis, **Index X (deg)** and **Index Y (deg)**. |
| Home Timeout | How long a home index seek may take. The element is **Timeout (s)**, from 10 to 180. The time starts when the slew to the home anchor ends. |
| Home Direction X, Home Direction Y | Which way each axis seeks the home index. |
| Alignment Type | Polar or AltAz. |
| Cal Blocking | While Yes, a Sync that would calibrate is refused. |
| Fault Clear Arm, Clear Event Faults | Clears latched stall, overcurrent, and overspeed faults. The arm choices are **Not armed** and **Arm clear**. The clear button is **Clear stall/overcurrent/overspeed**. Select **Arm clear** first. |
| Void Align Arm, Void Alignment | Discards the alignment. The arm choices are **Not armed** and **Arm void**. The button is **Void alignment**. Select **Arm void** first. |
| Discover Confirm, Home Discover | Finds the home index positions. The telescope must be aligned. On **Discover Confirm**, select **I am at the telescope** first, and only when you are. The other choice is **Not at the telescope**. The discover button is **Discover home indexes**. |
| LED Brightness | The controller's LED level, 0 to 8. The element is **Level (0-8)**. |

### ATCS Limits

![ATCS Limits tab](./images/atcs_limits.webp)

| Row | What it does |
| --- | --- |
| Soft Limit | The soft limit the mount has reached, or None. The element is **Soft limit**. |
| Time To Limit | The time left before tracking reaches the east or west soft limit. The element is **Seconds to E/W limit**. |
| Limit Status | Lights labelled **Down soft**, **Up soft**, **East/West soft**, **Meridian warn**, **Hard RA**, **Hard Dec**, **Axial east**, **Axial west**, **Axial up**, and **Axial down**. Green is clear and red means that limit has been reached. |
| Soft Limits | **East (deg)**, **West (deg)**, **Down (deg)**, **Up (deg)**, **Up enabled**, **Meridian warn (deg)**, and **GoTo horizon (deg)**. |
| Meridian Avoidance | None, Lower, or Full(GEM). |

> [!WARNING]
> Soft limits protect the telescope. Change them only when you know the safe range of your mount. The driver refuses limit changes while the mount is moving. The controller does not enforce soft limits until it is aligned.

### ATCS Status

![ATCS Status tab](./images/atcs_status.webp)

All rows on this tab are read-only.

| Row | What it shows |
| --- | --- |
| Motor Steps | Motor steps per revolution, **Steps/rev X** and **Steps/rev Y**. This is the controller's live count. The number you edit is on ATCS Setup, under **Motors**. |
| Axial Position | Each axis's angle in degrees and velocity in arcseconds per second: **Axial X (deg)**, **Axial Y (deg)**, **Vel X ("/s)**, **Vel Y ("/s)**. |
| Pointing Model | Whether DynaCorr and refraction correction are on. |
| Refraction Inputs | The pressure and temperature used for refraction. **Auto (Weather)** updates this row when it writes the controller. With **Sea-Level (QNH)** selected, the pressure here is the converted station pressure. |
| Supply | The controller's supply voltage. |
| Autoguider Inputs | The live state of the AG port's Up, Down, Left, and Right inputs, as four digits. The element is **UDLR**. |
| Comms Counters | Commands sent, and counts of extraneous and overlapped characters, overflows, overruns, framing errors, and timeouts. |

### Pointing

![Pointing tab](./images/pointing_1.webp)

![Pointing tab, scrolled](./images/pointing_2.webp)

| Row | What it does |
| --- | --- |
| Pointing File | The path of the pointing-only file. The element is **File**. |
| Pointing Params | **Save pointing parameters** or **Load pointing parameters**. |
| Refraction | **Refraction enabled**, **Pressure**, **Temperature**, and **DynaCorr enabled**. Use 1 for on and 0 for off. **Manual** on **Refraction Source** leaves these values as you type them. Pressure is written as `PSrp` (`DDDD.DDmb`, for example `1013.25mb`) and temperature as `PSrt` (`sDD.DdegC`). |
| Refraction Source | **Manual** (default) or **Auto (Weather)**. The property is `ATCS_REFRACTION_SOURCE`. Saved with the driver configuration. |
| Weather Pressure | **Station (Local)** (default) or **Sea-Level (QNH)**. The property is `ATCS_WEATHER_PRESSURE_TYPE`. Saved with the driver configuration. |
| Pointing Terms | The 31 DynaCorr pointing-model terms. Read and write. The property is `ATCS_POINTING_TERMS`. |

Writes on this tab are refused while the mount is moving.

**Pointing Terms** (`ATCS_POINTING_TERMS`) is a read/write (`IP_RW`) number property. A remote INDI client reads and writes the pointing coefficients directly over the INDI protocol. The 31 elements are **IX**, **IY**, **SX**, **SY**, **YX**, **YXD**, **OY**, **FF**, **SA**, **SH**, **FL**, **FS**, **FT**, and the periodic X, Y, U, and V frequency, magnitude, and phase terms (**X1F**, **X1M**, **X1P**, and the same three for X2, Y1, Y2, U1, and V1). On the Pointing tab those elements are **Index X (")**, **Index Y (")**, **Scale X**, **Scale Y**, **Y non-perp**, **Y dynamic non-perp**, **Optical non-perp**, **Fork flexure**, **Pole angle**, **Pole horizontal**, **Flop**, **Tube flexure sin**, **Tube flexure tan**, and the periodic X, Y, U, and V frequency, magnitude, and phase terms. Index, scale, non-perpendicularity, flexure, pole, and flop terms run from −10000 to 10000. Frequency terms run from 1 to 20, magnitude terms from 0 to 900, and phase terms from −180 to 180.

A write is refused while the mount is moving or the driver is disconnected. The property is set to `IPS_ALERT` and no setter is sent. Before any setter is sent, every element is checked against its catalog range. A value outside its range is refused the same way: the property is set to `IPS_ALERT` and nothing is sent.

Values that pass are sent with the catalog setters (`PSix`, `PSiy`, and the rest). Each term is formatted in fixed point before it is sent. Index, scale, non-perpendicularity, flexure, pole, flop, magnitude, and phase terms use one decimal place. Frequency terms use two. Those are the steps the controller stores: 0.1 for those terms, and 0.01 for a frequency. If a setter is refused partway through the write, the driver puts every term already sent back to its previous value, and the property is set to `IPS_ALERT`.

After the setters, the driver reads the getters back. Success publishes `IPS_OK`. A failed setter or a failed read-back publishes `IPS_ALERT` and logs an error.

**Pointing File** (`ATCS_POINTING_FILE`) and **Pointing Params** (`ATCS_POINTING_FILE_ACTION`) are the pointing-file path and its save and load buttons. Loading a pointing file updates **Pointing Terms**.

**Refraction Source** (`ATCS_REFRACTION_SOURCE`) is **Manual** by default. **Manual** keeps the pressure and temperature you enter on **Refraction**. **Auto (Weather)** snoops `WEATHER_PARAMETERS` from the driver named in **Weather** (`ACTIVE_WEATHER`). `WEATHER_TEMPERATURE` in °C is written with `PSrt`. `WEATHER_PRESSURE` in hPa/mbar is written with `PSrp`. If the weather driver publishes `WEATHER_BAROMETER` instead (Vantage, MBox), that element is used. Pressing **Set** on **Refraction** (`ATCS_REFRACTION_SET`) to apply manual temperature and pressure values while **Auto (Weather)** is selected switches **Refraction Source** to **Manual** (a rejected write or a write while the mount is moving leaves **Auto (Weather)** selected).

**Weather Pressure** (`ATCS_WEATHER_PRESSURE_TYPE`) is on the Pointing tab and is saved with the driver configuration. **Station (Local)** is the default. It sends the snooped pressure directly as local station pressure. A WeatherFlow Tempest reports local station pressure, so leave **Station (Local)** selected. **Sea-Level (QNH)** converts sea-level or relative pressure to local station pressure before `PSrp`, using the mount's site elevation. That elevation is **Elevation (m)** on **Scope Location** (`GEOGRAPHIC_COORD`), in meters. The conversion is the troposphere barometric formula:

```text
P_station = P_sealevel * (1 - 0.0065 * h / T_0)^5.25588
```

`h` is the site elevation in meters. `T_0` is the sea-level temperature in kelvin. When a snooped site temperature `T_site` (in K) is available, `T_0 = T_site + 0.0065 * h`. When no temperature is available, the ISA standard sea-level temperature, 288.15 K, is used directly. The 100 to 1500 hPa check applies to this station pressure, after the conversion.

Weather drivers that report sea-level or relative pressure should use **Sea-Level (QNH)**, with an accurate site elevation. That includes Davis Vantage, AAG Solo, OpenWeatherMap, and indi-duino. Using sea-level pressure at elevation overstates atmospheric refraction, about 25% at 2000 m. When **Sea-Level (QNH)** is selected and the site elevation is 0 m, the formula leaves the value unchanged, and the driver warns that the sea-level pressure is being used as station pressure. Switching between **Station (Local)** and **Sea-Level (QNH)** clears the weather tracking state. In **Auto (Weather)**, a weather sample already received is sent again using the newly selected type.

Manual **Refraction** writes and automatic weather writes use the same controller formats. Pressure (`PSrp`) is `DDDD.DDmb`, for example `1013.25mb`. Temperature (`PSrt`) is `sDD.DdegC`.

The first valid sample after you select **Auto (Weather)** is sent immediately. Later updates are sent at most once every 5 minutes, and only when temperature has changed by at least 0.5 °C or pressure by at least 1 hPa. A sample in Alert (`IPS_ALERT`) or Busy (`IPS_BUSY`), a value that is not a number, a station pressure outside 100 to 1500 hPa, or a temperature outside −60 to 60 °C is ignored. An invalid reading does not replace the controller's settings. An automatic update is also skipped while the mount is moving.

The driver ingests weather samples only from `setNumberVector` updates in state `Ok`. An initial `defNumberVector`, including `WeatherInterface`'s all-zero startup state, is ignored, and a `Busy` update is ignored as well. Those zeros never overwrite the controller's temperature or pressure, and they never start the 5-minute rate limit. If the weather station disconnects and deletes `WEATHER_PARAMETERS`, the cached sample is cleared.

Connecting again, on serial or on TCP, clears the weather tracking and deadband state. The next valid reading is sent immediately.

### ATCS Setup

![ATCS Setup tab](./images/atcs_setup_1.webp)

![ATCS Setup tab, scrolled](./images/atcs_setup_2.webp)

These are commissioning settings. The rows appear in this order:

1. **Setup Arm**
2. **Settings File**
3. **All Settings** (Load and Save)
4. **Q Key** (`ATCS_Q_KEY`)
5. **Motors**
6. **Drift Trim**
7. **Drift Result**
8. **Encoders**
9. **Backlash**
10. **Gearing**
11. **Hard Limits**
12. **Motor polarity X**
13. **Motor polarity Y**
14. **Y polarity valid in**
15. **Encoder polarity X**
16. **Encoder polarity Y**

> [!CAUTION]
> Wrong values here can drive the telescope into its mechanical stops. Every write on this tab needs **Setup Arm** set to **Arm setup writes**, and is refused while the mount is moving, except **Q Key** (`ATCS_Q_KEY`). Assigning the hand-controller key does not move the mount, so **Q Key** does not need Setup Arm and is accepted while the mount is slewing. Setup Arm stays armed until you switch it off or the driver disconnects. The choices are **Not armed** and **Arm setup writes**.

| Row | What it does |
| --- | --- |
| Setup Arm | Allows writes on this tab, other than **Q Key**, and a full settings load. |
| Settings File, All Settings | The path, then **Save all settings** and **Load all settings**. See [Settings files](#settings-files). |
| Q Key (`ATCS_Q_KEY`) | The function the PrimeTCS hand-controller Q key runs. It reads and writes slot 1 (`KGq1` / `KSq1`). The choices are the 24 Maestro Q-key functions: CalFromEnc, CalFromLastGoTo, DriftToggle, FocusPulseToggle, GoToAnchor, GoToLast, GoToPark, Hunt, InvertToggle, Mark, MarkReturn, MirrorToggle, Momentary1, Momentary2, Momentary3, Nothing, OneShot, Return, TimeStamp, TrackLockOn, Toggle1, Toggle2, Toggle3, and Wobble. The controller stores the assignment. Saving the INDI configuration leaves it unchanged, and loading that configuration does not write it back. Only slot 1 is exposed. The driver does not send `KGq2`–`KGq7`, `KSq2`–`KSq7`, or `KEqk`. Hardware-dependent Q-key functions, such as `FocusPulseToggle` when no Astrometric focuser is configured on the mount, may be rejected by the controller. The driver then leaves the current Q-key assignment unchanged and reports an alert. |
| Motors | **Steps/rev X**, **Steps/rev Y**, **VelMax X ("/s)**, **VelMax Y ("/s)**, **AccelMax X ("/s^2)**, and **AccelMax Y ("/s^2)**. The left-hand steps/rev number is always the controller's real count. See [Drift trim](#drift-trim) before you change steps/rev. |
| Drift Trim | The measured drift, in arcsec/min. See [Drift trim](#drift-trim). |
| Drift Result | The steps/rev count that **Set** on **Motors** will write. See [Drift trim](#drift-trim). |
| Encoders | Encoder on or off and counts per revolution for each axis, the calibration disparity, and the track-lock settings. |
| Backlash | Backlash compensation on or off, burst rate, and magnitude for each axis. |
| Gearing | The X gear period, and the gear index, its hysteresis, and its gate. |
| Hard Limits | The east, west, up, and down hard-limit angles, and whether each limit is on. |
| Motor polarity X and Y, Y polarity valid in, Encoder polarity X and Y | The direction of each motor and encoder. |

On this tab and the Pointing tab, a value of 1 means Yes and 0 means No.

## Drift trim

Drift trim turns a measured tracking error into a new steps/rev count. **Set** on **Drift Trim** only stages the new steps/rev count, shown in **Drift Result**. The write happens later, when you press **Set** on **Motors**.

The two fields are **RA/X arcsec/min** and **DEC/Y arcsec/min**.

### Sign

A positive number means the mount tracks **fast**. On the RA axis, fast tracking makes the stars drift east and the plate-solved RA **decrease**. The rate is RA-axis arcseconds per minute: 15 times the change in seconds of RA. Do not multiply by cos(Dec).

A negative number means the mount tracks slow.

The same sign is used for Dec: positive means that axis is running fast. On an equatorial mount, Dec drift is usually polar misalignment, not the gearing. Polar-align before you trim Dec. See [Measuring the drift](#measuring-the-drift).

### What Set on Drift Trim does

The driver reads the controller's current steps/rev and computes

```text
f = drift / (15.041067 × 60)
new count = round(controller / (1 + f))
```

`15.041067` is the sidereal rate in arcseconds per second. A positive drift makes `f` positive, so the new count is smaller and the axis runs faster.

Rules:

- The new **Set** replaces any previous proposal. It does not stack on top of it.
- A zero drift, or a drift that rounds to the same count, clears the proposal.
- A drift that would move the count outside 1000 to 99999998, or by more than 5 percent, is refused. Exactly 5 percent is allowed. The previous proposal is left as it was.
- You can compute the proposal while the mount is tracking. You cannot write it until the mount is parked or idle.

### Drift Result

**Drift Result** has one line for X and one for Y.

- Nothing waiting: `-`
- A count waiting: `Staged X: 48,128,695 (now 48,384,000)`

The first number is the count that will be written. The number after **now** is the controller's current count. Y uses the same shape.

The light on the row:

| Light | Meaning |
| --- | --- |
| Busy (yellow) | At least one axis has a staged count. |
| Idle | Nothing is staged. This is also the state after a successful write, a zero drift, or a disconnect. |
| Alert (red) | The last attempt to write a staged count was refused, for example because Setup Arm was off or the mount was not parked or idle. |

### Writing the count

1. On **Setup Arm**, select **Arm setup writes**.
2. Park the mount, or leave it idle. Stop tracking, slewing, and GoTo.
3. On **Motors**, leave the steps/rev spin box showing the controller's current count if you want the staged value. Type a different whole number if you want that number instead. A typed number wins.
4. Press **Set** on **Motors**.

The left-hand number then updates to whatever the controller reports. The controller keeps the new steps/rev across a power cycle. The write clears the controller's alignment. **Alignment** on Main Control is read again immediately and will show **NotAligned**. Align on a star before the next GoTo.

Steps/rev must be a whole number from 1000 to 99999998, and within 5 percent of the count the controller already has.

## Measuring the drift

Use two plate solves of the same field, with guiding off, so the drift is the mount's tracking and not the guider.

1. Polar-align first if you care about Dec. Dec drift on an equatorial mount is mostly polar misalignment.
2. Pick a field near the meridian and the celestial equator, well above the horizon, so refraction is small.
3. Start sidereal tracking. Turn guiding off.
4. In Ekos **Align**, run a solve only. Do not sync. A sync would change the pointing model between the two solves.
5. Write down the solved RA, the solved Dec, and the time.
6. Wait a fixed interval. Ten to twenty minutes is a practical start. A longer wait makes the rate more precise.
7. Solve again, still with no sync. Write down the new RA, Dec, and time.

RA drift in arcseconds per minute is

```text
(RA2 − RA1, in seconds of time, × 15) / minutes elapsed
```

That formula is negative when the solved RA fell. A falling solved RA means the mount is tracking fast, so you enter the **positive** number in **RA/X arcsec/min**. A rising solved RA means the mount is tracking slow, so you enter a negative number.

Do not multiply by cos(Dec). The field wants RA-axis arcseconds, which are already 15 times the seconds of RA.

Repeat the pair of solves two or three times and average the values you will type in. One noisy solve can move the steps/rev by more than the real error.

Dec drift is `(Dec2 − Dec1, in arcseconds) / minutes`. Do not put a large Dec number into **DEC/Y arcsec/min** until polar alignment is good and you have a reason to believe the Dec gearing is the cause.

### Worked example

First solve: RA 06h 42m 05s at 22:00:00.

Second solve: RA 06h 41m 54s at 22:34:28.

The solved RA fell by 11 seconds of time. That is `11 × 15 = 165` RA-axis arcseconds. The wait was 34 minutes and 28 seconds, which is `34 + 28/60 = 34.4667` minutes.

```text
165 / 34.4667 = 4.787 arcsec/min
```

The solved RA decreased, so the mount tracks fast. Enter **+4.787** in **RA/X arcsec/min**, not −4.787.

If the controller's steps/rev is 48,384,000, that drift stages **48,128,695**. **Drift Result** then reads:

```text
Staged X: 48,128,695 (now 48,384,000)
```

Press **Set** on **Motors**, with the spin box left on 48,384,000, while the mount is parked or idle and Setup Arm is on. Then align on a star before the next GoTo.

## Settings files

The driver reads and writes a settings-file text format, so a file saved here can be loaded again later.

| Tab | Controls | What is saved and loaded |
| --- | --- | --- |
| ATCS Setup | Settings File, then All Settings | All telescope settings. Load needs **Setup Arm**. |
| Pointing | Pointing File, then Pointing Params | The pointing parameters and nothing else |

Type the path of the file and press **Set**, then press **Save** or **Load**. The path is on the computer that runs the driver. The defaults are `~/.indi/ATCS_pointing.txt` and `~/.indi/ATCS_settings.txt`. Save creates the folder if it is missing. The paths are kept when you save the driver configuration on the Options tab.

Loading follows these rules:

- Only the telescope section of the file is read.
- A file with a line the driver does not recognise is refused, and nothing is sent. On the Pointing tab, so is a file with any line that is not a pointing parameter.
- Only values that differ from the controller's are sent. If the controller still refuses a value after a second try, every value already sent is put back.
- A load is refused while the mount is moving. Loading every setting also needs **Setup Arm**.
- Loading the pointing parameters updates **Pointing Terms** (`ATCS_POINTING_TERMS`).
- After loading every setting, disconnect and connect again so all tabs show the new values.

Saving will not overwrite a file that is not a settings file.

## Troubleshooting

- **No USB connection:** check that the port is the controller's FTDI device and the baud rate is 115200, and check that your account can open serial ports.
- **No Ethernet connection:** check that the passcode is set and is not `0xFFFF0000`, that **Server** shows the controller's address and port 399, and that the controller was power-cycled after its network settings changed.
- **GoTo refused:** the controller is not aligned, the mount is parked, or the target is outside the soft limits or below the GoTo horizon. Check **Alignment** on Main Control and the lights on ATCS Limits. A steps/rev write clears the alignment.
- **Coordinates in Alert:** the controller is not aligned. Align or Sync on a known star.
- **Manual motion is slow:** the controller is not aligned, so the driver allows slew rates 1 and 2 only.
- **Drift Result stays red:** the staged count was not written. Arm setup writes, park or stop the mount, and press **Set** on **Motors** again.
- **A setting is refused:** stop the mount first. For the ATCS Setup tab, select **Arm setup writes** on **Setup Arm**. **Q Key** (`ATCS_Q_KEY`) does not need the arm and is accepted while the mount is slewing.
- **"Internal error" from the controller:** the driver stops sending commands. Power-cycle the controller and reconnect.

## Tested configuration

On a PrimeTCS-Ui with firmware 4.00.103, the full set of telescope-control commands was run over USB and over Ethernet. Writing steps/rev was shown to clear the alignment.

## License

The driver is licensed under **LGPL-2.1-or-later**.
