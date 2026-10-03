Mainline Linux and postmarketOS v26.06 (Phosh) on the Light L16 camera, dual-booted with the stock LightOS.

> [!WARNING]
> This is an in-development port. Installing it rewrites partitions on your camera and runs new, lightly tested drivers. Back up first, and use it at your own risk. See the [README](https://github.com/artillect/l16-linux#readme) for the full notice.

## Where to start

1. [[Flash mode]]: get the camera talking to your computer over fastboot.
2. [[Unlocking and backups]]: back up, update LightOS to 1.3.5.1, unlock the bootloader, root with Magisk.
3. [[Making room for Linux]]: add the `linux` partition (erases Android's data). Only if you want to keep Android alongside Linux; to replace Android entirely, skip this.
4. Install: [[Dual boot]] to keep Android alongside Linux, or [[Installation]] to replace Android with Linux.
5. [[Using Linux]]: switching between Linux and Android, updates, first steps.

Stuck, or found a bug? Ask in the [postmarketOS thread](https://discord.com/channels/1152992591256760401/1556041895342375003) on the [L16 community Discord](https://discord.gg/e3c2wEVDU4) (join the server first), or [open an issue](https://github.com/artillect/l16-linux/issues).

Changing how the hardware behaves: [[Tinkering]]. How the cameras work: [[Camera internals]]. Working on the port: [[Development]].

## Status

| Works | Not yet |
|---|---|
| Display, touchscreen, GPU (Adreno 530) | Video recording |
| Cameras: live preview and full 16-module photos (Viewfinder, Lightbox) | 3.5 mm microphone jack |
| The five proximity sensors around the lenses | USB OTG, DisplayPort (ANX7688) |
| Touch strip (volume outside the camera app), haptics | Proximity sensor beside the screen |
| Speaker, front and rear microphones | |
| Battery and charging, charging light | |
| Accelerometer, gyroscope, magnetometer, light sensor | |
| Wi-Fi, Bluetooth, USB networking | |
| GPS (with XTRA assistance, for apps through geoclue) | |
| Suspend with deep sleep, screen rotation (including the lock screen) | |

## Sources and thanks

Much of this wiki builds on what the community found and shared in the [XDA thread](https://xdaforums.com/t/light-l16-firmware.4403267/) and the [L16 community Discord](https://discord.gg/e3c2wEVDU4). These projects helped a lot too:

- [openlight-camera](https://github.com/ookami125/openlight-camera) by ookami125: Viewfinder is laid out after it
- [lri-rs](https://github.com/gennyble/lri-rs) by gennyble: reading the LRI format
- [chiaro](https://github.com/shinf1x/chiaro) by shinf1x: an open replacement for Lumen
- [Light-L16-Archive](https://github.com/helloavo/Light-L16-Archive) by helloavo: Light's firmware and software, kept available
