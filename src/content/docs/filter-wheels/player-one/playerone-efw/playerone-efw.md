---
title: PlayerOne EFW
categories: ["filter-wheels"]
description: PlayerOne EFW
thumbnail: ./playerone-efw.webp
---

## Features

The PlayerOne EFW driver (`indi_playerone_wheel`) controls Player One Astronomy electronic filter wheels (such as the Phoenix) through the Player One SDK. It provides:

-   Standard INDI filter wheel control: slot selection and filter names.
-   Detection of the number of slots from the wheel.
-   Uni-directional motion mode.
-   Calibration.
-   Hot-plug: wheels connected after the driver has started are detected.
-   Multiple wheels, each identified by its serial number and an optional nickname.

## Connecting

Connect the wheel via USB to your PC or SBC (Single board computer) and connect the **PlayerOne EFW** device in your client.

When you connect, the driver waits for the wheel's initial rotation to finish. During this time the connection stays **busy** and the filter controls are not shown yet. They appear when the wheel is ready, and the driver logs the detected number of slots and the current slot. The driver allows at least 20 seconds of scheduled waiting, excluding time spent in SDK calls. If initialization times out, the error is logged and the connection is closed. Retry connecting after the wheel has stopped moving.

## Main Control

![Main Control](./images/main_control.webp)

-   **Uni Direction**: When enabled, the wheel only rotates in one direction. The setting is saved to the configuration.
-   **Calibrate**: Starts a calibration run of the wheel. Calibration can only be started while the wheel is idle, and is given up after 5 minutes.

## Filter Wheel Tab

![Filter Wheel](./images/filter_wheel.webp)

The **Filter Slot** shows and selects the current slot. While the wheel is moving or calibrating, new selections are refused and an error is logged. If a move does not finish within 60 seconds, or the position cannot be read, the slot property shows **Alert**.

Set the name of each filter in the **Filter** property (the example shows a 7-slot wheel). Names are saved with the configuration like for other INDI filter wheels.

## General Info

![General Info](./images/general_info.webp)

The **General Info** tab shows the driver name, executable and version, and shows the **Serial Number** and an editable **Nickname**. A nickname is stored per serial number and is used as the device name the next time the driver starts, which helps to tell several wheels apart.

## Options

![Options](./images/options.webp)

Use **Configuration → Save** in the **Options** tab to store the settings. The polling period defaults to 250 ms. **Debug** gives more detail in the log when reporting a problem.

## Known Issues

-   After an initialization timeout or error, disconnect and connect again.
-   If the wheel cannot be closed cleanly on disconnect, the driver keeps it open and refuses to reconnect until the close succeeds.