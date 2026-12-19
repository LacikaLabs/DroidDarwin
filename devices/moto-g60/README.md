# Motorola Moto G60

**Status: research target only — not supported yet.**

DroidDarwin's first planned device target is the Motorola Moto G60.

## Known starting point

- SoC family: Qualcomm Snapdragon 732G
- CPU architecture: ARM64
- GPU family: Qualcomm Adreno (exact variant and driver requirements to verify)

## Required device facts

Before writing device-specific boot or kernel code, record:

- Exact model number and codename
- Board / platform identifiers
- Bootloader and firmware versions
- RAM and storage configuration
- Partition layout and boot image format
- Device tree and kernel source matching the installed firmware
- Display, touch, storage, USB, audio, Wi-Fi, Bluetooth, sensor, and power IC identifiers
- Verified recovery procedure and available debug console

## Safety

Do not flash experimental firmware or overwrite boot-related partitions based on assumptions. Keep a known-good stock firmware package and verify the recovery path first.

## Status tracking

| Area | Status |
|---|---|
| Hardware inventory | Not started |
| Boot-chain analysis | Not started |
| UEFI feasibility | Not started |
| XNU platform feasibility | Not started |
| Console bring-up | Not started |
| Peripheral drivers | Not started |
| Darwin userspace | Not started |

Update this table only when supported by evidence.
