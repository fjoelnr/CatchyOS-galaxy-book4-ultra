# CachyOS on Samsung Galaxy Book 4 Ultra (NP960XGL-XG1DE)

Practical hardware fixes and field notes for running CachyOS Linux on the Samsung Galaxy Book 4 Ultra.

This repository focuses on one concrete machine variant: `NP960XGL-XG1DE`. It documents what already works, what still needs work, and which patches or workarounds are currently required.

> Inspired by [fedora-galaxy-book4-ultra](https://github.com/regiscaio/fedora-galaxy-book4-ultra), but tailored to CachyOS and this exact hardware target.

## Scope

- Audio and speaker bring-up
- Fingerprint sensor support
- NVIDIA setup and known pitfalls
- Camera/kernel patching status
- Reproducible setup notes for this laptop model

Out of scope:

- Generic Linux laptop tuning unrelated to this device
- Unsupported distro-specific variants beyond CachyOS
- Claims for untested Galaxy Book 4 Ultra SKUs

## Hardware

| Component | Spec |
| --- | --- |
| CPU | Intel Core Ultra 9 185H (Meteor Lake) |
| GPU | Intel Arc (iGPU) + NVIDIA GeForce RTX 4070 Laptop |
| RAM | 32 GB LPDDR5X |
| Storage | 1 TB NVMe PCIe Gen4 |
| Display | 16" WQXGA+ AMOLED 2880x1800 |
| Audio | Realtek ALC298 + 4x Maxim MAX98390 amps |
| Camera | OmniVision OV02C10 (Intel IPU6 MIPI) |
| Fingerprint | LighTuning ETU905A80-E (`1c7a:05a1`) |
| WiFi | Intel Wi-Fi 6E AX211 |
| Bluetooth | Intel AX211 |

## Status

| Feature | Status | Notes |
| --- | --- | --- |
| Internal speakers | Working | Requires `linux-cachyos` ≥ 7.0 (stable) or `linux-cachyos-rc` |
| NVIDIA RTX 4070 | Working | Use open kernel modules, no DKMS |
| Intel Arc iGPU | Working | Out of the box |
| WiFi | Working | Out of the box |
| Bluetooth | Working | Out of the box |
| Fingerprint (sudo) | Working | Requires patched `libfprint` |
| Camera | Working | Requires DKMS patches + libcamera built from source |
| Platform features | Working | `samsung-galaxybook` exposes backlight, profiles, battery threshold, firmware attributes |
| Thunderbolt/USB4 | Untested | No verified notes yet |

## Quick Start

### 1. Update to kernel 7.1

Linux 7.1 stable is in `linux-cachyos` as of July 2026. The default CachyOS
kernel includes the speaker fix — no RC kernel required.

```bash
sudo pacman -Syu
```

If you previously ran the RC kernel specifically for audio, you can now switch back
to `linux-cachyos` stable and remove the RC kernel if desired:

```bash
sudo pacman -Rns linux-cachyos-rc linux-cachyos-rc-headers linux-cachyos-rc-nvidia-open
```

### 2. Remove conflicting speaker DKMS if present

```bash
sudo dkms remove max98390-hda/1.0 --all
sudo pacman -Rns max98390-hda
```

### 3. Install NVIDIA open kernel modules

```bash
sudo pacman -S \
  linux-cachyos-nvidia-open \
  linux-cachyos-lts-nvidia-open
```

### 4. Verify fingerprint support before applying the historical workaround

Run from the laptop's active local session:

```bash
fprintd-list "$USER"
fprintd-verify
```

Repeat verification after reboot. The 2026-11-29 field check used unmodified
`libfprint 1.94.100-2.1`; the user reported a successful post-reboot test. Keep a
working current library. Review the dated [fingerprint notes](fingerprint/README.md)
before using the older SDCP fork.

### 5. Review the component docs

- [Audio](audio/README.md)
- [Fingerprint](fingerprint/README.md)
- [Camera](camera/README.md)
- [NVIDIA](nvidia/README.md)
- [Platform features](platform/README.md)
- [Kernel / OV02C10 patch](kernel/README.md)
- [Current repo status](docs/STATUS.md)

## Verification

Use [docs/verification.md](docs/verification.md) after kernel, driver, or package changes to quickly retest the machine baseline.

## Repository Layout

```text
audio/         Speaker/audio fix notes
camera/        Camera status and current blockers
fingerprint/   SDCP/libfprint workaround
kernel/        Kernel notes and OV02C10 patch
nvidia/        NVIDIA installation guidance
platform/      samsung-galaxybook platform-driver features
docs/          Project overview and operations notes
```

## Known Gaps

- Camera works via `simple` pipeline; the IPU6 hardware pipeline (`ipu6`) remains unsupported due to V4L2 routing API incompatibilities.
- `CameraSensorHelperOv02c10` is not yet in upstream libcamera — manual source build required after any `libcamera` system update.
- Speaker fix not in mainline Linux 7.0 (thesofproject/linux PR #5616 was closed; patches need submission via linux-sound@vger.kernel.org) — CachyOS carries them as downstream patches.
- Thunderbolt/USB4 is not yet documented.
- Suspend/resume and long-term stability notes are still thin.
- The repository still needs more polished hardware test logs across kernel upgrades.

## Audience

This repository is useful for:

- owners of the same Samsung laptop model
- Linux users testing CachyOS on recent Intel + NVIDIA hybrid laptops
- contributors who want to upstream or document working fixes

## Current Baseline

Verified running baseline on 2026-11-29: stable `7.3.6-3-cachyos`, Plasma
`6.8.3-1.1`, and loaded NVIDIA `620.73.04` with matching 32-bit/OpenCL libraries.
SSH, Ethernet/Wi-Fi, and service health were checked live. The user replied `+`
to a combined speaker/camera/fingerprint checklist; this is recorded as user
confirmation rather than an independently recorded camera stream or biometric trace.

Latest field check: [2026-11-28 recovery and maintenance](docs/maintenance-2026-11-28.md). Plasma login was restored and the full repository update installed (stable kernel 7.3.6 / Plasma 6.8.3); NVIDIA 620 alignment, Flatpak updates, and the stable-kernel reboot are verified; the authorized WoWUp 2.25.5 update and bounded cleanup are complete, with19 GiB free and verified rollback pairs retained. The July baseline below is historical.

- Tested on `linux-cachyos` `7.1.2-3` / `linux-cachyos-rc` `7.2.rc1-2` (July 2026)
- KDE Plasma `6.7.2`, NVIDIA driver `610`, Mesa `26.1.3`
- Speaker fix: in `linux-cachyos` stable since 7.0 — RC kernel no longer required
- Camera: working via DKMS patches + libcamera `v0.7.1` built from source; `CameraSensorHelperOv02c10` still absent from upstream libcamera
- Fingerprint workaround uses an SDCP-capable `libfprint` fork ([MR #146](https://gitlab.freedesktop.org/libfprint/libfprint/-/merge_requests/146) still unmerged upstream)
- Platform controls work through the upstream `samsung-galaxybook` kernel driver
- MAX98390 audio patches still not in mainline Linux 7.1 — CachyOS carries them as downstream patches

## Contributing

Contributions should prefer evidence over guesses:

- include exact kernel/package versions
- state whether the test was performed on `NP960XGL-XG1DE`
- document expected and actual behavior
- keep distro-specific commands explicit

For repository conventions and agent-oriented structure, see [AGENTS.md](AGENTS.md).
