# DroidDarwin bring-up plan

This is a research checklist. Items remain incomplete until evidence is added.

## Phase 0 — Repository and source provenance

- [ ] Record the upstream XNU repository URL, exact revision, and license.
- [ ] Record all external projects and their licenses in a third-party notice.
- [ ] Decide whether upstream sources are referenced as submodules, manifests, or reproducible fetch scripts.
- [ ] Add contribution and build-environment documentation.

## Phase 1 — Moto G60 hardware inventory

- [ ] Record exact model / codename / board identifiers from the device.
- [ ] Record SoC and board revision.
- [ ] Document bootloader state, firmware version, partition map, and verified-boot state.
- [ ] Identify available serial / UART console options and safe recovery procedure.
- [ ] Inventory RAM, storage, display, touch, USB, audio, Wi-Fi, Bluetooth, sensors, and power components.
- [ ] Collect existing Linux device tree and kernel configuration as reference material.

## Phase 2 — Boot research

- [ ] Map the actual boot chain and supported image formats.
- [ ] Inspect existing UEFI projects for the exact device and SoC family.
- [ ] Determine whether an EFI application can be launched safely on the target.
- [ ] Establish a non-destructive test and recovery workflow.
- [ ] Produce a minimal diagnostic EFI application before attempting XNU.

## Phase 3 — XNU feasibility

- [ ] Pin an upstream XNU revision.
- [ ] Audit ARM64 architecture support and platform-specific dependencies.
- [ ] Identify required low-level platform interfaces.
- [ ] Build only in a reproducible host environment.
- [ ] Document compile failures and missing platform pieces.
- [ ] Do not describe a generic ARM64 build as Moto G60 support.

## Phase 4 — Minimal platform bring-up

- [ ] Establish a reliable early console.
- [ ] Validate memory map and memory allocator assumptions.
- [ ] Bring up exception handling.
- [ ] Bring up timer and interrupt controller.
- [ ] Validate secondary CPU startup and coherency.
- [ ] Establish stable kernel diagnostics.

## Phase 5 — Peripherals and userspace

- [ ] Storage and filesystem access.
- [ ] Display and framebuffer / graphics path.
- [ ] Touch input.
- [ ] USB.
- [ ] Audio.
- [ ] Networking.
- [ ] Power, charging, and thermal management.
- [ ] Darwin userspace packaging and service startup.

## Evidence standard

Every completed item should link to a commit, source file, build log, boot log, test report, or reproducible procedure. Planned, researched, implemented, and tested are distinct statuses.
