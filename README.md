# Dell Laptop — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-AMD-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-1-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Dell Laptop** (Laptop, AMD).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Dell G15 5515** | - | - | macOS | [Download 7z](https://github.com/ocboot/Dell-Laptop-Hackintosh-EFI/releases/download/latest/Dell-G15-5515-EFI.7z) · [Details](https://ocboot.com/dell-g15-5515-efi/) |

## Model Notes & BIOS Settings

### Dell G15 5515

Hybrid Graphics mode must be enabled in BIOS, otherwise dGPU-only mode cannot install macOS.

Disable Secure Boot in BIOS.

Dell G15 5515 Ryzen Edition.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Dell-Laptop-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
