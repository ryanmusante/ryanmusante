<p align="center">
  <img src="hero-blueprint.svg" alt="Ryan Musante · Systems Engineering. CachyOS / GTR9 Pro. A processor with copper and cyan circuit traces. Project index at ryanmusante.github.io." width="100%">
</p>

<p align="center">
  <strong><a href="https://ryanmusante.github.io/">Printable&nbsp;index</a></strong> · <a href="https://ryanmusante.github.io/CHANGELOG.html">Changelog</a> · <a href="https://ryanmusante.github.io/#version-and-file-checks">File&nbsp;checks</a> · <a href="https://github.com/ryanmusante?tab=repositories">Repositories</a> · <a href="https://orcid.org/0009-0005-6764-258X">ORCID</a>
</p>

# <a id="ryan-musante--systems-engineering"></a>CachyOS tools and field guides

Explore **24 projects** by Ryan Musante, from CachyOS tools for the Beelink GTR9 Pro to field guides on networking, keyboards, gaming, Bluetooth audio and comics.

[Workstation](#workstation) · [Builds](#builds) · [Networking](#networking) · [Keyboards](#input) · [Games&nbsp;and&nbsp;devices](#games) · [Reading](#reading)

Project titles open the live repositories. Script and PDF links point to specific commits. **[Verify downloads][checks]** before use.

## <a id="01--workstation--02--reference-builds-73120-baseline"></a><a id="01--workstation--02--reference-builds-73120-lockstep-suite"></a><a id="core-workstation--audit-suite"></a><a id="01--workstation--02--builds-and-reference-guides-73120-lockstep-suite"></a><a id="workstation"></a>01 · [CachyOS on the GTR9 Pro](https://ryanmusante.github.io/#cachyos-on-the-gtr9-pro)

Use **[ry-verify][verifier]** to check the installed profile and **[ry-install][installer]** to deploy it. Both target the GTR9 Pro v2.2 with a Ryzen AI Max+ 395.

**Standalone install** · Use both scripts at **7.313.0**. [Verify the downloads][checks]. Use Fish 3.6 or later with `regex-easyesc` enabled. Run `sudo -v`, then launch each script as your regular user.

**Existing installs** · Match the verifier to the installed profile. The ISO kit and offline KVM review use the [7.312.0 pair][iso-sources].

### [ry-install][ry-install]

`7.313.0` · The [unattended installer][installer] upgrades the system and manages 18 files. It targets nine packages for removal but keeps any that other packages require. It blocks new inbound SSH, disables sleep, hibernation and IPv6 and requests the `US` Wi-Fi region. [Plan remote access][install-ssh] first.

**Test a full backup.** Disable idle suspend and close other package managers. Save `/boot/loader/entries/` separately. With `REMOVE_EXISTING=yes`, installation and kernel upgrades can delete every `*.conf` entry there.

**Do not reboot** after exit `4`, a boot-critical failure or an interrupted package or boot step. See pages 5–6 and 17 of the recovery guide. Repair interrupted hooks and package scriptlets before retrying. Confirm the failed step succeeded. Check regenerated entries, restore custom and dual-boot entries and use the checklist on page 20.\
[Requirements][install-prereqs] · [Boot entry changes][install-boot] · [Package removals][install-packages] · [Recovery guide (PDF)][install-pdf]

### [ry-verify][ry-verify]

`7.313.0` · After a successful install and reboot, run `--verify` for the full audit. Review warnings and skipped checks. [Updated comments][verify-changes] can cause a `MangoHud.conf` mismatch. Compare the files first.

The silent `--check` covers a subset. Read `$status` immediately in Fish. `0` means the subset passed, `10` confirms drift and `3` is inconclusive.\
[Compare checks][verify-checks] · [Verifier][verifier] · [Verification and drift guide (PDF)][verify-pdf]

### [Boot log analysis][gtr9-postboot-log-analysis]

`7.43.0` · Save the bug report privately and decline upload. Within five minutes, start ry-verify with `--verify` on the [same boot][report-pairing]. Give the report builder the bug report and full JSONL log. Use `--no-attach` to omit raw logs and `--compare` with an earlier JSON summary to compare runs. Review the PDF and optional JSON for private data.\
[Log inputs][log-usage] · [Report builder][log-script] · [Post-boot guide (PDF)][log-pdf]

### [Dashboard][ry-dashboard]

`1.9.0` · Monitor clocks, temperatures, storage, Wi-Fi and services against the 7.312.0 baseline. On Strix Halo, `gpu_power` reports whole-package power.\
[Dashboard script][monitor] · [Profile baseline][monitor-profile]

## <a id="builds"></a>02 · [Builds and reference guides](https://ryanmusante.github.io/#builds-and-reference-guides)

### [GTR9 Pro UEFI][gtr9-pro-bios-reference]

`1.14.6` · Disconnect update media before identifying the board and BIOS. The guide lists 918 settings in `GTRPRPI1001C` and marks 900 standard defaults. Compare them with saved settings and Linux readings. The 85 W limits are specific to the tuning profile. Confirm firmware compatibility with Beelink.\
[UEFI guide (PDF)][bios-pdf] · [Board identification][bios-machine] · [Linux checks][bios-checks] · [Verify UEFI guide][bios-digest]

### [CachyOS tuning][cachyos-tuning-audit]

`7.313.0+rev.21` · The 208-page book covers the 7.313.0 scripts, analyzer 7.43.0 and UEFI guide 1.14.6. Start with 14 worked cases on page 7. For boot problems, see the decision table on page 189 and the checklist on page 208. The [field addendum][book-field] proposes 52 acceptance tests.\
[Book (PDF)][book-pdf] · [Cover (PDF)][book-cover] · [Contents][book-contents] · [Print setup][book-print] · [Verify PDFs][book-verify] · [Revision notes][book-release]

### [GTR9 live ISO][cachyos-gtr9-iso]

`7.312.0` · Stage the [pinned scripts][iso-sources] in separate checkouts on a rebooted GTR9 Pro running the 7.312.0 profile. As the desktop user, run `sudo -v` before `setup.fish`. Setup stages 17 static files. Installation generates the 18th for the target root UUID. Build in isolation because the builder can modify `/usr/bin/mkarchiso`. Verify the image and test in a disposable networked UEFI VM. Calamares applies the profile automatically.\
[Setup script][iso-setup] · [Source revisions][iso-sources] · [Build guide][iso-build]

### [ISO builder fork][CachyOS-Live-ISO]

The GTR9 kit fetches upstream commit `8881bd4b`. This fork mirrors that revision.\
[Upstream source][upstream] · [Fork][builder-tree] · [Build script][builder-script] · [Builder license][builder-license]

### [CachyOS KVM][cachyos-kvm-configuration]

`7.3.0` · For offline review, stage both 7.312.0 scripts and the Fish companion before disconnecting the guest. Back up the powered-off VM and test a separate restore.\
[KVM guide (PDF)][kvm-pdf] · [Fish companion][kvm-fish] · [Preview steps][kvm-preview]

## <a id="03--networking--04--keyboards-and-linux-input"></a><a id="networking-peripherals-devices--print-guides"></a><a id="03--networking--04--keyboards-and-input"></a><a id="networking"></a>03 · [Networking](https://ryanmusante.github.io/#networking)

### [RT-BE92U audit][rt-be92u-ssh-audit]

`1.9.1` · Start in Asuswrt. Skip SSH unless C-01 and C-02 pass and LAN-only key access already works. A local audit cannot rule out compromise.\
[Runbook (PDF)][router-pdf] · [SSH snapshot][router-ssh] · [Listener check][router-listeners] · [Verify runbook][router-digest]

### [RT-BE92U Wi-Fi][rt-be92u-wifi-expansion-report]

`1.13.0` · Test Ethernet for a single workstation. For wider coverage, compare wired AiMesh, coax and wireless backhaul against a measured baseline.\
[Wi-Fi report (PDF)][wifi-pdf] · [18-model comparison][wifi-list] · [CachyOS tests][wifi-tests] · [Trial plan][wifi-trial]

## <a id="input"></a>04 · [Keyboards and input](https://ryanmusante.github.io/#keyboards-and-input)

### [Mechanical keyboards][mechanical-keyboards-and-accessories]

Rev. 59 · Compare 32 keyboards, 143 accessories and three builds in the 115-page guide. It targets PDF/X-4 and PDF/UA-1 with `Coated FOGRA39` and 0.125 in bleed. See the Mecha 65 desk card on page 95. The decorative straps on pages 103–104 are untested. Lift the keyboard by its case.\
[Field guide (PDF)][keys-pdf] · [Verify field guide][keys-digest]

### [PBTfans Blush][pbtfans-blush-buying-guide]

Rev. 5 · Check the delivered price of an assembled Evo75 and a Blush Base Kit in one order. Use the keycap map on page 2.\
[Buying guide (PDF)][blush-pdf] · [Verify buying guide][blush-digest]

### [keychron-udev][keychron-udev]

`1.8.0` · Connect by USB data cable. Select Cable mode if available. Run `--self-test` and `--check` separately. If the rule matches, run `--verify` as your desktop user and open Launcher in a native Chromium-based browser.\
[Fish script][keychron-script] · [Supported devices][keychron-devices]

### [Joystick checks][joystick-ignore-check]

`1.13.6` · If typing triggers controller prompts, exit Steam and check the game’s stored settings. Match device IDs and save each trace before the next run. Run `--proton-log` separately on each file and compare the last sessions.\
[Python script][joystick-script] · [Game settings][joy-game] · [Proton checks][joystick-proton] · [Runtime trace][joy-trace]

## <a id="05--games-and-other-devices--06--reading-and-collecting"></a><a id="05--games-and-devices--06--reading-and-collecting"></a><a id="05--games-and-other-devices-apple-tv-4k-cachyos-gaming-crostini--firmware"></a><a id="games"></a>05 · [Games and other devices](https://ryanmusante.github.io/#games-and-other-devices)

### [RetroArch on Apple TV 4K][retroarch-appletv4k]

Edition 6 · For RetroArch 1.22.2 on a third-generation Apple TV 4K, compare two off-device backups. With no game open, turn off **Save Configuration on Quit**. Use WebDAV on a trusted LAN to replace `/config/retroarch.cfg` with v5.8. If the upload is unconfirmed, keep RetroArch open and follow the **[recovery steps][tv-recovery]**. Do not rerun the installer. After verifying the file, force-quit without saving. Reopen, wait for assets, check directories and save settings, then select **Save Current Configuration**.\
[Setup guide (PDF)][tv-pdf] · [Global profile][tv-config] · [Backup steps][tv-backup]

### [RetroArch cores][retroarch-configs]

`v5.8` · Back up saves. Test one profile at a time. Check Sega CD and Nintendo 64 memory settings first. Keep `FinalBurn Neo.opt` for reference only.\
[Core guide (PDF)][cores-pdf] · [Install one profile][cores-test] · [Missing saves][core-saves]

### [Steam Link][pc-to-tv-game-streaming-1440p]

Rev. 23 · Test 1440p at 60 fps from CachyOS to Apple TV 4K. Set a 40 Mbit/s cap. Run the same three-minute scene twice and record the received resolution and client frame rate.\
[Streaming guide (PDF)][steam-pdf] · [Host checks][steam-host]

### [Vox Populi][vox-populi-linux-guide]

22 Dec 2026 · Use the Windows build of Civilization V under Proton for Vox Populi 5.5.1. Check DLC and save compatibility. Skip the installation checker for modpacks.\
[Linux guide (PDF)][vox-pdf] · [Installation check][vox-check]

### [Zero Hour Reforged][zero-hour-reforged-linux-guide]

Rev. 59 · Use licensed *Generals* and *Zero Hour* data. For v6.0.1, see page 20 for standalone downloads or pages 3 and 16 for source builds. Close the game and back up the entire profile. Keep `profile.tar.gz` and `SHA256SUMS` together outside the build tree. Use matching versions for multiplayer.\
[Game guide (PDF)][zh-pdf] · [Backup script][zh-script]

### [Marshall Middleton II][reconnect-middleton-ii]

`2.3.0` · Reconnect a paired speaker on CachyOS. Run `--list` and confirm the address. The script defaults to LE Audio with LC3. Choose `a2dp` for a Classic pairing. The [stock ry-install profile][install-audio] uses A2DP. The `--status` check can pass while the connection is idle. Select the speaker and confirm playback at low volume.\
[Playback guide (PDF)][middleton-guide] · [Fish script][middleton-script] · [Quick start][middleton-setup] · [Optional user service][middleton-service]

### [ry-crostini][ry-crostini]

`9.0.1` · Back up the ChromeOS Linux container before setup. This installer targets ARM64 Debian 12 and 13 on devices such as the Lenovo IdeaPad Duet 5.\
[Crostini script][cro-script] · [Existing installs][cro-migrate] · [Verification][cro-verify]

### [Kenwood DDX57][kenwood-ddx57-firmware-update-guide]

`1.3.0` · DDX5707S and DDX57S only. After any update attempt, go to page 8. Before downloading, match the region, APP and MCU. Ask Kenwood about uncertain matches. Wait if the portal is offline.\
[Firmware guide (PDF)][ddx-pdf] · [Version pairs][ddx-pairs] · [Kenwood portal][kenwood]

## <a id="06--reading-and-collecting--portfolio-architecture-26-repository-catalog"></a><a id="reading"></a>06 · [Reading and collecting](https://ryanmusante.github.io/#reading-and-collecting)

### [Horror and Rome in Comics][reading-collecting-horror-rome-comics]

Rev. 18.2 · Browse 288 entries across 135 pages. Start with horror on page 5 or ancient Rome on page 87. Compare six publisher covers on pages 81–83. The title and creator indexes begin on pages 128 and 132.\
[Reading guide (PDF)][rome-pdf] · [Verify reading guide][rome-verify]

### [Print plan][print-plan-and-collectors-guide]

Rev. 9 · Price one color copy, review a proof or identify one of 67 crowdfunded horror comics.\
[Collector’s guide (PDF)][print-pdf] · [Print charges][print-price] · [Prepress checks][print-proof]

## <a id="architecture-index-profile--upstream-build-repositories-26-repository-catalog"></a><a id="architecture-index--profile-repositories-25-repository-catalog"></a>About this directory

Index 2.1.0 covers **27 public repositories**. These include 24 projects, the ISO builder fork, this profile and the index itself. [Check the scripts and 20 PDFs (864 pages)][checks].

**[Project index][site]** · [Site source][site-source] · [Styles][site-css] · [Social card][site-art] · [Site license (MIT)][site-license]\
**[Profile source][profile]** · [Profile artwork](./hero-blueprint.svg) · [Profile license (MIT)](./LICENSE)

[bios-checks]: https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/d642e574ad9566a2d6db4fa83c08df953d00d92c/README.md#interpret-the-linux-checks
[bios-digest]: https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/d642e574ad9566a2d6db4fa83c08df953d00d92c/README.md#verify-the-pdf
[bios-machine]: https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/d642e574ad9566a2d6db4fa83c08df953d00d92c/README.md#match-the-machine-first
[bios-pdf]: https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/d642e574ad9566a2d6db4fa83c08df953d00d92c/GTR9Pro_BIOS_Settings.pdf
[blush-digest]: https://github.com/ryanmusante/pbtfans-blush-buying-guide/blob/0c01394882d274a4855b70fd2567f83b91b4b6af/README.md#verify-the-download
[blush-pdf]: https://github.com/ryanmusante/pbtfans-blush-buying-guide/blob/0c01394882d274a4855b70fd2567f83b91b4b6af/PBTfans_Blush_Buying_Guide.pdf
[book-contents]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/d9f7c8fa3789eb5a0f5928688f974a5bdb6c7953/README.md#contents
[book-cover]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/d9f7c8fa3789eb5a0f5928688f974a5bdb6c7953/CachyOS-Tuning-Audit_Hardcover.pdf
[book-field]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/d9f7c8fa3789eb5a0f5928688f974a5bdb6c7953/README.md#field-addendum
[book-pdf]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/d9f7c8fa3789eb5a0f5928688f974a5bdb6c7953/CachyOS-Tuning-Audit_Interior.pdf
[book-print]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/d9f7c8fa3789eb5a0f5928688f974a5bdb6c7953/README.md#print-setup
[book-release]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/d9f7c8fa3789eb5a0f5928688f974a5bdb6c7953/CHANGELOG.md#73130rev21---2026-12-31
[book-verify]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/d9f7c8fa3789eb5a0f5928688f974a5bdb6c7953/README.md#verify-the-pdfs
[builder-license]: https://github.com/ryanmusante/CachyOS-Live-ISO/blob/8881bd4bea1f00efdfc27152e2ad44307de808df/LICENSE
[builder-script]: https://github.com/ryanmusante/CachyOS-Live-ISO/blob/8881bd4bea1f00efdfc27152e2ad44307de808df/buildiso.sh
[builder-tree]: https://github.com/ryanmusante/CachyOS-Live-ISO/tree/8881bd4bea1f00efdfc27152e2ad44307de808df
[cachyos-gtr9-iso]: https://github.com/ryanmusante/cachyos-gtr9-iso
[cachyos-kvm-configuration]: https://github.com/ryanmusante/cachyos-kvm-configuration
[CachyOS-Live-ISO]: https://github.com/ryanmusante/CachyOS-Live-ISO
[cachyos-tuning-audit]: https://github.com/ryanmusante/cachyos-tuning-audit
[checks]: https://ryanmusante.github.io/#version-and-file-checks
[core-saves]: https://github.com/ryanmusante/retroarch-configs/blob/da2c7f7f6a1d05c4d6b61d21c9770586457046ad/README.md#troubleshooting
[cores-pdf]: https://github.com/ryanmusante/retroarch-configs/blob/da2c7f7f6a1d05c4d6b61d21c9770586457046ad/retroarch-configs-v5.8.pdf
[cores-test]: https://github.com/ryanmusante/retroarch-configs/blob/da2c7f7f6a1d05c4d6b61d21c9770586457046ad/README.md#install-one-profile
[cro-migrate]: https://github.com/ryanmusante/ry-crostini/blob/8d1c632441f5265a05e7b3b21d98101cd3951be4/README.md#existing-installations
[cro-script]: https://github.com/ryanmusante/ry-crostini/blob/8d1c632441f5265a05e7b3b21d98101cd3951be4/ry-crostini.sh
[cro-verify]: https://github.com/ryanmusante/ry-crostini/blob/8d1c632441f5265a05e7b3b21d98101cd3951be4/README.md#verification
[ddx-pairs]: https://github.com/ryanmusante/kenwood-ddx57-firmware-update-guide/blob/0cdff5efbb00c073e7749535b32f7df7b11e2c1e/README.md#match-the-installed-pair
[ddx-pdf]: https://github.com/ryanmusante/kenwood-ddx57-firmware-update-guide/blob/0cdff5efbb00c073e7749535b32f7df7b11e2c1e/ddx57-firmware-update-guide.pdf
[gtr9-postboot-log-analysis]: https://github.com/ryanmusante/gtr9-postboot-log-analysis
[gtr9-pro-bios-reference]: https://github.com/ryanmusante/gtr9-pro-bios-reference
[install-audio]: https://github.com/ryanmusante/ry-install/blob/acadbc40ec3d939348342c45335f5e2348079c91/README.md#bluetooth-audio
[install-boot]: https://github.com/ryanmusante/ry-install/blob/acadbc40ec3d939348342c45335f5e2348079c91/README.md#boot-loader-keys
[install-packages]: https://github.com/ryanmusante/ry-install/blob/acadbc40ec3d939348342c45335f5e2348079c91/README.md#packages
[install-pdf]: https://github.com/ryanmusante/ry-install/blob/acadbc40ec3d939348342c45335f5e2348079c91/README.pdf
[install-prereqs]: https://github.com/ryanmusante/ry-install/blob/acadbc40ec3d939348342c45335f5e2348079c91/README.md#requirements
[install-ssh]: https://github.com/ryanmusante/ry-install/blob/acadbc40ec3d939348342c45335f5e2348079c91/README.md#desktop-and-network-issues
[installer]: https://github.com/ryanmusante/ry-install/blob/acadbc40ec3d939348342c45335f5e2348079c91/ry-install.fish
[iso-build]: https://github.com/ryanmusante/cachyos-gtr9-iso/blob/eec5804cbc15d136fc105981e168574e12a04e92/README.md#build-the-iso
[iso-setup]: https://github.com/ryanmusante/cachyos-gtr9-iso/blob/eec5804cbc15d136fc105981e168574e12a04e92/setup.fish
[iso-sources]: https://github.com/ryanmusante/cachyos-gtr9-iso/blob/eec5804cbc15d136fc105981e168574e12a04e92/README.md#source-revisions
[joy-game]: https://github.com/ryanmusante/joystick-ignore-check/blob/513b781671f6a42b1b82a4edb9d0b75c14d43774/README.md#check-a-game
[joy-trace]: https://github.com/ryanmusante/joystick-ignore-check/blob/513b781671f6a42b1b82a4edb9d0b75c14d43774/README.md#runtime-trace
[joystick-ignore-check]: https://github.com/ryanmusante/joystick-ignore-check
[joystick-proton]: https://github.com/ryanmusante/joystick-ignore-check/blob/513b781671f6a42b1b82a4edb9d0b75c14d43774/README.md#proton-and-cachyos
[joystick-script]: https://github.com/ryanmusante/joystick-ignore-check/blob/513b781671f6a42b1b82a4edb9d0b75c14d43774/joystick-ignore-check.py
[kenwood]: https://www.kenwood.com/cs/ce/mm/firmware/2020/2020e3/eng.html
[kenwood-ddx57-firmware-update-guide]: https://github.com/ryanmusante/kenwood-ddx57-firmware-update-guide
[keychron-devices]: https://github.com/ryanmusante/keychron-udev/blob/914237086b28cd3379ac16b6f0fcfeec0bc304f9/README.md#devices-covered
[keychron-script]: https://github.com/ryanmusante/keychron-udev/blob/914237086b28cd3379ac16b6f0fcfeec0bc304f9/keychron-udev.fish
[keychron-udev]: https://github.com/ryanmusante/keychron-udev
[keys-digest]: https://github.com/ryanmusante/mechanical-keyboards-and-accessories/blob/57f53738242d456a9b50aca621fbf7db4d071799/README.md#print-color-and-accessibility-specifications
[keys-pdf]: https://github.com/ryanmusante/mechanical-keyboards-and-accessories/blob/57f53738242d456a9b50aca621fbf7db4d071799/Mechanical_Keyboards_and_Field_Guide.pdf
[kvm-fish]: https://github.com/ryanmusante/cachyos-kvm-configuration/blob/7ddbe8337e4c558c00c2282390a55ffe041d91a4/cachyos-kvm-configuration.fish
[kvm-pdf]: https://github.com/ryanmusante/cachyos-kvm-configuration/blob/7ddbe8337e4c558c00c2282390a55ffe041d91a4/cachyos-kvm-configuration.pdf
[kvm-preview]: https://github.com/ryanmusante/cachyos-kvm-configuration/blob/7ddbe8337e4c558c00c2282390a55ffe041d91a4/README.md#using-the-fish-companion
[log-pdf]: https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/4614cd0b17640bd4bc20885fe9a1c3cdb09b29bc/README.pdf
[log-script]: https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/4614cd0b17640bd4bc20885fe9a1c3cdb09b29bc/build_report.py
[log-usage]: https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/4614cd0b17640bd4bc20885fe9a1c3cdb09b29bc/README.md#usage
[mechanical-keyboards-and-accessories]: https://github.com/ryanmusante/mechanical-keyboards-and-accessories
[middleton-guide]: https://github.com/ryanmusante/reconnect-middleton-ii/blob/e0b3f4252b20209cd4eb29322d70835b6a5667da/Marshall-Middleton-II-Bluetooth-LE-Audio-LC3-on-CachyOS.pdf
[middleton-script]: https://github.com/ryanmusante/reconnect-middleton-ii/blob/e0b3f4252b20209cd4eb29322d70835b6a5667da/reconnect-middleton-ii.fish
[middleton-service]: https://github.com/ryanmusante/reconnect-middleton-ii/blob/e0b3f4252b20209cd4eb29322d70835b6a5667da/README.md#install-at-login
[middleton-setup]: https://github.com/ryanmusante/reconnect-middleton-ii/blob/e0b3f4252b20209cd4eb29322d70835b6a5667da/README.md#quick-start
[monitor]: https://github.com/ryanmusante/ry-dashboard/blob/7a587f9bfaa8bae7e7ea290dbb6868b5c093127b/ry-dashboard.bash
[monitor-profile]: https://github.com/ryanmusante/ry-dashboard/blob/7a587f9bfaa8bae7e7ea290dbb6868b5c093127b/README.md#profile-baseline
[pbtfans-blush-buying-guide]: https://github.com/ryanmusante/pbtfans-blush-buying-guide
[pc-to-tv-game-streaming-1440p]: https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p
[print-pdf]: https://github.com/ryanmusante/print-plan-and-collectors-guide/blob/44745297dbb185f6bedc4222e86c47f544a0b2ec/Print_Plan_and_Collectors_Guide.pdf
[print-plan-and-collectors-guide]: https://github.com/ryanmusante/print-plan-and-collectors-guide
[print-price]: https://github.com/ryanmusante/print-plan-and-collectors-guide/blob/44745297dbb185f6bedc4222e86c47f544a0b2ec/README.md#check-the-seven-print-charges
[print-proof]: https://github.com/ryanmusante/print-plan-and-collectors-guide/blob/44745297dbb185f6bedc4222e86c47f544a0b2ec/README.md#prepress-guardrails-before-approving-a-proof
[profile]: https://github.com/ryanmusante/ryanmusante
[reading-collecting-horror-rome-comics]: https://github.com/ryanmusante/reading-collecting-horror-rome-comics
[reconnect-middleton-ii]: https://github.com/ryanmusante/reconnect-middleton-ii
[report-pairing]: https://github.com/ryanmusante/gtr9-postboot-log-analysis/blob/4614cd0b17640bd4bc20885fe9a1c3cdb09b29bc/README.md#pairing
[retroarch-appletv4k]: https://github.com/ryanmusante/retroarch-appletv4k
[retroarch-configs]: https://github.com/ryanmusante/retroarch-configs
[rome-pdf]: https://github.com/ryanmusante/reading-collecting-horror-rome-comics/blob/9f9fd1483b9815048b7a1e53af1f4234be6ae267/Reading_and_Collecting_Horror_and_Rome_Rev18.pdf
[rome-verify]: https://github.com/ryanmusante/reading-collecting-horror-rome-comics/blob/9f9fd1483b9815048b7a1e53af1f4234be6ae267/README.md#verification
[router-digest]: https://github.com/ryanmusante/rt-be92u-ssh-audit/blob/ab20794662c1c7d3428ef79d959a4224afcaeb88/README.md#verify-the-pdf
[router-listeners]: https://github.com/ryanmusante/rt-be92u-ssh-audit/blob/ab20794662c1c7d3428ef79d959a4224afcaeb88/README.md#optional-listener-check
[router-pdf]: https://github.com/ryanmusante/rt-be92u-ssh-audit/blob/ab20794662c1c7d3428ef79d959a4224afcaeb88/rt-be92u-ssh-audit.pdf
[router-ssh]: https://github.com/ryanmusante/rt-be92u-ssh-audit/blob/ab20794662c1c7d3428ef79d959a4224afcaeb88/README.md#optional-ssh-snapshot
[rt-be92u-ssh-audit]: https://github.com/ryanmusante/rt-be92u-ssh-audit
[rt-be92u-wifi-expansion-report]: https://github.com/ryanmusante/rt-be92u-wifi-expansion-report
[ry-crostini]: https://github.com/ryanmusante/ry-crostini
[ry-dashboard]: https://github.com/ryanmusante/ry-dashboard
[ry-install]: https://github.com/ryanmusante/ry-install
[ry-verify]: https://github.com/ryanmusante/ry-verify
[site]: https://ryanmusante.github.io/
[site-art]: https://github.com/ryanmusante/ryanmusante.github.io/blob/main/social-card.png
[site-css]: https://github.com/ryanmusante/ryanmusante.github.io/blob/main/project.css
[site-license]: https://github.com/ryanmusante/ryanmusante.github.io/blob/main/LICENSE
[site-source]: https://github.com/ryanmusante/ryanmusante.github.io
[steam-host]: https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p/blob/a6a96ef1ce5717e4e7a57f5bb8c54154e3a415b4/README.md#read-only-host-checks
[steam-pdf]: https://github.com/ryanmusante/pc-to-tv-game-streaming-1440p/blob/a6a96ef1ce5717e4e7a57f5bb8c54154e3a415b4/Steam_Link_Apple_TV_1440p.pdf
[tv-backup]: https://github.com/ryanmusante/retroarch-appletv4k/blob/df0be8643c7271ca8b3837eb3b50da851c4fff60/README.md#back-up
[tv-config]: https://github.com/ryanmusante/retroarch-appletv4k/blob/df0be8643c7271ca8b3837eb3b50da851c4fff60/retroarch.cfg
[tv-pdf]: https://github.com/ryanmusante/retroarch-appletv4k/blob/df0be8643c7271ca8b3837eb3b50da851c4fff60/RetroArch_Apple_TV_4K_v5.8_Edition_6.pdf
[tv-recovery]: https://github.com/ryanmusante/retroarch-appletv4k/blob/df0be8643c7271ca8b3837eb3b50da851c4fff60/README.md#install-with-fish-on-linux
[upstream]: https://github.com/CachyOS/CachyOS-Live-ISO/tree/8881bd4bea1f00efdfc27152e2ad44307de808df
[verifier]: https://github.com/ryanmusante/ry-verify/blob/b0182fec8079ea48c673cbf899b2df82d0ca8b38/ry-verify.fish
[verify-changes]: https://github.com/ryanmusante/ry-verify/blob/b0182fec8079ea48c673cbf899b2df82d0ca8b38/CHANGELOG.md#73130---2026-12-30
[verify-checks]: https://github.com/ryanmusante/ry-verify/blob/b0182fec8079ea48c673cbf899b2df82d0ca8b38/README.md#checks
[verify-pdf]: https://github.com/ryanmusante/ry-verify/blob/b0182fec8079ea48c673cbf899b2df82d0ca8b38/README.pdf
[vox-check]: https://github.com/ryanmusante/vox-populi-linux-guide/blob/860dbb6c4640094beb96a0c09a3ad3802720590c/README.md#check-an-installation
[vox-pdf]: https://github.com/ryanmusante/vox-populi-linux-guide/blob/860dbb6c4640094beb96a0c09a3ad3802720590c/vox-populi-linux.pdf
[vox-populi-linux-guide]: https://github.com/ryanmusante/vox-populi-linux-guide
[wifi-list]: https://github.com/ryanmusante/rt-be92u-wifi-expansion-report/blob/94e3bc50a7e3277210ec2558f855e7f279eb2f09/README.md#curated-18-router-multi-brand-benchmark
[wifi-pdf]: https://github.com/ryanmusante/rt-be92u-wifi-expansion-report/blob/94e3bc50a7e3277210ec2558f855e7f279eb2f09/wifi-expansion-report-v1.13.pdf
[wifi-tests]: https://github.com/ryanmusante/rt-be92u-wifi-expansion-report/blob/94e3bc50a7e3277210ec2558f855e7f279eb2f09/README.md#field-notes-for-cachyos
[wifi-trial]: https://github.com/ryanmusante/rt-be92u-wifi-expansion-report/blob/94e3bc50a7e3277210ec2558f855e7f279eb2f09/README.md#run-a-reversible-trial
[zero-hour-reforged-linux-guide]: https://github.com/ryanmusante/zero-hour-reforged-linux-guide
[zh-pdf]: https://github.com/ryanmusante/zero-hour-reforged-linux-guide/blob/53afa5c4caeb7242db51e67f773543f0a70e6a1e/Zero_Hour_Reforged_Guide.pdf
[zh-script]: https://github.com/ryanmusante/zero-hour-reforged-linux-guide/blob/53afa5c4caeb7242db51e67f773543f0a70e6a1e/profile-backup.fish
