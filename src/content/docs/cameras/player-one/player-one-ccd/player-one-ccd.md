---
title: Player One Astronomy Cameras
categories: ["cameras"]
description: PlayerOne CCD
thumbnail: ./player-one-ccd.webp
---


## Features

![Main Control Panel](./images/main_control.webp)

The driver supports the standard single-frame capture mode in addition to video streaming when supported. Furthermore, it supports:

-   Guiding via the camera's ST4 port, if the camera has one.
-   Color and Mono cameras.
-   RAW8, RAW16 and RGB24 image data support.
-   Temperature control and cooler monitoring if a cooler is available.
-   Lens heater and fan power control on cameras that provide them.
-   Black and White balance adjustments.
-   USB bandwidth control and frame rate limit.
-   Gain, Offset, Flip, Hard Bin, etc controls.
-   Blink exposures before a capture and sensor mode selection when supported by the camera.
-   Hot-plug: cameras connected or disconnected while the driver is running are detected.

The driver is based on the Player One Astronomy camera SDK. The driver version is shown in the **General Info** tab and the SDK version in the same tab.

## Operation

### Connecting to PlayerOne Cameras

Simply connect the camera via USB to your PC or SBC (Single board computer). The camera can be connected to an external powered hub as well. You can connect multiple cameras.

Each camera appears as its own INDI device. If you connect or unplug a camera while the driver is running, the device is added or removed automatically. If the camera cannot be disconnected cleanly (for example, a capture or video stream does not stop in time), the driver keeps it open and reports an error; stop the capture and try again.

The **General Info** tab shows the SDK version, the camera serial number and an editable **Nickname**. A nickname is stored per serial number in `~/.indi/PlayerOneNicknames.xml` and is used as the device name the next time the driver starts, which helps to tell identical cameras apart.

### General Info

![General Info](./images/general_info.webp)

This provides general information about the currently running driver and driver version. It also lets you set the Observer and Object Information for the FITS Header.

### Capture

To capture a single-frame image, simply set the desired exposure time in seconds and click **Set**. After the capture is complete, it should be downloaded as a FITS image. To change the capture format and bit depth (if supported), select a different image format in the **Image Settings** tab.

If the driver cannot set up, start or read an exposure, or if the camera does not deliver the image within the exposure time plus 30 seconds, the exposure is stopped and shown as **Alert**, and an error is written to the log. Aborting an exposure waits for the camera thread to stop before the camera is touched again.

### Cooling

On cameras with a cooler, the **Main Control** tab provides the target temperature, the **Cooler** switch (ON/OFF) and the read-only **Cooling Power** (%). The sensor temperature is polled every second.

> [!IMPORTANT]
> Cooler, target temperature, lens heater and fan power are **not restored** when the driver loads its saved configuration, even if they were saved. This avoids switching the cooler or the heater on unexpectedly when the driver starts or the configuration is loaded. After connecting, the driver reads the current cooler state from the camera. Set the cooler, heater and fan explicitly in your client (or script) whenever you need them. If a saved value is ignored, a warning is written to the log.

### Blink

The **Blink** property in the **Controls** tab takes a number of blink exposures (**Blinks before exposure**) and their duration, which are taken before the main exposure. If you abort during the blinks, the main exposure is not started.

### Sensor Mode

Cameras that offer several sensor modes show a **Sensor Mode** selection in the **Controls** tab. Choose the mode before starting an exposure.

### Video Streaming

If the camera supports it, video streaming and recording are available through the standard INDI **Streaming** properties. The exposure time can be changed while streaming. If reading frames repeatedly fails, the driver stops the stream and reports an error. When the stream cannot be stopped in time, the camera stays open and an error is reported.

### Guiding via ST4

If the camera has an ST4 port (**Guider** properties for North/South and West/East), the driver sends timed guide pulses through the camera. Only one direction per axis is active at a time: a pulse in the opposite direction first switches the previous direction off, and a new pulse in the same direction restarts the timer with the requested duration. If the driver fails to switch a direction off, it sets the guide property to **Alert** and retries every second. A new pulse on that axis first tries to switch the previous direction off, and is not started (Alert) if that still fails. If a direction cannot be switched on, the pulse is not started and Alert is reported. On disconnect, both axes are switched off, and an error is logged if that fails.

> [!WARNING]
> If a guide output cannot be switched off, check the mount's guide input and disconnect the ST4 cable if necessary. Software cannot guarantee that the physical output is off in that case.

If you guide through your client (for example, Ekos internal guiding sending corrections directly to the mount), the camera's ST4 port is not used.

### Options

![Options](./images/options.webp)

The Options tab contains settings for default file locations, upload behavior, and debugging. The polling period for this driver should be kept as is unless you need to reduce it for a specific reason.

1.  **Debug**: Toggle driver debug logging on/off
2.  **Configuration**: After changing driver settings, click  **Save**  to save the changes to the configuration file. The saved values are used when starting the driver again in the future, except for the cooler, target temperature, lens heater and fan power (see [Cooling](#cooling)). The configuration file is saved to the user home directory under  **.indi**  directory in an XML file.(e.g. ~/.indi/camera_name.xml)
3.  **Snoop Device**: The camera driver can  _listen_  to properties defined in other drivers. This can be used to store the relevant information in the FITS header (like the mount's RA and DE coordinates). The respective drivers (Telescope, Focuser..etc) are usually set by the client, but can be set directly if desired.
4.  **Rapid Guide**: Rapid Guide uses internal algorithm to automatically select guide stars.
5.  **Telescope**: Toggle between  _Primary_  and  _Guide_  scope selection. This selection is required in order to calculate World-Coordinate-System (WCS) values like Field-Of-View (FOV). When  **WCS**  is enabled, the FITS header is populated with WCS keywords that enable clients to map the sources in the image to physical coordinates in the sky. Usually, you do not need to toggle this setting manually as it is usually set by the client automatically
6.  **Upload**: Selects how the captured image is saved/uploaded?
    -   **Client**: The image is uploaded the client (i.e. Ekos or SkyCharts)
    -   **Local**: The image is saved to local storage only.
    -   **Both**: The image is saved to local storage and also uploaded to the client.
7.  **Upload Settings**: Sets the  _local_  desired directory and prefix used to save the image when either the  **Local**  or  **Both**  upload modes are active. The  _IMAGE_XXX_  is automatically replaced by the image name where the XXX is the image counter (i.e. M42_005.fits). The driver scan the local storage and increments the counter automatically when a new image is captured and stored.

### Image Settings

![Image Settings](./images/image_settings.webp)

In the  _Image Settings_  tab, you can configure the framing and binning of the captured image:

-   **Frame**: Set the desired  _Region-Of-Interest_  (ROI) by specifying the starting X and Y positions of the image and the desired width and height. It is recommended to set use even numbers only to enable binning if required. The ROI values are independent of the binning used.
-   **Binning**: Set the desired binning. The supported binning modes depend on the camera.

Image compression can be turned on in image settings to compress FITS images. This might require more processing but can reduce the size of the image by  **up to 70%**. The uploaded image would have an extension of .fits.fz and it can be viewed in multiple clients like KStars.

The  **Frame Type**  property is used to mark the frame type in the FITS header which is useful information for some processing applications. If there an electronic or mechanical shutter, the driver closes it automatically when taking dark frames.

To restore the ROI to the default values, click on the  **Reset**  button.

### Image Info

![Image Info](./images/image_info.webp)

The image info tab contains information on the resolution of the CCD (Maximum Width & Height) in addition to the pixel size in microns. If the camera supports Bayer mask, then the bayer filter and offset can be set here. These are usually set automatically by the driver, but can be adjusted manually if needed.

### Controls

![Controls](./images/controls.webp)

The controls tab provides settings to adjust common camera parameters such as gain, gamma, brightness, contrast..etc.

The  **Auto**  switches enable to automatically calibrate exposure and while/black balance using the camera own internal algorithms. For astronomy, it is usually recommended to set all controls manually to achieve the most level of control over the produced images.

Some cameras support higher bit depth rates such as 10, 12, and 14bits. However, the generated FITS file is either 8bit or 16bit, so any intermediate bit depths are automatically stored as 16bit.

For color camera, the formats are  **RGB**  and  **RAW**. If RGB is selected, the FITS color image would be stored as an 8bit per channel color image. For RAW images, the FITS image is stored using higher bit depths if supported by the camera (10, 12..etc). Therefore, to capture images in high bit-depths, select the RAW format.


