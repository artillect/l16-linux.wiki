> [!IMPORTANT]
> **Want to keep Android?** Then this isn't your page: follow [[Dual boot]] instead. The steps here **replace Android with Linux**: they overwrite Android's kernel and erase its storage (you can [put Android back](#going-back-to-android) later).

This page installs Linux on its own. Linux takes Android's place: its kernel goes into `boot` and its root filesystem into `userdata`, so it gets all of the camera's storage and nothing needs repartitioning.

## Before you start

- [[Unlocking and backups]]: unlocked bootloader, stock partitions backed up.
- Copy off anything in Android you want to keep (`adb pull /sdcard/DCIM`): flashing erases Android's photos, apps and settings.
- fastboot on your computer (on Windows, see the driver in [[Flash mode]]).

## Prebuilt image

Download from the newest [release](https://github.com/artillect/l16-linux/releases):

- `light-lfc-rootfs.img.xz`: the root filesystem
- `light-lfc-boot.img`: the signed kernel image
- `SHA256SUMS`

Put all three in one folder and open a terminal there.

**Check the download.** `SHA256SUMS` lists a fingerprint for each file. Checking them confirms the files arrived complete and unchanged, so you don't flash a broken download onto your camera:

```sh
sha256sum -c SHA256SUMS
```

Each file should say `OK`. If one says `FAILED`, download it again. On Windows, in PowerShell, run `Get-FileHash light-lfc-rootfs.img.xz` and `Get-FileHash light-lfc-boot.img`, and check that each hash matches the one next to that file's name in `SHA256SUMS` (open it in Notepad; capital and small letters count as the same).

**Unpack the root filesystem.** It's compressed to save download time, and fastboot needs it unpacked:

```sh
xz -d light-lfc-rootfs.img.xz
```

This leaves `light-lfc-rootfs.img` (about 2 GB) in its place. On Windows, use [7-Zip](https://www.7-zip.org/): right-click the file, then 7-Zip → Extract Here.

Then, in [[Flash mode]]:

> [!CAUTION]
> **These commands erase Android.** `userdata` is Android's storage: flashing Linux there deletes every photo, app and setting in it. `boot` is Android's kernel: Linux's replaces it, so Android won't start afterwards. Before running them, make sure your backups from [[Unlocking and backups]] are on your computer, and copy off anything you want to keep from Android. If Linux is already installed here, this also erases it and everything in it.

```sh
fastboot flash userdata light-lfc-rootfs.img
fastboot flash boot light-lfc-boot.img
fastboot reboot
```

The camera now starts Linux. `recovery` and flash mode are untouched.

If the camera had a dual-boot install before, also run `fastboot erase misc` before `fastboot reboot`: dual boot leaves a note there that makes the camera start the old Linux in `recovery`.

## First boot

Log in as `user` with password `147147`, then change it right away (Settings, or `passwd` in a terminal).

To use your own username instead of `user`: create the new account, give it the same groups, log out and back in as it, then remove `user`. Removing it deletes everything in its home folder, photos included, so move anything you want to keep to the new account first:

```sh
sudo adduser yourname
for g in $(id -Gn user); do [ "$g" = user ] || sudo addgroup yourname "$g"; done
# log out, log in as yourname, check that `sudo true` works, then:
sudo deluser --remove-home user
```

The first boot grows the root filesystem to the whole partition, and the clock is set once Wi-Fi is connected. SSH is off; see [[Using Linux|Using-Linux#ssh]].

## Going back to Android

> [!CAUTION]
> **This erases Linux and everything in it**, photos taken in Linux included. Copy off anything you want to keep first (from Linux, or over SSH with `scp`).

For `boot.img`, use your Magisk-patched image from [[Unlocking and backups]], or the plain `boot.img` from the 1.3.5.1 update zip if you don't want root. Not the one from your backup if it's from an older LightOS version. Then, in [[Flash mode]]:

```sh
fastboot flash boot boot.img
fastboot erase userdata
fastboot reboot
```

Android sets itself up again; the first boot sits on the logo for a few minutes. With the Magisk-patched image, reinstall the Magisk app and let it finish its setup.

## Building it yourself

You need [pmbootstrap](https://wiki.postmarketos.org/wiki/Pmbootstrap) on Linux or [WSL](#from-windows-wsl).

```sh
git clone https://github.com/artillect/l16-linux
pmbootstrap init            # channel v26.06; any device for now
l16-linux/pmaports/sync.sh  # copies the L16 packages into pmbootstrap's pmaports
pmbootstrap init            # device light-lfc, UI phosh, service manager systemd (the default)
pmbootstrap install --single-partition
```

systemd with Phosh is what's tested and released. OpenRC (for a UI that defaults to it, such as Sxmo or Sway) and UIs other than Phosh are community-supported: the L16's services come in OpenRC versions too, installed automatically on an OpenRC system, but nobody tests them before a release, and things made for Phosh (Viewfinder staying in landscape, the Android quick setting) won't work elsewhere. Reports and fixes are welcome. `--single-partition` has nothing to do with single or dual boot: it makes pmbootstrap produce one bare filesystem instead of a disk image with its own partition table, so that it can be flashed straight onto a partition. Then, in [[Flash mode]]:

> [!CAUTION]
> As with the prebuilt image, **this erases Android** (its storage and its kernel) and any Linux already installed here. Have your backups on your computer first.

```sh
pmbootstrap flasher flash_rootfs --partition userdata
pmbootstrap flasher flash_kernel --partition boot
fastboot reboot
```

For dual boot, flash to the partitions in [[Dual boot|Dual-boot#building-it-yourself]] instead.

### From Windows (WSL)

pmbootstrap works in WSL 2. To let it reach the camera, share the camera with [usbipd-win](https://github.com/dorssel/usbipd-win) while it is in flash mode:

```powershell
usbipd list                          # the camera in flash mode is 18d1:d00d
usbipd bind --busid <busid>          # once, as administrator
usbipd attach --wsl --busid <busid>  # each time
```

If `attach` fails to load `vhci_hcd`, run `sudo modprobe vhci_hcd` in WSL first.
