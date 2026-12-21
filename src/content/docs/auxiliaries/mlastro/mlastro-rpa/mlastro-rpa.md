---
title: MLAstro RPA
categories: ["auxiliaries"]
description: INDI driver for the MLAstro Robotic Polar Alignment (RPA) base, with automatic polar alignment correction in Ekos and jog controls for both axes.
thumbnail: ./mlastro-rpa.webp
---

The MLAstro **RPA** (Robotic Polar Alignment) is a motorised base that corrects the polar alignment of a mount in azimuth and altitude. Its ESP32 controller drives one stepper motor per axis through TMC2209 drivers and is controlled over USB serial.

The driver implements the INDI **PAC (Polar Alignment Correction)** interface, so the Ekos Polar Alignment Assistant can measure the error and move the RPA to correct it.

## Features

- Relative corrections in degrees on azimuth and altitude; a move on both axes runs azimuth first, then altitude
- Automatic correction loop in Ekos
- Correction percentage and a software overshoot for altitude, to avoid overcorrection and to end every correction from the same direction
- Jog: hold a direction to move an axis continuously, with a stop before the soft limits
- Five speed levels
- Set Home, Return Home and Reset Home
- Soft limits per axis
- Firmware backlash compensation and firmware altitude overshoot routine
- Direction reverse per axis
- Motor settings (current, microsteps, acceleration, steps per degree, StealthChop or SpreadCycle)
- WiFi station and access point settings
- Abort

## Installation

The driver is part of INDI core and needs no extra dependencies. Connect the RPA controller by USB; it appears as a serial port such as `/dev/ttyUSB0`. Depending on the unit, its USB serial adapter is a CP2102 or a CH340.

To run it on its own:

```shell
indiserver -v indi_mlastro_rpa
```

> [!TIP]
> Other devices with the same USB serial adapter, for example an MLAstro One mount, can show the same name under `/dev/serial/by-id/`. If they do, pick the port by the USB socket it is plugged into, under `/dev/serial/by-path/`.

## Configuration

1. In the Ekos profile editor, select **MLAstro RPA** under Auxiliary.
2. In the INDI Control Panel, choose the port on the **Connection** tab (115200 baud) and click **Connect**. The driver takes control of the controller with the MLAstro handshake, switches it to relative (angle) moves and reads all of its settings.
3. Check the soft limits on the **Options** tab and the **Correction** settings.
4. Check the directions once, as described in [Direction check](#direction-check).
5. Save the configuration on the **Options** tab.

While the driver is connected, the controller locks out its own web page. If someone reloads that web page, the controller gives control back to it and waits for a new handshake: disconnect the driver and connect it again.

## Tabs and properties

### Main Control

![Main Control tab of the MLAstro RPA driver in the INDI Control Panel](./images/mlastro-rpa-main-control.webp)

| Property | Meaning |
|----------|---------|
| Status | Machine state reported by the controller, for example `READY`, `MOVING`, `HOMING`, `ALIGNING` or `ERROR` |
| WiFi | Green when the controller is connected to a WiFi network |
| Abort Motion | Stop both axes with a smooth deceleration; also ends a jog |
| Position | Azimuth and altitude in degrees, as reported by the controller |
| Home | **Set Home**, **Return Home** and **Reset Home**; see [Home](#home) |

### Motion Control

![Motion Control tab of the MLAstro RPA driver](./images/mlastro-rpa-motion-control.webp)

| Property | Meaning |
|----------|---------|
| Manual Adjustment | Relative move in **degrees** per axis, range ±10. Positive azimuth is right, positive altitude is up. The **Correction** settings apply to these moves too |
| Speed | Speed level 1 (slowest) to 5 (fastest), for moves and jogs |
| Jog Azimuth | **Left** or **Right**: the axis moves while the switch is on and stops when you turn it off |
| Jog Altitude | **Up** or **Down**, as Jog Azimuth |

### Options

![Options tab of the MLAstro RPA driver](./images/mlastro-rpa-options.webp)

Besides the usual INDI options (debug, simulation, configuration, polling period):

| Property | Meaning |
|----------|---------|
| AZ Limits / ALT Limits | Soft limits per axis in degrees, Min −90 to 0 and Max 0 to 90. The controller refuses a move whose target is outside them |
| Alt Overshoot | Firmware altitude overshoot routine. **Enable Overshoot on Firmware** makes the controller overshoot the target and come back, so it settles in a fixed direction |
| Overshoot Direction | Moves the firmware routine applies to: **On Move Up**, **On Move Down** or both |
| Overshoot Amount | Firmware overshoot in degrees, 0 to 10.9997 |
| Azimuth / Altitude Reverse | Invert an axis if it moves the wrong way |
| Backlash | Enable or disable the firmware backlash compensation |
| Backlash Steps | Backlash per axis in motor steps, 0 to 10000 |

### Correction

![Correction tab of the MLAstro RPA driver](./images/mlastro-rpa-correction.webp)

These settings belong to the driver; they are not sent to the controller. They shape every relative move: the corrections from Ekos and Manual Adjustment.

| Property | Meaning |
|----------|---------|
| Correction Percentage | Share of the requested move that is run, 1 to 100 %. Default 75 %. It always applies to azimuth, and to altitude unless the software overshoot is active for that direction |
| Software Overshoot (ALT) | **Enable overshoot** to run the full altitude error plus the overshoot amount |
| Run Overshoot Direction | Altitude directions that get the software overshoot: **Run overshoot for moving Up**, **Run overshoot for moving Down** or both |
| Overshoot Amount (arcmin) | Software overshoot in arcminutes, 0 to 240. Default 30 |

Applying slightly less than the full error prevents overcorrection; Ekos repeats the correction until the error is below your threshold. With the software overshoot, an altitude correction in the selected direction ends past the target; the next correction comes back from the other side, so the last approach is always in the direction you did not select.

### Motor Config

![Motor Config tab of the MLAstro RPA driver](./images/mlastro-rpa-motor-config.webp)

| Property | Meaning |
|----------|---------|
| Azimuth Motor / Altitude Motor | Run Current (mA), Hold Current (mA), Microsteps, Acceleration, Deceleration (steps/s²), Steps/Degree, Start Boost (%), CoolStep (%), and Mode (0 = StealthChop, 1 = SpreadCycle) |
| Save & Reboot | Store all current settings in the controller and restart it |

> [!CAUTION]
> Change the motor settings only if you know the right values for your unit. A wrong **Steps/Degree** makes every move the wrong size, and a wrong current can stall the motor or make it hot. The driver also uses **Deceleration** and **Steps/Degree** to stop a jog before a soft limit.

### Network

| Property | Meaning |
|----------|---------|
| Station SSID / Station Password | WiFi network the controller joins |
| Access Point | Name (AP SSID) and IP address of the controller's own WiFi hotspot |
| AP Password | Password of the hotspot |

The passwords are write-only: the driver never reads them back and never saves them in its configuration.

### Info

| Property | Meaning |
|----------|---------|
| Firmware | Firmware version and serial number, from the handshake. Older firmware that does not report them leaves these fields empty |
| WiFi Info | SSID, IP and MAC address of the access point and of the station connection |

## Settings and the configuration

Settings changed from the driver (soft limits, reverse, backlash, overshoot, motor and network settings) take effect at once. The controller keeps them after a power cycle only after **Save & Reboot**. The controller then restarts; disconnect the driver and connect it again once it is back.

The driver saves the speed, reverse, backlash, soft limits, firmware overshoot, motor and correction settings in its configuration. When the configuration loads after connecting, it sends these saved values to the controller. **Home** is not saved, so loading the configuration never sets or clears the home position.

## Home

- **Set Home** makes the current position the home position (0, 0).
- **Return Home** moves both axes back to the home position. It is refused when no home position is set.
- **Reset Home** clears the home position.

The Home property shows the state: busy while the RPA returns home, green when it has arrived, red if the command was refused or failed.

## Jog

Turn **Left**, **Right**, **Up** or **Down** on to move an axis continuously at the selected speed, and turn it off to stop. Both axes can jog at the same time. Switching to the other direction releases the first one before the new one starts. **Abort Motion** ends any jog.

While a direction is on, the driver repeats the move command every 250 ms. The controller stops by itself 500 ms after the last one, so a jog also ends if the connection is lost. After 60 seconds the driver ends the jog; turn the switch on again to continue.

The controller does not check its soft limits during a jog. The driver therefore reads the position on every repeat, estimates where the axis would come to rest from its speed and the **Deceleration** and **Steps/Degree** settings, and ends the jog before that point passes a soft limit. The jog switch then turns red and the log says which limit was near. A jog back from beyond a limit, towards the allowed range, still runs.

> [!WARNING]
> The RPA does not stop at once when a jog ends: it decelerates. At high speed levels it can run on by several degrees. Use a low speed level near the ends of the travel.

A jog is refused while a move or Return Home is running, and a move or Return Home is refused while a jog is running.

## Direction check

1. Start the Polar Alignment Assistant and let it reach the refresh phase.
2. Enter a small azimuth move, for example `0.1`, in **Manual Adjustment** and watch the error in Ekos. If the error grows instead of shrinking, enable **Azimuth Reverse**.
3. Repeat with altitude and **Altitude Reverse**.

Remember that the **Correction Percentage** scales these moves too.

## Troubleshooting

- **No connection or "Unexpected handshake response":** check that no other program (for example N.I.N.A) uses the port, and that you selected the RPA's port and not another USB serial device.
- **Moves are smaller than requested:** that is the **Correction Percentage** (75 % by default). The log shows the requested and the applied value of every move.
- **"Motion rejected: soft limit reached":** the target is outside the soft limits. Move back, or widen the limits if the mechanics allow it.
- **"Motion rejected: hard limit triggered":** the controller detected a stall (StallGuard) in that direction. Check the mechanics before you move on.
- **"Motion rejected: system is locked":** the controller is in an error state. Restart it.
- **"No home position set. Please set home first.":** Return Home needs a home position; use **Set Home** first.
- **"Jog stopped at … the … soft limit is near":** the jog was ended before a soft limit, as described in [Jog](#jog).

## Known issues

- Loading the configuration sends the saved motor and other settings to the controller, also when the controller holds other values, for example after you changed them with the MLAstro web page or another program. Change these settings from the driver, or set the same values in the driver afterwards: it sends them to the controller and saves them.
