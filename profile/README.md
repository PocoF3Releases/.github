<p align="center">
  <img src="https://raw.githubusercontent.com/PocoF3Releases/.github/main/profile/assets/pocof3releases-banner.webp" alt="PocoF3Releases: Android for alioth" width="100%" />
</p>

# Android 17 for the POCO F3, Redmi K40 and Mi 11X (alioth)

The **Evolution X** custom ROM for the **POCO F3 / Redmi K40 / Mi 11X** (code name `alioth`, Snapdragon 870): the device sources, the kernel, the stock camera app and the fixes that this phone needs.

**Newest release:** Evolution X 12.6, Android 17 QPR2, December 26, 2026, unofficial, with the December 5, 2026 security patch.

**Only want the ROM?** Releases, changelogs and support are in the **[Telegram group](https://t.me/PocoF3_Updates)**. You do not need anything else from this page.

**Want to build it?** Go to the [build guide](#build-it-yourself) · [All repositories](https://github.com/orgs/PocoF3Releases/repositories) · [Project knowledge](https://github.com/PocoF3Releases/Agents.md) · [Website with the phone in 3D](https://johnmart19.github.io/)

> [!NOTE]
> The sources are based on Android 17 QPR2 (Evolution X 12.6). They build, and the result was tested on a POCO F3. QPR1 can no longer be built from these branches.

> [!IMPORTANT]
> A custom kernel needs the BPF changes of [our kernel](https://github.com/PocoF3Releases/kernel_xiaomi_sm8250) to start this version: [67fe5f59](https://github.com/PocoF3Releases/kernel_xiaomi_sm8250/commit/67fe5f59de60) and [a69cb0ca](https://github.com/PocoF3Releases/kernel_xiaomi_sm8250/commit/a69cb0ca6312). With an older kernel the phone restarts again and again.

## What the F3 gets

| On the phone | Made in |
| --- | --- |
| **Xiaomi Camera**: the stock app, with the macro lens in Professional mode and 960 fps slow motion | [Camera](https://github.com/PocoF3Releases/device_xiaomi_camera) |
| **Xiaomi Parts**: thermal profiles that follow what you do, refresh rate and touch controls per app, MiSound, anti-flicker and high brightness, and turning on for alarms | [Common device tree](https://github.com/PocoF3Releases/device_xiaomi_sm8250-common) |
| **Steadier 120 Hz and the full stock brightness range**: the screen keeps its rate between touches and at low brightness, and gets brighter in sunlight | [Device tree](https://github.com/PocoF3Releases/device_xiaomi_alioth) |
| **Gaming profile** that uses full speed while the phone is cool | [Device tree](https://github.com/PocoF3Releases/device_xiaomi_alioth) · [Vendor files](https://github.com/PocoF3Releases/vendor_xiaomi_alioth) |
| **Screen recording** at the refresh rate of the display, with a switch for blur | [frameworks/base](https://github.com/PocoF3Releases/frameworks_base) |
| **Dolby, vibration, fingerprint and sensors** | [hardware/xiaomi](https://github.com/PocoF3Releases/hardware_xiaomi) |
| **Updater** that installs a downloaded ROM file reliably | [Updater](https://github.com/PocoF3Releases/packages_apps_Updater) |
| **Battery usage** that includes CPU power on the 4.19 kernel | [frameworks/native](https://github.com/PocoF3Releases/frameworks_native) · [BPF programs](https://github.com/PocoF3Releases/system_bpfprogs) |
| **Redline kernel**, with the BPF support of Android 17 QPR2, faster Wi-Fi downloads, safer charging of replacement batteries, and fixes for touch, display and USB | [Kernel](https://github.com/PocoF3Releases/kernel_xiaomi_sm8250) |

## Build it yourself

This builds the ROM with the stock Evolution X recovery.

### 1. Sync Evolution X

Sync the [Evolution X Android 17 QPR2 manifest](https://github.com/Evolution-X/manifest/tree/cnb-q2) (`cnb-q2`).

### 2. Select our sources

Select the `aosp-17` branch of every source below by hand:

- **The path does not exist yet:** clone into it.
- **Repo already manages the path:** after syncing, fetch `aosp-17` into the existing checkout and select it.

```sh
# Example for a path that does not exist yet, from the top of the Android checkout
git clone -b aosp-17 https://github.com/PocoF3Releases/device_xiaomi_alioth device/xiaomi/alioth
```

**Device, vendor files and kernel**

| Checkout path | Source |
| --- | --- |
| `device/xiaomi/alioth` | [device_xiaomi_alioth](https://github.com/PocoF3Releases/device_xiaomi_alioth) |
| `device/xiaomi/sm8250-common` | [device_xiaomi_sm8250-common](https://github.com/PocoF3Releases/device_xiaomi_sm8250-common) |
| `vendor/xiaomi/alioth` | [vendor_xiaomi_alioth](https://github.com/PocoF3Releases/vendor_xiaomi_alioth) |
| `vendor/xiaomi/sm8250-common` | [vendor_xiaomi_sm8250-common](https://github.com/PocoF3Releases/vendor_xiaomi_sm8250-common) |
| `kernel/xiaomi/sm8250` | [kernel_xiaomi_sm8250](https://github.com/PocoF3Releases/kernel_xiaomi_sm8250) |
| `hardware/xiaomi` | [hardware_xiaomi](https://github.com/PocoF3Releases/hardware_xiaomi) |

**Camera** (both are needed)

| Checkout path | Source |
| --- | --- |
| `device/xiaomi/camera` | [device_xiaomi_camera](https://github.com/PocoF3Releases/device_xiaomi_camera) |
| `vendor/xiaomi/camera` | [vendor_xiaomi_camera](https://gitlab.com/johnmart19/vendor_xiaomi_camera) on GitLab |

**Qualcomm audio, display, media and USB**

| Checkout path | Source |
| --- | --- |
| `hardware/qcom-caf/sm8250/audio` | [hardware_qcom-caf_sm8250_audio](https://github.com/PocoF3Releases/hardware_qcom-caf_sm8250_audio) |
| `hardware/qcom-caf/sm8250/display` | [hardware_qcom-caf_sm8250_display](https://github.com/PocoF3Releases/hardware_qcom-caf_sm8250_display) |
| `hardware/qcom-caf/sm8250/media` | [hardware_qcom-caf_sm8250_media](https://github.com/PocoF3Releases/hardware_qcom-caf_sm8250_media) |
| `vendor/qcom/opensource/usb` | [vendor_qcom_opensource_usb](https://github.com/PocoF3Releases/vendor_qcom_opensource_usb) |

The USB HAL and the common device tree contain paired changes, so select both.

**Android framework and apps**

| Checkout path | Source |
| --- | --- |
| `frameworks/base` | [frameworks_base](https://github.com/PocoF3Releases/frameworks_base) |
| `frameworks/av` | [frameworks_av](https://github.com/PocoF3Releases/frameworks_av) |
| `frameworks/native` | [frameworks_native](https://github.com/PocoF3Releases/frameworks_native) |
| `system/bpfprogs` | [system_bpfprogs](https://github.com/PocoF3Releases/system_bpfprogs) |
| `frameworks/opt/telephony` | [frameworks_opt_telephony](https://github.com/PocoF3Releases/frameworks_opt_telephony) |
| `hardware/interfaces` | [android_hardware_interfaces](https://github.com/PocoF3Releases/android_hardware_interfaces) |
| `external/tinycompress` | [external_tinycompress](https://github.com/PocoF3Releases/external_tinycompress) |
| `packages/apps/Updater` | [packages_apps_Updater](https://github.com/PocoF3Releases/packages_apps_Updater) |

> [!IMPORTANT]
> Select `frameworks/native` and `system/bpfprogs` together. With only one of them, battery usage has no CPU power.

Keep `bootable/recovery` and everything else from the manifest. If your checkout had the enhanced recovery before, go back to a source tree for the stock recovery first.

### 3. Build

Preparing the build used about 72 GB of memory. With 64 GB of RAM, add at least 16 GB of swap.

```sh
source build/envsetup.sh
lunch lineage_alioth-cp4a-user
m evolution
```

For release signing, select the private `aosp-17` signing repository at `vendor/evolution-priv/keys` using your authorized access.

## Optional: enhanced recovery

A recovery with touch menus that can unlock the internal storage, install from it, and install the bundled Magisk or APatch. It uses the sources above plus its own patches. [What it does](https://github.com/PocoF3Releases/android_bootable_recovery) · [Integration steps](https://github.com/PocoF3Releases/android_bootable_recovery/tree/aosp-17/integration)

## More

- [Project notes and validation](https://github.com/PocoF3Releases/Agents.md): what we learned about the phone, and what was checked.
- [Stock Xiaomi research references](https://github.com/PocoF3Releases/references_code): Xiaomi and Qualcomm code for comparison, with a search tool.
