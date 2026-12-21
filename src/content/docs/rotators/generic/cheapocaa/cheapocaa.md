---
title: CheapoCAA
categories: ["rotators"]
description: The Cheapo Camera Angle Adjuster, or CheapoCAA, is a low cost, build-it-yourself rotator.
thumbnail: ./cheapocaa.webp
---

The Cheapo Camera Angle Adjuster (CheapoCAA) is a build-it-yourself astrophotography camera rotator. The CheapoCAA uses off-the-shelf electronics modules built around an ESP32-S3 Super Mini. The mechanical components are built around an AliExpress manual Camera Angle Adjuster and 3D-printed components. All details are outlined in the [build document](https://hcomet.github.io/CheapoCAA/CheapoCAABuild.html). 

## Features

The CheapoCAA project goal is to build a reliable and accurate astrophotography device for a reasonable amount of 
effort and cost. With some patience and minimal effort, you should be able to build a CheapoCAA for less than US$100. This will
provide a rotator with the following specifications and capabilities:

* Provides a step size around 0.01° of rotation with an achievable accuracy of 0.1°.
* Thickness of 12.5 mm in the optical train.
* Weighs approximately 650 g.
* Supports homing, reverse, position sync, wire-wrap prevention, and shortest-path movement.
* No coding or Arduino IDE experience necessary with both [WebFlash](https://hcomet.github.io/CheapoCAA/CheapoCAAFlash.html)
  and [HTTP OTA Update](https://hcomet.github.io/CheapoCAA/CheapoCAAWebUpdate.html) support.
* Comprehensive [Web UI](https://github.com/hcomet/CheapoCAA/#web-ui) for runtime configuration and control.
* Extensive API for integration with third-party products.

When running the driver for the first time, the default Server Address, **cheapocaa.local**, should work. If not, go to the **Connection** tab to change the Server Address. Enter your CheapoCAA IP address or modified hostname then retry the connection using the Connect button on the **Main Control** tab. After connecting successfully, go to the **Options** tab and save the settings.

## Operation

All the primary capabilities required to operate the CheapoCAA are available through the INDI driver configuration tabs.
However, for device configuration, the [Web UI](https://github.com/hcomet/CheapoCAA/#web-ui) is the recommended interface.

**NOTE:** The CheapoCAA supports both TCP API and ASCOM Alpaca protocols. This INDI driver relies on the TCP API. The
**TCP API Server State** must be set to **On** for this driver to work properly, The TCP API Server is configured
in the CheapCAA [Web UI](https://github.com/hcomet/CheapoCAA/#tcp-api-server-configuration).

### CheapoCAA Absolute Position Model

The INDI/EKOS rotator controls operate using current position which includes any offsets accumulated using position
synchronization. CheapoCAA maintains a physical mechanical position model which tracks the absolute position of the rotator
relative to the home position (0°). This absolute position model is recalculated when a homing operation is performed and when 
the rotator forward direction is changed by **Enabling** or **Disabling** the **Reverse** function.

Maintaining this absolute position model is required to implement wire wrap protection in the CheapoCAA firmware. 
The wire wrap protection parameters of **Wrap Position** and **Active Zone** are also absolute-position-based parameters. This 
allows for proper tracking of the physical mechanical position of the rotator relative to the physical mechanical 
wire wrap limits.

**NOTE:** Changing the **Homing Type** or **Homing Direction** and then homing the rotator will create a new absolute position model
that may invalidate your wire wrap protection parameters. For this reason, it is best to set all of these parameters with 
eyes-on your equipment and before an imaging session. Using the CheapoCAA [Web UI](https://github.com/hcomet/CheapoCAA/#web-ui)
and the information in the CheapoCAA [User Guide](https://hcomet.github.io/CheapoCAA/CheapoCAAUserGuide.html) is recommended.

### Connection Tab

Connection details are based on the configuration of the hostname set in the CheapoCAA [Web UI](https://github.com/hcomet/CheapoCAA#wifi-configuration).
Only TCP/IP network connections are supported.

![Connection Tab](./images/connection.webp)

*   **Driver Info**: Provides information about the current driver.
*   **Connection Mode**: Only Network is supported.
*   **Server**: CheapoCAA uses mDNS with a default hostname of **cheapocaa.local** which should allow for an automatic connection. If you changed your CheapoCAA hostname, you will need to update the server address. Use the default port number of 58000.
*   **Connection Type**: Only TCP is supported.
*   **Device**: Provides the version of firmware running on the CheapoCAA.

### Main Control Tab

The Main Control tab is where rotator movement is controlled. 

![Main Control Tab](./images/maincontrol.webp)

*   **Connection**: Shows current connection state as well as the ability to **Connect** or **Disconnect**.
*   **Goto**: Shows current rotator position and can be used to move the rotator to a new position.
*   **Abort Motion**: Will cause an emergency stop of any rotator motion.
*   **Sync**: Will synchronize the current position to the entered position.  
*   **Homing**: Will start a homing operation to reset the Zero position of the rotator. The **Homing Type** is set on the
    **Options Tab**.
*   **Reverse**: Will change the forward direction of rotator movement if switched between **Disabled** and **Enabled**. Changing this value will cause
    a recalculation of the absolute position of the rotator but current position will be maintained.
*   **Backlash**: Enable or Disable backlash compensation for rotator moves.
*   **Backlash**: Sets the number of Steps for backlash compensation. Backlash must be Enabled before the backlash steps may be set.
*   **Limits**: Used to restrict rotator movement to a safe range in degrees. If the range = x, then rotator movement is 
restricted to positions 0 to x/2 and 360 - x/2 to 360.  
    **NOTE**: The CheapoCAA has wire wrap protection built into the firmware. The recommendation is to leave this Limits
    value set to 0, which will disable this function. Use the **Wrap Limits** on the **Options Tab**.
*   **Speed**: Sets the rotator speed.
    * **Slow**: Rotator rotates at 5°/second.
    * **Medium**: Rotator rotates at 7.5°/second.
    * **Fast**: Rotator rotates at 10°/second.
*   **Acceleration**: Sets the rotator acceleration.
    * **Low**: Rotator reaches full speed in 4 seconds.
    * **Medium**: Rotator reaches full speed in 2 seconds.
    * **High**: Rotator reaches full speed in 1.33 seconds.
*   **Motor**: Provides the stepper motor temperature in °C.
*   **Settings**: Click **Refresh** to force an update of configuration values from the CheapoCAA.

### Options Tab

Under the Options tab, you can configure options for the CheapoCAA driver.

![Options Tab](./images/options.webp)

*   **Debug**: Not currently supported.
*   **Configuration**: Load/Save/set to Default/Purge the configuration for connection setup. CheapoCAA rotator settings are automatically saved in the device.
*   **Polling**: Polling defines the period in milliseconds that the driver uses to retrieve data from the rotator. The default is 2,000 milliseconds or 2 seconds. This is the recommended polling period to update rotator position regularly during rotator
movement.
*   **Homing Type**: Sets the homing process type.
    *   **Home to Zero**: Homing moves to the limit switch and sets the rotator Zero position at the limit switch backoff point.
    *   **Home to Offset**: Homing moves to the limit switch and sets the rotator Zero position at the limit switch backoff 
    point plus the **Homing Offset** steps.
    *   **Home Set Offset**: Homing sets the current position as the rotator Zero position. The offset to the current position will be
    determined and the **Homing Offset** will be updated to reflect the number of steps to the current position. 
    **Homing Type** will be set to **Home to Offset** after this operation completes.
*   **Homing Direction**: Sets the direction to move the rotator relative to **Rotator Direction**.
*   **Homing Offset**: The offset in steps used to set the Zero point when using **Home to Offset**.
*   **Home on Power Up**: Set home on power up to **Enabled** or **Disabled**. It is recommended to leave this feature
**Disabled**. Homing ignores wire wrap protection and homing on power up after a power interruption is risky.
*   **Absolute Position**: The current physical mechanical position of the rotator relative to the home position. Not impacted by synchronization of positions.
*   **Wrap Limits**: Used to set the physical wire wrap limits for rotator movement relative to the home position. These limits are not impacted by position synchronization.
    *   **Wrap Position**: The absolute position, in degrees, of the center of the wire wrap limit.
    *   **Active Zone**: The zone centered opposite the **Wrap Position** in degrees where the rotator may rotate to without causing wire
        wrap issues.
*   **Driver**: Sets the CheapoCAA stepper motor driver current as a percentage 0 to 100. See the CheapoCAA
[build document](https://hcomet.github.io/CheapoCAA/CheapoCAABuild.html#set-tmc2209-driver-current) for details on setting the driver
current values.
    *   **Run Current**: Driver run current used while the rotator is in motion.
    *   **Hold Current**: Driver hold current used while the rotator is stationary.

### Presets Tab

Allows up to three preset locations to be saved. These are NOT absolute positions and their accuracy and repeatability are impacted by
position synchronization.

![Preset Tab](./images/presets.webp)

*   **Presets**: Allows setting of up to three preset positions.
*   **Goto**: Click one of the Preset buttons to move the rotator to the preset position.

## Issues

There are no known bugs for this driver. If you find a bug, please report it at INDI's [GitHub issues](https://github.com/indilib/indi/issues) page.