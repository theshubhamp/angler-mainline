# Patch index

Apply in numerical order against Linux 7.4. See the [build instructions](../README.md#apply).

| Patch | Area | Change |
| --- | --- | --- |
| [0001](0001-gcc-pcie.patch) | PCIe clocks | Use the external PIPE parent, separate the PCIe1 AXI and configuration gates and program the auxiliary divider at its full width. |
| [0002](0002-pcie-phy.patch) | PCIe PHY | Bring up the PCIe SerDes and check the PHY ready indication before link training. |
| [0003](0003-pcie-host.patch) | PCIe host | Restore the secure PCIe configuration and program the controller for the onboard BCM4358 Wi-Fi endpoint. |
| [0004](0004-rmi-reset.patch) | Touch reset | Release the touchscreen from hardware reset after its supplies stabilize and wait for the controller to start. |
| [0005](0005-rmi-f12.patch) | Touch reports | Stop each interrupt read after Data1 and account for the register prefix when decoding contacts. |
| [0006](0006-ocmem-scm.patch) | Secure monitor | Route OCMEM lock and unlock requests to the Qualcomm SiP service. |
| [0007](0007-ocmem.patch) | Graphics memory | Use the word stride of the power control registers and describe all four on-chip memory regions. |
| [0008](0008-gpu-power.patch) | GPU power | Avoid treating the register at offset zero as an isolation clamp when enabling the graphics domain. |
| [0009](0009-ubwc.patch) | Buffer layout | Select the uncompressed layout for the display and graphics hardware. |
| [0010](0010-iommu.patch) | Address translation | Program ARMv7 short descriptors and restore lost non-secure context banks when the graphics domain powers up. |
| [0011](0011-adreno-430.patch) | GPU | Match the GPU revision in the Nexus 6P to the existing A430 firmware and operations. |
| [0012](0012-interconnect.patch) | Memory bandwidth | Connect both MDP ports to external memory through the multimedia and memory interconnects. Use MMCC for the multimedia clock and RPM for the memory clock. |
| [0013](0013-dsi-pll.patch) | DSI clocks | Provide the byte and pixel clocks for the paired 20 nm DSI PHYs. |
| [0014](0014-mdp5-bonded.patch) | Display engine | Assign one mixer and controller to each half of the panel. Synchronize both outputs from the primary start trigger and skip the initial wait before scanout begins. |
| [0015](0015-s6e3ha3.patch) | Panel | Power and initialize the 1440 × 2560 OLED over its two DSI links. |
| [0016](0016-regulators.patch) | Power supplies | Describe the PM8994 and PMI8994 regulators. Original patch by Petr Vorel. |
| [0017](0017-angler-input.patch) | Board and input | Describe touchscreen supplies and interrupts, reserve the crash log, and provide bootloader reboot selection. |
| [0018](0018-angler-wifi.patch) | Board Wi-Fi | Wire the PCIe PHY, clocks, supplies and wake pins for the wireless controller. |
| [0019](0019-angler-gpu.patch) | Board graphics | Connect the graphics core to its power domains, IOMMU and on-chip memory. |
| [0020](0020-angler-display.patch) | Board display | Describe the active display IOMMU, both DSI controllers, the panel and the two memory bandwidth paths. |

## Sources

The [Google angler kernel](https://android.googlesource.com/kernel/msm/+/android-msm-angler-3.10-oreo-mr1/)
provides the hardware reference for PCIe, display clocks, panel commands
and interconnect topology. The PCIe PHY and DSI PLL patches retain the
Qualcomm driver credits. Patch 0016 preserves [Petr Vorel’s regulator
patch](https://lore.kernel.org/linux-arm-msm/20230203122118.15219-1-pvorel@suse.cz/)
with updated series numbering.
