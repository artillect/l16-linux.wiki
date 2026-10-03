The L16's bootloader speaks fastboot ("flash mode"). There is no fastboot menu: the screen stays on the Light logo.

## adb and fastboot

Two command-line tools from Google do all the talking to the camera: `adb` while Android runs, and `fastboot` in flash mode, which writes partitions. Get them from [SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools) (on Linux, your distribution usually packages them as `android-tools` or `adb` and `fastboot`). Unzip it and open a terminal in its folder, or add the folder to your `PATH`, so the commands on these pages work. On Windows, fastboot also needs the driver below.

## Entering flash mode

**With the buttons:**

1. Power off the camera and plug it into your computer.
2. Hold **Shutter** and **Power**.
3. When it turns on, let go of **Power** but keep holding **Shutter**.

Check with `fastboot devices`: it should print one line, the camera's serial number followed by `fastboot`. If it prints nothing, the camera isn't in flash mode or (on Windows) the driver isn't set up yet.

> [!NOTE]
> With the USB cable **unplugged**, the same buttons boot `recovery` instead, which is Linux once it's installed.

**From Android** (USB debugging on): `adb reboot bootloader`

**From Linux:** `sudo reboot-mode bootloader`

## Leaving flash mode

`fastboot reboot` (starts Android), or hold **Power** for about 15 seconds.

## Windows driver

In flash mode the L16 is USB ID `18D1:D00D`, which the Google USB Driver doesn't cover.

1. Enter flash mode.
2. In [Zadig](https://zadig.akeo.ie/), choose *Options → List All Devices*, select the device with USB ID `18D1 D00D`, and install *WinUSB*.
3. In Device Manager, open the device's properties and copy its *Device instance path* (Details tab). The serial is the part after the last backslash, e.g. `LFCXXXXXXXXXXXXX`.
4. Zadig registers a different interface GUID than fastboot looks for. In PowerShell as administrator, replacing `<serial>`:
   ```powershell
   $k = 'HKLM:\SYSTEM\CurrentControlSet\Enum\USB\VID_18D1&PID_D00D\<serial>\Device Parameters'
   Set-ItemProperty -Path $k -Name DeviceInterfaceGUIDs -Type MultiString -Value @('{2520BF43-6602-4851-A5BE-33CAE90B7028}','{F72FE0D4-CBCB-407D-8814-9ED673D0DD6B}')
   ```
5. Unplug and replug. `fastboot devices` should list it.
