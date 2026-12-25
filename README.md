# Ryan Musante · Systems Engineering

Reproducible CachyOS Linux deployment, drift verification, post-boot diagnostics and hardware reference guides centered on the **Beelink GTR9 Pro** (`AMD Ryzen AI Max+ 395` · `Radeon 8060S`). Browse task-by-task operational notes and pinned source revisions in the **[Systems Engineering Project Index](https://ryanmusante.github.io/)**.

## Core Workstation & Audit Suite

| Project | Role & Baseline |
| :--- | :--- |
| **[ry-install](https://github.com/ryanmusante/ry-install)** | Unattended Fish `3.6+` installer deploying 18 managed files, packages, units and `systemd-boot` entries (`7.312.0`) |
| **[ry-verify](https://github.com/ryanmusante/ry-verify)** | Full static + runtime auditor (`--verify`) and silent drift probe (`--check`) for the deployed profile (`7.312.0`) |
| **[gtr9-postboot-log-analysis](https://github.com/ryanmusante/gtr9-postboot-log-analysis)** | Turns `cachyos-bugreport.log` and verifier JSONL logs into a PDF report with findings and next steps (`7.42.0`) |
| **[ry-dashboard](https://github.com/ryanmusante/ry-dashboard)** | Read-only Bash 5 TUI monitor for CPU, Radeon 8060S UMA `GTT`/`VRAM`, Wi-Fi 7 MLO, NVMe, units and thermals (`1.9.0`) |
| **[cachyos-gtr9-iso](https://github.com/ryanmusante/cachyos-gtr9-iso)** | Custom CachyOS live ISO build tree and Calamares stage pinned to `ry-install` and `ry-verify` (`7.312.0`) |
| **[cachyos-kvm-configuration](https://github.com/ryanmusante/cachyos-kvm-configuration)** | 33-page PDF/UA-1 guide and 75-listing Fish companion (`--self-test`) for air-gapped and proxied KVM guests (`7.3.0`) |
| **[gtr9-pro-bios-reference](https://github.com/ryanmusante/gtr9-pro-bios-reference)** | 100-page UEFI catalog covering 918 `GTRPRPI1001C` settings plus `GTRPR07` and `GTRPR09` comparisons (`1.11.3`) |
| **[cachyos-tuning-audit](https://github.com/ryanmusante/cachyos-tuning-audit)** | Configuration parity audit, kernel GPU-hang window guidance and 33 frame-time test candidates (`7.311.0`) |

## Networking, Peripherals, Devices & Print Guides

- **ASUS RT-BE92U Networking** — [Stock Asuswrt SSH security and health runbook](https://github.com/ryanmusante/rt-be92u-ssh-audit) (`1.9.1`, 20 graded checks and local listener audit) · [Whole-home Wi-Fi expansion report](https://github.com/ryanmusante/rt-be92u-wifi-expansion-report) (`1.12.1`, 22 designs across Ethernet, MoCA and AiMesh)
- **Keyboards & Linux Input** — [Mechanical keyboards and Dry Studio Mecha 65 field guide](https://github.com/ryanmusante/mechanical-keyboards-and-accessories) (Revision 57) · [PBTfans Blush single-store US buying guide](https://github.com/ryanmusante/pbtfans-blush-buying-guide) (Revision 4) · [Keychron and Lemokey Launcher udev rules](https://github.com/ryanmusante/keychron-udev) (`1.7.4`) · [Proton HID joystick inspector](https://github.com/ryanmusante/joystick-ignore-check) (`1.11.1`)
- **Apple TV 4K & Strategy Games** — [RetroArch setup and global v5.8 profile](https://github.com/ryanmusante/retroarch-appletv4k) (Edition 6) · [RetroArch per-core v5.8 profiles](https://github.com/ryanmusante/retroarch-configs) · [Steam Link 1440p streaming guide](https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p) (Revision R22) · [Civilization V with Vox Populi 5.5.1](https://github.com/ryanmusante/vox-populi-linux-guide) · [Zero Hour Reforged on CachyOS](https://github.com/ryanmusante/zero-hour-reforged-linux-guide) (Revision 58)
- **Other Devices & Books** — [Crostini on the Lenovo Duet 5](https://github.com/ryanmusante/ry-crostini) (`9.0.1`) · [Kenwood DDX57 firmware update guide](https://github.com/ryanmusante/kenwood-ddx57-firmware-update-guide) (`1.2.2`) · [Horror and Rome in Comics](https://github.com/ryanmusante/reading-collecting-horror-rome-comics) (Revision 18) · [Print Plan & Collector’s Guide](https://github.com/ryanmusante/print-plan-and-collectors-guide) (40-page single-book cost and 66-record edition index)

[Project index](https://ryanmusante.github.io/) · [Index changelog](https://ryanmusante.github.io/CHANGELOG.html) · [Index source](https://github.com/ryanmusante/ryanmusante.github.io) · [All 25 repositories](https://github.com/ryanmusante?tab=repositories)
