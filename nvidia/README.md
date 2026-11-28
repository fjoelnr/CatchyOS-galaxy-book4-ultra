# NVIDIA RTX 4070 Laptop

## Status: working — live check 2026-11-29

Verified after reboot into `7.3.6-3-cachyos`: `nvidia-smi` reports both userspace and
loaded kernel driver `620.73.04`. NVIDIA package files for the LTS kernel were also
checked; the LTS kernel was not separately booted during this acceptance test.

The earlier installation mixed a 615 driver with 580xx 32-bit/OpenCL libraries.
An unqualified update retained those legacy providers. For this machine's configured
v3 repositories, select the real packages explicitly and keep the full transaction:

```bash
sudo pacman -Syu cachyos-v3/lib32-nvidia-utils \
  cachyos-v3/opencl-nvidia cachyos-v3/lib32-opencl-nvidia
```

Review the replacement prompts for the three 580xx packages. Verify literal package
names, not just virtual provides:

```bash
pacman -Q | grep -E '^(nvidia-utils|lib32-nvidia-utils|opencl-nvidia|lib32-opencl-nvidia) '
nvidia-smi
```

All four libraries must match the installed driver's release. The original notes
below describe the prebuilt-open-module setup; see the [field report](../docs/maintenance-2026-11-28.md).

The RTX 4070 Laptop GPU works out of the box with the prebuilt open kernel modules from
the CachyOS repositories. No DKMS required.

## Root Cause (common pitfall)

The `nvidia-dkms` / `nvidia-580xx-dkms` packages fail to compile against
`linux-cachyos-rc` (7.0-rc3) because of incompatible kernel API changes. They also
break other kernel variants' initramfs if referenced in `/etc/mkinitcpio.d/`.

**Do not use DKMS NVIDIA packages on this machine.**

## Fix

Install the prebuilt open modules for all kernels you use:

```bash
sudo pacman -S \
    linux-cachyos-rc-nvidia-open \
    linux-cachyos-nvidia-open \
    linux-cachyos-lts-nvidia-open
```

On the verified 2026-11-29 baseline these packages ship driver **620.73.04** built against their respective kernels; exact versions change with full upgrades.

### Verify

```bash
nvidia-smi
```

Expected output identifies the RTX 4070 Laptop and matching userspace/kernel driver versions. The 2026-11-29 report showed driver 620.73.04 and CUDA UMD 13.5.

## Power Management

Prime offloading works normally. The iGPU (Intel Arc) handles display output;
the RTX 4070 is used on demand.

```bash
# Run an application on the dGPU
__NV_PRIME_RENDER_OFFLOAD=1 __GLX_VENDOR_LIBRARY_NAME=nvidia <app>

# Or via prime-run
prime-run <app>
```

## Technical Details

- GPU: NVIDIA GeForce RTX 4070 Laptop (AD106M)
- Verified driver: 620.73.04 (open kernel modules, 2026-11-29)
- Packages: `linux-cachyos-rc-nvidia-open`, `linux-cachyos-nvidia-open`, `linux-cachyos-lts-nvidia-open`
- Driver report: CUDA UMD 13.5 (2026-11-29)
- Display: handled by Intel Arc iGPU (PRIME offload setup)
