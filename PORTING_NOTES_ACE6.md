# OnePlus Ace 6 (`PLQ110` / `OP6113L1` / `ktm`) HakiOS Porting Notes

Based on `wuxianlin/hakios_devices_dodge` (OnePlus 13 `dodge`, SM8750 `"sun"`).
Internal directory/target name `dodge` is intentionally preserved so all upstream `hakios-xnu-kernel` build scripts, `patches/kernel-common.patch`, and `Mu-Silicium` `dodgePkg` paths stay conflict-free.

## Verified Hardware Differences vs OnePlus 13 (`dodge`)

| Subsystem | OnePlus 13 (`dodge`) | OnePlus Ace 6 (`PLQ110` / `ktm`) | Applied Patch |
|---|---|---|---|
| SoC / Core / SMMU / SMEM / RSC / IPCC / cmd-db | SM8750 (`sun`) | SM8750 (`sun`) — all 12 addresses match FDT 100% | Reused as-is |
| Boot DTB `qcom,board-id` | `0x40008, 0x0` (`dodge.dtb`) | `0x50008, 0x0` (`uefi/ace6.dtb` dumped from live `/sys/firmware/fdt`) | `.github/workflows/build.yml`, `build.sh`, `docker/build.sh` |
| UEFI Framebuffer (`dodge.dsc`) | `1440×3168` (`AA569`) | `1272×2800` (`AA605_P_7_A0020`, `splash_region` `0xFC800000`, `0x2B00000`) | `uefi/mu-silicium.patch` |
| UEFI `MemoryMapLib.c` (`DXE_Heap` / `DBI_Dump`) | `DBI_Dump 0xB81C0000+0x00F00000`, `DXE_Heap 0xB90C0000+0x1D500000` | `Global_SYNC 0x82600000+0x100000`; `DBI_Dump 0xB81C0000+0x05770000` (stops before `gunyah_hyp_region1@bd930000`); `DXE_Heap 0xBE360000+0x16AC3000` (stops before `hwfence-shmem@d4e23000`) | `uefi/mu-silicium.patch` |
| Display Brightness (DCS51) | `AA569`, `bl_ctrl_dcs`, normal max `3515` (`0xdbb`) | `AA605`, `bl_ctrl_dcs`, `oplus,dsi-bl-normal-max-level = 0xdbb` (`3515`), `max = 4094` | Reused as-is |
| Touch Controller | Synaptics S3910, SPI GPIO 48–51, RST 161, IRQ 162, `ldob4`, AVDD `pm8550vs@9` GPIO 3 (`0x98a`) | Synaptics S3910 (`20352×44800`), same SPI/RST/IRQ/`ldob4`, AVDD `pm8550ve@8` GPIO 3 (**`0x88a`**) | `drivers/input/hakios.synaptics.c` |
| Buttons | PON + `pm8550@1` GPIO 6 (`buttons_pin=0x18d buttons_swap=1`) | Identical (`phandle 0x68b -> pm8550@1` GPIO 6) | Reused as-is |
| ADSP Reserved Memory | `0x9ee00000`, `run-linux.sh` had `adsp_size=0x5100000` | FDT `adspslpi_region@9ee00000` = **`0x5080000`** | `run-linux.sh` (`device-args`) + real Ace 6 `fw-audio/` (78 files) |
| GPU & Video Firmware | Adreno 830 (`gen80000_*`) + `vpu35_4v.mbn` | Pulled directly from live Ace 6 `/vendor/firmware/` | `fw-gpu/`, `fw-video/` |
| Wi-Fi | WCN7851 `peach`/`peach_v2` (`17cb:110e`) | WCN7850 `kiwi_v2` (`17cb:1107`) | Stage 1 skips `op13-wifi-*` in `launcher/hackios.py` (`FORCE_WIFI=1` to override) |
| Audio Amps / Slider / BT / Haptics | AW88230 / Alert Slider / `hmtbtfw` / `7692 us` `2400 mV` | Dual `tfa98xx` / no slider / `brhbtfw` / `5882 us` `1260 mV` | Disabled in Stage 1 `run-linux.sh` `BASE=` for clean first boot; Stage 2 bring-up after Home Screen confirmed |

## Safe RAM-Only Boot Procedure (Zero Partition Flashing)

1. Never use `fastboot flash`. All boots run strictly via `fastboot boot boot.img`.
2. Rebooting or holding Power for ~10s always returns cleanly to Android 17.
3. UEFI logs also mirror to `rawdump` (`/dev/block/by-name/rawdump`) if early UEFI diagnostics are ever needed.
