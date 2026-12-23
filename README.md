# LineageOS 13.0 (Android 6.0.1) for Wiko Highway 4G (`s9321` / Tegra 4i `T148`)

Unofficial LineageOS 13.0 (CyanogenMod 13.0) port for the **Wiko Highway 4G** (Tinno ODM `s9321`, board `ceres`, **NVIDIA Tegra 4i `T148` / `SL460N`**, Linux `3.4.65`), running in **SELinux Enforcing** mode with full NVIDIA hardware acceleration and zero restarting services.

> **Status:** Daily-drivable / Release build — `lineage-13.0-20261223-UNOFFICIAL-s9321.zip`

## Latest Release Checksums

| File | MD5 |
|---|---|
| `lineage-13.0-20261223-UNOFFICIAL-s9321.zip` | `560c61a38ccab4fb88cfa3f25ab028d4` |
| `boot.img` | `bacef09b43c3a477f72d2dd89998341c` |

## What's Working

| Subsystem | Status | Notes |
|---|---|---|
| Display / 3D GPU / HWC | **Working (60.05 FPS)** | `glcomposer`, dual-window Tegra DC HW overlays (`libshim_hwc.so`), SmartDimmer washout disabled (`cmu=1`) |
| HW Video Decode & Encode | **Working (1080p)** | `OMX.Nvidia.h264.decode` (NvMMLite TVMR/NVAVP) & `OMX.Nvidia.h264.encoder` (MSENC) via `libshim_omx.so` |
| Camera & Flash/Torch | **Working (16 MP / 8 MP)** | Rear OV16825 + front IMX179 via `libshim_camera.so` |
| Wi-Fi & Networking | **Working** | BCM43341, `pmf=0`, Linux 3.4 `netd` patch, clean-flash firmware symlinks, 112 updated root CAs |
| Bluetooth | **Working** | CM-13.0 `libbt-vendor.so` |
| Audio & Mic | **Working** | MAX98090 (`I2C6 0x10`), `-6 dB` mic gain, `libshim_icu51.so` |
| GPS | **Working** | Broadcom BCM4752 (`glgps_nvidiaTegra2android` + `libshim_gps.so`, `0x6 MSB MSA`) |
| Cellular / LTE Modem & RIL | **Working** | Icera i500 BBC (`fild`, `rild`, `libril-icera.so` + `libshim_ril.so`) |
| LP0 Deep Sleep & Thermals | **Working** | Multi-minute LP0 deep sleep, ~200 ms resume |
| ZRAM Swap | **Working** | 768 MB LZO compressed swap (`CONFIG_SWAP=y`, `vm.swappiness=60`, `page-cluster=0`) |
| Power Plan Settings | **Working** | NVIDIA Shield-style **Power Plan** applet (Max Performance / Optimized / Battery Saver / Custom CPU+GPU+core+LP limits) |
| Modern Emojis | **Working** | Backported `NotoColorEmoji.ttf` v2.047 (CBDT bitmap format) |
| Runtime Permissions (`vold`) | **Working** | Linux 3.8 `/proc/<pid>/ns/mnt` + `setns(CLONE_NEWNS)` kernel backport |
| SELinux | **Enforcing** | Cold-boot `Enforcing`, zero restarting services |

## Known Notes

- **Camera2 API:** Defaults to standard legacy mode (`persist.tegra.camera2.manual=0`) for rock-solid compatibility with the stock camera app. An optional gated manual-sensor bridge (`nv-picture-iso`, `nv-exposure-time`, `nv-focus-position`) exists in the framework.
- **microG on Android 6.0.1:** Use **microG GmsCore `v0.2.27.223616`** (or earlier). Newer `v0.3.x` builds can exceed Android 6.0's Binder transaction parcel limit during `ContactsProvider` scans and crash `android.process.acore`. Signature spoofing (`FAKE_PACKAGE_SIGNATURE`) is not patched into this build.
- **App RAM usage:** The device has 2 GB LPDDR3. Heavy modern React Native / WebView apps (e.g., Discord 201.x using ~450 MB PSS alone) will cause UI jank; the ROM itself is lean (`system_server` ~58 MB, `SystemUI` ~50 MB).

## Installation (TWRP)

> **Warning:** **NEVER wipe, format, or overwrite the `MDM` partition (`mmcblk0p8`)** — it contains your device's modem calibration/NVRAM.

1. Back up your data and verify you have TWRP installed in `SOS` (recovery).
2. Boot into TWRP.
3. For a clean flash: wipe **System**, **Cache**, **Dalvik / ART Cache**, and **Data** (do **not** touch `MDM`).
4. Flash `lineage-13.0-20261223-UNOFFICIAL-s9321.zip`.
5. Reboot to system. First boot takes ~1–2 minutes to optimize Dalvik cache.

## Technical Details & Source Structure

- [TECHNICAL_WRITEUP.md](TECHNICAL_WRITEUP.md) — full reverse-engineering summary (kernel backports, `LD_SHIM_LIBS` binary shims, Power HAL/GPU fix, framework patches).
- Proprietary blobs are **not** included; extract them from your own stock `S9321_PR_KK_WIKO_FR_02_17` firmware using `extract-files.sh`.

## License

- Kernel modifications: GPLv2
- Android device tree / HAL / shims / patches: Apache License 2.0

## Source Repositories (Spider Web)

| Repository | Description |
|---|---|
| [lineage-13.0-s9321](https://github.com/momochisoundpost/lineage-13.0-s9321) | Hub, release builds, MD5 checksums, and [TECHNICAL_WRITEUP.md](TECHNICAL_WRITEUP.md) |
| [android_device_wiko_s9321](https://github.com/momochisoundpost/android_device_wiko_s9321) | Device tree, SELinux policy, rootdir (stab.ceres, init.ceres.rc), and all LD_SHIM_LIBS shims |
| [android_hardware_nvidia_power](https://github.com/momochisoundpost/android_hardware_nvidia_power) | Tegra 4i Power HAL (
vpowerhal.cpp, POWER_HINT_SET_PROFILE, persistent PM QoS, gr3d scaling) |
| [s9321-cm13-patches](https://github.com/momochisoundpost/s9321-cm13-patches) | Linux 3.4.65 kernel diff, rameworks/native, rameworks/base, system/netd, and Settings Power Plan UI |
| [android_kernel_wiko_s9321](https://github.com/momochisoundpost/android_kernel_wiko_s9321) | Full Linux `3.4.65` kernel source (SELinux v30, `/proc/<pid>/ns/mnt`, ZRAM, `pod_scaling.c` GPU `max_freq` fix) |
| [proprietary_vendor_wiko_s9321](https://github.com/momochisoundpost/proprietary_vendor_wiko_s9321) | Full `vendor/wiko/s9321` proprietary blobs & makefiles |
