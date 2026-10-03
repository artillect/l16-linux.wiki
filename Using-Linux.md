## Switching between Linux and Android

- A restart from Linux comes back to Linux.
- The **Android** quick setting (pull down the top bar) restarts into the stock LightOS.
- From Android, `adb reboot recovery` starts Linux. So does holding **Shutter** and **Power** with the USB cable unplugged.
- Powering on normally starts Android.

## Updates

Installs use the [l16-linux package repository](https://artillect.github.io/l16-linux/) along with postmarketOS's own, so updates are the usual:

```sh
sudo apk upgrade
```

Kernel updates are signed and written to `recovery` automatically.

## Phone apps

Phosh brings apps a camera has no use for. To remove them:

```sh
sudo apk del calls chatty
```

## Firmware

No firmware ships with this port. It is loaded at every boot from the stock `modem`, `persist`, `dsp`, `bluetooth` and `system` partitions, so don't wipe them.
