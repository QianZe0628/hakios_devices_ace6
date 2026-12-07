# HakiOS for the OnePlus Ace 6 (`PLQ110` / `OP6113L1` / `ktm`)

A [HakiOS](https://github.com/oosexgang/hakios-xnu-kernel) device port for the **OnePlus Ace 6** (`PLQ110` / `ktm`, Qualcomm SM8750 `"sun"`, Snapdragon 8 Elite, `AA605` `1272×2800` OLED), adapted from [`wuxianlin/hakios_devices_dodge`](https://github.com/wuxianlin/hakios_devices_dodge) (OnePlus 13 `dodge`) with memory map cross-checks from [`xiaoan919/UniXNU-ace6`](https://github.com/xiaoan919/UniXNU-ace6).

**Zero Android partition flashing**: iOS 16.5 (`20F66`) boots entirely from RAM via `fastboot boot boot.img`. Holding the Power button for ~10 seconds always returns cleanly to Android.

<p align="center">
  <img src="docs/ace6-ios16.5-screenshot.png" alt="iOS 16.5 running on OnePlus Ace 6 (1272x2800)" width="320">
</p>

## OnePlus Ace 6 Stage 1 Status (Verified on Real Hardware `PLQ110`)

See [PORTING_NOTES_ACE6.md](PORTING_NOTES_ACE6.md) for the complete hardware diff vs OnePlus 13 (`dodge`).

| Subsystem | Status | Notes |
|---|---|---|
| UEFI + Boot DTB | **Works** | Mu-Silicium UEFI patched for `1272×2800` GOP + Ace 6 `MemoryMapLib.c` (`DBI_Dump 0xB81C0000+0x05770000`, `DXE_Heap 0xBE360000+0x16AC3000`, avoiding `gunyah_hyp_region1@bd930000` & `hwfence-shmem@d4e23000`) + Ace 6 `uefi/ace6.dtb` (`qcom,board-id = 0x50008, 0x0`) |
| Display & Brightness | **Works** | Native `1272×2800` (`0xFC800000`) + `/dev/brightness` DCS51 (`AA605` panel, `0xdbb = 3515` normal max) |
| GPU (Adreno 830) | **Works** | Mesa 26 hardware GL (`adreno8=23 gl=1 metal=1`), ~`1.3 ms/frame`, 0 GL errors |
| Touch (Synaptics S3910) | **Works** | Bit-banged SPI GPIO 48–51, `ldob4`, AVDD patched to `pm8550ve@8` GPIO 3 (`ppid 0x88a`), verified 5,600+ reports / 0 bad frames |
| Buttons | **Works** | Power + Volume Up/Down (`buttons_pin=0x18d buttons_swap=1`) |
| UFS Fast Load & Data Volume | **Works** | `system-create.sh` loads 2.4 GB `system.apfs` from UFS 4.0 in **1 s**; optional `/private/var` persistence via `data-create.sh` |
| ADSP / Battery / Iris VPU | **Partial** | Real Ace 6 ADSP (`adsp_size=0x5080000`), GPU, and VPU (`vpu35_4v.mbn`) firmware; PMIC GLINK online (OPlus OEM gauge parsing still Stage 2) |
| Wi-Fi (`kiwi_v2` `17cb:1107`) | **TODO (Stage 2)** | Ace 6 uses WCN7850 `kiwi_v2` (`17cb:1107`) instead of `dodge`'s `peach` (`17cb:110e`); skipped by default in `hackios.py` |
| Speakers (`tfa98xx`), BT, Haptics | **TODO (Stage 2)** | Ace 6 uses dual NXP `tfa98xx` (`0x34`/`0x35`), `hv-haptics` `5882 us / 1260 mV`; disabled in Stage 1 `device-args` for safe boot |

## Quick Start (Release Zip)

Requires: Unlocked bootloader, Python 3, and Android `platform-tools` (`adb` + `fastboot`).

```bash
# Option 1 (Recommended if rooted — avoids slow USB 2.0 2.4 GB upload / watchdog timeout):
./system-create.sh                      # once per build: pins system.apfs to /data/hakios/system (removable via ./system-delete.sh)
python3 hackios.py boot
SYS=system.map python3 hackios.py ramdisk   # loads 2.4 GB from UFS in ~1 s
SECS=1800 STAY=1 python3 hackios.py run

# Option 2 (Pure USB RAM-only — requires fast USB 3.0 connection):
./run.sh
```

> **Note**: Cold-reboot (hold Power ~10 s) between runs; TrustZone locks the ADSP region after the first kernel run until a hardware reset.

---

## Upstream OnePlus 13 (`dodge`) Reference Documentation

A [HakiOS](https://github.com/oosexgang/hakios-xnu-kernel) device repository (internal target name `dodge` is preserved for upstream build/patch compatibility): everything the
OnePlus 13 (dodge, Qualcomm SM8750 "sun", Snapdragon 8 Elite) needs to boot and run unmodified
iOS 16.5 — its own kernel drivers, its SoC family's layer, its UEFI platform, its firmware, and
two patches against the common repository. Nothing is flashed: the system boots over `fastboot
boot` and lives in RAM -- and what iOS keeps can live on the phone's own storage, in a file of
Android's (the data volume, below).

Built against the common repository at `main` (pinned revision in `apply-kernel-patches.sh`),
which this repository does not modify beyond what `patches/` carries -- one patch per repository:
`patches/kernel-common.patch` for the common tree, `patches/xnu.patch` for Apple's XNU tree.
`tools/hakios-device.py sync` in the common tree clones this into `devices/dodge/`.

### Upstream `dodge` Status Reference

Seen working on the phone, November 2026 (one line per area, the same words as `device.conf`):

| Area | State | Notes |
|---|---|---|
| Display | **Works** | The loader's framebuffer; the panel's own brightness over DSI (`/dev/brightness`, DCS51, the user-space agent) |
| Touch | **Works** | Synaptics S3910 on bit-banged GPIO SPI, TouchCom: multitouch, edge gestures, 125 Hz (`synaptics=1`) |
| Buttons | **Works** | Power from the PON, volume from PM8550VS GPIO6 through the SPMI write side (`buttons_pin=0x18d buttons_swap=1`) |
| Audio | **Works** | The audio DSP adopted, the AudioReach graph, both AW88230 amplifiers, true stereo; iOS's software volume (`adsp=1 sound=4`) |
| Wi-Fi | **Works** | The WCN7850 brought up in the loader over MHI, the lease adopted by the kernel, a network joined over DHCP (`wifi=1`). Either revision of the chip an OnePlus 13 carries, peach or peach_v2: the loader tells them apart by the chip's own second aperture before anything is downloaded, and downloads that revision's firmware out of the one image the host stages. Seen on a phone of each revision (2026-11-28: the network joined on both, traffic on the first); and, on peach_v2 (2026-11-30): an address over DHCP 8.9 s after the join, IPv6 addresses as well, `example.com` resolved in 0.09 s, a TCP connection in 0.01 s, pages fetched over HTTPS (`net_test`: RC_JOBS=`rc.jobs.net`). A build made with no `fw-wifi/network` beside it -- the CI's -- brings the radio up and joins nothing at boot; a network is joined by hand there too: Settings > Wi-Fi, the network chosen, its passphrase entered (2026-12-01, on the CI's package: joined, an address over DHCP, connections over it) |
| Bluetooth | Partial | On the phone of peach_v2, over the chip's UART (SE14, H4): the kernel downloads the rampatch and the NVM of its ROM revision (`fw-bt/`), and `bluetool` stands in for Apple's BlueTool -- the switch in Settings, the phone discoverable (as "(null)": it is given no name), nearby devices found by a scan; a pairing this phone starts fails, one the other device starts succeeds but says Not Connected until it is tapped, and a file sent from the other device fails (2026-11-30). As before on the chip's first revision: over PCIe, scan, pairing, A2DP (`bt=4 pcie_bt_en=1`) |
| Battery | **Works** | Level, health and charging state through the audio DSP's GLINK (`batt_dsp=4`) |
| GPU | **Works** | Adreno 830: hardware GL through Mesa, SpringBoard and the frosted wallpaper (`adreno8=23 gl=1`). The table of IOSurface textures in the GL library no longer runs out (the black rectangles after some use); the kernel driver and Mesa carry the fixes of the REDMI K90 port and of ios-dodge that this port had not taken; a vibrant colour matrix is laid over what is behind it (the App Library's category boxes were a flat dark grey) |
| Alert slider | **Works** | The three positions through the PMIC's accelerometer pole (`slider=1`) |
| Torch | **Works** | The flashlight from the camera driver's rails (`torch=3`) |
| CPU | Partial | Four cores by default (the proven boot); all eight have been booted (`cpus=8`) |
| Sensors | Partial | The alert slider; no others yet |
| Storage | **Partial** | The phone's storage through the loader's block service (`ufs=2`): every partition a read-only block device, and the data volume kept in Android's `/data/hakios` as iOS's writable `/private/var` (`hakios_data=1`; [docs/data-persistence.md](docs/data-persistence.md)): a file pinned and reserved, its image written to its blocks of the raw partition in plaintext, served only where a map with a guard for every extent says it is. Files' **On My iPhone** is on that volume and kept from boot to boot (HFS Plus answers the sync-root fsctls FileProvider asks of a volume, as the memory filesystem does); without the volume it lives there and is lost at power-off (the local storage provider's executable in the image, fileproviderd given the volume). Files' *Downloads* on it is not working (opened, it shows the level above it again), and a file Safari downloads stays in Safari's container (2026-11-30: what was found of it is in the document's last section). No UFS driver of the kernel's own here yet |
| Camera | Partial | The video half works: the Iris VPU decodes H.264/HEVC (PAS 9, HFI Gen2, the VideoToolbox plugin); the still camera itself (the ISP pipeline, the sensors) is not brought up |
| Cellular | Missing | The modem is not started; `soc.args` carries the IPA addresses for when it is |
| Haptic | **Works** | The PMIH010x hv-haptics block over SPMI: iOS Actuator waveforms played directly (`haptic=4`), this phone's motor (7692 us, 2400 mV) |
| Thermal, network | Missing | Not started |

## How it is put together

| What | Where |
|---|---|
| The common tree: the rewrites of its drivers (the audio DSP, the Wi-Fi core, the input hub, the battery, the torch, the storage, the stubs' guards), the loader's bring-up (the WCN7850's MHI -- both revisions of the chip: the second aperture sized once BAR 0 is placed tells them apart before anything is downloaded -- the brightness protocol votes, the platform table), its block service with the volumes it maps in Android's userdata, the user space (the brightness agent, bluetool, the flashlight, the VideoToolbox plugin), the build tools, and its own files for Apple's tree (`xnu/files/`) | `patches/kernel-common.patch` |
| Apple's XNU tree: the fixes the phone's kernel needs (the 128 MB IO submap, the NULL processors skipped, the 4096-byte boot line), and HFS Plus answering FileProvider's sync-root fsctls (Files' On My iPhone on the data volume) | `patches/xnu.patch` |
| The drivers only this phone has — the Synaptics touch, the DSI brightness, the alert slider, the AudioReach graph builder, the DSP battery, Bluetooth over PCIe, the MHI lease adoption, the Adreno 830 and its GPU service, the Iris video decode — under upstream-style names, found by the tree's own sync ([docs/porting/drivers.md](https://github.com/oosexgang/hakios-xnu-kernel/blob/main/docs/porting/drivers.md)) | `drivers/` |
| The ath12k station stack, from ios-dodge's port with thanks | `wifi/`; built against [FreeBSD](https://www.freebsd.org)'s LinuxKPI, pulled from FreeBSD's own archive |
| [Mesa](https://www.mesa3d.org) 26.2.5 with Freedreno: ios-dodge's consolidated patch, with only the GPU service's name adapted at build time, and on top of it the K90 port's fixes this port had not taken (the A830 without early preambles and without the fragment texture prefetch, a linear import whose last rows are padded, no shadow of imported buffers, zeroed descriptors for unbound texture and UBO slots, the framebuffer read bound to layer 0); Mesa's tarball from [Mesa's own archive](https://archive.mesa3d.org) | `mesa-files/` |
| The SoC family's layer (the SM8750's addresses) | `soc/` |
| UEFI for the phone: a port of [Mu-Silicium](https://github.com/Project-Silicium/Mu-Silicium) | `uefi/` |
| The phone's firmware, so the CI's package works out of the box; refreshed off the phone by `pull-firmware.sh`, hash-guarded (the ODM board file and regulatory database are never overwritten by the stock ones) | `fw-audio/`, `fw-bt/`, `fw-wifi/`, `fw-gpu/`, `fw-video/` |
| The WCN7850's firmware, a set for each revision an OnePlus 13 carries (`peach/`, `peach_v2/`), and `combined.bin`: both sets in the one image the host stages, made by `tools/compose_combined.py`, which holds the loader's table of them to what it composed | `fw-wifi/` |
| Tools: the firmware composer, the board-file matcher, the IPA installer, the slider calibrator, the data volume's | `tools/` |
| The data volume — iOS keeping `/private/var` in Android's `/data` from boot to boot: the loader's mapped volume and the kernel's driver (in the patches), the phone-side tool, the host tools, and five scripts: create, boot with and delete it, and put the system image on the phone | `tools/hakios-pin/`, `tools/hakios-data.py`; `data-create.sh`, `data-boot.sh`, `data-delete.sh`, `system-create.sh`, `system-delete.sh`; [docs/data-persistence.md](docs/data-persistence.md) |

The boot is one complete set: every run boots the resident system image with `root.apfs` as its
RAM disk. The CI's package runs with one command (`run.sh` at the root of the zip), the WCN7850's loader
bring-up included.

## The data volume (keeping what iOS makes)

By default iOS starts with an empty `/private/var` every time. The data volume is a disk of iOS's own
that lives in Android's `/data/hakios`: a file, pinned and its size reserved, whose blocks carry an
HFS Plus volume — written to the phone's raw storage in plaintext, because Android's `userdata` is
encrypted below its file system on this phone and nothing written through Android could be read
back. The loader gives the volume to the kernel as a block device and `init` mounts it on
`/private/var`, so apps' data, settings and Files' On My iPhone stay from boot to boot.

```sh
./data-create.sh [SIZE]      # once: 64G by default. The phone in Android with root; Linux with mkfs.hfsplus (hfsprogs)
./data-boot.sh [SECS]        # every boot with the data kept (900 s by default)
./data-delete.sh             # its space back for Android: everything on the volume goes
./system-create.sh           # once per build: this build's system image on the phone, the same way
./system-delete.sh           # it off again: data-boot.sh uploads the image as before
```

Each boot reads where Android keeps the volume's blocks right before leaving Android, and the
loader refuses the volume unless every extent is still there — Android's own data is never written
over, and nothing is flashed. The CI zip carries the same five scripts and tools. The design, what
was measured on a phone, and what was not: [docs/data-persistence.md](docs/data-persistence.md).

## Building

```sh
./apply-kernel-patches.sh          # the pristine upstream + our patch + this repository's layers
docker/build.sh                    # the kernel inside the build container (loader too: docker/build.sh loader)
IPSW=<iOS 16.5's ipsw> ./build.sh  # the images, the data volume's phone-side tool, the bootable package; IPSW= only the first time
```

The CI ([.github/workflows/build.yml](.github/workflows/build.yml)) does the same from a bare
runner — the pristine clone, the two patches, the same checks the tree gives (`hakios-device.py
check`, `drivers-check.py`, `boot-args.py --check`), the loader's firmware table against the
firmware (`compose_combined.py --check`), the data volume's phone-side tool, the kernel, the
loader, UEFI, the system image, and one zip in the artifact.

The patches are changed in the build trees and written afresh from them: `tools/mkpatch.sh` (the
common tree; `--xnu` for Apple's), then `./apply-kernel-patches.sh` says whether the tree is as its
patch says, and the patch is committed. The IPSW is yours (Apple's licence); firmware comes from
your phone.

## Running

`fastboot boot` only -- nothing is flashed. From the common repository's top: `./xl enter`, `./xl ramdisk`,
`./xl run`; here: `run-linux.sh` / `run-windows.bat`; from the CI's zip: `./run.sh` (Linux) or `run.bat`
(Windows), with `platform-tools` beside it or in `PATH`, the phone unlocked and in Android with USB
debugging or in fastboot. iOS is up in about two minutes and runs for `SECS` seconds (900 by default);
the session's end freezes the screen -- that is the session ending, not a hang.

Wi-Fi: the radio is brought up by the loader at every boot. A build made beside `fw-wifi/network` (this
clone's, not shipped) joins that network as the kernel starts; the CI's zip is made without the file, and
joins nothing until a network is joined in Settings > Wi-Fi -- the network chosen, its passphrase entered
(tried on the CI's package, 2026-12-01: joined, an address over DHCP, connections over it). Bluetooth works
in part (the table above).

With the data volume, iOS keeps what it makes from boot to boot: `./data-boot.sh` instead of `./run.sh`,
the phone in Android with root (*The data volume*, above).

## Acknowledgements

- [HakiOS](https://github.com/oosexgang/hakios-xnu-kernel) -- the common repository this port is built on
- [ios-dodge](https://github.com/faridbtw/ios-dodge) -- the Mesa GLES patch, the ath12k stack, the MHI lease model
- [hackios-redmi-k90-annibale](https://github.com/iola1999/hackios-redmi-k90-annibale) -- the same-SoC sibling port (SM8750)
- [Project Silicium](https://github.com/Project-Silicium/Mu-Silicium) -- the UEFI implementation
- [Mesa](https://www.mesa3d.org) and [FreeBSD](https://www.freebsd.org) -- the GL and the LinuxKPI
