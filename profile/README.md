<p align="center">
  <img src="https://raw.githubusercontent.com/PocoF3Releases/.github/main/profile/assets/pocof3releases-banner.webp" alt="PocoF3Releases — Android for alioth" width="100%" />
</p>

# Android 17 for POCO F3

**Evolution X** device sources for **POCO F3 / Redmi K40 / Mi 11X (alioth)**, Snapdragon 870.

[Telegram updates and support](https://t.me/PocoF3_Updates) · [All repositories](https://github.com/orgs/PocoF3Releases/repositories) · [Project knowledge](https://github.com/PocoF3Releases/Agents.md)

## Device stack

Sync the complete device, vendor, kernel and camera stack. Both camera repositories are required; see the [integration guide](https://github.com/PocoF3Releases/device_xiaomi_camera#readme).

| Component | Repositories | Branch |
| --- | --- | --- |
| Device | [alioth](https://github.com/PocoF3Releases/device_xiaomi_alioth) · [sm8250-common](https://github.com/PocoF3Releases/device_xiaomi_sm8250-common) | `aosp-17` |
| Proprietary files | [alioth](https://github.com/PocoF3Releases/vendor_xiaomi_alioth) · [sm8250-common](https://github.com/PocoF3Releases/vendor_xiaomi_sm8250-common) | `aosp-17` |
| Kernel | [Redline SM8250](https://github.com/PocoF3Releases/kernel_xiaomi_sm8250) | `aosp-17` |
| Camera | [integration](https://github.com/PocoF3Releases/device_xiaomi_camera) · [prebuilts (GitLab)](https://gitlab.com/johnmart19/vendor_xiaomi_camera) | `aosp-17` |

## ROM and native recovery

Start with the [Alioth build manifest](https://github.com/PocoF3Releases/local_manifests/tree/cnb).
It selects the ROM and native recovery sources and applies our changes as one verified patch series.
[Xiaomi hardware](https://github.com/PocoF3Releases/hardware_xiaomi) contains Dolby and shared HALs.
XiaomiParts and MiSound are in the shared device tree.

[Build and verification guidance](https://github.com/PocoF3Releases/Agents.md/blob/main/operations/framework-manifest.md) ·
[Stock references](https://github.com/PocoF3Releases/references_code/tree/android13-miui14-cn_beta)
