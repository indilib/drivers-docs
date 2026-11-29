---
title: Esatto Arco
categories: ["focusers", "rotators"]
description: INDI driver for a PrimaLuceLab ESATTO focuser with an ARCO camera rotator.
thumbnail: ./esatto-arco.webp
---

This driver controls a PrimaLuceLab **ESATTO** robotic focuser together with an **ARCO** camera rotator connected to it. The focuser and the rotator appear as one INDI device. For an ESATTO without a rotator, use the [Esatto](/focusers/primaluce-lab/esatto/esatto) driver.

## Features

- Focuser: absolute and relative moves, abort, backlash stored in the focuser, backlash measurement
- Rotator: GoTo by angle or by steps, sync, abort, reverse, calibration
- Motor temperature and optional external temperature probe
- 12 V and USB input voltage readout, motor speed, serial numbers and firmware version

## Installation

The driver is part of INDI core and needs no extra dependencies. To run it on its own:

```shell
indiserver -v indi_esattoarco_focus
```

## Connection

Connect the ESATTO by USB and select its port on the **Connection** tab. The default baud rate is 115200. The ARCO is powered through the ESATTO, so the ESATTO needs a 12 V supply of at least 1 A; USB power alone may not be enough to rotate.

The driver enables the ARCO when it connects. If the ARCO was disabled before, the driver warns that it has to be calibrated.

## Driver Controls

### Main Control

- **Absolute Position / Relative Position:** move the draw tube in steps.
- **Max. Position:** the travel measured by the last calibration. It is read from the focuser.
- **Motor Speed:** updated during a move.
- **Backlash:** **Start** begins a measurement. Move the focuser until the focus changes and press **Next**, move in the opposite direction until the focus changes again, then press **Next** to store the result in the focuser.

### Rotator

- **Angle:** the rotator angle in degrees.
- **Goto:** the rotator position in steps.
- **Sync:** set the current position to a given angle.
- **Reverse:** handled by the driver, not by the rotator firmware.
- **Calibrate:** starts the ARCO calibration. It takes about a minute; the angle is set to 0 when it is done.

### Options

- **Calibrate:** **Start** sets a new zero position of the focuser at its inner sensor, as the ESATTO web interface does. The focuser must not be moving. On an LP model it can be anywhere in its travel: away from its sensor, the focuser moves in to the sensor by itself and calibrates there (on an ESATTO 2" LP about 5 s from position 30000 and 22 s from the middle of the travel). On the other models, move the focuser fully in first: the driver only starts the calibration while the sensor is active and the focuser is in the inner half of its travel. Moves are refused until the calibration is done. The calibration shows **Ok** only if the focuser counted it as complete, otherwise it shows an error. **Abort** stops the motor, but the zero position is no longer valid afterwards. Moves are then refused until a calibration has completed, started here or from the ESATTO web interface. The ARCO is calibrated separately on the **Rotator** tab.

### Environment

- **Temperature:** the motor sensor, and the external probe if one is connected. A value of -273.15 means there is no external probe.
- **Voltage in:** the 12 V and USB inputs.

## Operation

- Calibrate the ARCO after enabling it, and again if it was rotated mechanically relative to the focuser. The calibration makes a full 360° rotation, so make sure the cables can follow it before you start.
- On an ARCO 2, 10000 steps are about 1.76° (about 5689 steps per degree, measured).

## Troubleshooting

- **Moves are refused with "The focuser reports a running calibration":** a calibration started from the web interface or the hand pad is still running, or one was aborted: the focuser keeps reporting it for about a minute, or about two minutes after one started away from the sensor on an LP model. Wait, then calibrate again if it was aborted.
- **Moves are refused with "The position is not valid after an incomplete calibration":** a calibration was aborted or did not complete, so the zero position is off. On an LP model, calibrate it with **Calibrate** on the **Options** tab, wherever the focuser is, or from the ESATTO web interface. On the other models, calibrate it from the ESATTO web interface, which also works away from the sensor. Afterwards it moves normally. The lock is kept only while the driver runs: restarting the driver lifts it, but does not correct the position.
- **Calibrate is refused with "the driver cannot tell at which end the focuser is":** a standard ESATTO (not an LP model) has a sensor at each end. While moves are locked, its position is not valid, so the driver cannot tell which of the two sensors is active and does not calibrate. Calibrate it from the ESATTO web interface.
- **A move in to a position close to the inner end stops at 0:** when moving in, the firmware first moves past the target by its backlash and then back. For a target closer to the inner end than that (about 816 steps on an ESATTO 2" LP, about 1900 on an ESATTO 2"), it goes to 0 instead. Approach such positions from 0 outward.
- **The rotator does not move or clicks:** check the 12 V supply first. If the power is fine, the manual describes how to adjust the worm gear.
- **A warning that the ARCO has to be calibrated:** run **Calibrate** on the **Rotator** tab.
