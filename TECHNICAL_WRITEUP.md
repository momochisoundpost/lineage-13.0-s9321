# Reverse Engineering NVIDIA Tegra 4i (`s9321` / `ceres`) Beyond Android 4.4 KitKat

Public technical write-up of the kernel backports, binary ABI shims, HAL fixes, and framework patches powering **LineageOS 13.0 (Android 6.0.1, SELinux Enforcing)** on the **Wiko Highway 4G** (Tinno ODM `s9321`, board `ceres`, NVIDIA Tegra 4i `T148` / `SL460N`).

---

## 1. Kernel Backports & Fixes (`kernel/wiko/s9321`, Linux `3.4.65`)

1. **SELinux Policy v30 + `rootfs` Xattr Backport:** Backported AOSP `android-3.4` policy v30 (`allowxperm` / `ioctl`) and enabled `SE_SBLABELSUPP` for `rootfs`, `debugfs`, and `cgroup` in `security/selinux/hooks.c` so `/init` transitions properly to `u:r:init:s0` under **Enforcing** mode.
2. **Linux 3.8 Mount Namespace Backport (`/proc/<pid>/ns/mnt` + `setns(CLONE_NEWNS)`):** Implemented `proc_alloc_inum`/`proc_free_inum`, magic symlinks in `/proc/<pid>/ns/mnt`, and `mntns_operations` across `include/linux/proc_fs.h`, `fs/proc/{generic,inode,namespaces}.c`, and `fs/{mount.h,namespace.c}` for Marshmallow `vold` runtime permission remounts.
3. **Permanent SmartDimmer Washout Fix (`drivers/video/tegra/dc/nvsd.c`):** Forced `settings->enable = 0` in `nvsd_init()` while keeping `cmu_enable=1`.
4. **Haptic Mutex Deadlock Fix (`drivers/input/misc/max77660_haptic.c`):** Fixed missing unlock on `enable_lock` for invalid writes.
5. **Marshmallow `netd` Netfilter Configs:** Enabled `CONFIG_NETFILTER_XT_TARGET_IDLETIMER=y`, `CONFIG_NETFILTER_XT_MATCH_OWNER=y`, and `CONFIG_NETFILTER_XT_TARGET_TCPMSS=y`.
6. **ZRAM Swap (`CONFIG_SWAP=y`):** `CONFIG_ZRAM=y` and `CONFIG_ZSMALLOC=y` were already enabled; enabling `CONFIG_SWAP=y` with `fstab.ceres` (`zramsize=805306368`) and `swapon_all /fstab.ceres` brings up 768 MB LZO compressed swap.
7. **GPU `max_freq` Clamp Fix (`drivers/video/tegra/host/gr3d/pod_scaling.c`):** Replaced unconditional `df->min_freq = ext_stat->min_freq; df->max_freq = ext_stat->max_freq;` overwrites on every devfreq tick with bounds clamping so userspace/Power HAL GPU ceilings take effect.

---

## 2. Binary Shims (`LD_SHIM_LIBS` — zero `patchelf` on vendor blobs)

All stock KitKat vendor blobs remain untouched and are shimmed via `export LD_SHIM_LIBS` in `init.ceres.rc`:

| Shim / Stub | Target Blob | Root Cause | Fix |
|---|---|---|---|
| `libnvcpl.so` / `libcplconnectclient.so` | `libGLESv2_tegra_impl.so` | 48-byte KitKat `Parcel` stack buffer overflowed in `eglMakeCurrent()` | Clean zero-`Parcel` C stubs returning `-1` |
| `libshim_hwc.so` | `hwcomposer.tegra.so` | Hardcoded `operator new(120)` heap overflow + `SIGFPE` on `bytesPerPixel(YUV) == 0` | Intercepts `_Znwj(120)` → `sizeof(GraphicBuffer)` and wraps `bytesPerPixel` (`<=0` → `1`) |
| `libshim_omx.so` | `libnvomxadaptor.so` | KitKat 2-arg `MemoryDealer` ctor vs Marshmallow 3-arg ctor | Forwards to 3-arg ctor with `flags=0` |
| `libshim_camera.so` | `camera.tegra.so` | KitKat `Singleton<SensorManager>` statics, 36-byte ctor, old signatures | Exports statics + safe 36-byte no-op ctor + `getInstanceForPackage("camera")` forwarders (avoid overriding `strtol`/`strtod`, which breaks `NvCameraIspConfigFileLoad`!) |
| `libshim_icu51.so` | `audio.primary.tegra.so`, `libnvoice.so` | Missing `snd_card_get_card_id_from_sub_string()` + ICU `_51` symbols | Parses `/proc/asound/cards` and forwards `_51` → `_55` |
| `libshim_gps.so` | `glgps_nvidiaTegra2android` | BoringSSL removed `CRYPTO_malloc`; old `SensorManager` ABI | Forwards `CRYPTO_malloc` → `malloc` + wraps `SensorManager` |
| `libshim_ril.so` | `libril-icera.so` | BoringSSL removed `BIO_f_base64`; `libnetutils` removed `ifc_add_route` | Implements `BIO_METHOD` base64 filter + IPv4/IPv6 `ifc_add_route` |

---

## 3. Power HAL, Settings & Framework Patches

- **SurfaceFlinger 60.05 FPS:** Triple-buffering (`NUM_FRAMEBUFFER_SURFACE_BUFFERS := 3`), DispSync phase offsets (`7.5 ms` / `5.0 ms`), and keeping `-DDONT_USE_FENCE_SYNC` in `frameworks/native/libs/gui/Android.mk`.
- **HWUI & WebView:** `debug.hwui.render_dirty_regions=false` and `eglClientWaitSyncKHR` fallback in `eglApi.cpp`.
- **Tegra 4i Power HAL & Power Plan Applet:** `hardware/nvidia/power/nvpowerhal.cpp` wired to `/dev/cpu_freq_{min,max}`, `/dev/{min,max}_online_cpus`, `/dev/emc_freq_min`, `gr3d` `min_freq`/`max_freq`, and `no_lp` via `POWER_HINT_SET_PROFILE` (`0x12`). UI implemented as `PowerPlanSettings` (`packages/apps/Settings`) with speedometer dashboard icon (`ic_settings_power_plan.xml`).
- **Wi-Fi / Networking:** Disabled Linux 3.10+ `FRA_UID_START`/`END` in `system/netd/server/RouteController.cpp`, `pmf=0` for `bcmdhd`, clean-flash BCM43341 firmware symlinks in `init.ceres.rc`.
- **Memory & Security:** Marshmallow `jemalloc` (removed `MALLOC_IMPL := dlmalloc`), 112 updated root CAs, and `NotoColorEmoji.ttf` v2.047 (CBDT bitmap format).
- **Camera2 Note:** A gated manual-sensor bridge (`persist.tegra.camera2.manual`) maps `SENSOR_SENSITIVITY`, `SENSOR_EXPOSURE_TIME`, and `LENS_FOCUS_DISTANCE` to NVIDIA's `nv-picture-iso`, `nv-exposure-time`, and `nv-focus-position`. It defaults to `0` for maximum stock camera compatibility.
