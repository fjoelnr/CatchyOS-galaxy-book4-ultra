# Field check and recovery — 2026-11-28

## Confirmed recovery

Device: Samsung Galaxy Book 4 Ultra, NP960XGL family. The graphical login appeared but could not launch the Wayland session. Text-console login worked.

`plasmalogin` reported an invalid session entry and no command for `/usr/share/wayland-sessions/plasma.desktop`. That file contained 3909 NUL bytes. Selected Breeze metadata and avatar files were also entirely zero-filled. `pacman -Qkk plasma-workspace` reported 145 altered files. The package's local `desc` and `files` records were empty; this also explains why `pacman -Qo` could not identify the session file's owner.

The exact installed `plasma-workspace 6.7.5-1.1` archive and detached signature were available in the package cache. No paths in that archive belonged to another installed package. A recovery script checked the archive hash and signature, preserved the existing package database/files, and reinstalled only that same package. The overwrite exception was limited by the single package target and the explicit ownership check. It is not a general system-repair command.

After recovery:

- The user confirmed successful graphical login.
- A live session was active with `Desktop=KDE` and `Type=wayland`.
- `startplasma-wayland`, `kwin_wayland`, and `plasmashell` were running.
- `pacman -Qkk plasma-workspace` reported **6786 total files, 0 altered files**.
- A complete reboot acceptance test has not yet been performed.

The cause of the zero-filled files is **unknown**. The inspected boot journal contained no demonstrated Btrfs/NVMe I/O failure. The subsequent administrative preflight passed NVMe SMART health with no critical warning or media errors; all five Btrfs device-error counters were zero. These checks do not establish the cause of the zero-filled files.

## Observed baseline before the next system update

| Component | Live observation |
| --- | --- |
| Running kernel | `7.2.7-1-cachyos` |
| Installed kernel alternatives | LTS `6.18.52-1`, RC `7.3.rc4-1` |
| Plasma workspace | `6.7.5-1.1`, restored and integrity-checked |
| NVIDIA userspace / loaded driver | `615.71.09`, `nvidia-smi` responds |
| 32-bit NVIDIA | Legacy `lib32-nvidia-580xx-utils 580.178.04-1`; mismatched with the active driver |
| libcamera | Package `0.7.2-4.1`, with local source-build differences |
| Camera enumeration | Internal OV02C10 camera detected by the `simple` pipeline; no streaming/brightness acceptance in this check |
| libfprint | `1.94.100-1.1`, **0 altered package files**; current SDCP-fork installation is not evidenced |
| Fingerprint detection | One device found; enrollment query over SSH denied by polkit; persistence/matching not tested |
| Audio | PipeWire devices/sinks present; MAX98390 modules loaded; no audible speaker acceptance in this check |
| Camera DKMS | `ov02c10`, `ipu-bridge-fix`, `v4l2loopback` installed for all three existing kernel variants |
| Networking | Both Ethernet and Wi-Fi connected |
| Platform driver | `samsung_galaxybook` loaded |
| Remaining failed units | `systemd-userdbd.service` and `.socket`; worker-rate/start-limit errors, cause not yet established |

The broad package check found differences in locally rebuilt camera packages and ordinary configuration files. Those are not, by themselves, proof of additional corruption. In particular, preserve the existing libcamera build rather than overwriting it just to make the stock-package checksum match.

## Initial update plan — 2026-11-28

A fresh `checkupdates` run against a separate temporary sync database found **751 installed packages with updates**. A prospective full transaction resolved successfully without installation. Selected targets at check time:

| Component | Target |
| --- | --- |
| Stable kernel | `linux-cachyos 7.3.6-3` |
| LTS kernel | `linux-cachyos-lts 6.18.65-1` |
| Plasma workspace | `6.8.3-1.1` |
| NVIDIA | `620.73.04-1` |
| systemd | `262.2-1` |

The transaction includes `lib32-nvidia-utils`, `opencl-nvidia`, and `lib32-opencl-nvidia` to replace the conflicting legacy 580xx libraries and match the current NVIDIA driver series. Keep prebuilt open kernel modules; do not introduce NVIDIA DKMS.

Before installation, the staged local maintenance runner requires:

1. AC power, adequate root and boot free space, NVMe SMART health, and zero Btrfs device-error counters.
2. A new root snapshot using the existing Snapper configuration.
3. A separate `/boot` archive, since a root snapshot does not cover that filesystem.
4. Backup of package versions, local hooks, and the current camera/fingerprint library files.

It then runs a full `pacman -Syu` transaction with the three matching NVIDIA library targets. There is no partial repository upgrade, no blanket overwrite, and no automatic reboot. Post-install checks cover package-database consistency, Plasma integrity, camera library linkage, matching NVIDIA userspace versions, and stable/LTS kernel module and DKMS availability. If a check fails, keep the system running for diagnosis before rebooting.

The existing camera and fingerprint hooks **print reminders only**. They do not rebuild either customization. At this check, libcamera itself was not in the pending repository update set; libfprint was a package-release update within `1.94.100`. Do not reinstall the old SDCP fork solely because its source directory still exists.

AUR and Flatpak updates were discovered but not installed. Review the AUR build recipes and camera-related packages separately after the official repository transaction; then update Flatpaks against the final driver version. Post-reboot desktop, audio, camera streaming, fingerprint persistence, networking, and NVIDIA checks remain required before declaring a new fully working hardware baseline.

## First maintenance attempt and corrected retry

The first attempt stopped **before any package update**. Its root snapshot was created, but GNU tar returned exit 1 because `/boot/<machine-id>/limine_history` changed during the boot archive. That is a volatile Limine history file, not a demonstrated storage error. Package versions and the package log remained unchanged.

The retry excludes only `*/limine_history` from the boot archive. A self-check with test files verified that the boot configuration and kernel entry remain included. Other archive errors still stop the run.

The installed database also had two pre-existing missing dependencies: `intel-ipu6-camera-bin` required the absent `intel-ipu6-dkms-git`; `lib32-pam` required the absent `lib32-audit`. Reverse-dependency checks and a successful print-only removal resolved the affected packages into exactly two closed chains:

- Legacy Intel HAL: `icamerasrc-git`, `intel-ipu6-camera-hal-git`, `intel-ipu6-camera-bin`.
- Orphan 32-bit multimedia chain: `lib32-gst-plugins-base-libs`, `lib32-gstreamer`, `lib32-libcap`, `lib32-pam`.

No installed package outside these chains required them, and the active camera relay uses libcamera. The reviewed AUR alternatives would require extra builds and include an old libcap version constraint. The prepared retry therefore removes exactly these seven packages **after the snapshot and boot backup**, using ordinary dependency-checked `pacman -R`, before the full upgrade. This cleanup completed before the full package transaction; see the subsequent verification below. It does not remove the active libcamera pipeline, the camera DKMS fixes, Steam, or the matching 32-bit NVIDIA packages in the full update target list.

The retry also copies the last 200 maintenance-log lines into the operator's private cache on exit, avoiding another manual privileged-log handoff. Local administrative authentication is still required to start it.

## Package update verification — 2026-11-29

The package log confirms the seven-package cleanup at 2026-11-28 23:48 CET and a full `pacman -Syu` transaction completed at 23:52 CET. A later repeat of the maintenance runner stopped on already-removed legacy package names; that repeat does not mean the earlier update failed.

Verified installed versions: stable `7.3.6-3`, LTS `6.18.65-1`, RC `7.4.rc4-1`, Plasma `6.8.3-1.1`, systemd `262.2-1`, NVIDIA userspace `620.73.04-1`. The **running** kernel remains `7.2.7-1-cachyos` until reboot; the new driver has not been loaded or accepted in a fresh graphical session.

Fresh checks:

- `pacman -Dk`: no database errors.
- `pacman -Qkk plasma-workspace`: **6756 total files, 0 altered files**.
- Stable and LTS module files report NVIDIA `620.73.04`; all three camera DKMS components are installed for both kernel variants.
- The RC tree has the stock OV02C10 module rather than the patched DKMS copy. Camera support on RC `7.4` is not accepted; select stable for normal use.
- The locally built libcamera library has no unresolved shared-library dependency.
- No repository updates remained against the newly synchronized package database at check time.

The full transaction retained the three legacy NVIDIA 580xx providers despite the unqualified target names. They were upgraded within their old series and are still inconsistent with the 620 driver. A separate print-only plan explicitly qualifying `cachyos-v3/lib32-nvidia-utils`, `cachyos-v3/opencl-nvidia`, and `cachyos-v3/lib32-opencl-nvidia` selects exactly `620.73.04-1`. A small idempotent finalizer is staged for local sudo execution; it does not repeat removals or the large boot archives.

User-scope Flatpak updates completed successfully. The NVIDIA `620-73-04` user runtime extension is installed in advance of reboot. The sole user-scope app is HytaleLauncher, whose GNOME 48 runtime is flagged end-of-life by Flatpak; no arbitrary application replacement was made. System-scope Flatpaks are pending in the finalizer, together with both 64-bit and 32-bit NVIDIA 620 extensions and persistent SSH startup.

Eight AUR update candidates remain: accounts-qml-module, kwin-x11, lib32-libtirpc, lib32-mpg123, lib32-openal, lib32-orc, litehtml0.9, and wowup-cf-bin. They were not blindly built or installed. Several are no longer required by installed packages; that fact alone is not proof that manually installed applications do not use them. The current Wayland session does not need the old X11 compositor for this acceptance test.

`systemd-userdbd` still carries the earlier boot failure state. The finalizer will retest it after the systemd package update. Final NVIDIA provider correction, system Flatpaks, reboot, and actual hardware acceptance remain open. Retain existing snapshots and boot backups until those checks pass; free root space was approximately 18 GiB before the final user GPU runtime download.

## Final pre-reboot verification — 2026-11-29

The explicit repository-qualified NVIDIA transaction completed. The old 580xx providers were removed; literal installed package names now confirm all four packages at **620.73.04-1**: `nvidia-utils`, `lib32-nvidia-utils`, `opencl-nvidia`, and `lib32-opencl-nvidia`.

The finalizer completed successfully and fresh SSH checks confirmed:

- Package database: no errors.
- Plasma workspace: 6756 files, 0 altered.
- Stable and LTS module files: NVIDIA620 and the required camera DKMS components checked.
- User and system Flatpak updates completed. The system scope has no pending Flatpak updates at check time. Matching NVIDIA620 GL and GL32 extensions are installed system-wide, and the GL extension is also installed in the user scope.
- `sshd` is both enabled and active for post-reboot access.
- `systemd-userdbd` was restarted after its update; `userdbctl user` succeeded. No failed system services remain in the fresh check.
- All five Btrfs device-error counters remain zero.

The running kernel is still7.2.7 until reboot. The next acceptance test is booting **stable7.3.6**, logging into KDE, and checking the live NVIDIA driver, networking, audio, camera streaming, and fingerprint behavior. RC7.4 camera support remains unaccepted.

Root free space is now approximately **7GiB** after the updates, runtime downloads, and retained backups. After the stable boot is accepted, identify and prune redundant maintenance archives, unneeded Flatpak runtimes, and package-cache versions while retaining a verified rollback snapshot and its matching boot backup. Do not start further AUR builds before recovering adequate space. The eight AUR candidates and the HytaleLauncher GNOME48 runtime limitation remain open; this is not a fully accepted post-reboot hardware baseline yet.

## Stable reboot acceptance and cleanup preparation — 2026-11-29

The laptop rebooted successfully into **7.3.6-3-cachyos**. A local graphical session is active and key-authenticated SSH returned without manual service startup. Live `nvidia-smi` reports both NVIDIA userspace and KMD at **620.73.04**. Neither system nor user systemd units are failed. Ethernet and Wi-Fi are connected, Bluetooth is powered, and the MAX98390, OV02C10, ipu-bridge, v4l2loopback, and Samsung platform modules are loaded. PipeWire selects the internal speaker output. The local patched libcamera0.7.2 enumerates the internal sensor through its simple pipeline.

The user answered `+` to a combined question about audible speakers, the camera image, and local `fprintd-verify`. The response was explicitly interpreted in chat as confirmation of those three tests. This is user-reported acceptance, not an independently stored camera capture or fingerprint trace.

The boot journal still contains ACPI/firmware diagnostics and an old battery-threshold udev rule targeting an absent sysfs attribute. No battery or firmware settings were changed to hide those messages. RC7.4 camera support remains unaccepted; the stable and LTS module files are the supported maintenance targets.

Root free space is approximately6.8GiB. Cache inventory found8GiB in `/var/cache/pacman/pkg`,4.4GiB in user Flatpaks, and13GiB in system Flatpaks. `/var/tmp` and `/var/cache` are separate Btrfs subvolumes, so their redundant archives/cache can be reclaimed without deleting the retained root snapshots. A cache dry run selected **5.86GiB** while protecting every cached version of the installed kernel, NVIDIA, Plasma-workspace, camera, fingerprint, and loopback packages. User-scope unused Flatpak cleanup completed and removed old580/615 GPU runtimes while retaining the pinned620 extension.

A bounded cleanup helper is staged but not executed. It first validates the pre-update snapshot and boot archive and compares the retained post-update stable kernel/initramfs archive with the live boot files. It removes only the failed first attempt's duplicate boot archive, prunes the reviewed nonprotected cache candidates, and removes only unused system Flatpak runtimes. Both the pre-update and current boot archives remain. It creates a new accepted root snapshot after completion; it does not delete existing snapshots or application data.

The user explicitly authorized updating WoWUp CF from2.22.0 to2.25.5 after automatic review required specific approval for the AUR recipe's AppImage extraction. The reviewed recipe and launcher files were inspected; all four source SHA256 checks passed. `makepkg` completed as the normal user and produced `wowup-cf-bin 1:2.25.5-1`. Package SHA256: `c9c67a70afa16cbbfab542c15ee3c9d037372f5f64ef136202e9f83d8d8ae9f6`. Installation is included in the staged cleanup helper and is **still pending**. The helper was syntax-checked and refuses non-root execution.

The other seven AUR candidates remain unevaluated for installation: accounts-qml-module, kwin-x11, lib32-libtirpc, lib32-mpg123, lib32-openal, lib32-orc, and litehtml0.9. Several have no installed-package consumer; no broader orphan purge or automatic rebuild was performed. HytaleLauncher's GNOME48 runtime remains a vendor/application follow-up.

## Sources

- Live SSH command output from this maintenance session: `pacman -Q/-Qkk`, `journalctl`, `loginctl`, `dkms status`, `nvidia-smi`, `cam --list`, `nmcli`, and `checkupdates`.
- User report confirming successful graphical login after the staged recovery.
- This repository's `origin/develop` at `8fc76ae`, fetched on 2026-11-28; earlier setup notes remain historical evidence.
- [Arch pacman manual](https://man.archlinux.org/man/pacman.8.en): query/integrity and complete upgrade operations.
- [CachyOS Btrfs snapshots](https://wiki.cachyos.org/configuration/btrfs_snapshots/): snapshot-based recovery context.
