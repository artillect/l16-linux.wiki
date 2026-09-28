## Layout

| Path | What |
|---|---|
| `pmaports/` | `device-light-lfc` and `linux-light-lfc`; `sync.sh` copies them into pmbootstrap's pmaports |
| `kernel/patches/` | The L16 changes against msm8996-mainline `v6.19.5-msm8996`, one topic per patch |
| `kernel/config-light-lfc.aarch64` | Kernel config (arm64 defconfig + `l16.config`) |
| `kernel/mkpatches.sh` | Regenerates `patches/` from a kernel tree |
| `tools/` | On-device test and debug helpers |

## Kernel

Base: [msm8996-mainline](https://gitlab.com/msm8996-mainline/linux), tag `v6.19.5-msm8996` (commit `1aed438cb5f4`).

1. Check out that tag and `git apply kernel/patches/*.patch`.
2. Make your changes, then `kernel/mkpatches.sh <tree>`.
3. `pmaports/sync.sh`, bump `pkgrel`, `pmbootstrap checksum linux-light-lfc`, `pmbootstrap build linux-light-lfc`.

## How it boots

FIH's LK boots `boot` normally and `recovery` for the recovery reboot reason. It only boots images followed by an Android Verified Boot 1.0 signature, but doesn't check the key: `light-lfc-bootsig` appends one from boot-deploy's `deviceinfo_mkinitfs_postprocess` hook, with a key made on the camera. Dual boot is detected from the root partition's name (`linux`): `light-lfc-bootmode` then makes plain reboots ask for `recovery` (a patched reboot-mode driver). Linux-only installs keep the kernel in `boot` instead.
