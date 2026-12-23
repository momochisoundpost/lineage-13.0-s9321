# LineageOS 13.0 for NVIDIA Tegra 4i (`s9321` / Wiko Highway 4G)

**After 10 years on Android 4.4.2 KitKat, NVIDIA Tegra 4i (`T148` / `SL460N`) finally runs modern Android 6.0.1 Marshmallow in full SELinux Enforcing mode with complete NVIDIA hardware acceleration.**

This repository is the central hub, release archive, and reverse-engineering reference for bringing the **Wiko Highway 4G** (Tinno ODM `s9321`, board `ceres`) beyond KitKat — preserving 60.05 FPS 3D/HWC graphics, 1080p HW video decode/encode, 16 MP Camera ISP, Wi-Fi, Bluetooth, Audio, GPS, Icera i500 LTE modem/RIL, and multi-minute LP0 deep sleep using untouched KitKat vendor blobs via `LD_SHIM_LIBS` and targeted Linux `3.4.65` kernel backports.

---

## Latest Release

- **Download:** [lineage-13.0-20261223-UNOFFICIAL-s9321](https://github.com/momochisoundpost/lineage-13.0-s9321/releases/tag/lineage-13.0-20261223-UNOFFICIAL-s9321)

| File | MD5 |
|---|---|
| `lineage-13.0-20261223-UNOFFICIAL-s9321.zip` | `560c61a38ccab4fb88cfa3f25ab028d4` |
| `boot.img` | `bacef09b43c3a477f72d2dd89998341c` |

---

## What Makes Tegra 4i (`T148`) Hard — Key Reverse-Engineering Discoveries

Tegra 4i (`T148`) was NVIDIA's only integrated LTE Cortex-A9 r4 SoC (4+1 SMP, 60-core ULP GeForce `gr3d` v3, on-die Icera i500 baseband) and was skipped by mainline Linux and modern AOSP trees. Bringing it from KitKat (API 19) to Marshmallow (API 23) required solving several non-obvious hardware and ABI breaks:

1. **Undocumented Hybrid Hardware (`host1x03` + `gr3d` v3 + `MAX77660`):**
   - `T148` mixes Cortex-A9 + relocated PL310 L2 (`0x50061000`) with Tegra K1-style relocated APB DMA (`0x60020000`), Audio AHUB (`0x70300000`), `I2C6` (`0x7000D100`), and `host1x03` (`48` syncpoints, sync reg base moved to `0x2100`).
   - Stock `tegra148-ceres.dtb` is only a 1,161-byte 10-node stub; all board peripherals live in legacy C board files (`board-s9321*.c`).
2. **Never `patchelf` KitKat Vendor Blobs (`LD_SHIM_LIBS` Only):**
   - `patchelf` alters `PT_LOAD` alignment and trips Bionic's strict Marshmallow ELF loader. All vendor `.so` binaries remain untouched and are shimmed cleanly via `LD_SHIM_LIBS` in `init.ceres.rc`.
3. **GLES `eglMakeCurrent()` Stack Overflow (`libnvcpl.so`):**
   - Stock `libnvcpl.so` allocated a 48-byte stack buffer for KitKat `android::Parcel`, overflowing saved `r4` in `eglMakeCurrent()` on Marshmallow. Replaced with zero-`Parcel` C stubs (`libnvcpl.so` / `libcplconnectclient.so`).
4. **Tegra HWC 1.1 Dual-Crash (`libshim_hwc.so`):**
   - `hwcomposer.tegra.so` hardcoded `operator new(120)` (KitKat `sizeof(GraphicBuffer)`) causing heap corruption, and divided by `bytesPerPixel(format)` which returns `0` for planar YUV (`YV12`/`NV12`) on Marshmallow (`SIGFPE`). Intercepting `_Znwj(120)` and wrapping `bytesPerPixel` restores native `glcomposer` and dual-window Tegra DC overlays at **60.05 FPS** (with `-DDONT_USE_FENCE_SYNC` and triple-buffering).
5. **1080p HW Video, Camera ISP, Audio, GPS & Icera i500 LTE (`libshim_{omx,camera,icu51,gps,ril}.so`):**
   - Bridged `MemoryDealer` 2-arg → 3-arg ctor (`OMX.Nvidia.h264.{decode,encoder}`), `Singleton<SensorManager>` statics/ctors (Camera & GPS), ICU `_51` → `_55` + `/proc/asound/cards` parser (Audio), BoringSSL `CRYPTO_malloc` + `BIO_f_base64`, and `ifc_add_route` + `/modem` mountpoint (Icera i500 `rild`/`fild`).
6. **Kernel `3.4.65` Backports & Fixes:**
   - **SELinux Enforcing:** Backported policy v30 (`allowxperm`) + `SE_SBLABELSUPP` on `rootfs`/`debugfs`/`cgroup`.
   - **Runtime Storage Permissions (`vold`):** Backported Linux 3.8 `/proc/<pid>/ns/mnt` + `setns(CLONE_NEWNS)`.
   - **GPU Ceiling Fix (`pod_scaling.c`):** Fixed NVIDIA's `pod_scaling` devfreq governor unconditionally overwriting `df->max_freq` on every tick, enabling real GPU clock capping (`153.6–710.4 MHz`).
   - **768 MB ZRAM & Display/Haptic Fixes:** Enabled `CONFIG_SWAP=y` + LZO `zram0`, permanently disabled SmartDimmer contrast washout in `nvsd.c`, and fixed the `max77660_haptic.c` mutex deadlock.

> **Deep-Dive Documentation:**
> - [TECHNICAL_WRITEUP.md](TECHNICAL_WRITEUP.md) — Detailed engineering breakdown of every kernel backport, binary shim, and framework patch.
> - [TEGRA4I_HARDWARE_AND_ABI_REFERENCE.md](TEGRA4I_HARDWARE_AND_ABI_REFERENCE.md) — Complete T148 MMIO/IRQ/clock/powergate/I2C/GPIO map, `host1x03`/`gr3d` v3/`tegradc`/`nvmap` ioctls, Icera i500 BBC architecture, and Android 7.1+/Linux 4.x+ porting roadmap.

---

## Hardware Status

| Subsystem | Status | Details |
|---|---|---|
| Display / 3D GPU / HWC | **Working (60.05 FPS)** | `glcomposer`, dual-window Tegra DC overlays, SmartDimmer off (`cmu=1`) |
| HW Video Decode & Encode | **Working (1080p)** | `OMX.Nvidia.h264.decode` (NvMMLite) & `OMX.Nvidia.h264.encoder` (MSENC) |
| Camera & Flash/Torch | **Working (16 MP / 8 MP)** | Rear OV16825 + Front IMX179 + DW9714A VCM + SGM3780 flash |
| Wi-Fi & Networking | **Working** | BCM43341, `pmf=0`, Linux 3.4 `netd` patch, 112 updated root CAs |
| Bluetooth | **Working** | CM-13.0 `libbt-vendor.so` |
| Audio & Mic | **Working** | MAX98090 (`I2C6 0x10`), `-6 dB` mic gain |
| GPS | **Working** | Broadcom BCM4752 (`glgps_nvidiaTegra2android`, `0x6 MSB MSA`) |
| Cellular / LTE & RIL | **Working** | Icera i500 BBC (`fild`, `rild`, `libril-icera.so`) |
| Deep Sleep & Thermals | **Working** | Multi-minute LP0 deep sleep, ~200 ms resume |
| ZRAM Swap | **Working** | 768 MB LZO compressed swap (`swappiness=60`, `page-cluster=0`) |
| Power Plan | **Working** | NVIDIA Shield-style **Power Plan** Settings applet (Max Perf / Optimized / Battery Saver / Custom CPU+GPU+cores+LP) |
| Emojis | **Working** | Backported **Noto Color Emoji v2.047** (CBDT bitmap font) |
| Vibration / Haptics | **Untested** | Likely not working (`max77660_haptic` mutex deadlock fixed in kernel, vibrator HAL untested) |
| SELinux | **Enforcing** | Cold-boot `Enforcing`, zero restarting services |

---

## Source Repositories

| Repository | Description |
|---|---|
| [lineage-13.0-s9321](https://github.com/momochisoundpost/lineage-13.0-s9321) | Central hub, release builds, checksums, and reverse-engineering documentation |
| [android_kernel_wiko_s9321](https://github.com/momochisoundpost/android_kernel_wiko_s9321) | Complete Linux `3.4.65` kernel source with SELinux v30, `/proc/<pid>/ns/mnt`, ZRAM, and `pod_scaling.c` GPU fixes |
| [android_device_wiko_s9321](https://github.com/momochisoundpost/android_device_wiko_s9321) | Device tree, `BoardConfig.mk`, `rootdir/`, `sepolicy/`, `libnvcpl/`, and all `LD_SHIM_LIBS` shims |
| [proprietary_vendor_wiko_s9321](https://github.com/momochisoundpost/proprietary_vendor_wiko_s9321) | Proprietary vendor blobs and makefiles (`s9321` / `ceres`) |
| [android_hardware_nvidia_power](https://github.com/momochisoundpost/android_hardware_nvidia_power) | Tegra 4i Power HAL (`nvpowerhal.cpp`, `POWER_HINT_SET_PROFILE`, persistent PM QoS, `gr3d` scaling) |
| [s9321-cm13-patches](https://github.com/momochisoundpost/s9321-cm13-patches) | Clean `git diff` patches for `frameworks/native`, `frameworks/base`, `system/netd`, `packages/apps/Settings`, and `Settings_PowerPlan/` |

---

## Installation (TWRP)

> **CRITICAL WARNING:** **NEVER wipe, format, or overwrite the `MDM` partition (`mmcblk0p8`).** It holds your device's modem calibration/NVRAM.

1. Ensure TWRP recovery is installed on `SOS`.
2. Boot into TWRP.
3. For a clean flash: wipe **System**, **Cache**, **Dalvik / ART Cache**, and **Data** (leave `MDM` untouched).
4. Flash `lineage-13.0-20261223-UNOFFICIAL-s9321.zip`.
5. Reboot to system (first boot takes ~1–2 minutes for Dalvik optimization).

### Tips & Known Notes
- **microG on Android 6.0.1:** Use **microG GmsCore `v0.2.27.223616`** (or earlier). Newer `v0.3.x` builds exceed Android 6.0's Binder transaction buffer during `ContactsProvider` scans and crash `android.process.acore`. Signature spoofing (`FAKE_PACKAGE_SIGNATURE`) is not patched into this build.
- **2 GB RAM Tuning:** Heavy modern apps (e.g., Discord 201.x at ~450 MB PSS) will saturate 2 GB LPDDR3; lightweight/older API 23 clients and NewPipe run smoothly.
- **Camera2 API:** Defaults to `persist.tegra.camera2.manual=0` for rock-solid stock camera compatibility.

---

## License

- Kernel source & modifications (`android_kernel_wiko_s9321`): **GPLv2**
- Device tree, Power HAL, shims, and framework patches: **Apache License 2.0**
- Proprietary vendor blobs (`proprietary_vendor_wiko_s9321`): Copyright respective owners (NVIDIA / Wiko / Tinno / Broadcom / Icera)
