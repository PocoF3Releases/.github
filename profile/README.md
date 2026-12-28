<p align="center">
  <img src="https://raw.githubusercontent.com/PocoF3Releases/.github/main/profile/assets/pocof3releases-banner.webp" alt="PocoF3Releases: Android for alioth" width="100%" />
</p>

# Android 17 for the POCO F3, Redmi K40 and Mi 11X (alioth)

The **Synkaeon** custom ROM for the **POCO F3 / Redmi K40 / Mi 11X** (code name `alioth`, Snapdragon 870): the device sources, the kernel, the stock camera app and the fixes that this phone needs.

**Newest release:** December 26, 2026: Android 17 QPR2 with the December 5, 2026 security patch, unofficial. It was still called Evolution X 12.6. The next one is Synkaeon.

**Only want the ROM?** Releases, changelogs and support are in the **[Telegram group](https://t.me/PocoF3_Updates)**. You do not need anything else from this page.

**Want to build it?** Go to the [build guide](#build-it-yourself) · [All repositories](https://github.com/orgs/PocoF3Releases/repositories) · [Project knowledge](https://github.com/PocoF3Releases/Agents.md) · [Website with the phone in 3D](https://johnmart19.github.io/)

> [!NOTE]
> Moving to Synkaeon from an older release needs **Format data** once, because the signing keys changed.

> [!IMPORTANT]
> A custom kernel needs the BPF changes of [our kernel](https://github.com/Synkaeon-Devices/kernel_xiaomi_sm8250-alioth) to start this version: the two commits titled "bpf: Allow bpf_get_netns_cookie in ..." and "bpf, arm64: Support more atomic operations". With an older kernel the phone restarts again and again.

## What the F3 gets

| On the phone | Made in |
| --- | --- |
| **Xiaomi Camera**: the stock app, with the macro lens in Professional mode and 960 fps slow motion | [Camera](https://github.com/PocoF3Releases/device_xiaomi_camera) |
| **Xiaomi Parts**: thermal profiles that follow what you do, refresh rate and touch controls per app, MiSound, anti-flicker and high brightness, and turning on for alarms | [Common device tree](https://github.com/Synkaeon-Devices/device_xiaomi_sm8250-common-alioth) |
| **Steadier 120 Hz and the full stock brightness range**: the screen keeps its rate between touches and at low brightness, and gets brighter in sunlight | [Device tree](https://github.com/Synkaeon-Devices/device_xiaomi_alioth) |
| **Gaming profile** that uses full speed while the phone is cool | [Device tree](https://github.com/Synkaeon-Devices/device_xiaomi_alioth) · [Vendor files](https://github.com/Synkaeon-Devices/vendor_xiaomi_alioth) |
| **Screen recording** at the refresh rate of the display, with a switch for blur | Part of Synkaeon |
| **Dolby, vibration, fingerprint and sensors** | [hardware/xiaomi](https://github.com/PocoF3Releases/hardware_xiaomi) |
| **Battery usage** that includes CPU power on the 4.19 kernel | [frameworks/native](https://github.com/PocoF3Releases/frameworks_native) · [BPF programs](https://github.com/PocoF3Releases/system_bpfprogs) |
| **Redline kernel**, with the BPF support of Android 17 QPR2, faster Wi-Fi downloads, safer charging of replacement batteries, and fixes for touch, display and USB | [Kernel](https://github.com/Synkaeon-Devices/kernel_xiaomi_sm8250-alioth) |

## Build it yourself

### 1. Sync Synkaeon

Sync the [Synkaeon Android 17 QPR2 manifest](https://github.com/Synkaeon/manifest/tree/cnb) (`cnb`).

### 2. Get the phone's sources

At the top of the source tree:

```sh
git clone -b cnb https://github.com/Synkaeon-Devices/device_xiaomi_alioth device/xiaomi/alioth
source build/envsetup.sh
breakfast alioth user
```

The device, vendor and kernel trees are in [Synkaeon-Devices](https://github.com/Synkaeon-Devices). `breakfast` fetches everything else for the phone from the list in [`synkaeon.dependencies`](https://github.com/Synkaeon-Devices/device_xiaomi_alioth/blob/cnb/synkaeon.dependencies):

| Checkout path | Source |
| --- | --- |
| `device/xiaomi/sm8250-common` | [device_xiaomi_sm8250-common-alioth](https://github.com/Synkaeon-Devices/device_xiaomi_sm8250-common-alioth) |
| `device/xiaomi/camera` | [device_xiaomi_camera](https://github.com/PocoF3Releases/device_xiaomi_camera) |
| `vendor/xiaomi/camera` | [vendor_xiaomi_camera](https://gitlab.com/johnmart19/vendor_xiaomi_camera) on GitLab |
| `vendor/xiaomi/alioth` | [vendor_xiaomi_alioth](https://github.com/Synkaeon-Devices/vendor_xiaomi_alioth) |
| `vendor/xiaomi/sm8250-common` | [vendor_xiaomi_sm8250-common-alioth](https://github.com/Synkaeon-Devices/vendor_xiaomi_sm8250-common-alioth) |
| `kernel/xiaomi/sm8250` | [kernel_xiaomi_sm8250-alioth](https://github.com/Synkaeon-Devices/kernel_xiaomi_sm8250-alioth) |
| `hardware/xiaomi` | [hardware_xiaomi](https://github.com/PocoF3Releases/hardware_xiaomi) |
| `hardware/qcom-caf/sm8250-xiaomi/audio` | [hardware_qcom-caf_sm8250_audio](https://github.com/PocoF3Releases/hardware_qcom-caf_sm8250_audio) |
| `hardware/qcom-caf/sm8250-xiaomi/display` | [hardware_qcom-caf_sm8250_display](https://github.com/PocoF3Releases/hardware_qcom-caf_sm8250_display) |
| `hardware/qcom-caf/sm8250-xiaomi/media` | [hardware_qcom-caf_sm8250_media](https://github.com/PocoF3Releases/hardware_qcom-caf_sm8250_media) |

### 3. Build

Preparing the build used about 72 GB of memory. With 64 GB of RAM, add at least 16 GB of swap.

```sh
m synkaeon
```

The device tree is set to an official build, which needs Synkaeon's private signing keys. For your own build, set `SYNK_BUILD_TYPE := Unofficial` in `lineage_alioth.mk` first.

## Our changes to the ROM itself

These forks replace repositories of the ROM. They are temporary: what helps other phones goes to Synkaeon as pull requests, and we will decide about the rest later. Our own releases use them.

| Checkout path | Source | Without it |
| --- | --- | --- |
| `frameworks/base` | [frameworks_base](https://github.com/PocoF3Releases/frameworks_base) | The flashlight does not recover after a camera service failure |
| `frameworks/av` | [frameworks_av](https://github.com/PocoF3Releases/frameworks_av) | Dolby and MiSound do not follow the sound output reliably |
| `frameworks/native` and `system/bpfprogs` | [frameworks_native](https://github.com/PocoF3Releases/frameworks_native) and [system_bpfprogs](https://github.com/PocoF3Releases/system_bpfprogs), always both | Battery usage has no CPU power |
| `frameworks/opt/telephony` | [frameworks_opt_telephony](https://github.com/PocoF3Releases/frameworks_opt_telephony) | No switch to turn 2G off |
| `hardware/interfaces` | [android_hardware_interfaces](https://github.com/PocoF3Releases/android_hardware_interfaces) | The audio service can crash with Xiaomi's audio driver |

To use them, save this as `.repo/local_manifests/alioth-forks.xml` and sync again:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<manifest>
  <remote name="poco" fetch="https://github.com/PocoF3Releases" revision="aosp-17" />

  <remove-project name="frameworks_av" path="frameworks/av" />
  <remove-project name="frameworks_base" path="frameworks/base" />
  <remove-project name="frameworks_native" path="frameworks/native" />
  <remove-project name="frameworks_opt_telephony" path="frameworks/opt/telephony" />
  <remove-project name="hardware_interfaces" path="hardware/interfaces" />
  <remove-project name="platform/system/bpfprogs" path="system/bpfprogs" />

  <project path="frameworks/av" name="frameworks_av" remote="poco" />
  <project path="frameworks/base" name="frameworks_base" remote="poco" />
  <project path="frameworks/native" name="frameworks_native" remote="poco" />
  <project path="frameworks/opt/telephony" name="frameworks_opt_telephony" remote="poco" />
  <project path="hardware/interfaces" name="android_hardware_interfaces" remote="poco" />
  <project path="system/bpfprogs" name="system_bpfprogs" remote="poco" />
</manifest>
```

## Optional: enhanced recovery

A recovery with touch menus that can unlock the internal storage, install from it, and install the bundled Magisk or APatch. It uses the ROM changes above plus its own patches. [What it does](https://github.com/PocoF3Releases/android_bootable_recovery) · [Integration steps](https://github.com/PocoF3Releases/android_bootable_recovery/tree/aosp-17/integration)

## More

- [Project notes and validation](https://github.com/PocoF3Releases/Agents.md): what we learned about the phone, and what was checked.
- **Found a security problem?** Report it privately through the Security tab of the repository, for example [the kernel](https://github.com/Synkaeon-Devices/kernel_xiaomi_sm8250-alioth/security).
- [Stock Xiaomi research references](https://github.com/PocoF3Releases/references_code): Xiaomi and Qualcomm code for comparison, with a search tool.
