# DroidDarwin architecture

## Status

This document describes the intended architecture. It is not a claim that the boot chain, XNU port, drivers, or Darwin userspace currently work on any Android device.

## Design principles

- Preserve upstream source history and license notices.
- Keep device-specific code separate from generic ARM64 work.
- Make hardware support evidence-based: record the source, implementation, and test result for every claimed feature.
- Never overwrite a device's boot chain or flash experimental images without a verified recovery path.

## Intended boot flow

```text
Qualcomm device firmware
        |
Existing device boot chain / documented entry path
        |
DroidDarwin UEFI or loader (implementation TBD)
        |
ARM64 XNU platform bring-up (major work required)
        |
Platform drivers and interrupt / timer / memory support
        |
Darwin userspace (separate compatibility and packaging work)
```

The exact entry path must be established from the Moto G60 bootloader, firmware, partition layout, and available UEFI work. Do not assume that a generic UEFI image can boot on this device.

## Layers

### Boot and firmware

Investigate the device's actual boot ROM, bootloader stages, verified-boot constraints, firmware interfaces, and any existing UEFI implementation. Document a safe, reversible test method before attempting boot experiments.

### XNU

Start from a pinned, identifiable upstream XNU revision. Determine which existing ARM64 platform code can be reused and which Apple-specific assumptions need adaptation. A successful compile is not equivalent to a bootable kernel.

### Platform support

The minimum platform bring-up work includes memory map discovery, page tables and MMU setup, exception vectors, interrupt controller, timers, CPU topology, cache coherency, and console output. These are prerequisites for higher-level peripherals.

### Device drivers

Track display, GPU, touch, storage, USB, audio, Wi-Fi, Bluetooth, charging, and power management as separate work items. Do not mark a component supported until it has a documented implementation and test.

### Darwin userspace

Kernel boot and a usable Darwin environment are separate milestones. Userspace needs a compatible set of binaries, libraries, launch services, filesystems, and device interfaces. Availability and licensing of each component must be reviewed independently.

## First target

Motorola Moto G60 (Qualcomm Snapdragon 732G / SM7150 family) is the initial research target. Exact board identifiers, memory configuration, firmware versions, and peripheral variants must be recorded before implementation.

## Out of scope for the initial milestone

- Claiming iOS application compatibility.
- Claiming full iOS or macOS support.
- Replacing Android as the daily operating system.
- Shipping flashable images before recovery and device-specific validation exist.
