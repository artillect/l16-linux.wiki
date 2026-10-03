## Switching between Linux and Android

With dual boot:

- A restart from Linux comes back to Linux.
- The **Android** quick setting (pull down the top bar) restarts into the stock LightOS.
- From Android, `adb reboot recovery` starts Linux. So does holding **Shutter** and **Power** with the USB cable unplugged.
- Powering on normally starts Android.

With Linux only, there is no Android to switch to; see [[Installation|Installation#going-back-to-android]] to bring it back.

## SSH

SSH lets you use the camera's terminal from your computer, and copy files to and from it. It's off on a new install. Change your password first (anyone who can reach the camera could log in with the default one), then turn it on, now and at every boot:

```sh
sudo rc-update add sshd default
sudo rc-service sshd start
```

The SSH switch in Settings (System) doesn't work: it only knows systemd, and this runs OpenRC.

With the USB cable plugged in, the camera is at `172.16.42.1`: `ssh user@172.16.42.1`. On Wi-Fi, use the camera's address from its network's details (the gear next to it) in Settings → Wi-Fi.

To log in without typing the password each time, give the camera your computer's SSH key. If you don't have one yet, make it with `ssh-keygen` (press Enter at each question). Then, from your computer:

```sh
ssh-copy-id user@172.16.42.1
```

On Windows, which has no `ssh-copy-id`, in PowerShell (if your key is `id_rsa.pub` instead, use that name):

```powershell
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh user@172.16.42.1 "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
```

After reinstalling, your computer warns that the camera's host key changed. Remove the old one with `ssh-keygen -R 172.16.42.1`.

## Updates

Installs use the [l16-linux package repository](https://artillect.github.io/l16-linux/) along with postmarketOS's own, so updates are the usual:

```sh
sudo apk upgrade
```

Kernel updates are signed and written automatically, to `recovery` with dual boot or `boot` with Linux only.

## Phone apps

The image leaves out Phosh's phone apps. On an install from before 0.1.0, remove them with:

```sh
sudo apk del calls chatty
```

## Firmware

No firmware ships with this port. It is loaded at every boot from the stock `modem`, `persist`, `dsp`, `bluetooth` and `system` partitions, so don't wipe them.
