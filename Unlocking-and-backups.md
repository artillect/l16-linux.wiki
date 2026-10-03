Getting the camera ready takes four steps, in this order:

1. [Back up the stock partitions](#1-back-up-the-stock-partitions)
2. [Update LightOS to 1.3.5.1](#2-update-lightos-to-1351)
3. [Unlock the bootloader](#3-unlock-the-bootloader)
4. [Root Android with Magisk](#4-root-android-with-magisk)

## 1. Back up the stock partitions

> [!IMPORTANT]
> Do this before installing anything. Light no longer exists, and there is no official way to get the L16's firmware back.

`persist` and `lightcal` matter most: they hold factory calibration unique to each camera, and nothing else has a copy. `lightcal` is the camera modules' calibration, which every photo carries (stock's and this port's); `persist` holds the motion sensors' settings. Linux also loads its firmware from `modem`, `persist`, `dsp`, `bluetooth` and `system`, so those must stay intact.


Reading partitions needs root. LightOS runs an old Android 6 kernel, so the [VIKIROOT](https://github.com/hyln9/VIKIROOT/releases/tag/v0.1.1) exploit gives a root shell without changing anything on the camera (method from [this XDA post](https://xdaforums.com/t/light-l16-firmware.4403267/post-87850603)).

1. In Android, enable developer options and USB debugging.
2. Download the VIKIROOT release and extract the `exploit` file.
3. Run it:
   ```sh
   adb push exploit /data/local/tmp
   adb shell
   cd /data/local/tmp
   chmod +x exploit
   ./exploit 2222
   ```
   If it hangs at "waiting for reverse connect shell", toggle Bluetooth off and on. No prompt appears afterwards; `whoami` should print `root`.
4. Copy each partition to internal storage, for example:
   ```sh
   dd if=/dev/block/bootdevice/by-name/persist of=/storage/emulated/0/persist.img bs=4m
   ```
   Do the same for `lightcal`, `boot`, `recovery`, `modem`, `system` and every other partition in `/dev/block/bootdevice/by-name/`, then copy the images to your computer with `adb pull`.

## 2. Update LightOS to 1.3.5.1

1.3.5.1 is Light's last release, and what this port is built and tested on: Linux loads its firmware from LightOS's partitions. Check your version with `adb shell getprop ro.build.id`; if it says `LightOS-1.3.5.1-118`, skip this step.

> [!WARNING]
> - **Back up first** (step 1). The update reformats `persist`, where the motion sensors' factory settings live, and only writes one sensor settings file back. It leaves the camera calibration in `lightcal` alone (its files were checked before and after an update).
> - **No Magisk.** Root can soft-brick the camera during the update. Temporary root (VIKIROOT) is fine: it doesn't change anything.
> - Do it **before unlocking the bootloader**. That's how it was done here; updating while unlocked is untested.
> - Charge the battery to at least half. Photos and other data are kept.

1. Download `LFC-1351-0-00WW-A01-update.zip` from the [Light-L16-Archive](https://github.com/helloavo/Light-L16-Archive/releases/tag/1.3.5.1) (676,639,832 bytes). Check it:
   ```
   sha256: 3ec0d49fd225cb44eae6eb61ce0d26b2da634684a63af450c7c1e398e6d08854
   ```
2. Copy it, still zipped, to the top of the camera's internal storage:
   ```sh
   adb push LFC-1351-0-00WW-A01-update.zip /sdcard/
   ```
   (Or over USB file transfer, into *L16 → Internal storage*.)
3. Unplug the camera, turn it off, and turn it back on.
4. A notification offers the update. Agree to the terms and choose **Install Now**. The camera restarts several times.
5. Check: `adb shell getprop ro.build.id` should print `LightOS-1.3.5.1-118`.

## 3. Unlock the bootloader

In [[Flash mode]]:

```sh
fastboot oem devlock off
fastboot reboot
```

No unlock code is needed, nothing appears on screen, and your data is kept.

## 4. Root Android with Magisk

[[Making room for Linux]] needs lasting root in Android. Use **[Magisk 26.4](https://github.com/topjohnwu/Magisk/releases/tag/v26.4)**: it's the version this was done with, and the notes below are about it.

1. Install the Magisk 26.4 APK on the camera: `adb install Magisk-v26.4.apk`.
2. Open the Magisk app and look at **Installed** on its home screen:
   - **26.4** (or another version): the camera is already rooted. You're done here.
   - **N/A**: not rooted. Continue.
3. Take `boot.img` out of `LFC-1351-0-00WW-A01-update.zip` (from step 2) and copy it to the camera: `adb push boot.img /sdcard/Download/`. Use this one, not the one from your backup: that is from your old LightOS version.
4. In the Magisk app, choose *Install → Select and Patch a File*, and pick `boot.img` in Downloads. It saves `magisk_patched-26400_*.img` next to it.
5. Copy it to your computer and flash it:
   ```sh
   adb pull /sdcard/Download/magisk_patched-26400_XXXXX.img magisk_patched.img
   adb reboot bootloader
   fastboot flash boot magisk_patched.img
   fastboot reboot
   ```
6. Open Magisk once more and let it finish its setup.

The community image `boot_magisk_1_3_5_1_hy.img` shared on Discord for LightOS 1.3.5.1 was checked against the official 1.3.5.1 boot image and Magisk 26.4: the kernel and the stock files are unchanged, and Magisk's files match the official APK. Patching the `boot.img` from the update zip yourself gives the same result without trusting a download.

With Magisk 26.4, only the first raw block device opened in each `su -c` call can be read or written (run one `dd` per `su -c`), and Android's own `dd` can't handle large offsets (use Magisk's `/sbin/.magisk/busybox/dd`).
