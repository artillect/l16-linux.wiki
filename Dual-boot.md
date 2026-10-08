Dual boot keeps the stock LightOS on the camera and installs Linux alongside it. Turning the camera on normally starts Android; holding **Shutter** and **Power** starts Linux, and each can restart into the other.

Linux's kernel goes into the `recovery` partition and its root filesystem into its own 64 GiB `linux` partition. Android keeps `boot` and everything else.

> [!IMPORTANT]
> This page is only for dual boot. To replace Android with Linux instead, follow [[Installation]], not this page. Don't mix the two: the Linux-only commands overwrite Android's kernel and erase its storage.

## Before you start

- [[Unlocking and backups]]: unlocked bootloader, stock partitions backed up, Magisk root in Android.
- [[Making room for Linux]]: the `linux` partition. This erases Android's photos, apps and settings once.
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

> [!WARNING]
> **These commands replace the camera's recovery with Linux's kernel**, and fill the `linux` partition. Android and its data are left alone, but keep the `recovery` backup from [[Unlocking and backups]]: it's how you remove Linux later. If Linux is already installed here, this erases it and everything in it, photos taken in Linux included.

```sh
fastboot flash linux light-lfc-rootfs.img
fastboot flash recovery light-lfc-boot.img
fastboot reboot
```

`fastboot reboot` starts Android. Start Linux with `adb reboot recovery`, or with the camera unplugged, hold **Shutter** and **Power**.

Then see [[First boot|Installation#first-boot]] for logging in. Switching between the two afterwards is in [[Using Linux]].

## Building it yourself

You need [pmbootstrap](https://wiki.postmarketos.org/wiki/Pmbootstrap) on Linux or WSL (on Windows, see [[Installation|Installation#from-windows-wsl]] for reaching the camera from WSL).

```sh
git clone https://github.com/artillect/l16-linux
pmbootstrap init            # channel v26.06; any device for now
l16-linux/pmaports/sync.sh  # copies the L16 packages into pmbootstrap's pmaports
pmbootstrap init            # device light-lfc, UI phosh, service manager systemd (the default)
pmbootstrap install --single-partition
```

Then, in [[Flash mode]]:

> [!WARNING]
> As with the prebuilt image, this replaces the camera's recovery and erases any Linux already installed here. Android is left alone.

```sh
pmbootstrap flasher flash_rootfs --partition linux
pmbootstrap flasher flash_kernel --partition recovery
fastboot reboot
```

## Removing Linux

> [!CAUTION]
> **This erases Linux and everything in it, and Android's photos, apps and settings too.** Copy off anything you want to keep from both first.

To go back to Android alone, put the original partition table back as in [[Making room for Linux|Making-room-for-Linux#undoing-it]]. That also erases Android's data again. Then, in [[Flash mode]], put back the stock recovery from your backup and clear the note that makes the camera start Linux:

```sh
fastboot flash recovery recovery.img
fastboot erase misc
fastboot reboot
```
