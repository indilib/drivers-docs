---
title: Sunobserver eADC
categories: ["auxiliaries"]
description: INDI driver for the Sunobserver eADC, a four-prism electronic atmospheric dispersion corrector with a built-in tilt sensor.
thumbnail: ./sunobserver-eadc.webp
---

## Overview

The Sunobserver eADC is an electronic atmospheric dispersion corrector with four prisms in two groups. A built-in tilt sensor measures the altitude of the telescope, and the eADC sets its prisms for that altitude from a single compensation coefficient that you adjust once on a target. It follows the altitude by itself during the night and after a meridian flip.

![The eADC in an imaging train: display and knob](./images/mounted.webp)

![The eADC in an imaging train: USB cable side](./images/side.webp)

The eADC also works stand-alone with its knob and display. The INDI driver shows and changes the same settings from any INDI client, and shows the changes made with the knob.

The driver supports the four-piece eADC described in the user manuals V2.0 and V3.0, which use the same serial protocol. The firmware version cannot be read from the device.

## Connection

The eADC connects over USB through an FTDI USB serial chip, which Linux supports without extra drivers. It needs a 5 V supply of at least 400 mA, which a USB port normally provides.

1. In the **Connection** tab, select the serial port. The name under `/dev/serial/by-id/` (it contains `FTDI_FT230X`) stays the same when the eADC is plugged into another USB port, unlike `/dev/ttyUSB0`. The baud rate is 9600 and is set by the driver.
2. Click **Connect**.

![Connection](./images/connection.webp)

Connecting, loading the configuration and the regular status updates only read from the eADC; they never change its settings. If the USB cable is unplugged during a session, the driver disconnects and reports it; plug the cable in again and connect.

## Main Control

![Main Control](./images/main_control.webp)

- **Compensation**: the dispersion compensation coefficient, 1 to 999. Increase it until the red and blue fringes at the edges of the target disappear.
- **Tilt**: the horizontal tilt compensation in degrees, -89 to +89; positive values are clockwise. It removes a slight residual color on the left or right side of the target.
- **Mode**: **Mode 0** for refractors, catadioptric and Cassegrain telescopes and any other system without a diagonal in front of the eADC; **Mode 1** for Newtonians and other systems with a 90° mirror in front of the eADC. See the eADC manual for the installation in each mode.
- **Altitude**: the altitude measured by the eADC's sensor, 0 to 90 degrees. It is for reference only.
- **Temperature**: the temperature of the eADC's circuit board, in °C. It reads higher than the ambient temperature because the board warms itself. Below 0 °C the eADC reports 0.
- **Reboot Device**: restarts the eADC.

The eADC stores compensation, tilt and mode itself, so they are not part of the driver's saved configuration. A value changed with the knob is shown by the driver within one polling period.

> [!IMPORTANT]
> The eADC accepts a compensation of at most 255 from the computer: it keeps only the lowest 8 bits of a larger value, so 300 would become 44. The driver therefore refuses compensation above 255. Larger values can be set with the knob and are shown correctly.

After a mode change the eADC restarts by itself a few seconds later and shows *Initializing* for up to about a minute; it keeps working with the driver during that time. The eADC saves a changed setting about 4 seconds after the last change or serial command and loses it if it restarts before that. So after any change, made in the driver or with the knob, the driver pauses its status updates for a few seconds, and it refuses **Reboot Device** during that time.

## Options

![Options](./images/options.webp)

The **Options** tab holds the standard settings: **Debug** logging, **Configuration** (load, save, default, purge) and the **Polling** period, 2000 ms by default, which sets how often the driver reads the eADC's status.

## Use

1. Point the telescope at a target at an altitude of about 30°.
2. Adjust **Compensation** until the colored fringes are gone. The alignment tools of ASICAP and SharpCap 4.0 or newer can help.
3. If a slight color remains on one side, adjust **Tilt**.

Higher targets need no new adjustment, as the eADC follows the altitude. The manual recommends removing the eADC above an altitude of about 82°.
