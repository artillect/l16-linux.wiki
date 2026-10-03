Knobs for the L16's own hardware, for anyone who wants it to behave differently. Most of this needs root (`sudo`). How the camera works inside is on [[Camera internals]].

## Status light

The light by the shutter button is an RGB LED: `/sys/class/leds/rgb:status`, a multicolour LED on the PMI8994's LPG.

- `multi_index` is `blue green red`, and `multi_intensity` takes the three levels in that order (0-255).
- `brightness` scales all three (0-511).
- `trigger` is `none`, or `pattern` for a hardware pattern that keeps running while the camera sleeps.

The `light-lfc-led` service drives it like stock: blue breathing while charging, solid blue when full, red breathing below 10%. It only writes when the battery state changes. To take the light over, stop the service, and keep it from starting at boot:

```sh
sudo rc-service light-lfc-led stop
sudo rc-update del light-lfc-led
```

Solid green:

```sh
L=/sys/class/leds/rgb:status
echo none | sudo tee $L/trigger
echo "0 255 0" | sudo tee $L/multi_intensity
echo 511 | sudo tee $L/brightness
```

Blinking, with the hardware pattern (pairs of brightness and milliseconds). `repeat` must be `-1`: the LPG plays a pattern once or forever, and the trigger starts at 0. All three colours share the pattern, so a breathing colour mixes its channels at equal levels.

```sh
echo pattern | sudo tee $L/trigger
echo -1 | sudo tee $L/repeat
echo "511 500 511 0 0 500 0 0" | sudo tee $L/hw_pattern
```

Off: `echo 0 | sudo tee $L/brightness`. [light-lfc-led](https://github.com/artillect/l16-linux/blob/main/pmaports/device/testing/device-light-lfc/light-lfc-led) is a short shell script, and a good starting point for your own.

## Touch strip

The strip is an input device named **Light L16 touch strip**: `ABS_X` from 0 at one end to 767 at the other, and `BTN_TOUCH` while a finger is on it. The default user can read it (group `video`). Find its node with:

```sh
grep -l "Light L16 touch strip" /sys/class/input/event*/device/name
```

Outside the camera app, the `light-lfc-strip-volume` service turns it into volume keys: a tenth of the strip per step, sent as real volume key presses, so Phosh shows its volume display. It stands aside while `l16-camera` runs, which uses the strip for zoom. To use the strip for something else, stop the service:

```sh
sudo rc-service light-lfc-strip-volume stop
sudo rc-update del light-lfc-strip-volume
```

A minimal reader, with nothing but Python:

```python
import struct

EV_KEY, EV_ABS, ABS_X, BTN_TOUCH = 1, 3, 0, 330
with open("/dev/input/event2", "rb") as f:     # the strip's node, as found above
    while True:
        _, _, typ, code, value = struct.unpack("llHHi", f.read(24))
        if typ == EV_ABS and code == ABS_X:
            print("position", value)
        elif typ == EV_KEY and code == BTN_TOUCH:
            print("touch" if value else "release")
```

A new touch reports its position first, then the touch-down. The volume service ([light-lfc-strip-volume](https://github.com/artillect/l16-linux/blob/main/pmaports/device/testing/device-light-lfc/light-lfc-strip-volume)) shows how to send key presses through `uinput`.

Now and then the strip's controller loses its calibration and reports a touch that never lifts. The driver resets it when a touch lasts 20 seconds, so holding a finger on the strip that long also resets it.

## Shutter button

The shutter button is part of the `gpio-keys` input device (group `video`): a half press sends `KEY_CAMERA_FOCUS` and a full press `KEY_CAMERA`. Nothing uses them outside the camera app, so they're free for your own scripts.

## Vibration

The DW7800 motor is a force-feedback input device, `dw7800-haptics`. Phosh's feedback (feedbackd) uses it. Any program that plays a rumble effect works; [ffrumble.py](https://github.com/artillect/l16-linux/blob/main/tools/ffrumble.py) plays one. Give it the motor's node (find it like the strip's, with `grep -l dw7800-haptics /sys/class/input/event*/device/name`), how long to rumble in milliseconds, and optionally a strength from 0 to 65535:

```sh
sudo python3 ffrumble.py /dev/input/eventN 200
```

## Sleep and reboots

- **Suspend on blank:** a few seconds after the screen blanks on battery, the camera suspends, like a phone. It doesn't suspend on external power. It's `light-lfc-suspend-on-blank`, started from `/etc/xdg/autostart` (and, for the login screen, `/usr/share/phrog/autostart`). To keep your session awake, hide it with a file of your own that updates don't touch: `~/.config/autostart/light-lfc-suspend-on-blank.desktop` containing `[Desktop Entry]` and `Hidden=true`.
- **Where a reboot goes:** in a dual-boot install, `/sys/module/reboot_mode/parameters/default_mode` picks it: `recovery` starts Linux (the default), `normal` starts Android. The **Android** quick setting (pull down the top bar) sets `normal` for one reboot.

## Camera

- **Messages:** `echo 1 | sudo tee /sys/module/light_ccb/parameters/debug` logs every message to and from the camera ASICs in `dmesg`.
- **Controls:** the camera's controls (exposure, ISO, EV, flash, focus area, zoom, metering, preview module) are V4L2 controls on its subdev. List them with `v4l2-ctl -d /dev/v4l-subdevN --list-ctrls`, where `N` is the subdev whose `/sys/class/video4linux/v4l-subdevN/name` says `light-ccb`.
- **Scripted photos:** [l16-shoot](https://github.com/artillect/l16-linux/blob/main/tools/l16-shoot) takes photos from a script. `l16-shoot capture 28 DIR`, then `l16-shoot transfer DIR`, then `l16-lri-assemble OUT.lri DIR/asic*.raw`. It needs a preview running from another program, for example `gst-launch-1.0 libcamerasrc ! fakesink` in a second terminal. Not in the camera app, which keeps the transfer streams to itself (and PipeWire apps such as Snapshot don't see the cameras).
- **App settings:** the camera app keeps its settings in `~/.config/l16-camera/settings`, one `key=value` per line.
