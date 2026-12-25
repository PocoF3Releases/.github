<p align="center">
  <img src="https://raw.githubusercontent.com/PocoF3Releases/.github/main/profile/assets/pocof3releases-banner.webp" alt="PocoF3Releases — Android for alioth" width="100%" />
</p>

# Android 17 for POCO F3

**Evolution X** device sources for **POCO F3 / Mi 11X (alioth)**, Snapdragon 870.

[Telegram updates and support](https://t.me/PocoF3_Updates) · [All repositories](https://github.com/orgs/PocoF3Releases/repositories) · [Project knowledge](https://github.com/PocoF3Releases/Agents.md)

> [!WARNING]
> The sources are now based on Android 17 QPR2 (Evolution X 12.6). This version has not been built or tested on a phone yet, and QPR1 can no longer be built from these branches.

## Build with stock Evolution X recovery

Sync the [Evolution X Android 17 QPR2 manifest](https://github.com/Evolution-X/manifest/tree/cnb-q2) (`cnb-q2`), then select the `aosp-17` branch of the sources below by hand. Clone into absent paths. For an existing Repo-managed path, fetch `aosp-17` into its existing checkout and select it after syncing. The normal branches include the maximum FPS and blur options for the screen recorder and the paired Qualcomm USB changes in the common device tree and USB HAL.

| Checkout path | Source |
| --- | --- |
| `device/xiaomi/alioth` | [device_xiaomi_alioth](https://github.com/PocoF3Releases/device_xiaomi_alioth) |
| `device/xiaomi/sm8250-common` | [device_xiaomi_sm8250-common](https://github.com/PocoF3Releases/device_xiaomi_sm8250-common) |
| `vendor/xiaomi/alioth` | [vendor_xiaomi_alioth](https://github.com/PocoF3Releases/vendor_xiaomi_alioth) |
| `vendor/xiaomi/sm8250-common` | [vendor_xiaomi_sm8250-common](https://github.com/PocoF3Releases/vendor_xiaomi_sm8250-common) |
| `kernel/xiaomi/sm8250` | [kernel_xiaomi_sm8250](https://github.com/PocoF3Releases/kernel_xiaomi_sm8250) |
| `device/xiaomi/camera` | [device_xiaomi_camera](https://github.com/PocoF3Releases/device_xiaomi_camera) |
| `vendor/xiaomi/camera` | [vendor_xiaomi_camera](https://gitlab.com/johnmart19/vendor_xiaomi_camera) |
| `hardware/xiaomi` | [hardware_xiaomi](https://github.com/PocoF3Releases/hardware_xiaomi) |
| `frameworks/base` | [frameworks_base](https://github.com/PocoF3Releases/frameworks_base) |
| `frameworks/av` | [frameworks_av](https://github.com/PocoF3Releases/frameworks_av) |
| `frameworks/native` | [frameworks_native](https://github.com/PocoF3Releases/frameworks_native) |
| `frameworks/opt/telephony` | [frameworks_opt_telephony](https://github.com/PocoF3Releases/frameworks_opt_telephony) |
| `system/bpfprogs` | [system_bpfprogs](https://github.com/PocoF3Releases/system_bpfprogs) |
| `hardware/interfaces` | [android_hardware_interfaces](https://github.com/PocoF3Releases/android_hardware_interfaces) |
| `hardware/qcom-caf/sm8250/audio` | [hardware_qcom-caf_sm8250_audio](https://github.com/PocoF3Releases/hardware_qcom-caf_sm8250_audio) |
| `hardware/qcom-caf/sm8250/display` | [hardware_qcom-caf_sm8250_display](https://github.com/PocoF3Releases/hardware_qcom-caf_sm8250_display) |
| `hardware/qcom-caf/sm8250/media` | [hardware_qcom-caf_sm8250_media](https://github.com/PocoF3Releases/hardware_qcom-caf_sm8250_media) |
| `external/tinycompress` | [external_tinycompress](https://github.com/PocoF3Releases/external_tinycompress) |
| `vendor/qcom/opensource/usb` | [vendor_qcom_opensource_usb](https://github.com/PocoF3Releases/vendor_qcom_opensource_usb) |

Select `frameworks/native` and `system/bpfprogs` together. With only one of them, battery usage has no CPU power.

Keep `bootable/recovery` and everything else from the manifest. Use a stock-recovery source tree when starting from an earlier enhanced-recovery checkout. The stock build uses the upstream manifest plus the manual source selections above.

For release signing, select the private `aosp-17` signing repository at `vendor/evolution-priv/keys` using your authorized access.

```sh
source build/envsetup.sh
lunch lineage_alioth-cp4a-user
m evolution
```

Preparing the build used about 72 GB of memory. With 64 GB of RAM, add at least 16 GB of swap.

[Project notes and validation](https://github.com/PocoF3Releases/Agents.md) · [Stock Xiaomi research references](https://github.com/PocoF3Releases/references_code)

## Optional enhanced recovery

The optional Alioth recovery adds touch navigation, decrypted internal-storage installation, and bundled Magisk and APatch installers. It uses the manual source selection above plus its own recovery patches. [Repository and integration steps](https://github.com/PocoF3Releases/android_bootable_recovery/tree/aosp-17/integration)
