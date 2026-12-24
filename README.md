# Nexus 6P · Angler

**Tested kernel: [Linux 7.4](https://cdn.kernel.org/pub/linux/kernel/v7.x/linux-7.4.tar.xz)**

A kernel patch series for the Huawei Nexus 6P (`angler`, Qualcomm MSM8994).
The [20 patches](patches/README.md) extend the existing upstream device
tree and enable the dual-link OLED, Adreno 430, Synaptics touchscreen and
PCIe Wi-Fi.

## Apply

Start with a clean Linux Git checkout at `v7.4`. From its root, with
this repository in the adjacent directory, run

```sh
git am ../angler-mainline/patches/*.patch
```

## Build the device tree

With an arm64 toolchain configured, run

```sh
make ARCH=arm64 defconfig
make ARCH=arm64 qcom/msm8994-huawei-angler-rev-101.dtb
```

The DTB is written to
`arch/arm64/boot/dts/qcom/msm8994-huawei-angler-rev-101.dtb`.
The tested kernel used the following options alongside the Qualcomm
platform, clock, regulator and storage drivers.

| Subsystem | Kernel options |
| --- | --- |
| Display | `DRM_MSM_MDP5`, `DRM_MSM_DSI_20NM_PHY`, `DRM_PANEL_SAMSUNG_S6E3HA3_ANGLER`, `INTERCONNECT_QCOM_MSM8994` |
| Graphics and memory | `DRM_MSM`, `QCOM_OCMEM`, `QCOM_IOMMU`, `IOMMU_IO_PGTABLE_ARMV7S` |
| Touch | `I2C_QUP`, `RMI4_I2C`, `RMI4_F12` |
| Wi-Fi | `PCIE_QCOM`, `PHY_QCOM_MSM8994_PCIE`, `BRCMFMAC`, `BRCMFMAC_PCIE` |
| Real-time clock | `RTC_DRV_PM8XXX` built in, with `RTC_HCTOSYS` and `RTC_SYSTOHC` disabled |

## Firmware

Supply these files through the kernel firmware loader under
`/lib/firmware`. Include them in the initramfs if the drivers probe
before the root filesystem is mounted.

| Path | Source |
| --- | --- |
| `qcom/a420_pm4.fw`, `qcom/a420_pfp.fw` | Qualcomm GPU firmware from [linux-firmware](https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git/tree/qcom) |
| `brcm/brcmfmac4358-pcie.bin` | `firmware/fw_bcmdhd.bin` on the phone’s vendor partition |
| `brcm/brcmfmac4358-pcie.txt` | [Google’s angler board data](https://android.googlesource.com/device/huawei/angler/+/refs/tags/android-8.1.0_r52/bcmdhd.cal), with `macaddr` set to the individual phone’s Wi-Fi address |

## License

[GPL-2.0-only](LICENSE). Individual kernel files retain their SPDX terms.
