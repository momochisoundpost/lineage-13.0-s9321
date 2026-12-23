# NVIDIA Tegra 4i (`T148` / `SL460N`) & Wiko Highway 4G (`s9321` / `ceres`) â€” Complete Hardware, Kernel, & Binary ABI Reference

> **Purpose:** Authoritative reverse-engineering reference for porting **Linux 4.x+ / mainline kernels** and **Android 7.1 Nougat / 8.1 Oreo+ custom ROMs** to the undocumented NVIDIA Tegra 4i (`T148` / `SL460N`) SoC and Wiko Highway 4G (Tinno ODM `s9321`, board `ceres`).
> **Sources:** Stock DTB (`tegra148-ceres.dtb`), Linux `3.4.65` kernel source (`kernel/wiko/s9321`), closed-source KitKat vendor blobs (`stock_dump/system/`), and live hardware verification.

---

## 1. Executive Summary of Undocumented T148 Quirks

1. **Stock `tegra148-ceres.dtb` is only a 1,161-byte 10-node stub** (`nvidia,ceres`, `nvidia,tegra148`). Every board peripheral, PMIC rail, I2C slave, DSI panel, camera sensor, and pinmux lives in legacy C board files (`board-s9321*.c`, compiled via `CONFIG_MACH_S9321=y`).
2. **T148 is a unique hybrid between Tegra 3 (`T30`), Tegra 4 (`T114`), and Tegra K1 (`T124`):**
   - **CPU:** 4+1 **Cortex-A9 r4p1** (like T30) with an **external PL310 L2 cache relocated to `0x50061000`** (moved from `0x50043000` on T20/T30; absent on A15-based T114/T124).
   - **Peripherals:** Uses **T124-style relocated APB DMA (`0x60020000`, stride 64 B)**, **relocated Audio AHUB (`0x70300000`, 64 KB)**, and **6 I2C controllers** (adding T148/T124 `I2C6` at `0x7000D100`, SPI 63 â€” which hosts the **MAX98090** audio codec on `s9321`).
   - **Memory / IRAM:** **Single-channel LPDDR3 MC/EMC** (`0x70019000` / `0x7001B000`) with **192 KB IRAM** (shrunk from 256 KB on T20/T30/T114/T124).
   - **Host1x & GPU:** Uses **`host1x03`** (`12` channels, `48` syncpoints, sync reg base moved to **`0x2100`**, GR3D ACTMON IRQ bit `14`) â€” **skipped by mainline Linux** (which jumps from `host1x02` [T114] to `host1x04` [T124]). GPU is **`gr3d` v3** (`2` pixel pipes Ã— `6` ALUs = 12 fragment clusters / 60 cores, vs T114's `4Ã—3` = 72 cores).
   - **Display Controller:** Asymmetric **5-window Head A / 4-window Head B** (`Win A/B/C` Gen1 + `Win D/H` Gen2 linear-only 1Ã—), with **hardware flip/invert removed on all windows** (unlike T114).
   - **On-Die Icera i500 LTE Baseband (`BBC`):** Shares DRAM via `MC_BBC_MEM_REGIONS_0` (`0x700190F0`, 56 MB usable extmem `0x3800000`), signals AP via PMC/Flow Controller IPC (`INT_BB2AP_INT0=120`, `INT_BB2AP_MEM_REQ_SOON_INT=189`), introduces **LP1BB** suspend downgrade, and uses OBEX over `/dev/ttySHM0` + `tegra_bbc_proxy` sysfs to control host PMIC rails (`MAX77660`).
3. **Wiko Highway 4G (`s9321`) hardware corrections vs reference `ceres`:**
   - **Audio Codec:** **Maxim MAX98090** at `I2C6 0x10` (NOT RT5640, NOT MAX97236).
   - **Cameras:** **OmniVision OV16825** (16 MP Rear, `I2C3 0x36`) + **Sony IMX179** (8 MP Front, `I2C3 0x10`) + **DW9714A** VCM focuser (`I2C3 0x0C`) + **SGM3780** torch/flash.
   - **Touchscreen:** **Synaptics DSX I2C** (`I2C2 0x39`), NOT SPI.
   - **PMIC:** **Maxim MAX77660** (`I2C5 0x23`, IRQ 118) â€” **never mainlined** (this is the #1 blocker for Linux 4.x+ bring-up).

---

## 2. T148 SoC Memory Map, IRQs, Clocks & Powergates

### 2.1 MMIO Memory Map (`arch/arm/mach-tegra/include/mach/iomap.h`)

| Subsystem / Block | Physical Base | Size | T148-Specific Quirks |
|---|---|---|---|
| **DRAM** | `0x80000000` | up to 2 GB | Single-channel LPDDR3 |
| **IRAM** | `0x40000000` | **`192 KB`** | Reduced from 256 KB; first 1 KB = CPU reset handler |
| **Host1x (`host1x03`)** | `0x50000000` | `0x28000` | Sync reg base offset **`0x2100`** (was `0x3000`) |
| **ARM PERIPH (SCU/GIC/TWD)** | `0x50040000` | `8 KB` | GIC CPU `0x50040100`, TWD `0x50040600` (PPI 13 / IRQ 29) |
| **GIC Distributor** | `0x50041000` | `4 KB` | Cortex-A9 GIC |
| **PL310 L2 Cache** | **`0x50061000`** | `4 KB` | **Relocated from `0x50043000`** (T20/T30); absent on T114/T124 |
| **VI / ISP / GR2D / GR3D** | `0x54080000` / `54100000` / `54140000` / `54180000` | `256 KB` ea | Host1x clients (`gr3d` v3 = 60-core ULP GeForce) |
| **DC1 / DC2 / HDMI / DSIA / DSIB** | `0x54200000` / `240000` / `280000` / `300000` / `400000` | `256 KB` ea | `s9321` uses DC1 + DSIA (`Sharp 5" 1080p`); HDMI disabled |
| **MSENC / TSEC** | `0x544C0000` / `0x54500000` | `256 KB` ea | H.264/VP8 HW encoder v3.0 / Security engine v1.0 |
| **ICTLRs (Pri..Quint)** | `0x60004000`..`0x60004400` | `64 B` ea | 5 legacy ICTLRs (160 SPIs) |
| **Timers / TMRUS / WDT** | `0x60005000`..`0x6000519F` | â€” | TMRUS `0x60005010`, WDT0 `0x60005100` |
| **CAR (Clock & Reset)** | `0x60006000` | `4 KB` | 6 enable/reset banks (`L, H, U, V, W, X`) |
| **Flow Controller** | `0x60007000` | `0x510+` | CPU G/LP cluster switch + BBC IPC (`+0x500/504/508`) |
| **GPIO** | `0x6000D000` | `4 KB` | 8 banks (256 GPIOs), compatible with `nvidia,tegra30-gpio` |
| **BSEA / VDE** | `0x60010000` / `0x6001A000` | `4 KB` / `0x3C00` | AVP/VDE HW video decode |
| **APB DMA** | **`0x60020000`** (CH0 **`0x60021000`**, stride **64 B**) | `4 KB` | **Relocated from `0x6000A000` (stride 32 B)**; matches T124 |
| **APB_MISC (Pinmux/ChipID)** | `0x70000000` | `4 KB` | `TEGRA_CHIPID_TEGRA14 = 0x14` |
| **UART A / B / C / D / E** | `0x70006000` / `6040` / `6200` / `6300` / `6400` | `64â€“256 B` | UARTA=console, UARTB=GPS, UARTC=BT |
| **PWM (PWFM0..3)** | `0x7000A000` (stride `0x10`) | `256 B` | Backlight PWM |
| **I2C 1..6** | `0x7000C000`, `C400`, `C500`, `C700`, `D000`, **`D100`** | `256â€“512 B` | **I2C6 (`0x7000D100`, SPI 63)** added on T148 |
| **SPI 1..6** | `0x7000D400`..`0x7000DE00` (stride `0x200`) | `512 B` ea | Same IP as `spi-tegra114` |
| **RTC / KBC / PMC** | `0x7000E000` / `E200` / `E400` | `256 B+` | PMC IPC at `+0x500/504/508`, LP0 scratch regs |
| **FUSE / KFUSE / SE** | `0x7000F800` / `FC00` / `70012000` | `1K / 1K / 8K` | GPU pipe/ALU fuse config, speedo IDs |
| **MC / EMC** | `0x70019000` / `0x7001B000` | `2 KB` ea | Single-channel; MC `+0xF0` = `MC_BBC_MEM_REGIONS_0`, `+0x200/204` = hotreset |
| **SOCTHERM / MIPI_CAL** | `0x700E2000` / `0x700E3000` | `4 KB` / `256 B` | Same SOCTHERM IP as T114 |
| **CL-DVFS (DFLL)** | `0x70110000` | `1 KB` | Closed-loop CPU DVFS over I2C5 (`0x23` reg `0x47`) |
| **MIPI BIF** | **`0x70120000`** | `1 KB` | T148-only battery interface (SPI 22) |
| **Audio Cluster (AHUB)** | **`0x70300000`** | **`64 KB`** | **Relocated from `0x70080000`**; APBIF0..9, AHUB `0x800`, I2S0..4 `0x1000..1400`, DAM0..2, AMX0..1, ADX0..1, DMIC0..1, BBC1 |
| **SDMMC 1..4** | `0x78000000` / `0200` / `0400` / `0600` | `512 B` ea | SDMMC1=BCM43341 Wi-Fi, SDMMC4=eMMC |
| **USB 1..3 (EHCI/UDC)** | `0x7D000000` / `4000` / `8000` | `16 KB` ea | USB1=UTMI OTG |

### 2.2 Key IRQs (Linux IRQ = GIC SPI + 32)
- **TWD:** PPI 13 (IRQ `29`) | **SDMMC1..4:** `46, 47, 51, 63` | **USB1..3:** `52, 53, 129` | **MIPI BIF:** `54`
- **GPIO Banks 1..8:** `64, 65, 66, 67, 87, 119, 121, 157`
- **UART A..E:** `68, 69, 78, 122, 123` | **I2C 1..6:** `70, 116, 124, 152, 85, 95`
- **SOCTHERM / EDP / SE:** `80, 83, 90` | **Host1x Syncpt / Gen:** `97, 99` | **VI / ISP:** `101, 103` | **DISP1 / DISP2 / HDMI:** `105, 106, 107`
- **PMC Wake:** `108` | **External PMU (MAX77660):** `118` | **Audio Cluster:** `135`
- **BBC IPC (`BB2AP_INT1` / `INT0` / `MEM_REQ_SOON`):** `112`, `120`, `189`
- **AVP / VDE (`SHR_SEM_INBOX_IBF` / `VDE` / `AVP_UCQ`):** `36`, `49`, `50`

### 2.3 CAR Clock Banks, PLLs & Powergate Partitions
- **6 CAR Enable/Reset Banks:** `L` (`0x004/010`), `H` (`0x008/014`), `U` (`0x00C/018`), `V` (`0x358/360`), `W` (`0x35C/364`), **`X` (`0x28C/280`)**.
- **PLLs:** `pll_x` (`0x0E0`, CPU G/LP, up to 2.01 GHz), `pll_m` (`0x090`, EMC/DRAM, `CONFIG_TEGRA_PLLM_SCALED=y`), `pll_c` (`0x080`), `pll_c2` (`0x4E8`, GR3D/MSENC), `pll_c3` (`0x4FC`), `pll_p` (`0x0A0`, fixed 408 MHz), `pll_a` (`0x0B0`, audio), `pll_d` (`0x0D0`, DSI), `pll_d2` (`0x4B8`, HDMI), `pll_u` (`0x0C0`, USB).
- **25 Powergate IDs (`powergate-t14x.c`):** `0=CRAIL`, `1=3D` (single partition), `2=VENC` (`isp/vi/csi`, **requires `DISA` ON**), `4=VDEC`, `5=C0L2`, `6=MPE` (`msenc`), `7=HEG` (`2d/epp`), `9..11=CPU1..3`, `12=CELP`, `14=CPU0`, `15..16=C0NC/C1NC`, `18=DISA` (**requires `tegra14x_mipical_calibrate()` WAR on unpowergate**), `19=DISB` (**requires `DISA` ON**), `20..22=XUSBA/B/C`, `23=VIC`, `24=IRAM`.
- **MC Hotreset Errata (`CONFIG_TEGRA_ERRATA_1213083`):** Requires 10 Âµs delay + 5 consecutive identical reads of `MC_CLIENT_HOTRESET_STAT` (`0x204`) during MC flush.

---

## 3. Wiko Highway 4G (`s9321`) Board Map

### 3.1 PMIC (`MAX77660`, I2C5 `0x23`, IRQ `118`)
Integrates 7 Buck regulators, 18 LDOs, 5 Load Switches, 3A battery charger, USB VBUS extcon, GPADC (`VTHM` thermal), dual-SIM hot-swap, 32 kHz clocks, ERM haptic motor, RTC, and 10 PMIC GPIOs:
- **Core/CPU/DRAM/BB:** `BUCK1/2` = `vdd_core` / `vdd_cpu` (SKU 1000 uses external TI `LP8755` at `0x60` for `vdd_cpu`), `BUCK3` = 1.2V LPDDR3, `BUCK4` = 1.1V `vdd_bb`, `BUCK5` = 1.8V always-on `vddio_sys`, `BUCK6/7` = `vdd_1v7_rf` / `vdd_2v65_rf`.
- **Peripherals:** `LDO2` (2.8V IMX179/DW9714A), `LDO3` (1.2V cam DVDD), `LDO4` (3.0V LCD/Touch), `LDO5` (2.8V MAX98090/OV16825), `LDO7/8` (SoC/BB PLLs), `LDO9` (2.8V sensors), `LDO14` (2.85V eMMC), `LDO15/16` (SIM0/SIM1), `SW1` (1.8V LCD), `SW2` (1.8V cam), `SW3` (1.8V audio/sensors), `SW5` (1.2V `avdd_dsi_csi`).

### 3.2 Complete I2C Bus & Slave Map

| Linux Bus | Controller | Rate | 7-bit Addr | Device | GPIOs / Notes |
|---|---|---|---:|---|---|
| **I2C-0** | `i2c1` (`0x7000C000`) | 100 kHz | `0x36` | **MAX17048** Fuel Gauge | Alert `PJ2`; 2350 mAh battery |
| | | | `0x39` | **Avago APDS-993x** ALS/Prox | IRQ `PN0` |
| | | | `0x4C` | **NCT72 / NCT1008** Thermal | Alert `PO1` |
| | | | `0x68` | **Invensense MPU-6515** Gyro/Accel | IRQ `PM7`; bridges **AK8963** compass at **`0x0E`** |
| **I2C-1** | `i2c2` (`0x7000C400`) | 100 kHz | `0x39` | **Synaptics DSX** Touchscreen | ATTN `PN1` (105), RST `PN2` (106); cap keys Menu/Home/Back |
| **I2C-2** | `i2c3` (`0x7000C500`) | 400 kHz | `0x0C` | **DW9714A** VCM Focuser | `/dev/focuser` |
| | | | `0x10` | **Sony IMX179** 8 MP Front Cam | 2-lane CSI-A; RST `PS3`, PWDN `PS2`, CSI-MUX `PS4`=1 |
| | | | `0x36` | **OmniVision OV16825** 16 MP Rear Cam | 4-lane CSI-A; PWDN `PS2`, SHTDN `PS0`, CSI-MUX `PS4`=0; EEPROM `0x50, 0x52..56` |
| **I2C-3** | `i2c4` (`0x7000C700`) | 100 kHz | â€” | HDMI DDC | Unused (HDMI disabled) |
| **I2C-4** | `i2c5` (`0x7000D000`) | 400 kHz | `0x23` | **Maxim MAX77660** PMIC | IRQ 118; CL-DVFS enabled |
| | | | `0x60` | **TI LP8755** (SKU 1000 only) | Optional external `vdd_cpu` |
| **I2C-5** | `i2c6` (`0x7000D100`) | 400 kHz | **`0x10`** | **Maxim MAX98090** Audio Codec | IRQ `PO5` (117), LDO1_EN `PN3`, HP_DET `MAX77660_GPIO5`, I2S0/I2S1/BBC1 |

### 3.3 Display, Storage, UARTs, Connectivity & Keys
- **Display (`panel-s-1080p-5.c`):** Sharp 5" 1080Ã—1920 24-bit 4-lane DSI video mode (`pclk=143.7 MHz`, H `1080/10/50/100`, V `1920/2/4/4` â†’ `60.045 Hz`). GPIOs: `PG4` RST, `PG3` AVDD EN, `PG2` BL PWM, `PG1` TE.
- **Storage & Wi-Fi:** `sdhci-tegra.3` = 8-bit eMMC (136 MHz, `tap=3, trim=3`); `sdhci-tegra.0` = Broadcom **BCM43341** Wi-Fi SDIO (82 MHz, `WLAN_PWR=PL7 (95)`, `WLAN_WOW=PO2 (114)`); no microSD slot (`sdhci-tegra.2` disabled).
- **UARTs:** `ttyS0` = debug console; `/dev/ttyHS1` (UARTB, 921600 baud) = Broadcom **BCM4752** GPS (`AP_GPS_EN = PH7 = GPIO 63`); `/dev/ttyHS2` (UARTC) = **BCM43341** Bluetooth (`BT_EN=PM3 (99)`, `BT_HOST_WAKE=PM2 (98)`, `BT_EXT_WAKE=PM1 (97)`).
- **Flash & Keys:** **SGM3780** torch (`PS5`) / flash (`PS1`); `KEY_POWER=PJ4`, `KEY_VOLUMEUP=PJ6`, `KEY_VOLUMEDOWN=PJ5`.

---

## 4. `host1x03`, `gr3d` v3, `tegradc`, & `nvmap` IOCTL Reference

### 4.1 Host1x Client Class IDs & Syncpoints
- `host1x03` (`0x01`, syncpt `0`), `gr3d` v3 (`0x60`, syncpt `22`, waitbase `3`, mlock `5`), `gr2d` (`0x51`/`0x52`/`0x58`, syncpts `18, 19, 30`, waitbases `1, 2`), `vi` (syncpts `11..17`), `isp` (syncpts `15..17`), `msenc` v3.0 (`0x21`, syncpt `23`, waitbase `4`), `tsec` v1.0 (`0xE0`, syncpt `28`, waitbase `5`), `nvavp` (syncpt `10`), `tegradc.0/.1` (syncpts `5..9, 20..21, 24..27, 31`).
- **`gr3d` v3 HW Errata (`gr3d_t114.c`):** Per-pipe ctxsave regs `0xc30/0xc40/0xc50` Ã— `num_pixel_pipes` (`2` on T148, read from `FUSE_SKU_DIRECT_CONFIG_0` & exposed via `/sys/module/tegra_fuse/parameters/tegra_gpu_num_*`). Indirect bank `0x207` = 1120 words, `0x803` = 1024 words. Bugs `962360` (`0xe44` first), `976976/972588` (`0x403`/`0xe45` order), `955371` (`0x7e0` before `0x804`), `990395` (`FDC_CONTROL_0_INVALIDATE` manual clear), `857882` (fragment shader single-epoch WAR in `libardrv_dynamic.so`).
- **Grate-Driver / Mesa Reality Check:** Mainline Linux DRM (`gpu/host1x` + `drm/tegra`) can support **`gr2d` + KMS/DSI** once `host1x03` (`nb_channels=12`, `nb_pts=48`, `sync_offset=0x2100`, `hintstatus` bit 14) and `tegra148-dc`/`dsi` are added. However, **Grate-driver 3D (Mesa `tegra`) only supports `gr3d` v1/v2 (T20/T30)** â€” open-source 3D on T148 requires adding **`gr3d` v3** (shared with T114) to Mesa/Grate.

### 4.2 IOCTL Magic Summary (ARM32)
- **`/dev/nvhost-ctrl` (magic `'H'`, nr `1..10`):** `SYNCPT_READ (1)`, `INCR (2)`, `WAIT (3)`, `MODULE_MUTEX (4)`, `MODULE_REGRDWR (5)`, `WAITEX (6)`, `GET_VERSION (7)`, `READ_MAX (8)`, `WAITMEX (9)`, `SYNC_FENCE_CREATE (10, 24B)`.
- **`/dev/nvhost-{gr3d,gr2d,vi,isp,msenc,tsec}` (magic `'H'`, nr `1..18, 23, 25`):** `SET_NVMAP_FD (5)`, `READ_3D_REG (8)`, `GET/SET_CLK_RATE (9/10)`, `SUBMIT (15, 68B packed)`, `GET_SYNCPOINT (16)` (required for syncpt IDs â‰¥ 32!), `GET_WAITBASE (17)`, `GET_MODMUTEX (23)`, `SET_CTXSWITCH (25)`.
- **`/dev/nvmap` & `/dev/knvmap` (magic `'N'`, nr `0..16`):** Identical ioctl table (`CREATE=0`, `FROM_ID=2`, `ALLOC=3`, `FREE=4`, `MMAP=5`, `WRITE/READ=6/7`, `PARAM=8`, `PIN/UNPIN_MULT=10/11`, `CACHE=12`, `GET_ID=13`, `SHARE=14`, `GET_FD/FROM_FD=15/16`); `/dev/knvmap` sets `priv->super = true`.
- **`/dev/tegra_dc_0` (magic `'D'`, nr `0x00..0x11`):** `SET_NVMAP_FD (0x00)`, `GET/PUT_WINDOW (0x01/0x02)`, `FLIP (0x03)`, `GET_STATUS (0x09, 16B)` vs `GET_VBLANK_SYNCPT (0x09, 4B)` *(shared nr `0x09` distinguished by `_IOC_SIZE`!)*, `GET_FEATURES (0x0B)`, `SET/GET_CMU (0x0D/0x0F, 2452B)`, `FLIP2 (0x0E, 24B â€” primary HWC 5-window flip)`, `SET_PROPOSED_BW (0x11)`.
- **`/dev/tegra-throughput` (magic `'g'`, nr `1`):** Raw `arg = target_fps` (no `copy_from_user`!), feeds `gr3d` `pod` DVFS.
- **`/dev/tegra_avpchannel` (magic `'n'`, nr `0x60..0x69`):** `SET_NVMAP_FD (0x60)`, `GET_SYNCPOINT_ID (0x61)`, `PUSH_BUFFER_SUBMIT (0x63)`, `SET/GET_CLOCK (0x64/0x65)`, `WAKE_AVP (0x66)`.
- **`/dev/tegra_camera` (magic `'i'`, nr `1..4`):** `ENABLE`, `DISABLE`, `CLK_SET_RATE`, `RESET`.
- **`/dev/camera.pcl` & `/dev/{camera,camera.1,focuser,torch}` (magic `'o'`):** PCL ioctls `100..150`, NVC ioctls `102..105, 200..202, 255`.

---

## 5. On-Die Icera i500 LTE Baseband (`T148` BBC) Architecture

- **Carveout & IPC:** Bootloader configures `MC_BBC_MEM_REGIONS_0` (`0x700190F0`); `tegra_bb` exposes `/dev/tegra_bb_priv0` (`0x3800000` = 56 MB usable extmem) and `/dev/tegra_bb_ipc0` (`nvshm` queues + 132 KB uncached mailbox). Reset toggled via `/sys/devices/platform/tegra_bb.0/reset` (`PMC_IPC_SET/CLEAR_0`).
- **Boot Flow:** `fild` (`--scheme 2 -f /dev/ttySHM0 --no-coredump`) loads `secondary_boot.wrapped` (100 KB, BT2 `0x10600`) â†’ BootROM authenticates â†’ loads `modem.wrapped` (8.16 MB) â†’ `NVSHM_IPC_READY (0x0005)` on `INT_BB2AP_INT0` (IRQ 120) â†’ `nvshm` parses `nvshm_config` (`0x00030000`) and creates `/dev/ttySHM0..12` + `wwan0..4` + `nvshm_rpc` â†’ `fild` serves `/data/rfs/` via OBEX over `/dev/ttySHM0`.
- **Channel Map:**
  - `ttySHM0`: `fild` OBEX RFS | `ttySHM1`: `rild` primary AT | `ttySHM2`: Audio HAL voice AT (`media:system`) | `ttySHM3`: `agpsd` AT-PAL (`/dev/socket/at_pal`) | `ttySHM4`: `/dev/log_modem` | `ttySHM5..6`: RIL `DLC01/02` | `ttySHM7`: Wi-Fi/LTE coex (`wifi:system`) | `ttySHM10`: `/dev/at_modem` | `wwan0..4`: Raw IP PDN netdevs (`rild` uses `wwan0/wwan1`).
- **`tegra_bbc_proxy` Remotes (`/data/rfs/data/remotes/`):** Exposes `sim/{sim0,sim1}_{enable,voltage}` (`LDO15/16`), `rf/{rf1v7,rf2v7}_{mode,voltage}` (`BUCK6/7`), `iso/{register,reserve_realize,la_bbcr,la_bbcw}`, and `edp/{i_max,threshold,request}`.
- **Suspend (LP1BB):** When BBC is active, T148 downgrades LP0 â†’ **LP1BB**, holds EMC floor (`600â€“760 MHz`), and gates MC clock-stop on `INT_BB2AP_MEM_REQ_SOON_INT` (IRQ 189).

---

## 6. Porting Roadmaps: Android 7.1/8.1 & Linux 4.x+ / Mainline

### 6.1 Android 7.1 Nougat (LineageOS 14.1) & Android 8.1 Oreo Shim Checklist
All 15 core graphics blobs have **0 `DT_TEXTREL`** (clean ARM32 PIC), and **`libEGL_tegra_impl.so` / `libGLESv2_tegra_impl.so` have ZERO C++ `android::` imports** once `libnvcpl.so` and `libcplconnectclient.so` are stubbed â€” making the GLES stack unusually Treble-friendly:
1. **`libshim_hwc.so` (`hwcomposer.tegra.so`):**
   - Keep `_Znwj(120)` â†’ `sizeof(GraphicBuffer)` and `bytesPerPixel(<=0) -> 1`.
   - **Nougat 7.1:** Add `_ZN7android13GraphicBufferC1EjjijjP13native_handleb` â†’ forward to 8-arg `GraphicBuffer(..., layerCount=1, ...)`.
   - **Oreo 8.1:** Forward to `HandleWrapMethod` ctor + shim removed `android_atomic_acquire_load` / `android_atomic_release_store` + wrap HWC 1.1 with `Hwc2On1Adapter`.
2. **`libshim_gralloc.so` (`gralloc.tegra.so`, Oreo 8.1+):** Shim removed `android_atomic_inc` / `android_atomic_dec` + wrap with `allocator@2.0` / `mapper@2.0`.
3. **`libshim_omx.so` (`libnvomxadaptor.so`):**
   - Keep `MemoryDealer` 2-arg â†’ 3-arg shim.
   - **CRITICAL for Nougat 7.1:** Add `_ZN7android13GraphicBufferC1EP19ANativeWindowBufferb` (removed in AOSP 7.0 `libui.so`) extracting fields from `ANativeWindowBuffer*` and forwarding to Nougat's 7-arg `GraphicBuffer` ctor.
4. **`mediacodec` Seccomp Policy (Nougat 7.1+):** Allowlist `ioctl` (`'n'`, `'H'`, `'N'`), `sysinfo`, `sched_setscheduler`, `readlinkat`, `uname` in `mediacodec-seccomp-arm.policy` and grant `mediacodec.te` access to `/dev/nvmap`, `/dev/nvhost-{ctrl,msenc,tsec,gr2d,gr3d}`, `/dev/tegra_avpchannel`.
5. **`libshim_camera.so` (`cameraserver`), `libshim_gps.so` (`glgps`), `libshim_ril.so` (`libril-icera.so`), `libshim_icu51.so`:** Reuse directly on Nougat 7.1 (update ICU `_55` â†’ `_56` in `libshim_icu51.so`, verify BoringSSL TLSv1 exports for `glgps`, and verify `RIL_RadioFunctions` v11/v12 in `libril.so`).
6. **Kernel 3.4 Backports for Nougat/Oreo:** `CONFIG_SECCOMP` / `CONFIG_SECCOMP_FILTER` (ARM 3.4), `__NR_getrandom` syscall, `binder` security/ABI updates, and `SE_SBLABELSUPP` on `rootfs` (already done!).

### 6.2 Linux 4.x+ / Mainline Kernel Bring-Up Priority Order
1. **Stage 1 (Serial + Boot):** `tegra148.dtsi` + `tegra148-wiko-s9321.dts`, `clk-tegra148.c` (6 CAR banks + T148 PLLs), `pinctrl-tegra148.c`, `TEGRA148` (`0x14`) + PL310 `0x50061000` in `mach-tegra` (start 4-core G-cluster SMP only).
2. **Stage 2 (PMIC + Storage + Connectivity):** Port **`drivers/mfd/max77660.c`** + regulator/gpio/charger/adc subdrivers (highest-priority new driver!), reuse mainline `i2c-tegra` (+ `i2c6`), `apbdma` (`0x60020000`, stride 64 B), `sdhci-tegra` (eMMC + `brcmfmac` BCM43341), `serial-tegra` (`ttyHS1` GPS + `ttyHS2` BT), `tegra-ehci`, `max98090` (I2C6 `0x10`), `synaptics_rmi4`, `max17048`, `inv-mpu6050`/`ak8975`, `apds993x`, `soctherm` (T114 layout).
3. **Stage 3 (Display & 2D):** Add `host1x03` backend (`12` ch, `48` pts, sync `0x2100`, `hintstatus` bit 14) + `tegra148-dc`/`dsi` + `panel-sharp-s-1080p-5` `drm_panel` + DISA `mipi-cal` unpowergate quirk.
4. **Stage 4 (Hardest Out-of-Tree / RE Work):** Port `tegra_bb` + `nvshm` + `tegra_bbc_proxy` (updating `sysfs_notify`â†’`kernfs_notify`, `ioremap_cached`â†’`memremap`, `tty_port`, `alloc_netdev`) for Icera i500 LTE; add **`gr3d` v3** support to Mesa/Grate for open-source 3D; port `ov16825` + `imx179` + `tegra-video` V4L2 for cameras.

