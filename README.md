# PK.OS

**A lightweight, fast, and privacy-focused Pakistani Linux-based operating system engineered for modern performance.**

Developed by **The Legends Lab** (Punjab, Pakistan), PK.OS is built from the ground up to deliver a clean, responsive, and secure computing experience without unnecessary bloatware or intrusive telemetry.

---

## Key Highlights

* **Lightweight & Fast:** Optimized resource management ensures smooth performance on both modern workstations and older hardware with low RAM usage.
* **Privacy-First Architecture:** Zero tracking, zero telemetry, and hardened default system configurations to keep your personal data under your control.
* **Modern Performance:** Tuned kernel parameters and streamlined background services for rapid boot times and snappy multitasking.
* **Clean User Experience:** Distraction-free desktop interface designed for productivity, developers, and everyday users.
* **Built in Pakistan:** Proudly engineered by The Legends Lab for local and global users seeking speed and digital privacy.

---

## System Requirements

| Component | Minimum | Recommended |
| :--- | :--- | :--- |
| **Processor** | 64-bit Dual-Core CPU (1.5 GHz+) | 64-bit Quad-Core CPU (2.0 GHz+) |
| **Memory (RAM)** | 2 GB | 4 GB or higher |
| **Storage** | 15 GB available space | 30 GB+ SSD |
| **Graphics** | Standard VGA / Integrated GPU | OpenGL 3.3+ compatible GPU |
| **Boot Mode** | Live USB | Legacy BIOS / UEFI | UEFI (Secure Boot compatible) |

---

## Download & Verification

Official ISO images are published exclusively in the **[Releases](../../releases)** section of this repository.

### Verify Your Download (SHA-256)
Before installing PK.OS, always verify the integrity of your downloaded `.iso` file using the provided `.sha256` checksum file.

**On Linux / macOS:**
```bash
sha256sum -c pk-os-v1.0.iso.sha256
```

**On Windows (PowerShell):**
```powershell
Get-FileHash .\pk-os-v1.0.iso -Algorithm SHA256
```
*(Ensure the generated hash matches the official checksum published on the release page.)*

---

## Installation Guide

1. **Download the ISO:** Grab the latest stable `.iso` image from the [Releases](../../releases) page.
2. **Create a Bootable USB:** Flash the ISO onto a USB drive (minimum 4 GB) using tools like **Rufus** (Windows), **BalenaEtcher**, or `dd` (Linux).
   ```bash
   sudo dd if=pk-os-v1.0.iso of=/dev/sdX bs=4M status=progress oflag=sync
   ```
   *(Replace `/dev/sdX` with your actual USB device identifier.)*
3. **Boot from USB:** Restart your computer, open the Boot Menu (`F12`, `F2`, `Esc`, or `Del` depending on your hardware), and select your USB drive.
4. **Test or Install:** Try PK.OS in **Live Mode** or launch the **PK.OS Installer** from the desktop to install it permanently.

---

## Issue Reporting & Feedback

This repository serves as the official public hub for **PK.OS releases, documentation, and community feedback**.

* **Found a bug?** Open an issue in the **[Issues](../../issues)** tab with your hardware specs and steps to reproduce the problem.
* **Feature requests:** Share your ideas to help shape future versions of PK.OS.

---

## License & Intellectual Property

**Copyright © 2026 The Legends Lab. All Rights Reserved.**

* **Proprietary Components:** All custom scripts, user interface elements, installers, logos, wallpapers, and branding in PK.OS are the exclusive intellectual property of **The Legends Lab** and are licensed strictly for **personal or internal end-user use only**. Unauthorized copying, modification, reverse engineering, or redistribution is strictly prohibited.
* **Open-Source Base:** PK.OS is built upon the Linux kernel and includes third-party open-source packages governed by their respective licenses (GPLv2, GPLv3, MIT, Apache 2.0).

---

**Developed with pride by The Legends Lab**
