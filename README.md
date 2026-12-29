<p align="center">
  <img src="hero-blueprint.svg" alt="Ryan Musante · Systems Engineering. Project index at ryanmusante.github.io." width="100%">
</p>

<p align="center">
  <strong><a href="https://ryanmusante.github.io/">Printable&nbsp;index</a></strong> · <a href="https://ryanmusante.github.io/CHANGELOG.html">Changelog</a> · <a href="https://ryanmusante.github.io/#version-and-file-checks">File&nbsp;checks</a> · <a href="https://github.com/ryanmusante?tab=repositories">Repositories</a> · <a href="https://orcid.org/0009-0005-6764-258X">ORCID</a>
</p>

# <a name="ryan-musante--systems-engineering"></a>CachyOS tools and field guides

I build CachyOS tools for the Beelink GTR9 Pro and write field guides on networking, keyboards, gaming and comics.

[Workstation](#workstation) · [Builds](#builds) · [Networking](#networking) · [Keyboards](#input) · [Games and devices](#games) · [Reading](#reading)

Project titles open live repositories. Script and PDF links point to reviewed commits. **[Verify downloads][checks]** before use.

## <a name="01--workstation--02--reference-builds-73120-baseline"></a><a name="01--workstation--02--reference-builds-73120-lockstep-suite"></a><a name="core-workstation--audit-suite"></a><a name="01--workstation--02--builds-and-reference-guides-73120-lockstep-suite"></a><a name="workstation"></a>01 · [CachyOS on the GTR9 Pro](https://ryanmusante.github.io/#cachyos-on-the-gtr9-pro)

Use **[ry-verify][verifier]** to check an existing installation and **[ry-install][installer]** to apply the profile. Both target the GTR9 Pro v2.2 with a Ryzen AI Max+ 395.

Keep both scripts and the ISO kit at **7.312.0**. **[Check both hashes][iso-sources]**. Use Fish 3.6 or later with `regex-easyesc` enabled. Run `sudo -v`, then launch each script as your regular user.

### [ry-install][ry-install]

`7.312.0` · Use the **[pinned script][installer]**. The release tag points to 7.154.1. The unattended upgrade manages 18 files, removes packages and replaces firewall rules. It also disables sleep, hibernation and IPv6 and sets the Wi-Fi country to `US`.

**Test a full backup.** Save `/boot/loader/entries/` separately. With `REMOVE_EXISTING=yes`, installation and kernel updates can delete every `*.conf` entry there.

**Do not reboot** after a boot-critical failure or an interrupted package or boot step. Follow the recovery guide. After a boot-critical failure, rerun the same operation successfully. Check regenerated entries and restore custom and dual-boot entries.\
[Requirements][install-prereqs] · [Boot entry changes][install-boot] · [Package removals][install-packages] · [Recovery guide (PDF)][install-pdf] · [Older tag (7.154.1)][old-installer]

### [ry-verify][ry-verify]

`7.312.0` · After reboot, run `--verify` for a full audit. Review warnings and skipped checks. The silent `--check` covers a subset. Read `$status` immediately in Fish. `0` means the subset passed, `10` confirms drift and `3` is inconclusive.\
[Compare checks][verify-checks] · [Verifier][verifier] · [Audit guide (PDF)][verify-pdf]

### [Boot log analysis][gtr9-postboot-log-analysis]

`7.42.0` · Pair a private bug report with the full verifier log from the same boot. Decline upload. Use `--no-attach` and check the PDF and JSON for private data.\
[Log requirements][log-usage] · [Report builder][log-script] · [Report guide (PDF)][log-pdf]

### [Dashboard][ry-dashboard]

`1.9.0` · Monitor clocks, temperatures, storage, Wi-Fi and services. On Strix Halo, `gpu_power` reports whole-package power.\
[Dashboard script][monitor] · [Profile baseline][monitor-profile]

## <a name="builds"></a>02 · [Builds and reference guides](https://ryanmusante.github.io/#builds-and-reference-guides)

### [GTR9 Pro UEFI][gtr9-pro-bios-reference]

`1.14.6` · Disconnect update media before identifying the board and BIOS. Compare 918 defaults from `GTRPRPI1001C` with saved settings and Linux readings. Confirm firmware compatibility with Beelink.\
[UEFI guide (PDF)][bios-pdf] · [Board identification][bios-machine] · [Linux checks][bios-checks] · [Verify UEFI guide][bios-digest]

### [CachyOS tuning][cachyos-tuning-audit]

`7.312.0+rev.16` · Start with 14 worked cases on page 7. For boot problems, use the decision table on page 189 and the reboot checklist on page 208. The book cites UEFI guide 1.13.0.\
[Book (PDF)][book-pdf] · [Cover (PDF)][book-cover] · [Contents][book-contents] · [Print setup][book-print] · [Verify PDFs][book-verify] · [Revision notes][book-release]

### [GTR9 live ISO][cachyos-gtr9-iso]

`7.312.0` · Build in isolation because the builder can modify `/usr/bin/mkarchiso`. Verify the image and test in a disposable networked UEFI VM. Calamares applies the profile automatically.\
[Setup script][iso-setup] · [Source revisions][iso-sources] · [Build guide][iso-build]

### [ISO builder fork][CachyOS-Live-ISO]

The GTR9 kit fetches upstream commit `8881bd4b`. This fork mirrors that revision.\
[Upstream source][upstream] · [Fork][builder-tree] · [Build script][builder-script] · [Builder license][builder-license]

### [CachyOS KVM][cachyos-kvm-configuration]

`7.3.0` · For offline review, stage `ry-install`, `ry-verify` and the Fish companion before disconnecting the guest. Back up the powered-off VM and test a separate restore.\
[KVM guide (PDF)][kvm-pdf] · [Fish companion][kvm-fish] · [Preview steps][kvm-preview]

## <a name="03--networking--04--keyboards-and-linux-input"></a><a name="networking-peripherals-devices--print-guides"></a><a name="03--networking--04--keyboards-and-input"></a><a name="networking"></a>03 · [Networking](https://ryanmusante.github.io/#networking)

### [RT-BE92U audit][rt-be92u-ssh-audit]

`1.9.1` · Start in Asuswrt. Skip SSH unless C-01 and C-02 pass and LAN-only key access already works. A local audit cannot rule out compromise.\
[Runbook (PDF)][router-pdf] · [SSH snapshot][router-ssh] · [Listener check][router-listeners] · [Verify runbook][router-digest]

### [RT-BE92U Wi-Fi][rt-be92u-wifi-expansion-report]

`1.13.0` · Test Ethernet for a single workstation. For wider coverage, compare wired AiMesh, coax and wireless backhaul against a measured baseline.\
[Wi-Fi report (PDF)][wifi-pdf] · [18-model comparison][wifi-list] · [CachyOS tests][wifi-tests] · [Trial plan][wifi-trial]

## <a name="input"></a>04 · [Keyboards and input](https://ryanmusante.github.io/#keyboards-and-input)

### [Mechanical keyboards][mechanical-keyboards-and-accessories]

Rev. 58 · Compare 32 keyboards, 180 accessories and three builds. Find the Mecha 65 desk card on page 104 and strap instructions on pages 124–125.\
[Field guide (PDF)][keys-pdf] · [Verify field guide][keys-digest]

### [PBTfans Blush][pbtfans-blush-buying-guide]

Rev. 5 · Check the delivered price of an assembled Evo75 and a Blush Base Kit in one order. Use the keycap map on page 2.\
[Buying guide (PDF)][blush-pdf] · [Verify buying guide][blush-digest]

### [keychron-udev][keychron-udev]

`1.8.0` · Connect by USB data cable. Select Cable mode if available. As your desktop user, run `--check` to inspect the rule and `--verify` to test permissions.\
[Fish script][keychron-script] · [Supported devices][keychron-devices]

### [Joystick checks][joystick-ignore-check]

`1.13.6` · If typing triggers controller prompts, exit Steam and check the game’s stored settings. Match device IDs and compare Proton traces with `--proton-log`.\
[Python script][joystick-script] · [Game settings][joy-game] · [Proton checks][joystick-proton] · [Runtime trace][joy-trace]

## <a name="05--games-and-other-devices--06--reading-and-collecting"></a><a name="05--games-and-devices--06--reading-and-collecting"></a><a name="05--games-and-other-devices-apple-tv-4k-cachyos-gaming-crostini--firmware"></a><a name="games"></a>05 · [Games and other devices](https://ryanmusante.github.io/#games-and-other-devices)

### [RetroArch on Apple TV 4K][retroarch-appletv4k]

Edition 6 · Compare two off-device backups before replacing the global configuration with v5.8. If the upload is unconfirmed, keep RetroArch open and follow the **[recovery steps][tv-recovery]**. Do not rerun the installer.\
[Setup guide (PDF)][tv-pdf] · [Global profile][tv-config] · [Backup steps][tv-backup]

### [RetroArch cores][retroarch-configs]

`v5.8` · Back up saves. Test one profile at a time. Check Sega CD and Nintendo 64 memory settings first. Keep `FinalBurn Neo.opt` for reference only.\
[Core guide (PDF)][cores-pdf] · [Install one profile][cores-test] · [Missing saves][core-saves]

### [Steam Link][pc-to-tv-game-streaming-1440p]

Rev. 23 · Test 1440p at 60 fps from CachyOS to Apple TV 4K. Start at 40 Mbit/s. Repeat the same scene and check the decoder resolution and frame rate.\
[Streaming guide (PDF)][steam-pdf] · [Host checks][steam-host]

### [Vox Populi][vox-populi-linux-guide]

22 Dec 2026 · Use the Windows build of Civilization V under Proton for Vox Populi 5.5.1. Check DLC and save compatibility. Skip the installation checker for modpacks.\
[Linux guide (PDF)][vox-pdf] · [Installation check][vox-check]

### [Zero Hour Reforged][zero-hour-reforged-linux-guide]

Rev. 59 · For v6.0.1, start on page 16. Use licensed *Generals* and *Zero Hour* data. Back up the entire profile outside the build tree. Use matching versions for multiplayer.\
[Game guide (PDF)][zh-pdf] · [Backup script][zh-script]

### [ry-crostini][ry-crostini]

`9.0.1` · Back up the ChromeOS Linux container before setup. This installer targets ARM64 Debian 12 and 13 on devices such as the Lenovo IdeaPad Duet 5.\
[Crostini script][cro-script] · [Existing installs][cro-migrate] · [Verification][cro-verify]

### [Kenwood DDX57][kenwood-ddx57-firmware-update-guide]

`1.3.0` · DDX5707S and DDX57S only. Match the region, APP and MCU before downloading. After any update attempt, go to page 8.\
[Firmware guide (PDF)][ddx-pdf] · [Version pairs][ddx-pairs] · [Kenwood portal][kenwood]

## <a name="06--reading-and-collecting--portfolio-architecture-26-repository-catalog"></a><a name="reading"></a>06 · [Reading and collecting](https://ryanmusante.github.io/#reading-and-collecting)

### [Horror and Rome in comics][reading-collecting-horror-rome-comics]

Rev. 18 · Start with horror on page 5 or ancient Rome on page 79. The title and creator indexes begin on pages 116 and 119.\
[Reading guide (PDF)][rome-pdf] · [Verify reading guide][rome-verify]

### [Print plan][print-plan-and-collectors-guide]

Rev. 9 · Price one color copy, review a proof or identify one of 67 crowdfunded horror comics.\
[Collector’s guide (PDF)][print-pdf] · [Print charges][print-price] · [Prepress checks][print-proof]

## <a name="architecture-index-profile--upstream-build-repositories-26-repository-catalog"></a><a name="architecture-index--profile-repositories-25-repository-catalog"></a>About this directory

Index 2.0.4 covers 26 public repositories, including 23 projects, the ISO builder fork, this profile and the index itself.

**[Project index][site]** · [Site source][site-source] · [Styles][site-css] · [Social card][site-art] · [Site license (MIT)][site-license]\
**[GitHub profile][profile]** · [Profile artwork](./hero-blueprint.svg) · [Profile license (MIT)](./LICENSE)

[ry-install]: https://github.com/ryanmusante/ry-install
[install-boot]: https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/README.md#bootloader-keys
[install-packages]: https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/README.md#packages
[install-prereqs]: https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/README.md#requirements
[old-installer]: https://github.com/ryanmusante/ry-install/releases/tag/ry-install
[installer]: https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/ry-install.fish
[install-pdf]: https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/README.pdf
[ry-verify]: https://github.com/ryanmusante/ry-verify
[verify-checks]: https://github.com/ryanmusante/ry-verify/blob/b179ac7684b4d2e9bcb17cbf57a0a9ba9d2a9359/README.md#checks
[verifier]: https://github.com/ryanmusante/ry-verify/blob/b179ac7684b4d2e9bcb17cbf57a0a9ba9d2a9359/ry-verify.fish
[verify-pdf]: https://github.com/ryanmusante/ry-verify/blob/b179ac7684b4d2e9bcb17cbf57a0a9ba9d2a9359/README.pdf
[gtr9-postboot-log-analysis]: https://github.com/ryanmusante/gtr9-postboot-log-analysis
[log-usage]: https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/663a1856e2df57debcbb368f89ee6177eb168fde/README.md#usage
[log-script]: https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/663a1856e2df57debcbb368f89ee6177eb168fde/build_report.py
[log-pdf]: https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/663a1856e2df57debcbb368f89ee6177eb168fde/README.pdf
[ry-dashboard]: https://github.com/ryanmusante/ry-dashboard
[monitor]: https://github.com/ryanmusante/ry-dashboard/blob/7a587f9bfaa8bae7e7ea290dbb6868b5c093127b/ry-dashboard.bash
[monitor-profile]: https://github.com/ryanmusante/ry-dashboard/blob/7a587f9bfaa8bae7e7ea290dbb6868b5c093127b/README.md#profile-baseline
[gtr9-pro-bios-reference]: https://github.com/ryanmusante/gtr9-pro-bios-reference
[bios-pdf]: https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/d642e574ad9566a2d6db4fa83c08df953d00d92c/GTR9Pro_BIOS_Settings.pdf
[bios-checks]: https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/d642e574ad9566a2d6db4fa83c08df953d00d92c/README.md#interpret-the-linux-checks
[bios-digest]: https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/d642e574ad9566a2d6db4fa83c08df953d00d92c/README.md#verify-the-pdf
[cachyos-tuning-audit]: https://github.com/ryanmusante/cachyos-tuning-audit
[book-pdf]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/dd92d2f805a12563dc7b1893e3abd9047dfbd344/CachyOS-Tuning-Audit_Interior.pdf
[book-cover]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/dd92d2f805a12563dc7b1893e3abd9047dfbd344/CachyOS-Tuning-Audit_Hardcover.pdf
[book-contents]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/dd92d2f805a12563dc7b1893e3abd9047dfbd344/README.md#contents
[book-print]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/dd92d2f805a12563dc7b1893e3abd9047dfbd344/README.md#print-setup
[book-verify]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/dd92d2f805a12563dc7b1893e3abd9047dfbd344/README.md#verify-the-pdfs
[book-release]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/dd92d2f805a12563dc7b1893e3abd9047dfbd344/CHANGELOG.md#73120rev16---2026-12-29
[cachyos-gtr9-iso]: https://github.com/ryanmusante/cachyos-gtr9-iso
[iso-setup]: https://github.com/ryanmusante/cachyos-gtr9-iso/blob/eec5804cbc15d136fc105981e168574e12a04e92/setup.fish
[iso-sources]: https://github.com/ryanmusante/cachyos-gtr9-iso/blob/eec5804cbc15d136fc105981e168574e12a04e92/README.md#source-revisions
[iso-build]: https://github.com/ryanmusante/cachyos-gtr9-iso/blob/eec5804cbc15d136fc105981e168574e12a04e92/README.md#build-the-iso
[CachyOS-Live-ISO]: https://github.com/ryanmusante/CachyOS-Live-ISO
[builder-tree]: https://github.com/ryanmusante/CachyOS-Live-ISO/tree/8881bd4bea1f00efdfc27152e2ad44307de808df
[builder-script]: https://github.com/ryanmusante/CachyOS-Live-ISO/blob/8881bd4bea1f00efdfc27152e2ad44307de808df/buildiso.sh
[builder-license]: https://github.com/ryanmusante/CachyOS-Live-ISO/blob/8881bd4bea1f00efdfc27152e2ad44307de808df/LICENSE
[cachyos-kvm-configuration]: https://github.com/ryanmusante/cachyos-kvm-configuration
[kvm-pdf]: https://github.com/ryanmusante/cachyos-kvm-configuration/blob/7ddbe8337e4c558c00c2282390a55ffe041d91a4/cachyos-kvm-configuration.pdf
[kvm-fish]: https://github.com/ryanmusante/cachyos-kvm-configuration/blob/7ddbe8337e4c558c00c2282390a55ffe041d91a4/cachyos-kvm-configuration.fish
[kvm-preview]: https://github.com/ryanmusante/cachyos-kvm-configuration/blob/7ddbe8337e4c558c00c2282390a55ffe041d91a4/README.md#using-the-fish-companion
[rt-be92u-ssh-audit]: https://github.com/ryanmusante/rt-be92u-ssh-audit
[router-pdf]: https://github.com/ryanmusante/rt-be92u-ssh-audit/blob/ab20794662c1c7d3428ef79d959a4224afcaeb88/rt-be92u-ssh-audit.pdf
[router-ssh]: https://github.com/ryanmusante/rt-be92u-ssh-audit/blob/ab20794662c1c7d3428ef79d959a4224afcaeb88/README.md#optional-ssh-snapshot
[router-listeners]: https://github.com/ryanmusante/rt-be92u-ssh-audit/blob/ab20794662c1c7d3428ef79d959a4224afcaeb88/README.md#optional-listener-check
[router-digest]: https://github.com/ryanmusante/rt-be92u-ssh-audit/blob/ab20794662c1c7d3428ef79d959a4224afcaeb88/README.md#verify-the-pdf
[rt-be92u-wifi-expansion-report]: https://github.com/ryanmusante/rt-be92u-wifi-expansion-report
[wifi-pdf]: https://github.com/ryanmusante/rt-be92u-wifi-expansion-report/blob/94e3bc50a7e3277210ec2558f855e7f279eb2f09/wifi-expansion-report-v1.13.pdf
[wifi-list]: https://github.com/ryanmusante/rt-be92u-wifi-expansion-report/blob/94e3bc50a7e3277210ec2558f855e7f279eb2f09/README.md#curated-18-router-multi-brand-benchmark
[wifi-tests]: https://github.com/ryanmusante/rt-be92u-wifi-expansion-report/blob/94e3bc50a7e3277210ec2558f855e7f279eb2f09/README.md#field-notes-for-cachyos
[mechanical-keyboards-and-accessories]: https://github.com/ryanmusante/mechanical-keyboards-and-accessories
[keys-pdf]: https://github.com/ryanmusante/mechanical-keyboards-and-accessories/blob/03e8258d21f4d7018fd5b986388a18a88225f45b/Mechanical_Keyboards_and_Field_Guide.pdf
[keys-digest]: https://github.com/ryanmusante/mechanical-keyboards-and-accessories/blob/03e8258d21f4d7018fd5b986388a18a88225f45b/README.md#verify-the-download
[pbtfans-blush-buying-guide]: https://github.com/ryanmusante/pbtfans-blush-buying-guide
[blush-pdf]: https://github.com/ryanmusante/pbtfans-blush-buying-guide/blob/0c01394882d274a4855b70fd2567f83b91b4b6af/PBTfans_Blush_Buying_Guide.pdf
[blush-digest]: https://github.com/ryanmusante/pbtfans-blush-buying-guide/blob/0c01394882d274a4855b70fd2567f83b91b4b6af/README.md#verify-the-download
[keychron-udev]: https://github.com/ryanmusante/keychron-udev
[keychron-script]: https://github.com/ryanmusante/keychron-udev/blob/914237086b28cd3379ac16b6f0fcfeec0bc304f9/keychron-udev.fish
[keychron-devices]: https://github.com/ryanmusante/keychron-udev/blob/914237086b28cd3379ac16b6f0fcfeec0bc304f9/README.md#devices-covered
[joystick-ignore-check]: https://github.com/ryanmusante/joystick-ignore-check
[joystick-script]: https://github.com/ryanmusante/joystick-ignore-check/blob/513b781671f6a42b1b82a4edb9d0b75c14d43774/joystick-ignore-check.py
[joystick-proton]: https://github.com/ryanmusante/joystick-ignore-check/blob/513b781671f6a42b1b82a4edb9d0b75c14d43774/README.md#proton-and-cachyos
[retroarch-appletv4k]: https://github.com/ryanmusante/retroarch-appletv4k
[tv-pdf]: https://github.com/ryanmusante/retroarch-appletv4k/blob/df0be8643c7271ca8b3837eb3b50da851c4fff60/RetroArch_Apple_TV_4K_v5.8_Edition_6.pdf
[tv-config]: https://github.com/ryanmusante/retroarch-appletv4k/blob/df0be8643c7271ca8b3837eb3b50da851c4fff60/retroarch.cfg
[tv-backup]: https://github.com/ryanmusante/retroarch-appletv4k/blob/df0be8643c7271ca8b3837eb3b50da851c4fff60/README.md#back-up
[tv-recovery]: https://github.com/ryanmusante/retroarch-appletv4k/blob/df0be8643c7271ca8b3837eb3b50da851c4fff60/README.md#install-with-fish-on-linux
[retroarch-configs]: https://github.com/ryanmusante/retroarch-configs
[cores-pdf]: https://github.com/ryanmusante/retroarch-configs/blob/da2c7f7f6a1d05c4d6b61d21c9770586457046ad/retroarch-configs-v5.8.pdf
[cores-test]: https://github.com/ryanmusante/retroarch-configs/blob/da2c7f7f6a1d05c4d6b61d21c9770586457046ad/README.md#install-one-profile
[pc-to-tv-game-streaming-1440p]: https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p
[steam-pdf]: https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p/blob/a6a96ef1ce5717e4e7a57f5bb8c54154e3a415b4/Steam_Link_Apple_TV_1440p.pdf
[steam-host]: https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p/blob/a6a96ef1ce5717e4e7a57f5bb8c54154e3a415b4/README.md#read-only-host-checks
[vox-populi-linux-guide]: https://github.com/ryanmusante/vox-populi-linux-guide
[vox-pdf]: https://github.com/ryanmusante/vox-populi-linux-guide/blob/860dbb6c4640094beb96a0c09a3ad3802720590c/vox-populi-linux.pdf
[vox-check]: https://github.com/ryanmusante/vox-populi-linux-guide/blob/860dbb6c4640094beb96a0c09a3ad3802720590c/README.md#check-an-installation
[zero-hour-reforged-linux-guide]: https://github.com/ryanmusante/zero-hour-reforged-linux-guide
[zh-pdf]: https://github.com/ryanmusante/zero-hour-reforged-linux-guide/blob/53afa5c4caeb7242db51e67f773543f0a70e6a1e/Zero_Hour_Reforged_Guide.pdf
[zh-script]: https://github.com/ryanmusante/zero-hour-reforged-linux-guide/blob/53afa5c4caeb7242db51e67f773543f0a70e6a1e/profile-backup.fish
[ry-crostini]: https://github.com/ryanmusante/ry-crostini
[cro-script]: https://github.com/ryanmusante/ry-crostini/blob/8d1c632441f5265a05e7b3b21d98101cd3951be4/ry-crostini.sh
[cro-migrate]: https://github.com/ryanmusante/ry-crostini/blob/8d1c632441f5265a05e7b3b21d98101cd3951be4/README.md#existing-installations
[cro-verify]: https://github.com/ryanmusante/ry-crostini/blob/8d1c632441f5265a05e7b3b21d98101cd3951be4/README.md#verification
[kenwood-ddx57-firmware-update-guide]: https://github.com/ryanmusante/kenwood-ddx57-firmware-update-guide
[ddx-pdf]: https://github.com/ryanmusante/kenwood-ddx57-firmware-update-guide/blob/0cdff5efbb00c073e7749535b32f7df7b11e2c1e/ddx57-firmware-update-guide.pdf
[ddx-pairs]: https://github.com/ryanmusante/kenwood-ddx57-firmware-update-guide/blob/0cdff5efbb00c073e7749535b32f7df7b11e2c1e/README.md#match-the-installed-pair
[reading-collecting-horror-rome-comics]: https://github.com/ryanmusante/reading-collecting-horror-rome-comics
[rome-pdf]: https://github.com/ryanmusante/reading-collecting-horror-rome-comics/blob/7d8056d9122dfe992be681246ba950dd2b92b616/Reading_and_Collecting_Horror_and_Rome_Rev18.pdf
[rome-verify]: https://github.com/ryanmusante/reading-collecting-horror-rome-comics/blob/7d8056d9122dfe992be681246ba950dd2b92b616/README.md#verification
[print-plan-and-collectors-guide]: https://github.com/ryanmusante/print-plan-and-collectors-guide
[print-pdf]: https://github.com/ryanmusante/print-plan-and-collectors-guide/blob/44745297dbb185f6bedc4222e86c47f544a0b2ec/Print_Plan_and_Collectors_Guide.pdf
[print-price]: https://github.com/ryanmusante/print-plan-and-collectors-guide/blob/44745297dbb185f6bedc4222e86c47f544a0b2ec/README.md#check-the-seven-print-charges
[print-proof]: https://github.com/ryanmusante/print-plan-and-collectors-guide/blob/44745297dbb185f6bedc4222e86c47f544a0b2ec/README.md#prepress-guardrails-before-approving-a-proof
[site]: https://ryanmusante.github.io/
[site-source]: https://github.com/ryanmusante/ryanmusante.github.io
[site-css]: https://github.com/ryanmusante/ryanmusante.github.io/blob/main/project.css
[site-art]: https://github.com/ryanmusante/ryanmusante.github.io/blob/main/social-card.png
[site-license]: https://github.com/ryanmusante/ryanmusante.github.io/blob/main/LICENSE
[profile]: https://github.com/ryanmusante/ryanmusante
[checks]: https://ryanmusante.github.io/#version-and-file-checks
[upstream]: https://github.com/CachyOS/CachyOS-Live-ISO/tree/8881bd4bea1f00efdfc27152e2ad44307de808df
[bios-machine]: https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/d642e574ad9566a2d6db4fa83c08df953d00d92c/README.md#match-the-machine-first
[wifi-trial]: https://github.com/ryanmusante/rt-be92u-wifi-expansion-report/blob/94e3bc50a7e3277210ec2558f855e7f279eb2f09/README.md#run-a-reversible-trial
[joy-game]: https://github.com/ryanmusante/joystick-ignore-check/blob/513b781671f6a42b1b82a4edb9d0b75c14d43774/README.md#check-a-game
[joy-trace]: https://github.com/ryanmusante/joystick-ignore-check/blob/513b781671f6a42b1b82a4edb9d0b75c14d43774/README.md#runtime-trace
[core-saves]: https://github.com/ryanmusante/retroarch-configs/blob/da2c7f7f6a1d05c4d6b61d21c9770586457046ad/README.md#troubleshooting
[kenwood]: https://www.kenwood.com/cs/ce/mm/firmware/2020/2020e3/eng.html
