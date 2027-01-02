<p align="center">
  <a href="https://ryanmusante.github.io/"><img src="hero-blueprint.svg" alt="Ryan Musante · Systems Engineering. Open the CachyOS and GTR9 Pro project index." width="100%"></a>
</p>

<p align="center">
  <strong><a href="https://ryanmusante.github.io/">Project&nbsp;index</a></strong> ·&nbsp;<a href="https://ryanmusante.github.io/#version-and-file-checks">File&nbsp;checks</a> ·&nbsp;<a href="https://ryanmusante.github.io/CHANGELOG.html">Changelog</a> ·&nbsp;<a href="https://orcid.org/0009-0005-6764-258X">ORCID</a>
</p>

# <a id="ryan-musante--systems-engineering"></a>CachyOS tools and field guides

CachyOS tools for the Beelink GTR9 Pro. [Audit an installation][ry-verify], [analyze a boot log][gtr9-postboot-log-analysis] or [benchmark a change][ry-benchmark].

**25 projects** ·&nbsp;[Workstation](#workstation) ·&nbsp;[Builds](#builds) ·&nbsp;[Networking](#networking) ·&nbsp;[Keyboards](#input) ·&nbsp;[Games&nbsp;and&nbsp;devices](#games) ·&nbsp;[Reading](#reading)

Project titles open live repositories. Scripts and PDFs link to the reviewed commits. [Check versions][checks].

## <a id="01--workstation--02--reference-builds-73120-baseline"></a><a id="01--workstation--02--reference-builds-73120-lockstep-suite"></a><a id="core-workstation--audit-suite"></a><a id="01--workstation--02--builds-and-reference-guides-73120-lockstep-suite"></a><a id="workstation"></a>01 · [CachyOS on the GTR9 Pro](https://ryanmusante.github.io/#cachyos-on-the-gtr9-pro)

For a standalone install on the GTR9 Pro v2.2 (Ryzen AI Max+ 395), pair **ry-install 7.313.0** with **ry-verify 7.313.0**. For an existing installation, match the verifier to the installed profile. The ISO kit and offline KVM review use the [7.312.0 pair][iso-sources].

Use Fish 3.6 or later with `regex-easyesc` enabled. Before running either script, refresh sudo credentials with `sudo -v`. Launch the script as your regular user.

### [ry-install][ry-install]

`7.313.0` · The [unattended installer][installer] upgrades CachyOS, manages 18 files and removes packages. It disables IPv6, suspend and hibernation and requests the `US` Wi-Fi region.

- **Protect access.** Keep a local console ready and save the live firewall rules. Installation blocks [new inbound SSH connections][install-ssh] and can replace VPN and container rules.
- **Test a full backup.** Save `/boot/loader/entries/` separately. With [`REMOVE_EXISTING=yes`][install-boot], installation and kernel upgrades can delete every `*.conf` entry there.
- **Before starting**, review [requirements][install-prereqs] and [package removals][install-packages]. Disable idle suspend and close other package managers.

> [!WARNING]
> **Do not reboot** after exit `4`, a boot-critical failure or an interrupted package or boot step. Follow the [recovery guide (PDF)][install-pdf] on pages 5–6 and 17. Repair interrupted hooks and package scriptlets before retrying. Confirm success, check the generated entries, restore custom and dual-boot entries and complete the checklist on page 20.

### [ry-verify][ry-verify]

`7.313.0` · After a successful install and reboot, use `--verify` to audit all 18 managed files and the running system. Exit `0` can include warnings. Read startup messages and both phase summaries. Compare `MangoHud.conf` before replacing it. [Revised comments][verify-changes] can trigger a mismatch.

The silent `--check` tests a subset. Read `$status` immediately in Fish. `0` means the subset passed, `10` confirms drift and `3` is inconclusive.\
[Compare checks][verify-checks] · [Verifier][verifier] · [Verification and drift guide (PDF)][verify-pdf]

### [Boot log analysis][gtr9-postboot-log-analysis]

`7.43.0` · Save the bug report privately and decline upload. Start `ry-verify.fish` with `--verify` within five minutes of capture on the [same boot][report-pairing]. Supply both the bug report and full JSONL log. The PDF embeds unmasked logs by default. Use `--no-attach` to omit them and review the visible report before sharing.\
[Log inputs][log-usage] · [Report builder][log-script] · [Post-boot guide (PDF)][log-pdf]

### [Dashboard][ry-dashboard]

`1.9.0` · Monitor clocks, temperatures, storage, Wi-Fi and services. This [unreleased update][dashboard-changes] checks profile **7.313.0**. Confirm with `--help`. On Strix Halo, `gpu_power` measures whole-package power.\
[Dashboard script][monitor] · [Profile baseline][monitor-profile] · [Check a recording][dashboard-capture]

### [ry-benchmark][ry-benchmark]

`2.0` · Measure CPU throughput, memory bandwidth, storage, graphics and scheduling latency on Linux. Run [local tests or installed Phoronix profiles][benchmark-workloads]. Keep the [project files][benchmark-files] together and use Python 3.12 or later.

In the [CPU study][benchmark-chart], giving two DEFLATE workers access to two logical CPUs instead of one increased throughput by a median 92.69% across six pairs. The [24 runs][benchmark-data] came from a Debian container on an Intel Xeon. [Replay the study][benchmark-start] or [plan a comparison][benchmark-pairs].\
[GTR9 Pro monitoring][benchmark-gtr9] · [MangoHud frame times][benchmark-frames] · [Offline tests][benchmark-tests]

## <a id="builds"></a>02 · [Builds and reference guides](https://ryanmusante.github.io/#builds-and-reference-guides)

### [GTR9 Pro UEFI][gtr9-pro-bios-reference]

`1.14.6` · Disconnect update media before identifying the board and BIOS. The guide lists 918 settings in `GTRPRPI1001C` and marks 900 standard defaults. Compare them with saved settings and Linux readings. The 85 W limits are specific to the tuning profile. Confirm firmware compatibility with Beelink.\
[UEFI guide (PDF)][bios-pdf] · [Board identification][bios-machine] · [Linux checks][bios-checks] · [Verify UEFI guide][bios-digest]

### [CachyOS tuning][cachyos-tuning-audit]

`7.313.0+rev.25` · The 208-page book covers the 7.313.0 scripts, analyzer 7.43.0 and UEFI guide 1.14.6. Start with 14 cases on page 7 or the [52 proposed tests][book-field]. For boot problems, see pages 189 and 208. [Identify the corrected interior][book-verify] before printing.\
[Book (PDF)][book-pdf] · [Cover 16 (PDF)][book-cover] · [Contents][book-contents] · [Print setup][book-print] · [Revision notes][book-release]

### [GTR9 live ISO][cachyos-gtr9-iso]

`7.312.0` · On a rebooted GTR9 Pro with the 7.312.0 profile, stage the [matching scripts][iso-sources] in separate checkouts. Setup stages 17 files. Installation generates the 18th from the target root UUID. Build in isolation because the builder can patch `/usr/bin/mkarchiso`. Verify the image and test in a disposable networked UEFI VM. Calamares applies the profile automatically.\
[Setup script][iso-setup] · [Source revisions][iso-sources] · [Build guide][iso-build]

#### [ISO builder fork][CachyOS-Live-ISO]

The fork mirrors the upstream revision `8881bd4b` that the GTR9 kit fetches.\
[Upstream source][upstream] · [Fork][builder-tree] · [Build script][builder-script] · [Builder license][builder-license]

### [CachyOS KVM][cachyos-kvm-configuration]

`7.3.0` · For offline review, stage both 7.312.0 scripts and the Fish companion before disconnecting the guest. Back up the powered-off VM and test a separate restore.\
[KVM guide (PDF)][kvm-pdf] · [Fish companion][kvm-fish] · [Preview steps][kvm-preview]

## <a id="03--networking--04--keyboards-and-linux-input"></a><a id="networking-peripherals-devices--print-guides"></a><a id="03--networking--04--keyboards-and-input"></a><a id="networking"></a>03 · [Networking](https://ryanmusante.github.io/#networking)

### [RT-BE92U audit][rt-be92u-ssh-audit]

`1.10.0` · Start in the local Asuswrt interface in Wireless Router mode. Do not click **Apply** when inspecting hidden SSH fields. Preserve logs and stop on unexplained activity. Review IPv4 and IPv6 controls separately, and skip SSH unless C-01 and C-02 pass and LAN-only key access already works. Local checks cannot rule out compromise.\
[Runbook (PDF)][router-pdf] · [SSH snapshot][router-ssh] · [Listener check][router-listeners] · [Verify runbook][router-digest]

### [RT-BE92U Wi-Fi][rt-be92u-wifi-expansion-report]

`1.13.1` · Test Ethernet for a single workstation. For wider coverage, compare wired AiMesh, MoCA 2.5 coax (checking DOCSIS 3.1 passband overlap) and wireless backhaul against a measured baseline.\
[Wi-Fi report (PDF)][wifi-pdf] · [18-model comparison][wifi-list] · [CachyOS tests][wifi-tests] · [Trial plan][wifi-trial]

## <a id="input"></a>04 · [Keyboards and input](https://ryanmusante.github.io/#keyboards-and-input)

### [Mechanical keyboards][mechanical-keyboards-and-accessories]

Rev. 59 · Compare 32 keyboards, 143 accessories and three builds across 115 pages. See the Mecha 65 desk card on page 95. The decorative straps on pages 103–104 are untested. Lift the keyboard by its case.\
[Field guide (PDF)][keys-pdf] · [Verify field guide][keys-digest]

### [PBTfans Blush][pbtfans-blush-buying-guide]

Rev. 6 · Check the keycap map on page 2, then confirm live stock and DDP versus DDU import terms before pricing an assembled ANSI Evo75 and Blush Base Kit in one shipment. See page 5 for the CachyOS WebHID `udev` rule and Evo75 VIA setup.\
[Buying guide (PDF)][blush-pdf] · [Verify buying guide][blush-digest]

### [keychron-udev][keychron-udev]

`1.8.0` · Connect by USB data cable. Select Cable mode if available. Run `--self-test` and `--check` separately. If the rule matches, run `--verify` as your desktop user and open Launcher in a native Chromium-based browser.\
[Fish script][keychron-script] · [Supported devices][keychron-devices]

### [Joystick checks][joystick-ignore-check]

`1.13.6` · If typing triggers controller prompts, save your launch options, exit Steam and check the game’s settings. Match device IDs and save each trace before the next run. Run `--proton-log` separately on each file and compare the last sessions.\
[Python script][joystick-script] · [Game settings][joy-game] · [Proton checks][joystick-proton] · [Runtime trace][joy-trace]

## <a id="05--games-and-other-devices--06--reading-and-collecting"></a><a id="05--games-and-devices--06--reading-and-collecting"></a><a id="05--games-and-other-devices-apple-tv-4k-cachyos-gaming-crostini--firmware"></a><a id="games"></a>05 · [Games and other devices](https://ryanmusante.github.io/#games-and-other-devices)

### [RetroArch on Apple TV 4K][retroarch-appletv4k]

Edition 6 · For RetroArch 1.22.2 on Apple TV 4K (3rd generation), finish Cloud Sync and switch to manual sync. If a game is open, copy any needed `.state.auto` file, save in a spare slot and choose **Close Content**. Choose **Save Current Configuration**, then compare two private off-device backups.

Profile v5.8 disables Cloud Sync and limits Favorites, History and each game’s numbered states to ten. With no game open, disable **Save Configuration on Quit**. Keep RetroArch open and replace `/config/retroarch.cfg` via WebDAV on a trusted LAN.

If the upload is unconfirmed, keep RetroArch open and follow the **[recovery steps][tv-recovery]**. Do not rerun the installer. After verifying the file, force-quit without saving. Reopen, wait for assets, check directories and save settings, then select **Save Current Configuration**.\
[Setup guide (PDF)][tv-pdf] · [Global profile][tv-config] · [Backup steps][tv-backup]

### [RetroArch cores][retroarch-configs]

`v5.8` · Back up saves. Test one profile at a time. Check Sega CD and Nintendo 64 memory settings first. Keep `FinalBurn Neo.opt` for reference only.\
[Core guide (PDF)][cores-pdf] · [Install one profile][cores-test] · [Missing saves][core-saves]

### [Steam Link][pc-to-tv-game-streaming-1440p]

Rev. 23 · Test 1440p SDR at 60 fps from CachyOS to Apple TV 4K with a 40 Mbit/s cap. Run the same three-minute scene twice and record the received resolution and client frame rate.\
[Streaming guide (PDF)][steam-pdf] · [Host checks][steam-host]

### [Vox Populi][vox-populi-linux-guide]

22 Dec 2026 · Use the Windows build of Civilization V under Proton for Vox Populi 5.5.1. Check DLC and save compatibility. Skip the installation checker for modpacks.\
[Linux guide (PDF)][vox-pdf] · [Installation check][vox-check]

### [Zero Hour Reforged][zero-hour-reforged-linux-guide]

Rev. 59 · Use licensed *Generals* and *Zero Hour* data. Before an update, close the game and back up the entire profile. Keep the complete backup outside the build tree. For v6.0.1, see page 20 for standalone downloads or pages 3 and 16 for source builds. Multiplayer requires matching versions.\
[Game guide (PDF)][zh-pdf] · [Backup script][zh-script]

### [Marshall Middleton II][reconnect-middleton-ii]

`2.7.0` · Run `--list` and confirm the paired address. Set `MODE=a2dp` in the speaker configuration for Classic audio with the [stock ry-install profile][install-audio]. To use the default LE Audio mode, follow the [LC3 setup][middleton-switch] on page 3. An idle connection can pass `--status`. Confirm playback at low volume on page 5, and repeat the install block when upgrading the login service.\
[Playback guide (PDF)][middleton-guide] · [Fish script][middleton-script] · [Quick start][middleton-setup] · [Optional user service][middleton-service]

### [ry-crostini][ry-crostini]

`9.0.3` · Set up ARM64 Debian 12 or 13 on ChromeOS, including the Lenovo IdeaPad Duet 5. Back up Linux outside the Crostini container or Baguette VM (M147+). Checkpoints from 9.0.1–9.0.2 block automatic resume. Review the migration notes and start at step 1. After setup, restart Linux before running `--verify`.\
[Crostini script][cro-script] · [Existing installs][cro-migrate] · [Verification][cro-verify]

### [Kenwood DDX57][kenwood-ddx57-firmware-update-guide]

`1.3.0` · DDX5707S and DDX57S only. After any update attempt, go to page 8. Before downloading, confirm the region and photograph the full APP and MCU strings. Skip the update if already current. Ask Kenwood about uncertain matches. Wait if the portal is offline.\
[Firmware guide (PDF)][ddx-pdf] · [Version pairs][ddx-pairs] · [Kenwood portal][kenwood]

## <a id="06--reading-and-collecting--portfolio-architecture-26-repository-catalog"></a><a id="reading"></a>06 · [Reading and collecting](https://ryanmusante.github.io/#reading-and-collecting)

### [Horror and Rome in Comics][reading-collecting-horror-rome-comics]

Rev. 18.2 · Browse 288 entries across 135 pages. Start with horror on page 5 or ancient Rome on page 87. Compare six publisher covers on pages 81–83. The title and creator indexes begin on pages 128 and 132.\
[Reading guide (PDF)][rome-pdf] · [Verify reading guide][rome-verify]

### [Print plan][print-plan-and-collectors-guide]

Rev. 9 · Compare print quotes for a single color copy on pages 4–5. Identify 67 crowdfunded horror comics by ID on page 12 or by title on pages 30–44.\
[Collector’s guide (PDF)][print-pdf] · [Print charges][print-price] · [Prepress checks][print-proof]

## <a id="architecture-index-profile--upstream-build-repositories-26-repository-catalog"></a><a id="architecture-index--profile-repositories-25-repository-catalog"></a>About this directory

**Index 2.4.1** · 2 January 2027 · [Version and file checks][checks]

The 25 projects, ISO builder fork, profile and index account for **[28 public repositories](https://github.com/ryanmusante?tab=repositories)**. The **20 PDFs** total **865 pages**, including the hardcover spread.

**[Project index][site]** · [Site source][site-source] · [Styles][site-css] · [Social card][site-art] · [Site license (MIT)][site-license]\
**[Profile source][profile]** · [Profile artwork](./hero-blueprint.svg) · [Profile license (MIT)](./LICENSE)

[benchmark-chart]: https://github.com/ryanmusante/ry-benchmark/blob/3fc1fca100d199cc5e66eb76e393c20169d1f0b4/paired-cpu.svg
[benchmark-data]: https://github.com/ryanmusante/ry-benchmark/blob/3fc1fca100d199cc5e66eb76e393c20169d1f0b4/example.json
[benchmark-files]: https://github.com/ryanmusante/ry-benchmark/tree/3fc1fca100d199cc5e66eb76e393c20169d1f0b4
[benchmark-frames]: https://github.com/ryanmusante/ry-benchmark/blob/3fc1fca100d199cc5e66eb76e393c20169d1f0b4/README.md#check-frame-times
[benchmark-gtr9]: https://github.com/ryanmusante/ry-benchmark/blob/3fc1fca100d199cc5e66eb76e393c20169d1f0b4/README.md#check-the-gtr9-pro
[benchmark-pairs]: https://github.com/ryanmusante/ry-benchmark/blob/3fc1fca100d199cc5e66eb76e393c20169d1f0b4/README.md#test-one-change
[benchmark-start]: https://github.com/ryanmusante/ry-benchmark/blob/3fc1fca100d199cc5e66eb76e393c20169d1f0b4/README.md#quick-start
[benchmark-tests]: https://github.com/ryanmusante/ry-benchmark/blob/3fc1fca100d199cc5e66eb76e393c20169d1f0b4/README.md#verify-the-application
[benchmark-workloads]: https://github.com/ryanmusante/ry-benchmark/blob/3fc1fca100d199cc5e66eb76e393c20169d1f0b4/README.md#choose-a-workload
[bios-checks]: https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/d642e574ad9566a2d6db4fa83c08df953d00d92c/README.md#interpret-the-linux-checks
[bios-digest]: https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/d642e574ad9566a2d6db4fa83c08df953d00d92c/README.md#verify-the-pdf
[bios-machine]: https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/d642e574ad9566a2d6db4fa83c08df953d00d92c/README.md#match-the-machine-first
[bios-pdf]: https://github.com/ryanmusante/gtr9-pro-bios-reference/blob/d642e574ad9566a2d6db4fa83c08df953d00d92c/GTR9Pro_BIOS_Settings.pdf
[blush-digest]: https://github.com/ryanmusante/pbtfans-blush-buying-guide/blob/d3999cf935249ceddef86231c6131f2a49748038/README.md#verify-the-download
[blush-pdf]: https://github.com/ryanmusante/pbtfans-blush-buying-guide/blob/d3999cf935249ceddef86231c6131f2a49748038/PBTfans_Blush_Buying_Guide.pdf
[book-contents]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/4263e973565ce90962847c1e404f76bf85b7d393/README.md#contents
[book-cover]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/4263e973565ce90962847c1e404f76bf85b7d393/CachyOS-Tuning-Audit_Hardcover.pdf
[book-field]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/4263e973565ce90962847c1e404f76bf85b7d393/README.md#field-addendum
[book-pdf]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/4263e973565ce90962847c1e404f76bf85b7d393/CachyOS-Tuning-Audit_Interior.pdf
[book-print]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/4263e973565ce90962847c1e404f76bf85b7d393/README.md#print-setup
[book-release]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/4263e973565ce90962847c1e404f76bf85b7d393/CHANGELOG.md#73130rev25---2027-01-01
[book-verify]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/4263e973565ce90962847c1e404f76bf85b7d393/README.md#verify-the-pdfs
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
[cro-migrate]: https://github.com/ryanmusante/ry-crostini/blob/5f6c3e7121ccca55e1c747a25753f0c3c6444794/README.md#existing-installations
[cro-script]: https://github.com/ryanmusante/ry-crostini/blob/5f6c3e7121ccca55e1c747a25753f0c3c6444794/ry-crostini.sh
[cro-verify]: https://github.com/ryanmusante/ry-crostini/blob/5f6c3e7121ccca55e1c747a25753f0c3c6444794/README.md#verification
[dashboard-capture]: https://github.com/ryanmusante/cachyos-tuning-audit/blob/4263e973565ce90962847c1e404f76bf85b7d393/README.md#check-a-dashboard-capture
[dashboard-changes]: https://github.com/ryanmusante/ry-dashboard/blob/c8fe69ede57f1917b5542f397663606e98398e0d/CHANGELOG.md#unreleased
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
[middleton-guide]: https://github.com/ryanmusante/reconnect-middleton-ii/blob/771a378376618e98bd462c9386f7fa730a43c24d/Marshall-Middleton-II-Bluetooth-LE-Audio-LC3-on-CachyOS.pdf
[middleton-script]: https://github.com/ryanmusante/reconnect-middleton-ii/blob/771a378376618e98bd462c9386f7fa730a43c24d/reconnect-middleton-ii.fish
[middleton-service]: https://github.com/ryanmusante/reconnect-middleton-ii/blob/771a378376618e98bd462c9386f7fa730a43c24d/README.md#install-at-login
[middleton-setup]: https://github.com/ryanmusante/reconnect-middleton-ii/blob/771a378376618e98bd462c9386f7fa730a43c24d/README.md#quick-start
[middleton-switch]: https://github.com/ryanmusante/reconnect-middleton-ii/blob/771a378376618e98bd462c9386f7fa730a43c24d/README.md#switching-from-classic-a2dp-to-le-audio-lc3
[monitor]: https://github.com/ryanmusante/ry-dashboard/blob/c8fe69ede57f1917b5542f397663606e98398e0d/ry-dashboard.bash
[monitor-profile]: https://github.com/ryanmusante/ry-dashboard/blob/c8fe69ede57f1917b5542f397663606e98398e0d/README.md#profile-baseline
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
[router-digest]: https://github.com/ryanmusante/rt-be92u-ssh-audit/blob/40bbe8552f6c431070111ed3a1f3359536440649/README.md#verify-the-pdf
[router-listeners]: https://github.com/ryanmusante/rt-be92u-ssh-audit/blob/40bbe8552f6c431070111ed3a1f3359536440649/README.md#optional-listener-check
[router-pdf]: https://github.com/ryanmusante/rt-be92u-ssh-audit/blob/40bbe8552f6c431070111ed3a1f3359536440649/rt-be92u-ssh-audit.pdf
[router-ssh]: https://github.com/ryanmusante/rt-be92u-ssh-audit/blob/40bbe8552f6c431070111ed3a1f3359536440649/README.md#optional-ssh-snapshot
[rt-be92u-ssh-audit]: https://github.com/ryanmusante/rt-be92u-ssh-audit
[rt-be92u-wifi-expansion-report]: https://github.com/ryanmusante/rt-be92u-wifi-expansion-report
[ry-benchmark]: https://github.com/ryanmusante/ry-benchmark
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
[wifi-list]: https://github.com/ryanmusante/rt-be92u-wifi-expansion-report/blob/2a1d0239af5d63979e90b5443a974b63a99c6196/README.md#curated-18-router-multi-brand-benchmark
[wifi-pdf]: https://github.com/ryanmusante/rt-be92u-wifi-expansion-report/blob/2a1d0239af5d63979e90b5443a974b63a99c6196/wifi-expansion-report-v1.13.1.pdf
[wifi-tests]: https://github.com/ryanmusante/rt-be92u-wifi-expansion-report/blob/2a1d0239af5d63979e90b5443a974b63a99c6196/README.md#field-notes-for-cachyos
[wifi-trial]: https://github.com/ryanmusante/rt-be92u-wifi-expansion-report/blob/2a1d0239af5d63979e90b5443a974b63a99c6196/README.md#run-a-reversible-trial
[zero-hour-reforged-linux-guide]: https://github.com/ryanmusante/zero-hour-reforged-linux-guide
[zh-pdf]: https://github.com/ryanmusante/zero-hour-reforged-linux-guide/blob/53afa5c4caeb7242db51e67f773543f0a70e6a1e/Zero_Hour_Reforged_Guide.pdf
[zh-script]: https://github.com/ryanmusante/zero-hour-reforged-linux-guide/blob/53afa5c4caeb7242db51e67f773543f0a70e6a1e/profile-backup.fish
