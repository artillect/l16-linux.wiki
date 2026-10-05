Getting the camera ready takes four steps, in this order:

1. [Back up the stock partitions](#1-back-up-the-stock-partitions)
2. [Update LightOS to 1.3.5.1](#2-update-lightos-to-1351)
3. [Unlock the bootloader](#3-unlock-the-bootloader)
4. [Root Android with Magisk](#4-root-android-with-magisk)

## 1. Back up the stock partitions

> [!IMPORTANT]
> Do this before installing anything. Light no longer exists, and there is no official way to get the L16's firmware back.

`persist` and `lightcal` matter most: they hold factory calibration unique to each camera, and nothing else has a copy. `lightcal` is the camera modules' calibration, which every photo carries (stock's and this port's); `persist` holds the motion sensors' settings. Linux also loads its firmware from `modem`, `persist`, `dsp`, `bluetooth` and `system`, so those must stay on the camera (don't wipe them).


Reading partitions needs root. LightOS runs an old Android 6 kernel, so the [VIKIROOT](https://github.com/hyln9/VIKIROOT/releases/tag/v0.1.1) exploit gives a root shell without changing anything on the camera (method from [this XDA post](https://xdaforums.com/t/light-l16-firmware.4403267/post-87850603)).

1. In Android, enable developer options and USB debugging.
2. Download the VIKIROOT release and extract the `exploit` file.
3. Copy it to the camera, open a shell on the camera, and run it there (`2222` is the value the XDA post uses):
   ```sh
   adb push exploit /data/local/tmp
   adb shell
   cd /data/local/tmp
   chmod +x exploit
   ./exploit 2222
   ```
   If it hangs at "waiting for reverse connect shell", toggle Bluetooth off and on. No prompt appears afterwards; `whoami` should print `root`. Keep this shell open for the next step: its commands run on the camera, as root.
4. Copy the important partitions to internal storage. Each `dd` line copies one whole partition (the names in `/dev/block/bootdevice/by-name/` are the camera's partitions) into a file in an `l16-backup` folder:
   ```sh
   mkdir -p /storage/emulated/0/l16-backup
   cd /dev/block/bootdevice/by-name
   dd if=persist of=/storage/emulated/0/l16-backup/persist.img bs=4m
   dd if=lightcal of=/storage/emulated/0/l16-backup/lightcal.img bs=4m
   dd if=modemst1 of=/storage/emulated/0/l16-backup/modemst1.img bs=4m
   dd if=modemst2 of=/storage/emulated/0/l16-backup/modemst2.img bs=4m
   dd if=fsg of=/storage/emulated/0/l16-backup/fsg.img bs=4m
   dd if=boot of=/storage/emulated/0/l16-backup/boot.img bs=4m
   dd if=recovery of=/storage/emulated/0/l16-backup/recovery.img bs=4m
   ```
5. On your computer, in a new terminal, copy the folder off the camera. It lands in the folder your terminal is in. Keep it somewhere safe, ideally in more than one place:
   ```sh
   adb pull /storage/emulated/0/l16-backup
   ```

What these are:

- `persist`, `lightcal`, `modemst1`, `modemst2`, `fsg`: unique to your camera, with no copy anywhere else. `lightcal` is the camera modules' calibration, `persist` the motion sensors' settings, and `modemst1`, `modemst2` and `fsg` the modem's settings and calibration (GPS runs on the modem).
- `boot`, `recovery`: Android's kernel and recovery, which you flash back to undo an install.

Everything else (`system`, `modem`, `dsp`, `bluetooth`, the bootloaders and the rest) is the same on every L16 and can be recovered from the 1.3.5.1 update zip, so backing it up is optional. To be thorough anyway, back up every partition except `userdata` (Android's storage, which is where the backups are going). It needs several GB free, and takes a few minutes; it prints each partition's name as it starts copying it:

```sh
cd /dev/block/bootdevice/by-name
for p in *; do [ "$p" = userdata ] || { echo "$p"; dd if=$p of=/storage/emulated/0/l16-backup/$p.img bs=4m; }; done
```

LightOS's `dd` is too old for `status=progress`, so it can't show progress within a partition. `system` (3 GB) is the slow one; `dd` prints a summary line when each partition finishes.

## 2. Update LightOS to 1.3.5.1

1.3.5.1 is Light's last release, and what this port is built and tested on: Linux loads its firmware from LightOS's partitions. Check your version with `adb shell getprop ro.build.id`; if it says `LightOS-1.3.5.1-118`, skip this step.

> [!WARNING]
> - **Back up first** (step 1). The update reformats `persist`, where the motion sensors' factory settings live, and only writes one sensor settings file back. It leaves the camera calibration in `lightcal` alone (its files were checked before and after an update).
> - **No Magisk.** Root can soft-brick the camera during the update. Temporary root (VIKIROOT) is fine: it doesn't change anything.
> - Do it **before unlocking the bootloader**. That's how it was done here; updating while unlocked is untested.
> - Charge the battery to at least half. Photos and other data are kept.

1. Download `LFC-1351-0-00WW-A01-update.zip` from the [Light-L16-Archive](https://github.com/helloavo/Light-L16-Archive/releases/tag/1.3.5.1). Before using it, make sure it downloaded completely and is Light's original file: its size should be exactly 676,639,832 bytes, and its SHA-256 fingerprint should be
   ```
   3ec0d49fd225cb44eae6eb61ce0d26b2da634684a63af450c7c1e398e6d08854
   ```
   Get the fingerprint with `sha256sum LFC-1351-0-00WW-A01-update.zip` (Linux), `shasum -a 256 LFC-1351-0-00WW-A01-update.zip` (macOS), or `Get-FileHash LFC-1351-0-00WW-A01-update.zip` in PowerShell (Windows; it prints capital letters, which count as the same). If either doesn't match, download it again.
2. Copy it, still zipped, to the top of the camera's internal storage:
   ```sh
   adb push LFC-1351-0-00WW-A01-update.zip /sdcard/
   ```
   (Or over USB file transfer, into *L16 → Internal storage*.)
3. Unplug the camera, turn it off, and turn it back on.
4. A notification offers the update. Agree to the terms and choose **Install Now**. The camera restarts several times.
5. Once it's back in Android, confirm the update took: `adb shell getprop ro.build.id` should now print `LightOS-1.3.5.1-118`. If it still shows the old version, the update didn't install; check that the zip is at the top of internal storage, still zipped, and restart the camera to get the notification again.

## 3. Unlock the bootloader

In [[Flash mode]]:

```sh
fastboot oem devlock off
fastboot reboot
```

This lets fastboot write the camera's partitions, which every later step needs. No unlock code is needed, nothing appears on screen, and your data is kept.

## 4. Root Android with Magisk

[[Making room for Linux]] needs lasting root in Android. Use **[Magisk 26.4](https://github.com/topjohnwu/Magisk/releases/tag/v26.4)**: it's the version this was done with, and the notes below are about it.

1. Install the Magisk 26.4 APK on the camera: `adb install Magisk-v26.4.apk`.
2. Open the Magisk app and look at **Installed** on its home screen:
   - **26.4** (or another version): the camera is already rooted. You're done here.
   - **N/A**: not rooted. Continue.
3. Take `boot.img` out of `LFC-1351-0-00WW-A01-update.zip` (from step 2) and copy it to the camera: `adb push boot.img /sdcard/Download/`. Use this one, not the one from your backup: that is from your old LightOS version.
4. In the Magisk app, choose *Install → Select and Patch a File*, and pick `boot.img` in Downloads. It saves `magisk_patched-26400_*.img` next to it.
5. Copy it to your computer, restart into flash mode, and flash it. This replaces Android's kernel with the patched one (flashing the update zip's plain `boot.img` the same way undoes it). Replace `XXXXX` with the end of the file's actual name:
   ```sh
   adb pull /sdcard/Download/magisk_patched-26400_XXXXX.img magisk_patched.img
   adb reboot bootloader
   fastboot flash boot magisk_patched.img
   fastboot reboot
   ```
6. Open Magisk once more and let it finish its setup.

The community image `boot_magisk_1_3_5_1_hy.img` shared on Discord for LightOS 1.3.5.1 was checked against the official 1.3.5.1 boot image and Magisk 26.4: the kernel and the stock files are unchanged, and Magisk's files match the official APK. Patching the `boot.img` from the update zip yourself gives the same result without trusting a download.

With Magisk 26.4, only the first raw block device opened in each `su -c` call can be read or written (run one `dd` per `su -c`), and Android's own `dd` can't handle large offsets (use Magisk's `/sbin/.magisk/busybox/dd`).
