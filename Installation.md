The L16 **dual boots**: Linux is installed next to the stock LightOS, which keeps working. Linux's kernel goes into the `recovery` partition and its root filesystem into a 64 GiB `linux` partition; Android keeps `boot` and everything else.

Replacing Android entirely (Linux only) is not supported yet.

## Before you start

- [[Unlocking and backups]]: unlocked bootloader, stock partitions backed up.
- A `linux` partition: [[Making room for Linux]]. This erases Android's data.
- fastboot on your computer (on Windows, see the driver in [[Flash mode]]).

## Prebuilt image

Download from the newest [release](https://github.com/artillect/l16-linux/releases):

- `light-lfc-rootfs.img.xz`: the root filesystem
- `light-lfc-boot.img`: the signed kernel image
- `SHA256SUMS`

```sh
sha256sum -c SHA256SUMS
xz -d light-lfc-rootfs.img.xz
fastboot flash linux light-lfc-rootfs.img
fastboot flash recovery light-lfc-boot.img
fastboot reboot
```

`fastboot reboot` starts Android. Start Linux with `adb reboot recovery`, or with the camera unplugged, hold **Shutter** and **Power**.

Log in as `user` with password `147147`, then change it right away (Settings, or `passwd` in a terminal).

To use your own username instead of `user`: create the new account, give it the same groups, log out and back in as it, then remove `user`:

```sh
sudo adduser yourname
for g in $(id -Gn user); do [ "$g" = user ] || sudo addgroup yourname "$g"; done
# log out, log in as yourname, check that `sudo true` works, then:
sudo deluser --remove-home user
```

The first boot grows the root filesystem to the whole partition, and the clock is set once Wi-Fi is connected.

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

### From Windows (WSL)

pmbootstrap works in WSL 2. To let it reach the camera, share the camera with [usbipd-win](https://github.com/dorssel/usbipd-win) while it is in flash mode:

```powershell
usbipd list                          # the camera in flash mode is 18d1:d00d
usbipd bind --busid <busid>          # once, as administrator
usbipd attach --wsl --busid <busid>  # each time
```

If `attach` fails to load `vhci_hcd`, run `sudo modprobe vhci_hcd` in WSL first.
