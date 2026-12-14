# SAMSUNG_A20_Manupa

Collection of flashing utility files for the **Samsung Galaxy A20** (Odin3 v3.14.4 Windows package and driver/guide references). For community firmware, kernels, and device-specific discussions, see the **Eureka Telegram Group**.

[![Repository](https://img.shields.io/badge/GitHub-Zektopic%2FSAMSUNG__A20__Manupa-181717?logo=github)](https://github.com/Zektopic/SAMSUNG_A20_Manupa)
[![Tool](https://img.shields.io/badge/Odin3-v3.14.4-1428A0)](odin3_v3.14.4/)
[![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?logo=windows)](odin3_v3.14.4/)

## Table of Contents

- [Overview](#overview)
- [Hardware & Flashing Safety Warnings](#hardware--flashing-safety-warnings)
- [Repository Structure & File Inventory](#repository-structure--file-inventory)
- [Odin3.ini Configuration Reference](#odin3ini-configuration-reference)
- [Prerequisites & Usage](#prerequisites--usage)
- [Binary Provenance & Integrity Verification](#binary-provenance--integrity-verification)
- [Security](#security)
- [Contributing](#contributing)
- [License](#license)

## Overview

This repository archives the **Odin3 v3.14.4** flashing tool package for Windows used to flash firmware and recovery images onto Samsung Galaxy A20 devices.

- **Included in this repository:** The `odin3_v3.14.4/` Windows utility package (`Odin3_v3.14.4.exe`, supporting DLLs, default `Odin3.ini`, credits, and external `.url` shortcuts for usage instructions and Samsung USB Drivers), plus `SHA256SUMS` for integrity verification.
- **Not included in this repository:** Galaxy A20 stock/custom firmware images (`BL`, `AP`, `CP`, `CSC`), custom recovery images (e.g., TWRP/OrangeFox), and the Samsung USB Driver installer itself. Download firmware matching your exact device variant separately.

## Hardware & Flashing Safety Warnings

> [!CAUTION]
> Flashing firmware onto a mobile device carries inherent risk of **data loss**, **bootloops**, or **permanent hardware bricking**. Proceed at your own risk.

Before flashing your Samsung Galaxy A20, observe the following precautions:

1. **Verify Your Exact Model & Binary Bit:** Confirm your exact Galaxy A20 variant (e.g., `SM-A205F`, `SM-A205FN`, `SM-A205G`, `SM-A205GN`, `SM-A205U`, `SM-A205W`) and bootloader binary revision (`U`/`S` bit). Flashing firmware for the wrong model or attempting an unsupported bootloader downgrade can brick the device.
2. **Back Up Personal Data & EFS:** Unlocking the bootloader or flashing stock/custom firmware will typically wipe user data. Back up important data beforehand. Never commit personal backups (especially `EFS` / `NVRAM` dumps containing your device IMEI) to any Git repository.
3. **Samsung Knox / Warranty:** Flashing unofficial binaries (custom recoveries, custom ROMs, or patched boot images) permanently trips the hardware **Samsung Knox** e-fuse (`0x1`), disabling Knox-dependent features (such as Samsung Pay and Secure Folder) and potentially voiding warranty.
4. **Do Not Enable Destructive Odin Options:** Keep **Re-Partition**, **Nand Erase**, and **Phone EFS Clear** disabled (`0`) unless you have an exact, verified recovery procedure requiring them.
5. **Stable Power & USB Connection:** Ensure the phone battery is charged (recommended >= 50%) and use a reliable USB cable connected directly to a motherboard USB port (avoid loose cables or unpowered hubs). Never disconnect the device while Odin is actively writing partitions.
6. **Scan & Verify Prebuilt Binaries:** The files under `odin3_v3.14.4/` are prebuilt third-party Windows executables/DLLs. Verify their SHA-256 checksums against [`SHA256SUMS`](SHA256SUMS) and scan with up-to-date antivirus software before execution.

## Repository Structure & File Inventory

```text
.
├── .gitignore
├── README.md
├── SECURITY.md
├── SHA256SUMS
└── odin3_v3.14.4/
    ├── Credits.txt
    ├── How to Use.url
    ├── Odin3.ini
    ├── Odin3_v3.14.4.exe
    ├── SS_DL.dll
    ├── cpprest141_2_10.dll
    └── Samsung Driver/
        └── Download.url
```

### Verified File Inventory (`odin3_v3.14.4/`)

| File | Type | Size | Role | SHA-256 |
| --- | --- | --- | --- | --- |
| [`odin3_v3.14.4/Odin3_v3.14.4.exe`](odin3_v3.14.4/Odin3_v3.14.4.exe) | PE32 executable (x86, Windows GUI) | 3.1 MiB | Odin3 v3.14.4 flashing application | `aa17ccf37d52c816bcea6e54dbdd6daf90fe2ac984641d01034ade77ff9dcb41` |
| [`odin3_v3.14.4/SS_DL.dll`](odin3_v3.14.4/SS_DL.dll) | PE32 DLL (x86, Windows) | 2.5 MiB | Samsung download protocol library used by Odin3 | `66047e604bca2ef6562059279a33865b80554535a051fc58919a1227674f4d2c` |
| [`odin3_v3.14.4/cpprest141_2_10.dll`](odin3_v3.14.4/cpprest141_2_10.dll) | PE32+ DLL (x86-64, Windows) | 5.0 MiB | C++ REST SDK runtime library bundled with the package | `63ac87ea205aa20d2ca2de8cd151d4fa69f76506c1e2e15464ed97311873ef20` |
| [`odin3_v3.14.4/Odin3.ini`](odin3_v3.14.4/Odin3.ini) | INI configuration | 328 B | Default Odin3 UI and flashing option settings | `ecfc21483ffa250915a7e935ecdf27f6d50bd3e17203a67e50605f231a3551fb` |
| [`odin3_v3.14.4/Credits.txt`](odin3_v3.14.4/Credits.txt) | ASCII text | 256 B | Packaging attribution (`odindownloader.com`) and external links | `09d019ba5aa870f773f4a35d0330aa6246bcab794a9aa17dbb850da7afc50b9a` |
| [`odin3_v3.14.4/How to Use.url`](odin3_v3.14.4/How%20to%20Use.url) | Windows Internet Shortcut | 156 B | Link to `https://odindownloader.com/tutorials/use-odin-downloader` | `0e411c849df02e9b3f3c807ede80bf5793c058a9dd3e70e852cd59091c355315` |
| [`odin3_v3.14.4/Samsung Driver/Download.url`](odin3_v3.14.4/Samsung%20Driver/Download.url) | Windows Internet Shortcut | 146 B | Link to `https://samsungusbdriver.com/category/download` | `175a7c347aec79173db4a8b2fd3fe7a8d3029d82b5e818c2f8d8ff142509cf0b` |

## Odin3.ini Configuration Reference

The bundled [`odin3_v3.14.4/Odin3.ini`](odin3_v3.14.4/Odin3.ini) ships with the following default settings:

- **`[Option]`:** `Title=odindownloader.com`, `FactoryResetTime=1`, `OptionEnable=1`, `DeviceInfo=0`, `Warning=1`
- **`[APOption]`:** `AutoReboot=1`, `FResetTime=1`; destructive options disabled (`RePartition=0`, `FlashLock=0`, `TFlash=0`, `NandErase=0`)
- **`[CPOption]`:** `PhoneEFSClear=0`, `PhoneBootUpdate=0k` *(preserved verbatim from the upstream package)*
- **`[UIOption]`:** `LED=0`
- **`[ButtonOption]`:** `Bootloader=1`, `PDA=1`, `Phone=1`, `CSC=1`, `UMS/PATCH=1` (enables the `BL`, `AP`, `CP`, `CSC`, and `USERDATA` slots in Odin3)

## Prerequisites & Usage

### Prerequisites

- **Host OS:** Windows (required to run `Odin3_v3.14.4.exe`)
- **Samsung USB Drivers:** Install the official Samsung USB Driver for Mobile Phones (see `odin3_v3.14.4/Samsung Driver/Download.url` or Samsung's official developer portal)
- **Firmware Package:** Stock or compatible firmware matching your exact Samsung Galaxy A20 model variant

### General Workflow

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Zektopic/SAMSUNG_A20_Manupa.git
   cd SAMSUNG_A20_Manupa
   ```
2. **Verify file integrity** (see [Binary Provenance & Integrity Verification](#binary-provenance--integrity-verification)).
3. **Install Samsung USB Drivers** on your Windows PC and reboot if prompted.
4. **Boot the Galaxy A20 into Download Mode** (power off the device, hold **Volume Up + Volume Down**, and connect the USB cable to the PC, then confirm entering Download Mode).
5. **Launch `odin3_v3.14.4/Odin3_v3.14.4.exe`** and verify that a `COM` port appears in the `ID:COM` field.
6. **Load the appropriate firmware files** into the corresponding slots (`BL`, `AP`, `CP`, `CSC` / `HOME_CSC`) and confirm only `Auto Reboot` and `F. Reset Time` are checked under **Options** (unless your specific flashing guide instructs otherwise).
7. **Click Start** and wait until Odin reports `PASS!` before disconnecting the device.

## Binary Provenance & Integrity Verification

According to [`odin3_v3.14.4/Credits.txt`](odin3_v3.14.4/Credits.txt), the Odin3 v3.14.4 bundle was packed and distributed by `www.odindownloader.com`. The binaries in this repository are preserved unmodified.

To verify the integrity of all files in `odin3_v3.14.4/` against [`SHA256SUMS`](SHA256SUMS):

**Linux / macOS / Git Bash:**
```bash
sha256sum -c SHA256SUMS
```

**Windows PowerShell:**
```powershell
Get-FileHash -Algorithm SHA256 .\odin3_v3.14.4\Odin3_v3.14.4.exe
```
Compare the output hash against the corresponding entry in [`SHA256SUMS`](SHA256SUMS).

## Security

See [`SECURITY.md`](SECURITY.md) for vulnerability reporting instructions, binary verification guidance, and device backup safety rules. Do not open public issues for security vulnerabilities.

## Contributing

Issues and pull requests are welcome. Keep changes focused and well-documented, and never commit multi-gigabyte firmware archives, device-specific EFS/NVRAM dumps, or personal secrets (see [`.gitignore`](.gitignore)).

## License

No `LICENSE` file has been added to this repository yet. Until the repository owner specifies a license, all rights are reserved for repository-authored documentation and metadata. Note that `odin3_v3.14.4/` contains third-party prebuilt binaries and shortcuts distributed by `odindownloader.com` / Samsung, which remain subject to their respective owners' terms.
