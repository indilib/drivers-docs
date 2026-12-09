---
title: Astrometric ATCS
categories: ["mounts"]
description: INDI telescope driver for the Astrometric Telescope Control System (PrimeTCS-Ui and SkyWalker controllers) over USB serial or Ethernet.
thumbnail: ./atcs.webp
---

This driver controls a telescope that runs the Astrometric Telescope Control System (ATCS). It talks to a PrimeTCS-Ui controller, or the older SkyWalker, over USB serial or Ethernet. KStars/Ekos and StellarMate can then point the telescope, and change its settings, without Maestro or a Windows computer. Select **Astrometric ATCS** in the telescope section of your Ekos equipment profile.

In the INDI catalogue the manufacturer is **Astrometric**, the same name as DomePro2.

The driver covers the telescope only. The dome, focuser, rotator, and filter wheel that the same controller family can run are not part of it.

## Features

- GoTo, slew without tracking, Sync, and Abort, in JNow coordinates.
- A **KILL ALL MOTION** button that stops everything, including tracking.
- Manual north/south/east/west motion with five slew rates.
- Tracking on and off, with sidereal, solar, lunar, and custom rates.
- Park and Unpark. Marking the current position is **Current** on **Park Options** (Site Management), not a third switch on **Parking**. The park position is kept in the controller.
- Find Home, and alignment from home, from the last position, from a named starting position, or at a given altitude and azimuth.
- Sync as a calibration or as an align-from-target, chosen from the controller's alignment state.
- PEC on and off when a PEC model has already been trained.
- Soft limits, GoTo horizon, and meridian avoidance, readable and writable.
- Live status: alignment state, move mode, scope orientation, faults, limit lights, time to limit, velocities, GoTo progress, axis positions, autoguider inputs, supply voltage, and communication counters.
- Controller sites 1 to 7, GPS time and position switches, and UT1-UTC.
- The pointing model and refraction settings.
- Controller setup: motors, encoders, backlash, gearing, hard limits, and polarities, behind an arming switch.
- The controller's Ethernet address, subnet, gateway, and ATCP passcode.
- Saving and loading Maestro settings files, either every telescope setting or the pointing parameters only.

Not supported:

- **Pulse guiding.** The controller has no timed-pulse command. Guide through the ST-4 cable into the controller's **AG** port.
- **Pier side and meridian flips.** The mount is reported as a fork. Turn meridian flips off in Ekos.
- **PEC training.** Train the model in Maestro.
- **Factory reset, the bootloader, and hard-limit override.** The driver never sends these.

## Requirements and installation

- INDI **2.0.9 or newer**. The driver is part of INDI Core and is built and tested against INDI 2.2.5.
- A PrimeTCS-Ui or SkyWalker controller on a USB port, or a PrimeTCS-Ui on the network.

Install INDI. The executable is `indi_atcs_telescope`, and **Astrometric ATCS** is in the Telescopes group. There is no separate driver package and no extra library.

> [!NOTE]
> Ubuntu 24.04's packaged INDI is 1.9.9, which is older than this driver. Use a current INDI build, such as StellarMate's packages or INDI built from source.

INDI does not install a udev rule for this controller. The USB id `0403:6015` is the FTDI FT-X id, and other devices use it too. The port is the usual `/dev/ttyUSB*` name. The account that runs INDI needs serial access, normally membership of the `dialout` group. A sample rule that also adds `/dev/atcs` is `99-atcs.rules` next to the driver sources. Install that rule only when no other FT-X device is on the machine.

To run an INDI server by hand:

```bash
indiserver -v indi_atcs_telescope
```

## Connectivity

![Connection tab](./images/connection.webp)

> [!IMPORTANT]
> Close Maestro before connecting. The controller accepts one program on its USB link at a time.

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

On connect the driver reads the firmware version and the controller's current state. It refuses a controller whose firmware reads `0.00.000`, which means the controller has not been programmed.

On disconnect the driver stops manual motion and puts back the coordinate format, epoch, command timeout, and packet checking it found at connect. Tracking and a GoTo in progress carry on unless **On Disconnect** on the Options tab is set to stop motion. If the link drops, the driver keeps trying until the controller answers, then stops any manual motion that was running.

## Operation

The driver's tabs, in order, are Main Control, Motion Control, Connection, Options, Site Management, ATCS, ATCS Limits, ATCS Status, Pointing, and ATCS Setup. Most rows appear when you connect.

### Main Control

![Main Control tab](./images/main-control.webp)

Enter JNow coordinates in **Eq. Coordinates** and choose **Track**, **Slew**, or **Sync** in **On Set**, as with any INDI mount. **Track** finishes the GoTo with tracking on. **Slew** leaves the mount without tracking.

> [!IMPORTANT]
> A controller that is not aligned refuses GoTo, limits manual motion to slew rates 1 and 2, and shows the coordinates in Alert instead of a false 0/0. Align first, using one of the **Align** buttons or a Sync on a known star. The **Alignment** row shows the current state.

| Row | What it does |
| --- | --- |
| Connection | Connects to and disconnects from the controller. |
| On Set | What happens when you set **Eq. Coordinates**: GoTo then track, GoTo without tracking, or Sync. |
| Eq. Coordinates | The telescope's position, and the target for a GoTo or Sync. |
| Abort Motion | Stops a GoTo, park, home seek, and manual motion. Tracking keeps running. If the mount is still moving after two seconds, the driver stops all motion. |
| Track Mode | Sidereal, Solar, Lunar, or Custom. |
| Tracking | Turns tracking on or off. |
| Track Rates | The custom rate in arcseconds per second. The offset from sidereal is limited to ±1,000,000 arcseconds per hour. |
| Find home | Slews to the home index without aligning. Allowed while parked, and unparks when the seek finishes. |
| Parking | **Park** slews to the park position stored in the controller. **UnPark** aligns from the last position if the alignment is not complete, then starts sidereal tracking. There is no **SET PARK** switch on this row. |
| KILL ALL MOTION | Stops all motion, tracking included. The track rate becomes Drift. |
| Move Mode | What the controller is doing, for example Track/Drift or a GoTo. |
| Scope Orientation | Primary or Secondary side, as the controller reports it. |
| Alignment | NotAligned with a yellow light, or Preliminary or Complete with a green light. Read again after every align and sync. |
| Fault | The controller's top active fault, or None. |
| GoTo Progress | How far the current GoTo has gone, in percent. |
| Horizontal Coords | The telescope's altitude and azimuth. |
| Align | The four alignment buttons in the next table. |
| Starting Position | The position **Align from starting position** uses: None, DueEast, DueWest, AtPoleMeridian, AtZenith, DueNorth, or DueSouth. |
| Align Alt/Az, Align at Alt/Az | Enter an altitude and azimuth, press **Set**, then press **Align at this Alt/Az**. This gives a complete alignment, which can be less precise than a star. |

| Align button | What it does |
| --- | --- |
| Find home and align | Seeks the home index, then aligns from home. Allowed while parked, and unparks when it succeeds. |
| Align from home (already at home) | Aligns from home without moving. Only works when the controller reports that it is at home. |
| Align from last position | Aligns from the position the controller last recorded. Use it when the telescope has not been moved since. |
| Align from starting position | Aligns from the **Starting Position**. This gives a Preliminary alignment. |

> [!NOTE]
> The Ekos Mount tab does not show the Find home button for this driver. Use Main Control in the INDI Control Panel.

KStars draws every INDI button the same way, so a driver cannot colour one. **KILL ALL MOTION** is `ATCS_ESTOP` and its state is Alert.

### Motion Control

![Motion Control tab](./images/motion-control.webp)

| Row | What it does |
| --- | --- |
| View Motion | The handpaddle view settings: view mode, mirror, invert, and slew. Read-only. The row is defined only while the driver is connected. |
| Motion N/S, Motion W/E | Moves the telescope while the button is held. |
| Reverse | Reverses the north/south or west/east buttons. |
| Slew Rate | Five rates. Rates 1 to 4 are the controller's four view velocities, and rate 5 is its maximum velocity. |
| Slew Target | The last GoTo target. |
| Mount Type | Always **Fork (Eq)**. |
| PEC Playback | Turns PEC on or off. Only useful when **PEC Trained** is lit. |
| Velocities (arcsec/s) | The four view velocities and the maximum velocity of each axis. Read-only. |
| AG Guide Rate | The rate the controller uses for ST-4 guide inputs on the AG port, in arcseconds per second. |
| Consistent Approach | When Yes, every GoTo finishes from the same declination direction to take up backlash. |
| Consistent Approach Dec | The direction the approach finishes from: North or South. |
| Consistent Approach Offset | How far past the target the approach starts, 1 to 60 arcminutes. |
| GoTo Orientation | The scope orientation a GoTo uses: Primary, Secondary, Current, or Fastest. |
| GoTo Blocks AG | Whether the autoguider inputs are ignored during a GoTo. |
| PEC Trained | Lit when the controller has a PEC model. |

### Options

![Options tab](./images/options.webp)

| Row | What it does |
| --- | --- |
| Polling | How often the driver reads the controller, 200 to 5000 ms. The default is 1000 ms. |
| Configuration | Loads, saves, restores, or deletes the driver's saved configuration. The saved configuration includes the settings file paths and the network settings. |
| Snoop devices, Dome Policy, Joystick, Snoop Joystick | INDI's standard mount options. |
| Time Policy | **Read controller** (default) leaves the controller clock alone. **Push to controller** sets it from the client. |
| Location Policy | **Read controller** (default) keeps the controller's site. **Push to selected site** writes the client's latitude and longitude to the selected site. |
| On Disconnect | **Keep tracking and GoTo** (default) or **Stop motion on disconnect**. |

### Site Management

![Site Management tab](./images/site-management.webp)

Time and location are read from the controller by default, so a client cannot overwrite the observatory's configuration. Change this with **Time Policy** and **Location Policy** on the Options tab.

| Row | What it does |
| --- | --- |
| UTC | The time the client sends. It is only written to the controller when **Time Policy** is **Push to controller**. |
| Scope Location | The site latitude, longitude, and elevation. While **Location Policy** is **Read controller**, a latitude or longitude sent by a client is ignored. |
| Park Options | **Current** (`PARK_CURRENT` on `TELESCOPE_PARK_OPTION`) stores the current position as the park position. It sends the controller's mark-park command and needs a completed alignment. The mount must be idle or tracking. **Default** does not apply a built-in park position: this controller keeps the park position itself. |
| Controller Site | The controller's site as it reports it, with a signed longitude. Read-only. |
| Controller Time | The controller's clock and date format. Read-only. |
| GPS Time, GPS Position | Whether the controller takes its time and its position from its GPS receiver. Shown only on controllers with GPS. |
| GPS | The GPS status, time and position sources, GPS latitude and longitude, and elevation. Read-only. |
| Park Axial | The park position as axis angles. Marking the current position with **Current** on **Park Options** is the recommended way to set it. |
| Site | Selects one of the controller's seven stored sites. |
| Site Name, Site Place | The selected site's name, latitude, east longitude, and time zone. |
| UT1-UTC | The UT1 correction in seconds. |

INDI stores longitude as 0 to 360 degrees east, so 119° W shows as 241° in **Scope Location**. **Controller Site** and **Site Place** show the signed value. The controller has no elevation command. While GPS position is on, elevation follows the GPS height. With GPS position off, elevation can be edited.

### ATCS

![ATCS tab](./images/atcs.webp)

| Row | What it does |
| --- | --- |
| Sync Mode | **Auto** aligns from the target unless the alignment is Complete, and calibrates when it is. **Calibrate only** and **Align only** force one or the other. |
| Verify Prompt, Verify Answer | Some commands make the controller ask for confirmation. The question appears in **Verify Prompt**. Answer with **OK** or **Cancel**. The driver never answers for you. |
| Verify Timeout | How long an unanswered question waits before the driver cancels it, 5 to 600 seconds. |
| Controller | The controller model and firmware version. |
| Link | The state of the link to the controller. |
| Controller Message | The last status message from the controller. |
| Mount | The alignment and mount type, and whether each axis has an encoder. |
| Home | Whether the home index has been discovered, whether the mount is at home, and any home error. |
| Home Index | The home index position of each axis, in degrees. |
| Home Timeout | How long a home index seek may take, 10 to 180 seconds. The time starts when the slew to the home anchor ends. |
| Home Direction X, Home Direction Y | Which way each axis seeks the home index. |
| Alignment Type | Polar or AltAz. |
| Calibration Blocking | While Yes, a Sync that would calibrate is refused. |
| Fault Clear Arm, Clear Event Faults | Clears latched stall, overcurrent, and overspeed faults. Select **Arm clear** first. |
| Void Alignment Arm, Void Alignment | Discards the alignment. Select **Arm void** first. |
| Home Discover Confirm, Home Discover | Finds the home index positions. The telescope must be aligned. Select **I am at the telescope** first, and only when you are. |
| LED Brightness | The controller's LED level, 0 to 8. |
| Settings File, All Settings | See [Settings files](#settings-files). |

### ATCS Limits

![ATCS Limits tab](./images/atcs-limits.webp)

| Row | What it does |
| --- | --- |
| Soft Limit | The soft limit the mount has reached, or None. |
| Time To Limit | The time left before tracking reaches the east or west soft limit, in seconds. |
| Limit Status | A light for each soft limit, the meridian warning, the RA and Dec hard limits, and each axial limit. Green is clear, red means the limit has been reached, and the meridian warning turns yellow. |
| Soft Limits | The east, west, down, and up limits, whether the up limit is on (1) or off (0), the meridian warning angle, and the GoTo horizon. All in degrees. |
| Meridian Avoidance | None, Lower, or Full(GEM). |

> [!WARNING]
> Soft limits protect the telescope. Change them only when you know the safe range of your mount. The driver refuses limit changes while the mount is moving. The controller does not enforce soft limits until it is aligned.

### ATCS Status

![ATCS Status tab](./images/atcs-status.webp)

All rows on this tab are read-only.

| Row | What it shows |
| --- | --- |
| Motor Steps | Motor steps per revolution for each axis. |
| Axial Position | Each axis's angle in degrees and velocity in arcseconds per second. |
| Pointing Model | Whether DynaCorr and refraction correction are on. |
| Refraction Inputs | The pressure and temperature used for refraction. |
| Supply | The controller's supply voltage. |
| Autoguider Inputs | The live state of the AG port's Up, Down, Left, and Right inputs, as four digits. |
| Comms Counters | Commands sent, and counts of extraneous and overlapped characters, overflows, overruns, framing errors, and timeouts. |

### Pointing

![Pointing tab](./images/pointing.webp)

| Row | What it does |
| --- | --- |
| Pointing File, Pointing Parameters | Save or load the pointing parameters only. See [Settings files](#settings-files). |
| Refraction | Refraction correction on (1) or off (0), the pressure and temperature, and DynaCorr on (1) or off (0). |
| Pointing Terms | The 31 pointing-model terms: index, scale, non-perpendicularity, fork and tube flexure, pole alignment, flop, and the periodic X, Y, U, and V terms. |

Writes on this tab are refused while the mount is moving.

### ATCS Setup

![ATCS Setup tab, top](./images/atcs-setup-1.webp)

![ATCS Setup tab, bottom](./images/atcs-setup-2.webp)

These are commissioning settings.

> [!CAUTION]
> Wrong values here can drive the telescope into its mechanical stops. Every write on this tab needs **Setup Arm** set to **Arm setup writes**, and is refused while the mount is moving. Setup Arm stays armed until you switch it off or the driver disconnects.

| Row | What it does |
| --- | --- |
| Setup Arm | Allows writes on this tab, and a full settings load. |
| Motors | Steps per revolution, maximum velocity, and maximum acceleration for each axis. |
| Encoders | Encoder on or off and counts per revolution for each axis, the calibration disparity, and the track-lock settings. |
| Backlash | Backlash compensation on or off, burst rate, and magnitude for each axis. |
| Gearing | The X gear period, and the gear index, its hysteresis, and its gate. |
| Hard Limits | The east, west, up, and down hard-limit angles, and whether each limit is on. |
| Motor polarity X and Y, Y polarity valid in, Encoder polarity X and Y | The direction of each motor and encoder. |

On this tab and the Pointing tab, a value of 1 means Yes and 0 means No.

## Settings files

The driver reads and writes the settings file format that Maestro saves, so a file can move between Maestro and the driver.

| Tab | Controls | What is saved and loaded |
| --- | --- | --- |
| Pointing | Pointing File, Pointing Parameters | The 37 pointing parameters and nothing else |
| ATCS | Settings File, All Settings | All 208 telescope settings |

Type the path of the file and press **Set**, then press **Save** or **Load**. The path is on the computer that runs the driver. The defaults are `~/.indi/ATCS_pointing.txt` and `~/.indi/ATCS_settings.txt`. Save creates the folder if it is missing. The paths are kept when you save the driver configuration on the Options tab.

Loading follows these rules:

- Only the telescope section of the file is read.
- A file with a line the driver does not recognise is refused, and nothing is sent. On the Pointing tab, so is a file with any line that is not a pointing parameter.
- Only values that differ from the controller's are sent. If the controller still refuses a value after a second try, every value already sent is put back.
- A load is refused while the mount is moving. Loading every setting also needs **Setup Arm**.
- The file's coordinate format and epoch are applied when the driver disconnects, because the driver needs its own while connected.
- After loading every setting, disconnect and connect again so all tabs show the new values.

Saving will not overwrite a file that is not a settings file.

## Troubleshooting

- **No USB connection:** close Maestro, check that the port is the controller's FTDI device and the baud rate is 115200, and check that your account can open serial ports.
- **No Ethernet connection:** check that the passcode is set and is not `0xFFFF0000`, that **Server** shows the controller's address and port 399, and that the controller was power-cycled after its network settings changed.
- **GoTo refused:** the controller is not aligned, the mount is parked, or the target is outside the soft limits or below the GoTo horizon. Check **Alignment** on Main Control and the lights on ATCS Limits.
- **Coordinates in Alert:** the controller is not aligned. Align or Sync on a known star.
- **Manual motion is slow:** the controller is not aligned, so the driver allows slew rates 1 and 2 only.
- **A setting is refused:** stop the mount first. For the ATCS Setup tab, select **Arm setup writes** on **Setup Arm**.
- **"Internal error" from the controller:** the driver stops sending commands. Power-cycle the controller and reconnect.

## Tested configuration

Automated tests run the driver against a simulated controller on Linux and on macOS (Apple Silicon), over both serial and ATCP. On a PrimeTCS-Ui with firmware 4.00.103, the full set of telescope-control commands was run over USB and over Ethernet.

## License

The driver is licensed under **LGPL-2.1-or-later**.
