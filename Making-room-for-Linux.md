> [!NOTE]
> **You only need this page if you want to keep Android.** There are two ways to install Linux on the L16, and only one of them needs it.

## Do you need this?

**Keeping Android (dual boot).** Linux is installed alongside the stock LightOS, and both stay on the camera. Turning the camera on normally starts Android; holding Shutter and Power starts Linux, and each can restart into the other. This is the way to go if you still want Light's own camera app, or want to try Linux without giving anything up. The catch is that Linux needs its own space on the camera's storage, which Android is using all of. This page takes 64 GiB from Android's storage and gives it to Linux, in a new partition called `linux`. It needs root in Android, and it erases Android's photos, apps and settings once (Android itself keeps working).

**Replacing Android (Linux only).** Linux takes Android's place and gets all of the camera's storage. Nothing needs repartitioning and you don't need root, so **skip this page** and go to [[Installation]]. This also erases Android's photos, apps and settings, and Android won't be on the camera afterwards, but you can put it back later: [[Installation|Installation#going-back-to-android]] explains how.

The rest of this page sets up dual boot, and only needs doing once.

> [!CAUTION]
> **This erases everything stored in Android**: photos, apps, settings. Copy off anything you want to keep first (`adb pull /sdcard/DCIM`). It also rewrites the partition table of the camera's main storage; a mistake there can leave Android unable to boot. Follow the steps exactly, and keep the backups from step 2 until you're done.

## You need

- An unlocked bootloader and **Magisk 26.4** root in Android: see [[Unlocking and backups]]. (The temporary VIKIROOT root is untested for this.)
- USB debugging on, and adb and fastboot on your computer.
- Python 3 on your computer, and [`l16-gpt.py`](https://github.com/artillect/l16-linux/raw/main/tools/l16-gpt.py).

> [!IMPORTANT]
> Run exactly one `dd` per `su -c`. With Magisk, only the first raw disk access in each `su -c` works; later ones fail with "Permission denied" and write nothing. Use Magisk's busybox `dd` (`/sbin/.magisk/busybox/dd`): Android's own `dd` fails at large offsets.

## 1. Find the disk size

```sh
adb shell su -c "cat /sys/block/sda/size"
```

This prints the size in 512-byte sectors (`488030208` on the camera this was done on). It's `SIZE` below.

## 2. Back up the partition table

The first and last MiB of the disk hold the partition table. These two commands copy them from the camera into two files on your computer, which are how you undo all of this if anything goes wrong. Work out `TAIL` = `SIZE` ÷ 8 − 256 (`61003520` on the camera this was done on), and put your number in place of `TAIL`:

```sh
adb exec-out su -c "/sbin/.magisk/busybox/dd if=/dev/block/sda bs=4096 count=256" > sda_head1M.img
adb exec-out su -c "/sbin/.magisk/busybox/dd if=/dev/block/sda bs=4096 skip=TAIL count=256" > sda_tail1M.img
```

Both files must be exactly 1048576 bytes. Keep them.

> [!WARNING]
> On Windows, run these two in Command Prompt or Git Bash, not PowerShell: PowerShell's `>` re-encodes the output as text and corrupts the files.

## 3. Make the new partition table

On your computer:

```sh
python3 l16-gpt.py sda_head1M.img sda_tail1M.img SIZE
```

It shows the current table. The last partition should be `userdata`; if it isn't, or the tool reports damage, stop. Then:

```sh
python3 l16-gpt.py sda_head1M.img sda_tail1M.img SIZE --add-linux 64 gpt
```

This writes four files to `gpt/`: `gpt-new-primary.img` and `gpt-new-backup.img` (the new table), and `gpt-orig-*.img` (the current one, for undoing). It also prints the two `dd` commands for your camera. Use those, since the `seek` value depends on your disk size.

## 4. Write it

> [!CAUTION]
> **This is the step that changes the camera's storage.** Check that the `SEEK` value is the one `l16-gpt.py` printed for your camera, and that you still have `sda_head1M.img` and `sda_tail1M.img` from step 2: they're the only way to undo a mistake here.

The first command copies the new table to the camera; the other two write it over the old one at the start and end of the disk. Put your `SEEK` value in the last one:

```sh
adb push gpt/gpt-new-primary.img gpt/gpt-new-backup.img /data/local/tmp/
adb shell su -c "/sbin/.magisk/busybox/dd if=/data/local/tmp/gpt-new-primary.img of=/dev/block/sda bs=4096 seek=0 conv=fsync"
adb shell su -c "/sbin/.magisk/busybox/dd if=/data/local/tmp/gpt-new-backup.img of=/dev/block/sda bs=4096 seek=SEEK conv=fsync"
```

`SEEK` is the number from the second command `l16-gpt.py` printed (`61003743` on the camera this was done on).

## 5. Erase userdata

`userdata` is now smaller than the filesystem on it, so Android has to start fresh. This deletes all of Android's photos, apps and settings (the warning at the top of this page):

```sh
adb reboot bootloader
fastboot getvar partition-size:userdata   # smaller than before
fastboot erase userdata
fastboot reboot
```

Android sets itself up again. The first boot sits on the logo for a few minutes while it encrypts the new storage. Magisk root survives; reinstall the Magisk app if it's gone.

The `linux` partition is ready. Continue with [[Dual boot]].

## Undoing it

Write the original table back the same way, using `gpt-orig-primary.img` and `gpt-orig-backup.img` with the same `seek` values as in step 4. Then erase `userdata` again as in step 5.
