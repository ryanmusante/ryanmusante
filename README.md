# Ryan Musante · Systems Engineering

**[Project Index](https://ryanmusante.github.io/)** · **[Index Changelog](https://ryanmusante.github.io/CHANGELOG.html)** · **[Index Source](https://github.com/ryanmusante/ryanmusante.github.io)** · **[All 25 Public Repositories](https://github.com/ryanmusante?tab=repositories)**

Reproducible CachyOS Linux provisioning, in-memory drift verification, post-boot log diagnostics and ISO 14289-1 (PDF/UA-1) technical manuals centered on the **Beelink GTR9 Pro** (`AMD Ryzen AI Max+ 395` · `Radeon 8060S gfx1151` · `128 GB` unified memory) and **ASUS RT-BE92U**.

## 01 · Workstation & 02 · Reference Builds (`7.312.0` Baseline)

| Repository | Version | Engineering Role & Primary Artifacts |
| :--- | :--- | :--- |
| **[ry-install](https://github.com/ryanmusante/ry-install)** | `7.312.0` | Unattended Fish `3.6+` profile installer (`ry-install.fish` + `README.pdf`) managing 18 configuration files, packages, systemd units, `fstab` and `systemd-boot` entries |
| **[ry-verify](https://github.com/ryanmusante/ry-verify)** | `7.312.0` | Full static and runtime auditor (`--verify`) plus silent drift probe (`--check`, exits `0` / `10` / `3`) regenerating all 18 managed files in memory (`ry-verify.fish` + `README.pdf`) |
| **[gtr9-postboot-log-analysis](https://github.com/ryanmusante/gtr9-postboot-log-analysis)** | `7.42.0` | Python `3.12+` builder (`build_report.py` + `README.pdf`) turning `cachyos-bugreport.log` and verifier JSONL logs into a reproducible PDF report |
| **[ry-dashboard](https://github.com/ryanmusante/ry-dashboard)** | `1.9.0` | Unprivileged Bash 5 TUI monitor (`ry-dashboard.bash`) for CPU scaling, Strix Halo UMA `GTT`/`VRAM`, Wi-Fi 7 MLO channels, NVMe/ext4, systemd units and thermals |
| **[cachyos-gtr9-iso](https://github.com/ryanmusante/cachyos-gtr9-iso)** | `7.312.0` | Custom CachyOS live ISO build tree (`setup.fish` + Calamares deployment scripts) pinned to `ry-install`, `ry-verify` and 17-file `STATIC_SHA` |
| **[cachyos-kvm-configuration](https://github.com/ryanmusante/cachyos-kvm-configuration)** | `7.3.0` | 33-page PDF/UA-1 guide and 75-listing Fish companion (`--self-test`) for air-gapped cold baselines (`P0`–`P9`) and Squid/`nftables` TCP `443` proxy VMs |
| **[gtr9-pro-bios-reference](https://github.com/ryanmusante/gtr9-pro-bios-reference)** | `1.11.3` | 100-page UEFI catalog (`GTR9Pro_BIOS_Settings.pdf`) covering 918 `GTRPRPI1001C` settings on the v2.2 RTL8127 board plus `GTRPR07` and `GTRPR09` comparisons |
| **[cachyos-tuning-audit](https://github.com/ryanmusante/cachyos-tuning-audit)** | `7.311.0` | Configuration parity audit (`cachyos-tuning-audit.md`), Linux `7.3.0`–`7.3.10` / `7.4-rc` GPU-hang window guidance and 33 frame-time test candidates |

## 03 · Networking & 04 · Keyboards and Linux Input

| Repository | Version | Engineering Role & Primary Artifacts |
| :--- | :--- | :--- |
| **[rt-be92u-ssh-audit](https://github.com/ryanmusante/rt-be92u-ssh-audit)** | `1.9.1` | 15-page stock Asuswrt `3.0.0.6.102` runbook (`rt-be92u-ssh-audit.pdf`) covering 20 graded checks, four `INFO` items, OpenSSH snapshots and BusyBox listener checks |
| **[rt-be92u-wifi-expansion-report](https://github.com/ryanmusante/rt-be92u-wifi-expansion-report)** | `1.12.1` | 20-page comparison (`wifi-expansion-report-v1.12.1.pdf`) of 22 Ethernet, MoCA and AiMesh designs with reversible trial procedures and US FCC model checks |
| **[mechanical-keyboards-and-accessories](https://github.com/ryanmusante/mechanical-keyboards-and-accessories)** | `Rev 57` | 123-page US buyer’s catalog (`Mechanical_Keyboards_and_Field_Guide.pdf`) covering 180 accessories, 32 keyboards, three KBDfans kits and the Dry Studio Mecha 65 |
| **[pbtfans-blush-buying-guide](https://github.com/ryanmusante/pbtfans-blush-buying-guide)** | `Rev 4` | Nine-page PDF/UA-1 US cart guide (`PBTfans_Blush_Buying_Guide.pdf`) pairing a Baby Pink Evoworks Evo75 with the PBTfans Blush Base Kit, row maps and import fee analysis |
| **[keychron-udev](https://github.com/ryanmusante/keychron-udev)** | `1.7.4` | Fish installer and sysfs verifier (`keychron-udev.fish`) managing `/etc/udev/rules.d/70-keychron.rules` for Keychron and Lemokey WebHID and WebUSB DFU devices |
| **[joystick-ignore-check](https://github.com/ryanmusante/joystick-ignore-check)** | `1.11.1` | Read-only Python `3.11+` inspector (`joystick_ignore_check.py`) auditing HID joystick exposure, Steam Input, CachyOS Proton modes and `PROTON_LOG=+hid` traces |

## 05 · Games and Devices & 06 · Reading and Collecting

| Repository | Version | Engineering Role & Primary Artifacts |
| :--- | :--- | :--- |
| **[retroarch-appletv4k](https://github.com/ryanmusante/retroarch-appletv4k)** | `Edition 6` | 23-page tvOS 27 setup guide (`RetroArch_Apple_TV_4K_v5.8_Edition_6.pdf`) and global `v5.8` `retroarch.cfg` for Apple TV 4K 3rd generation (`A2737` / `A2843`) |
| **[retroarch-configs](https://github.com/ryanmusante/retroarch-configs)** | `v5.8` | 21-page core reference (`retroarch-configs-v5.8.pdf`) and 14 `.cfg` and `.opt` files across seven emulator cores on Apple TV 4K 3rd generation |
| **[pc-to-tv-game-streaming-1440p](https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p)** | `Rev R22` | 20-page Steam Link `2560 × 1440` 60 fps SDR Remote Play guide (`Steam_Link_Apple_TV_1440p.pdf`) from a wired CachyOS host through an RT-BE92U |
| **[vox-populi-linux-guide](https://github.com/ryanmusante/vox-populi-linux-guide)** | `5.5.1` | 25-page Civilization V and Vox Populi `5.5.1` Proton `11.0` guide (`vox-populi-linux.pdf`) with the read-only `vp-check` DLC verifier and Launcher `2.2.0+` workflow |
| **[zero-hour-reforged-linux-guide](https://github.com/ryanmusante/zero-hour-reforged-linux-guide)** | `Rev 58` | 25-page native CachyOS Vulkan guide (`Zero_Hour_Reforged_Guide.pdf` with embedded `Commands.txt` and `Sources.txt`) plus `profile-backup.fish` |
| **[ry-crostini](https://github.com/ryanmusante/ry-crostini)** | `9.0.1` | Tagged-checkpoint Bash 5 provisioner and unprivileged verifier (`ry-crostini.sh`) for ARM64 Debian 12 and 13 on the Lenovo IdeaPad Duet 5 (`13Q7C6`) |
| **[kenwood-ddx57-firmware-update-guide](https://github.com/ryanmusante/kenwood-ddx57-firmware-update-guide)** | `1.2.2` | 10-page APP and MCU firmware update, eligibility and recovery procedure (`ddx57-firmware-update-guide.pdf`) for Kenwood `DDX5707S` and `DDX57S` receivers |
| **[reading-collecting-horror-rome-comics](https://github.com/ryanmusante/reading-collecting-horror-rome-comics)** | `Rev 18` | 122-page PDF/UA-1 catalog (`Reading_and_Collecting_Horror_and_Rome_Rev18.pdf`) covering 323 horror and ancient-Rome entries under 296 titles with valuation analysis |
| **[print-plan-and-collectors-guide](https://github.com/ryanmusante/print-plan-and-collectors-guide)** | `2026-12-17` | 40-page single-copy US Letter book-printing cost model (`Print_Plan_and_Collectors_Guide.pdf`) and 66-record horror crowdfunding and secondary-market index |
| **[ryanmusante.github.io](https://github.com/ryanmusante/ryanmusante.github.io)** | `1.9.1` | Jekyll and Just-the-Docs `0.12.0` project index and Keep a Changelog `1.1.0` release history with inline vector schematics and two-column print specification sheets |
