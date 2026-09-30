Mainline Linux and postmarketOS v26.06 (Phosh) on the Light L16 camera, dual-booted with the stock LightOS.

> [!WARNING]
> This is an in-development port. Installing it rewrites partitions on your camera and runs new, lightly tested drivers. Back up first, and use it at your own risk. See the [README](https://github.com/artillect/l16-linux#readme) for the full notice.

## Where to start

1. [[Flash mode]]: get the camera talking to your computer over fastboot.
2. [[Unlocking and backups]]: back up, update LightOS to 1.3.5.1, unlock the bootloader, root with Magisk.
3. [[Making room for Linux]]: add the `linux` partition (erases Android's data).
4. [[Installation]]: flash the prebuilt image, or build it yourself.
5. [[Using Linux]]: switching between Linux and Android, updates, first steps.

Changing how the hardware behaves: [[Tinkering]]. How the cameras work: [[Camera internals]]. Working on the port: [[Development]].

## Status

| Works | Not yet |
|---|---|
| Display, touchscreen, GPU (Adreno 530) | Video recording |
| Cameras: live preview and full 16-module photos | 3.5 mm microphone jack |
| Touch strip (volume outside the camera app), haptics | GPS |
| Speaker, front and rear microphones | USB OTG, DisplayPort (ANX7688) |
| Battery and charging, charging light | Proximity sensor |
| Accelerometer, gyroscope, magnetometer, light sensor | |
| Wi-Fi, Bluetooth, USB networking | |
| Suspend, screen rotation (including the lock screen) | |
