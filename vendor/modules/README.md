# redwood 6.18 modules

Vendored at `vendor/modules/` inside `android_kernel_xiaomi_redwood-6.18`
(upstream: [Suvkernel/redwood-6.18-modules](https://github.com/Suvkernel/redwood-6.18-modules)).
Contains the Qualcomm techpack drivers and `redwood` board drivers for the
**Redmi Note 12 Pro 5G / POCO X5 Pro 5G** (`redwood`, SM7325) on Linux 6.18,
built inline by `device/xiaomi/redwood/kernel/modules-6.18/Makefile` using the
scripts in `bringup/`.

## Layout

| Directory | Modules | What it is |
|---|---|---|
| `display-drivers` | `msm_drm` | Snapdragon display (SDE/DSI), M20 panel |
| `graphics-kernel` | `msm_kgsl` | Adreno 642L GPU (KGSL) |
| `mm-drivers` | `msm_ext_display` | External display glue for display and audio |
| `audio-kernel` | `machine_dlkm`, `q6_dlkm`, `bolero_cdc_dlkm`, `wcd938x_dlkm`, `wsa883x_dlkm`, … (30) | lahaina/yupik audio: ADSP (Q6/APR), Bolero macros, WCD codecs, SoundWire |
| `camera-kernel` | `camera` | Spectra (Titan 570) camera, including LRME |
| `securemsm-kernel` | `qseecom_dlkm`, `smcinvoke_dlkm`, `qce50_dlkm`, `qcedev-mod_dlkm`, `qcrypto-msm_dlkm`, `qrng_dlkm`, `hdcp_qseecom_dlkm`, `smmu_proxy_dlkm` | TrustZone clients and crypto engine |
| `wlan` | `wlan` (qcacld-3.0), `icnss2`, `cnss_*`, `wlan_firmware_service` | WCN6750 Wi-Fi |
| `dataipa` | `ipam`, `ipanetm`, `gsim` | IPA hardware offload |
| `datarmnet`, `datarmnet-ext` | `rmnet_core`, `rmnet_ctl`, `rmnet_mem` | rmnet mobile data |
| `nfc-driver` | `nxp-nci` | NXP NFC |
| `redwood` | 18 modules, see below | redwood's board drivers |
| `bringup` | — | Build and packing scripts, plus the 6.18 bring-up tools |

The Qualcomm trees came over from the redwood 6.12 kernel's `vendor/`, which
in turn comes from CodeLinaro. They're changed only where 6.18 needs it.
Each commit says what changed and why.

### redwood drivers

| Module | Hardware |
|---|---|
| `goodix_berlin_core`, `goodix_berlin_spi` | Goodix Berlin-D touch (the mainline driver) with double tap to wake |
| `focaltech_touch`, `xiaomi_touch` | Focaltech touch and Xiaomi's touch feature interface |
| `snd-soc-aw88261`, `snd-soc-aw88395-lib` | AW88261 smart speaker amps (mainline driver), with Xiaomi's controls |
| `aw8697-haptic` | AW8697 haptics |
| `goodix_fp`, `xiaomi_fp` | Fingerprint |
| `msm-vidc` | Video codecs: lahaina msm_vidc, the V4L2 ABI the vendor Codec2 uses |
| `frpc-adsprpc` | Legacy FastRPC (`/dev/adsprpc-smd`), needed by the vendor's libadsprpc |
| `btpower`, `bt_fm_slim` | WCN6750 Bluetooth power and the FM/BT SLIMbus link |
| `ir-spi` | IR blaster |
| `mi_thermal` | Xiaomi thermal interface |
| `subsys_compat`, `ioncompat` | Shims for the 5.4-era interfaces the vendor userspace uses |
| `usbrole` | Keeps the USB controller's role right while UCSI on the ADSP reports nothing |
| `bootlog`, `logcap`, `testguard` | Bring-up only: kernel and Android log to `logdump`, and a userdata guard for test boots. Not shipped |

[redwood/README.md](redwood/README.md) explains each one in detail.

## Build notes

These modules are built inline by `device/xiaomi/redwood/kernel/modules-6.18/Makefile`,
which invokes `bringup/build-{vendor,data,wlan,misc,redwood}618.sh` against the
configured kernel build.

- **Vermagic is strict.** Rebuild every module whenever the kernel version changes.
- **Ignore `sync_fence` and `hw_fence` failures.** They're part of `mm-drivers` but not used on yupik, so they're expected to fail.
- **datarmnet needs `CONFIG_IPA3`.** Without it, it links against the IPA stubs and every `rmnet_data` link fails with -ENOMEM. The script sets it.
- **Out-of-tree trees don't pass `out/Module.symvers` in `KBUILD_EXTRA_SYMBOLS`.** modpost already reads it through `O=`.

## License

GPL-2.0, like the drivers themselves. Each tree keeps its own license
headers.

Ported and maintained by Suvojeet Sengupta.
