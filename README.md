# MSI Desktop AMD — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-AMD-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-10-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **MSI Desktop AMD** (Desktop, AMD).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **MSI A520M PRO-VH** | - | - | macOS | [Download 7z](https://github.com/ocboot/MSI-Desktop-AMD-Hackintosh-EFI/releases/download/latest/MSI-A520M-PRO-VH-EFI.7z) · [Details](https://ocboot.com/msi-a520m-pro-vh-efi/) |
| **MSI A520M-A Pro** | - | - | macOS | [Download 7z](https://github.com/ocboot/MSI-Desktop-AMD-Hackintosh-EFI/releases/download/latest/MSI-A520M-A-Pro-EFI.7z) · [Details](https://ocboot.com/msi-a520m-a-pro-efi/) |
| **MSI B450M MORTAR** | - | - | macOS | [Download 7z](https://github.com/ocboot/MSI-Desktop-AMD-Hackintosh-EFI/releases/download/latest/MSI-B450M-MORTAR-EFI.7z) · [Details](https://ocboot.com/msi-b450m-mortar-rx6950xt-efi/) |
| **MSI B450M-A PRO MAX** | - | - | macOS | [Download 7z](https://github.com/ocboot/MSI-Desktop-AMD-Hackintosh-EFI/releases/download/latest/MSI-B450M-A-PRO-MAX-EFI.7z) · [Details](https://ocboot.com/msi-b450m-a-pro-max-efi/) |
| **MSI MAG B550M MORTAR WIFI** | - | - | macOS | [Download 7z](https://github.com/ocboot/MSI-Desktop-AMD-Hackintosh-EFI/releases/download/latest/MSI-MAG-B550M-MORTAR-WIFI-EFI.7z) · [Details](https://ocboot.com/msi-mag-b550m-mortar-wifi-efi/) |
| **MSI MAG X670E TOMAHAWK WIFI** | - | - | macOS | [Download 7z](https://github.com/ocboot/MSI-Desktop-AMD-Hackintosh-EFI/releases/download/latest/MSI-MAG-X670E-TOMAHAWK-WIFI-EFI.7z) · [Details](https://ocboot.com/msi-mag-x670e-tomahawk-wifi-efi/) |
| **MSI PRO A620M-E** | - | - | macOS | [Download 7z](https://github.com/ocboot/MSI-Desktop-AMD-Hackintosh-EFI/releases/download/latest/MSI-PRO-A620M-E-EFI.7z) · [Details](https://ocboot.com/msi-pro-a620m-e-rx6600xt-efi/) |
| **MSI PRO B650M-B** | - | - | macOS | [Download 7z](https://github.com/ocboot/MSI-Desktop-AMD-Hackintosh-EFI/releases/download/latest/MSI-PRO-B650M-B-EFI.7z) · [Details](https://ocboot.com/msi-pro-b650m-b-efi/) |
| **MSI Pro B650M-B RX6750GRE** | - | - | macOS | [Download 7z](https://github.com/ocboot/MSI-Desktop-AMD-Hackintosh-EFI/releases/download/latest/MSI-Pro-B650M-B-RX6750GRE-EFI.7z) · [Details](https://ocboot.com/msi-pro-b650m-b-rx6750gre-efi/) |
| **MSI TRX40 PRO 10G** | - | - | macOS | [Download 7z](https://github.com/ocboot/MSI-Desktop-AMD-Hackintosh-EFI/releases/download/latest/MSI-TRX40-PRO-10G-EFI.7z) · [Details](https://ocboot.com/msi-trx40-pro-10g-rx6950xt-efi/) |

## Model Notes & BIOS Settings

### MSI A520M PRO-VH

Simple Ryzen 5 5600G iGPU-only desktop build paired with a WD_BLACK SN850X 1TB SSD. Configuration is straightforward—just apply standard AMD desktop BIOS settings (disable CSM, enable Above 4G Decoding).

### MSI A520M-A Pro

The default config in this EFI supports 6-core AMD Ryzen APUs with iGPU. If you are using a CPU with a different core count or installing with a dGPU, you will need to adjust the CPU core patches and GPU configuration accordingly.

### MSI B450M-A PRO MAX

AMD desktop iGPU-only build, with the iGPU driven by NootedRed.kext.

### MSI MAG B550M MORTAR WIFI

Note: This RX 550 uses the Lexa core and requires a device-id spoof to work. There are two variants of the RX 550—only certain Sapphire models work OOB/natively, while other Lexa-core cards require spoofing.

For AMD iGPU-only builds, the onboard Intel Wi-Fi works. Under macOS Ventura 13.6, the iGPU is accelerated (without hardware video decoding), 4K60 video playback runs smoothly, and daily use works well.

RX 6750 XT works natively/OOB. Note: On macOS Sequoia, AppleALC cannot drive the ALC1220P audio codec on this board, so you must use VoodooHDA instead.

Compatible motherboards:

- MSI MAG B550M MORTAR
- B550M MORTAR WIFI
- MSI MAG B550M MORTAR WIFI
- MSI B550M MORTAR MAX WIFI

### MSI PRO A620M-E

The Ryzen 5 7500F has no iGPU and must be paired with an AMD dGPU. This EFI is tailored for motherboard BIOS version E7E28AMS.110; behavior may vary on other BIOS versions.

Secure Boot must be disabled in BIOS: this option can be hard to locate on this board, so use the BIOS search feature to search for "secure" and disable Secure Boot directly.

### MSI Pro B650M-B RX6750GRE

Configured for a 6-core CPU paired with an RX 6750 dGPU. No wireless card is installed on this build (Ethernet-only setup).

### MSI TRX40 PRO 10G

32-core / 64-thread HEDT platform. The included USB port mapping is tailored specifically to this build: rear motherboard ports are fixed and work properly, while front-panel USB ports on different PC cases may not work and will require re-mapping.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/MSI-Desktop-AMD-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
