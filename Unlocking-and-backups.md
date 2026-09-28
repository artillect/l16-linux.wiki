## Unlocking the bootloader

In [[Flash mode]]:

```sh
fastboot oem devlock off
fastboot reboot
```

No unlock code is needed, nothing appears on screen, and your data is kept.

## Backing up the stock partitions

> [!IMPORTANT]
> Do this before installing anything. Light no longer exists, and there is no official way to get the L16's firmware back.

`persist` matters most: it holds factory calibration unique to each camera. Linux also loads its firmware from `modem`, `persist`, `dsp`, `bluetooth` and `system`, so those must stay intact.

### Temporary root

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
   dd if=/dev/block/bootdevice/by-name/persist of=/storage/emulated/0/persist.img
   ```
   Do the same for `boot`, `recovery`, `modem`, `system` and every other partition in `/dev/block/bootdevice/by-name/`, then copy the images to your computer with `adb pull`.

### Permanent root (optional)

To keep root in Android, patch your own `boot.img` from the backup with the [Magisk](https://github.com/topjohnwu/Magisk) app, then flash it:

```sh
adb reboot bootloader
fastboot flash boot magisk_patched.img
fastboot reboot
```

Open Magisk once more to finish its setup. With Magisk, only the first raw block device opened in each `su -c` call can be read (run one `dd` per `su -c`), and Android's own `dd` can't handle large offsets (use `/sbin/.magisk/busybox/dd`).
