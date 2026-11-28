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

## Update plan — prepared, not executed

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

No installed package outside these chains required them, and the active camera relay uses libcamera. The reviewed AUR alternatives would require extra builds and include an old libcap version constraint. The prepared retry therefore removes exactly these seven packages **after the snapshot and boot backup**, using ordinary dependency-checked `pacman -R`, before the full upgrade. This cleanup has not yet been executed. It does not remove the active libcamera pipeline, the camera DKMS fixes, Steam, or the matching 32-bit NVIDIA packages in the full update target list.

The retry also copies the last 200 maintenance-log lines into the operator's private cache on exit, avoiding another manual privileged-log handoff. Local administrative authentication is still required to start it.

## Sources

- Live SSH command output from this maintenance session: `pacman -Q/-Qkk`, `journalctl`, `loginctl`, `dkms status`, `nvidia-smi`, `cam --list`, `nmcli`, and `checkupdates`.
- User report confirming successful graphical login after the staged recovery.
- This repository's `origin/develop` at `8fc76ae`, fetched on 2026-11-28; earlier setup notes remain historical evidence.
- [Arch pacman manual](https://man.archlinux.org/man/pacman.8.en): query/integrity and complete upgrade operations.
- [CachyOS Btrfs snapshots](https://wiki.cachyos.org/configuration/btrfs_snapshots/): snapshot-based recovery context.
