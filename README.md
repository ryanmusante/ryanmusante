<p align="center">
  <img src="hero-blueprint.svg" alt="Ryan Musante · Systems engineering. A processor connects six project areas, from CachyOS on the GTR9 Pro to reading and collecting. Project index at ryanmusante.github.io." width="100%">
</p>

<p align="center">
  <strong><a href="https://ryanmusante.github.io/">Printable&nbsp;index</a></strong> · <a href="https://ryanmusante.github.io/CHANGELOG.html">Changelog</a> · <a href="https://ryanmusante.github.io/#version-and-file-checks">File&nbsp;checks</a> · <a href="https://github.com/ryanmusante?tab=repositories">26&nbsp;repositories</a> · <a href="https://orcid.org/0009-0005-6764-258X">ORCID</a>
</p>

# <a name="ryan-musante--systems-engineering"></a>CachyOS tools and field guides

I maintain a CachyOS profile for the Beelink GTR9 Pro and write field guides on home networks, keyboards, games and comics.

Project titles open live repositories. File links in sections 01–06 pin exact commits. Check published SHA-256 digests if available. Use a PDF reader for bookmarks and attachments.

## <a name="01--workstation--02--reference-builds-73120-baseline"></a><a name="01--workstation--02--reference-builds-73120-lockstep-suite"></a><a name="core-workstation--audit-suite"></a><a name="01--workstation--02--builds-and-reference-guides-73120-lockstep-suite"></a>01 · [CachyOS on the GTR9 Pro](https://ryanmusante.github.io/#cachyos-on-the-gtr9-pro)

On the GTR9 Pro v2.2 with a Ryzen AI Max+ 395, use **7.312.0** for the installer, verifier and ISO kit. Both scripts need Fish 3.6 or later with `regex-easyesc` enabled. Verify **[both hashes][iso-sources]**. Run `sudo -v` and launch each script as your regular user.

### [ry-install][ry-install]

`7.312.0` · Use the linked script. GitHub’s automatic **Source code** ZIP contained `7.154.1` at review. Check requirements and disk space first. The unattended upgrade manages 18 files, removes packages, changes firewall rules, disables IPv6 at boot and configures `US` as the Wi-Fi country.

**Test a full backup** including `/boot/loader/entries/`. The installer sets `REMOVE_EXISTING=yes`. Installation and kernel updates can delete every `*.conf` entry there.

**Do not reboot** after a boot-critical failure or an interrupted package or boot step. Finish recovery first. A boot-critical failure requires a successful rerun of the same operation. Check the new entries and restore custom and dual-boot entries.\
[Requirements][install-prereqs] · [Boot entry changes][install-boot] · [Package removals][install-packages] · [Installer script][installer] · [Recovery guide (PDF)][install-pdf]

### [ry-verify][ry-verify]

`7.312.0` · After reboot, run `sudo -v` and use `--verify` for a full audit. Review warnings and skipped checks. The silent `--check` tests a subset. Read `$status` immediately in Fish. `0` means the subset passed, `10` confirms drift and `3` is inconclusive.\
[Compare checks][verify-checks] · [Verifier][verifier] · [Audit guide (PDF)][verify-pdf]

### [Boot log analysis][gtr9-postboot-log-analysis]

`7.42.0` · Collect the bug report privately and decline upload. Pair it with the verifier’s JSONL log from the same boot. Use `--no-attach` to omit raw logs. Review the PDF and JSON for private data before sharing.\
[Bug report and full `ry-verify` JSONL log from one boot][log-usage] · [Report builder][log-script] · [Report guide (PDF)][log-pdf]

### [Dashboard][ry-dashboard]

`1.9.0` · Monitor CPU scaling, GPU settings, Wi-Fi, storage, systemd services and temperatures in six terminal panels. On Strix Halo, `gpu_power` records power for the whole processor package.\
[Dashboard script][monitor] · [Profile baseline][monitor-profile]

## 02 · [Builds and reference guides](https://ryanmusante.github.io/#builds-and-reference-guides)

### [GTR9 Pro UEFI][gtr9-pro-bios-reference]

`1.14.0` · Look up 918 settings from `GTRPRPI1001C`. Match the board and BIOS before comparing saved values with defaults. Ethernet alone cannot identify compatible firmware. Check the upgrade path with Beelink.\
[UEFI guide (PDF)][bios-pdf] · [Linux checks][bios-checks] · [Verify UEFI guide][bios-digest]

### [CachyOS tuning][cachyos-tuning-audit]

`7.312.0+rev.12.3` · The 208-page book covers frame times and boot settings and cites UEFI guide 1.13.0. For boot repair use the **[installer guide][install-pdf]** on pages 5 and 17. The example on page 181 of the book can remove an active package lock.\
[Book (PDF)][book-pdf] · [Cover (PDF)][book-cover] · [Contents][book-contents] · [Print setup][book-print] · [Verify book and cover][book-verify] · [Book changelog][book-release]

### [GTR9 live ISO][cachyos-gtr9-iso]

`7.312.0` · Build in isolation because the kit can patch `/usr/bin/mkarchiso`. Verify the image digest. Test in a disposable UEFI VM with network access. Calamares downloads packages and applies the GTR9 profile automatically.\
[Setup script][iso-setup] · [Source revisions][iso-sources] · [Build guide][iso-build]

### [ISO builder fork][CachyOS-Live-ISO]

The GTR9 kit fetches this revision from upstream. The fork mirrors that commit. Its changelog lists `26.11`. Use the build date to identify the ISO version.\
[Pinned builder tree][builder-tree] · [Build script][builder-script] · [Builder license][builder-license]

### [CachyOS KVM][cachyos-kvm-configuration]

`7.3.0` · For offline script review, use verified standard CachyOS media. Back up the isolated guest while it is off. Keep all four files and `SHA256SUMS`. Test a separate restore.\
[KVM guide (PDF)][kvm-pdf] · [Fish companion][kvm-fish] · [Preview steps][kvm-preview]

## <a name="03--networking--04--keyboards-and-linux-input"></a><a name="networking-peripherals-devices--print-guides"></a><a name="03--networking--04--keyboards-and-input"></a>03 · [Networking](https://ryanmusante.github.io/#networking)

### [RT-BE92U audit][rt-be92u-ssh-audit]

`1.9.1` · Start in Asuswrt. Skip the optional SSH checks unless C-01 and C-02 pass and LAN-only key access already works. The 20 grades and four observations cannot rule out compromise.\
[Runbook (PDF)][router-pdf] · [SSH snapshot][router-ssh] · [Listener check][router-listeners] · [Verify runbook][router-digest]

### [RT-BE92U Wi-Fi][rt-be92u-wifi-expansion-report]

`1.13.0` · Compare wired and wireless links before installing a second node.\
[Wi-Fi report (PDF)][wifi-pdf] · [18-model comparison][wifi-list] · [CachyOS tests][wifi-tests]

## 04 · [Keyboards and input](https://ryanmusante.github.io/#keyboards-and-input)

### [Mechanical keyboards][mechanical-keyboards-and-accessories]

Rev. 57 · Compare 32 keyboards, 180 accessories and three KBDfans builds. Find setup and pairing steps for the Dry Studio Mecha 65.\
[Field guide (PDF)][keys-pdf] · [Verify field guide][keys-digest]

### [PBTfans Blush][pbtfans-blush-buying-guide]

Rev. 5 · Match the Blush Base Kit to the Baby Pink Evo75. US estimates use December 2026 prices and DHL’s January 2027 fees. Recheck shipping and duties.\
[Buying guide (PDF)][blush-pdf] · [Verify buying guide][blush-digest]

### [keychron-udev][keychron-udev]

`1.8.0` · Use `--check` to compare the installed rule. Connect by USB data cable and select Cable mode if available. Run `--verify` as your desktop user. Check browser permissions separately.\
[Fish script][keychron-script] · [Supported devices][keychron-devices]

### [Joystick checks][joystick-ignore-check]

`1.13.0` · Compare Linux input and Steam settings or read a Proton trace with `--proton-log`. The inspector leaves your settings unchanged.\
[Python script][joystick-script] · [Proton checks][joystick-proton]

## <a name="05--games-and-other-devices--06--reading-and-collecting"></a><a name="05--games-and-devices--06--reading-and-collecting"></a><a name="05--games-and-other-devices-apple-tv-4k-cachyos-gaming-crostini--firmware"></a>05 · [Games and other devices](https://ryanmusante.github.io/#games-and-other-devices)

### [RetroArch on Apple TV 4K][retroarch-appletv4k]

Edition 6 · On a third-generation Apple TV 4K, compare two private off-device backups. Check the upload against profile v5.8. If unconfirmed, keep RetroArch open and follow the **[recovery steps][tv-recovery]**. Do not rerun the installer.\
[Setup guide (PDF)][tv-pdf] · [Global profile][tv-config] · [Backup steps][tv-backup]

### [RetroArch cores][retroarch-configs]

`v5.8` · Back up before testing one of seven profiles. Check Sega CD and Nintendo 64 save settings. Keep `FinalBurn Neo.opt` as a reference only.\
[Core guide (PDF)][cores-pdf] · [Install one profile][cores-test]

### [Steam Link][pc-to-tv-game-streaming-1440p]

Rev. 23 · Try 1440p60 streaming from CachyOS to Apple TV 4K. Check the decoder and HDMI signal separately. The example on page 20 uses hypothetical measurements.\
[Streaming guide (PDF)][steam-pdf] · [Host checks][steam-host]

### [Vox Populi][vox-populi-linux-guide]

22 Dec 2026 · Run Civilization V with Vox Populi 5.5.1 under Proton. Check DLC and save compatibility. Use the checker only for standard installations. Load modpack saves from the main menu.\
[Linux guide (PDF)][vox-pdf] · [Installation check][vox-check]

### [Zero Hour Reforged][zero-hour-reforged-linux-guide]

Rev. 59 · Use licensed *Generals* and *Zero Hour* data. Verify the Linux download and close the game. Keep the entire profile backup, including `SHA256SUMS`. Match versions for multiplayer.\
[Game guide (PDF)][zh-pdf] · [Backup script][zh-script]

### [ry-crostini][ry-crostini]

`9.0.1` · Back up the ChromeOS Linux container externally. The IdeaPad Duet 5 setup targets ARM64 Debian 12 and 13.\
[Crostini script][cro-script] · [Existing installs][cro-migrate] · [Verification][cro-verify]

### [Kenwood DDX57][kenwood-ddx57-firmware-update-guide]

`1.3.0` · Check the DDX5707S or DDX57S sales region and APP and MCU versions before using Kenwood firmware. After any attempt, go straight to page 8.\
[Firmware guide (PDF)][ddx-pdf] · [Version pairs][ddx-pairs]

## <a name="06--reading-and-collecting--portfolio-architecture-26-repository-catalog"></a>06 · [Reading and collecting](https://ryanmusante.github.io/#reading-and-collecting)

### [Horror and Rome in comics][reading-collecting-horror-rome-comics]

Rev. 18 · Compare editions and reading paths across 323 entries under 296 title headings. The title index begins on page 116.\
[Reading guide (PDF)][rome-pdf] · [Verify reading guide][rome-verify]

### [Print plan][print-plan-and-collectors-guide]

Rev. 9 · Price a single color copy, check the proof and look up 67 crowdfunding records for horror comics. The example quotes are hypothetical.\
[Collector’s guide (PDF)][print-pdf] · [Print charges][print-price] · [Prepress checks][print-proof]

## <a name="architecture-index-profile--upstream-build-repositories-26-repository-catalog"></a><a name="architecture-index--profile-repositories-25-repository-catalog"></a>About this directory

This directory accompanies the **2.0.4 draft** of the printable index. The 26 repositories comprise 23 projects, one ISO builder fork and two directories.

**[Project index][site]** · [Site source][site-source] · [Styles][site-css] · [Social card][site-art] · [Site license (MIT)][site-license]\
**[GitHub profile][profile]** · [Blueprint illustration](./hero-blueprint.svg) · [Profile license (MIT)](./LICENSE)

[ry-install]: https://github.com/ryanmusante/ry-install
[install-boot]: https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/README.md#bootloader-keys
[install-packages]: https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/README.md#packages
[install-prereqs]: https://github.com/ryanmusante/ry-install/blob/82d7513c05cd9b9bd527f99461a3b078e2c1503b/README.md#requirements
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
[bios-pdf]: https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/d8aed5cf553e49c7b742979f107043b0f0a1e875/GTR9Pro_BIOS_Settings.pdf
[bios-checks]: https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/d8aed5cf553e49c7b742979f107043b0f0a1e875/README.md#interpret-the-linux-checks
[bios-digest]: https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/d8aed5cf553e49c7b742979f107043b0f0a1e875/README.md#verify-the-pdf
[cachyos-tuning-audit]: https://github.com/ryanmusante/cachyos-tuning-audit
[book-pdf]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/296cb06223ab11461ebada6a6eaaf7a7f9942da1/CachyOS-Tuning-Audit_Interior.pdf
[book-cover]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/296cb06223ab11461ebada6a6eaaf7a7f9942da1/CachyOS-Tuning-Audit_Hardcover.pdf
[book-contents]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/296cb06223ab11461ebada6a6eaaf7a7f9942da1/README.md#contents
[book-print]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/296cb06223ab11461ebada6a6eaaf7a7f9942da1/README.md#print-setup
[book-verify]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/296cb06223ab11461ebada6a6eaaf7a7f9942da1/README.md#verify-the-pdfs
[book-release]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/296cb06223ab11461ebada6a6eaaf7a7f9942da1/CHANGELOG.md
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
[keys-pdf]: https://github.com/ryanmusante/mechanical-keyboards-and-accessories/blob/3653dc8bbc02613216d372ddec97f44dbd7d5dd4/Mechanical_Keyboards_and_Field_Guide.pdf
[keys-digest]: https://github.com/ryanmusante/mechanical-keyboards-and-accessories/blob/3653dc8bbc02613216d372ddec97f44dbd7d5dd4/README.md#verify-the-download
[pbtfans-blush-buying-guide]: https://github.com/ryanmusante/pbtfans-blush-buying-guide
[blush-pdf]: https://github.com/ryanmusante/pbtfans-blush-buying-guide/blob/0c01394882d274a4855b70fd2567f83b91b4b6af/PBTfans_Blush_Buying_Guide.pdf
[blush-digest]: https://github.com/ryanmusante/pbtfans-blush-buying-guide/blob/0c01394882d274a4855b70fd2567f83b91b4b6af/README.md#verify-the-download
[keychron-udev]: https://github.com/ryanmusante/keychron-udev
[keychron-script]: https://github.com/ryanmusante/keychron-udev/blob/914237086b28cd3379ac16b6f0fcfeec0bc304f9/keychron-udev.fish
[keychron-devices]: https://github.com/ryanmusante/keychron-udev/blob/914237086b28cd3379ac16b6f0fcfeec0bc304f9/README.md#devices-covered
[joystick-ignore-check]: https://github.com/ryanmusante/joystick-ignore-check
[joystick-script]: https://github.com/ryanmusante/joystick-ignore-check/blob/47702852b1bcd48c1777eabd65fd3338a0cd7ce0/joystick-ignore-check.py
[joystick-proton]: https://github.com/ryanmusante/joystick-ignore-check/blob/47702852b1bcd48c1777eabd65fd3338a0cd7ce0/README.md#proton-and-cachyos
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
