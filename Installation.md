There are two ways to install Linux:

- **Dual boot**: Linux is installed next to the stock LightOS, which keeps working. Linux's kernel goes into the `recovery` partition and its root filesystem into a 64 GiB `linux` partition; Android keeps `boot` and everything else.
- **Linux only**: Linux replaces Android. Its kernel goes into `boot` and its root filesystem into `userdata`, so it gets all of the camera's storage and no repartitioning is needed. You can [go back to Android](#going-back-to-android) later.

Both use the same image; Linux tells which one it is from the partition it was flashed to.

## Before you start

- [[Unlocking and backups]]: unlocked bootloader, stock partitions backed up.
- For dual boot, a `linux` partition: [[Making room for Linux]]. This erases Android's data.
- For Linux only, nothing more, but flashing it erases Android's data (photos, apps, settings). Copy off anything you want to keep first (`adb pull /sdcard/DCIM`).
- fastboot on your computer (on Windows, see the driver in [[Flash mode]]).

## Prebuilt image

Download from the newest [release](https://github.com/artillect/l16-linux/releases):

- `light-lfc-rootfs.img.xz`: the root filesystem
- `light-lfc-boot.img`: the signed kernel image
- `SHA256SUMS`

```sh
sha256sum -c SHA256SUMS
xz -d light-lfc-rootfs.img.xz
```

Then, in [[Flash mode]]:

### Dual boot

```sh
fastboot flash linux light-lfc-rootfs.img
fastboot flash recovery light-lfc-boot.img
fastboot reboot
```

`fastboot reboot` starts Android. Start Linux with `adb reboot recovery`, or with the camera unplugged, hold **Shutter** and **Power**.

### Linux only

```sh
fastboot flash userdata light-lfc-rootfs.img
fastboot flash boot light-lfc-boot.img
fastboot reboot
```

The camera now starts Linux. `recovery` and flash mode are untouched.

Coming from a dual-boot install, also run `fastboot erase misc` before `fastboot reboot`: dual boot leaves a note there that makes the camera start the old Linux in `recovery`.

### First boot

Log in as `user` with password `147147`, then change it right away (Settings, or `passwd` in a terminal).

To use your own username instead of `user`: create the new account, give it the same groups, log out and back in as it, then remove `user`:

```sh
sudo adduser yourname
for g in $(id -Gn user); do [ "$g" = user ] || sudo addgroup yourname "$g"; done
# log out, log in as yourname, check that `sudo true` works, then:
sudo deluser --remove-home user
```

The first boot grows the root filesystem to the whole partition, and the clock is set once Wi-Fi is connected. SSH is off; see [[Using Linux|Using-Linux#ssh]].

## Going back to Android

From a Linux-only install, in [[Flash mode]]:

```sh
fastboot flash boot boot.img
fastboot erase userdata
fastboot reboot
```

For `boot.img`, use your Magisk-patched image from [[Unlocking and backups]], or the plain `boot.img` from the 1.3.5.1 update zip if you don't want root. Not the one from your backup if it's from an older LightOS version. Erasing `userdata` erases Linux and everything in it.

Android sets itself up again; the first boot sits on the logo for a few minutes. With the Magisk-patched image, reinstall the Magisk app and let it finish its setup.

## Building it yourself

You need [pmbootstrap](https://wiki.postmarketos.org/wiki/Pmbootstrap) on Linux or [WSL](#from-windows-wsl).

```sh
git clone https://github.com/artillect/l16-linux
pmbootstrap init            # channel v26.06; any device for now
l16-linux/pmaports/sync.sh  # copies the L16 packages into pmbootstrap's pmaports
pmbootstrap init            # device light-lfc, UI phosh, init system openrc
pmbootstrap install --single-partition
```

Only OpenRC is supported so far. `--single-partition` has nothing to do with single or dual boot: it makes pmbootstrap produce one bare filesystem instead of a disk image with its own partition table, so that it can be flashed straight onto the `linux` partition. Then, in [[Flash mode]]:

```sh
pmbootstrap flasher flash_rootfs --partition linux
pmbootstrap flasher flash_kernel --partition recovery
fastboot reboot
```

For Linux only, use `--partition userdata` and `--partition boot` instead.

### From Windows (WSL)

pmbootstrap works in WSL 2. To let it reach the camera, share the camera with [usbipd-win](https://github.com/dorssel/usbipd-win) while it is in flash mode:

```powershell
usbipd list                          # the camera in flash mode is 18d1:d00d
usbipd bind --busid <busid>          # once, as administrator
usbipd attach --wsl --busid <busid>  # each time
```

If `attach` fails to load `vhci_hcd`, run `sudo modprobe vhci_hcd` in WSL first.
