# CachyOS recovery and maintenance — 2026-11-28/29

## Accepted result

The Samsung Galaxy Book 4 Ultra (960XGL family) boots into its stable kernel and KDE again. The operating-system update, NVIDIA library alignment, Flatpak updates, and the explicitly approved WoWUp update are installed. The final root filesystem has **19 GiB free**, compared with approximately 7 GiB before cleanup.

| Component | Verified result |
| --- | --- |
| Running stable kernel | `7.3.6-3-cachyos` after reboot |
| KDE Plasma workspace | `6.8.3-1.1`; 6756 files checked, 0 altered |
| NVIDIA RTX4070 | Loaded KMD and userspace `620.73.04`; live `nvidia-smi` succeeds |
| NVIDIA libraries | Literal `nvidia-utils`, `lib32-nvidia-utils`, `opencl-nvidia`, `lib32-opencl-nvidia` all `620.73.04-1` |
| Package database | `pacman -Dk`: no errors |
| Services | No failed system or user units in the final check |
| SSH | Enabled and active; key-authenticated access returned automatically after reboot |
| Networking | Ethernet and Wi-Fi connected; Bluetooth powered |
| Audio | MAX98390 modules loaded, internal speaker selected; positive user report |
| Camera | Patched `libcamera v0.7.2+dirty`, OV02C10 enumerated via `simple`; positive user image report |
| Fingerprint | Unmodified distribution `libfprint 1.94.100-2.1`,71 files checked, 0 altered; positive user report |
| WoWUp CF | `1:2.25.5-1`; 305 files checked, 0 altered |
| Repository updates | None pending against the synchronized official package databases at final check |
| Flatpaks | User and system updates completed; matching NVIDIA 620 GL/GL32 extensions retained |

The user answered `+` to a combined question about speakers, the camera image, and local `fprintd-verify`; this was explicitly interpreted in chat as a positive result for all three. Those tests are **user-reported**, distinct from the SSH observations. No camera frame or independent biometric trace was collected. WoWUp's package installation was verified; the agent did not launch its GUI.

## Login failure and recovery

The graphical login appeared but could not launch the Wayland session; text-console login worked. `plasmalogin` reported an invalid entry and no command in `/usr/share/wayland-sessions/plasma.desktop`. That file contained 3909 NUL bytes. Selected Breeze metadata and avatar files were also entirely zero-filled, and `pacman -Qkk plasma-workspace` reported 145 altered files.

The local `plasma-workspace` package's `desc` and `files` records were empty. This explains why querying ownership did not identify the damaged session file. The exact installed `6.7.5-1.1` package and detached signature were available in the cache. Recovery checked the archive and signature, backed up existing files and metadata, checked that no archive path belonged to another installed package, and reinstalled only that exact package. Its overwrite exception was specific to this damaged ownership record and is not a general repair command.

After recovery, the user could log into KDE. The restored old release passed its full file check; the subsequently upgraded release also passed. **The cause of the zero-filled files remains unknown.** NVMe SMART passed with no critical warning or media errors, and all five Btrfs device-error counters were zero before maintenance and again at final acceptance.

## Upgrade decisions

The fresh initial `checkupdates` run used a separate temporary sync database and found 751 outdated official packages. Full upgrades installed stable 7.3.6, LTS 6.18.65, RC 7.4rc4, Plasma 6.8.3, systemd 262.2, and NVIDIA 620.

The old installation mixed NVIDIA 615 with legacy 580xx 32-bit/OpenCL packages. An unqualified update retained those virtual providers in the old series. Explicit real package targets from this machine's configured v3 repository corrected the mismatch:

```bash
sudo pacman -Syu cachyos-v3/lib32-nvidia-utils \
  cachyos-v3/opencl-nvidia cachyos-v3/lib32-opencl-nvidia
```

The three 580xx replacement prompts were reviewed. Validate the **literal installed names** with `pacman -Q`, as querying a virtual provide can return a legacy provider. Keep prebuilt open NVIDIA modules matched to the kernel; do not introduce NVIDIA DKMS as part of this machine's normal maintenance.

Two pre-existing broken dependency chains were removed with ordinary dependency-checked `pacman -R` after backup:

- Old Intel HAL path: `icamerasrc-git`, `intel-ipu6-camera-hal-git`, `intel-ipu6-camera-bin`.
- Orphan 32-bit multimedia chain: `lib32-gst-plugins-base-libs`, `lib32-gstreamer`, `lib32-libcap`, `lib32-pam`.

No installed package outside those chains required them. The active camera relay uses libcamera, and the current camera DKMS fixes were retained. The database is now consistent. No broad recursive orphan purge was performed.

The libcamera source build was preserved. Its package-file differences are expected and are not evidence of the Plasma corruption. Camera and fingerprint pacman hooks only print reminders; they do not rebuild custom libraries. The functioning current fingerprint library matches the distribution package, so the old SDCP fork was not blindly reinstalled. This local observation does not establish any upstream merge status.

`systemd-userdbd` initially failed with worker-rate/start-limit messages. After its package update and service restart, `userdbctl user` succeeded; it also remained healthy after reboot.

## Hardware boundaries

Stable 7.3.6 is the live accepted kernel. LTS 6.18.65 has the NVIDIA 620 and OV02C10/ipu-bridge/v4l2loopback module files checked, but was not separately boot-tested in this session. RC 7.4 lacks the patched OV02C10 DKMS override and is **not an accepted camera baseline**.

The camera still emits crop/property warnings during enumeration. Boot logs also contain ACPI/firmware diagnostics and an old battery-threshold udev rule targeting an absent sysfs attribute. Firmware and battery settings were not changed during this maintenance. Suspend/resume, Thunderbolt/USB4, and sustained PRIME workloads were not newly accepted.

## Backups and space cleanup

A root snapshot alone does not cover the separate `/boot` filesystem. Boot archives were therefore retained alongside root snapshots. The first archive attempt stopped because Limine updated its `limine_history` file during reading; the corrected archive excludes only that volatile history file. Other tar errors remain fatal. A self-check confirmed that the boot configuration and kernel entries remain included.

Retained local rollback pairs:

| Root snapshot | Matching boot archive | Validation |
| --- | --- | --- |
|134, before the main upgrade | `/var/tmp/cachyos-maintenance.1nOZSx0t/boot-before.tar` | Read-only snapshot exists; archive lists Limine configuration, stable kernel, and initramfs |
|144, accepted post-reboot state | `/var/tmp/cachyos-maintenance.GBXXIgPh/boot-before.tar` | Stable kernel and initramfs hashes match live boot files; accepted snapshot number recorded with archive |

The `/var/tmp` archives are local rollback artifacts subject to system housekeeping; copy them to durable storage if longer retention is required. Existing snapshots and both verified boot archives were retained at acceptance.

Cleanup removed only the failed first attempt's duplicate 2.2 GiB boot archive, **5.86 GiB of cached package archives**, and unused Flatpak runtimes. `/var/tmp` and `/var/cache` are separate Btrfs subvolumes. Every cached version of installed kernels, NVIDIA, Plasma-workspace, camera, fingerprint, and loopback packages was protected. Application data was not purged. Pinned NVIDIA 620 Flatpak extensions remain installed. Free root space is now19 GiB; `/boot` has6 GiB free.

## WoWUp and remaining follow-ups

The user explicitly approved the WoWUp CF update. Its AUR recipe and launcher files were reviewed, all four SHA256 source checks passed, and `makepkg` ran as the normal user. The resulting package was checked again before installation: SHA256 `c9c67a70afa16cbbfab542c15ee3c9d037372f5f64ef136202e9f83d8d8ae9f6`. The installed release is 2.25.5 and its package file check is clean.

Seven other AUR update candidates were left as separate follow-ups: accounts-qml-module, kwin-x11, lib32-libtirpc, lib32-mpg123, lib32-openal, lib32-orc, and litehtml0.9. Several have no installed-package consumer; no assumption was made about manually installed software, and they were neither blindly rebuilt nor removed. HytaleLauncher still depends on its vendor's GNOME 48 runtime, which Flatpak flags end-of-life; its runtime branch was not changed independently of the application.

## Evidence and references

- Live SSH checks: `uname`, `nvidia-smi`, `loginctl`, `systemctl`, `pacman -Q/-Qkk/-Dk/-Qu`, `dkms status`, `cam --list`, `wpctl`, `nmcli`, `bluetoothctl`, and `df`.
- Administrative maintenance logs, SMART output, Btrfs counters, package transaction log, source checks, and archive validation.
- User's reboot report and combined hardware-test response, distinguished from direct observations above.
- Repository baseline `origin/develop` at `8fc76ae` fetched before maintenance; earlier setup notes remain historical evidence.
- [Arch pacman manual](https://man.archlinux.org/man/pacman.8.en) and [CachyOS Btrfs snapshots](https://wiki.cachyos.org/configuration/btrfs_snapshots/).
