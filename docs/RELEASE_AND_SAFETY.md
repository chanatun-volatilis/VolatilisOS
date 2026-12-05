# Downloads, installer safety and release notes

**Public binary line:** VolatilisOS 2.2 Beta — “Navy Horizon”.
**Current release source:** private `VolatilisOS-source-code` commit `3dcd4bf69c243cb9969828808574c6beb9f29798` (5 December 2026).
**Archived root files:** source commit `549e6d454157675664eeb416975f50d8742b29f4` (24 November 2026).

The current downloads are fixed [GitHub Release assets](https://github.com/chanatun-volatilis/VolatilisOS/releases/tag/vos-build-3dcd4bf69c243cb9969828808574c6beb9f29798), with `BUILD-INFO` and `SHA256SUMS`. They do not automatically pick up new source changes. The older ISO files in the repository root are retained as an archive; their checksums remain in [README.md](../README.md).

## Choose a download

| Current release asset | Recommended use |
| --- | --- |
| [VolatilisOS-i386.iso](https://github.com/chanatun-volatilis/VolatilisOS/releases/download/vos-build-3dcd4bf69c243cb9969828808574c6beb9f29798/VolatilisOS-i386.iso) | Boot the full 32-bit GUI or CLI edition, or choose an installer mode |
| [VolatilisOS-x86_64-experimental.iso](https://github.com/chanatun-volatilis/VolatilisOS/releases/download/vos-build-3dcd4bf69c243cb9969828808574c6beb9f29798/VolatilisOS-x86_64-experimental.iso) | Preview the native 64-bit BIOS kernel and ELF64 probes; **no desktop or installer** |

For the least risky first experience, use a new virtual machine with no host disks attached. An ISO boot alone does not mean an installation has taken place.

## Verify what you downloaded

Download [SHA256SUMS](https://github.com/chanatun-volatilis/VolatilisOS/releases/download/vos-build-3dcd4bf69c243cb9969828808574c6beb9f29798/SHA256SUMS) and both ISO assets into one directory, then run:

```sh
sha256sum -c SHA256SUMS          # Linux
shasum -a 256 -c SHA256SUMS     # macOS
```

The release's `BUILD-INFO` names the source commit. Checksums detect unexpected changes or corruption relative to the published values; they are not a digital signature or a guarantee of safety. The older repository-root downloads have separate checksums in [README.md](../README.md).

## Try it in QEMU

```sh
qemu-system-i386 -m 1024 -cdrom VolatilisOS-i386.iso -boot d
qemu-system-x86_64 -m 256 -cdrom VolatilisOS-x86_64-experimental.iso -boot d
```

The GUI and CLI are **separate 32-bit kernels**. The i386 image selects between them at boot. The x86-64 image is a separate kernel preview. A legacy-BIOS VM profile is the conservative starting point. Physical hardware support is selective and may differ from QEMU.

## About installation

The development tree has a BIOS-first installer with explicit target selection, confirmation, partition safety mechanisms and QEMU tests. That does **not** certify installation on real disks or the same behavior in every published ISO.

The master and standalone CLI boot menus include **Command-Line Installation**.
From an ordinary CLI boot, `vos-install --cli` opens the same frontend. It
reuses the established installer backend rather than implementing separate
sector-writing logic. See [Command-line installation](CLI_INSTALLER.md).

**Never test the installer on a disk containing important data.** If you experiment with installation, use a new blank disposable VM disk, confirm the displayed target and all planned writes, and keep original VM images or snapshots backed up. Do not point the OS at an entire host device such as `/dev/sda` or a host NVMe namespace.

- **BIOS installer:** development code has installed-disk/QEMU evidence; physical boot after installation remains under active verification.
- **UEFI live boot:** has OVMF/QEMU evidence in the development tree, but do not assume every public image carries that boot path.
- **UEFI installer:** gated off, not a supported way to install.
- **Secure Boot:** not supported with the unsigned UEFI loaders.
- **USB-stick installation:** not release-certified; using USB mass storage as a file device is not the same as installing to and booting from it.
- **Writable external filesystems:** ext2/3/4, exFAT and NTFS remain read-only in development implementation.

## Input compatibility

These images move firmware USB ownership to the native controller before a
second i8042 reset and then enable VM absolute-pointer and USB HID input. QEMU
checks proved PS/2-only and EHCI USB-mouse movement and clicks after booting an
installed disk with no ISO attached. Synaptics packet tests cover pressure,
motion, tapping and scrolling. This is stronger regression evidence, not a
guarantee for every laptop; keep the installation media and a USB keyboard
available for the first physical retest.

## Artwork provenance

The Vista and MOD7 selectable icon themes are derivatives of user-supplied
Windows icon archives. Those archives contained no licence or redistribution
notice. The project records their provenance and does not claim the artwork as
original VolatilisOS work or as open-source. Download availability does not
grant permission to redistribute individual artwork or extracted assets.

The source project's release gate uses **NO-GO**, **PRERELEASE (VM ONLY)** and **RELEASE CANDIDATE**. The documented QEMU checks for this upload passed, but a formal physical-hardware release-candidate decision was not generated; this page does not claim one.

## Reporting a problem

Please include the specific ISO filename and its checksum, VM software/version, BIOS vs UEFI firmware, amount of RAM, exact action, error/screenshot and whether a disposable virtual disk was attached. If building from source, add the source commit hash, compiler toolchain and actual test output. Never upload passwords, private data, or a disk image containing personal files.

More context: [Current feature status](CURRENT_STATUS.md), [Architecture](ARCHITECTURE.md), and [Build/test guide](BUILD_AND_TEST.md).
