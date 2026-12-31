# VolatilisOS development status

<<<<<<< HEAD
**Status snapshot:** 21 December 2026
**Release line:** VolatilisOS **2.2 Beta — “Navy Horizon”**
**Current ISO source reference:** `chanatun-volatilis/VolatilisOS-source-code` `main` at `fc4d9d6d75ce19c99fa4d428a042c6585d9d470b`
**Scope:** Full i386 editions plus an experimental native x86-64 kernel image; **not** physical-hardware certification.

> **Current downloads:** the [21 December downloads](../downloads/2.2-beta-2026-12-21/) contain the combined 64+32-bit master, the 32-bit-only master, standalone i386 GUI and CLI ISOs, an experimental x86-64 ISO (BIOS + UEFI) and ARM64 developer images, with checksums and source provenance. See its [verification record](RELEASE_2026-12-21.md). The three ISO files tracked in the repository root are older 24 November builds from `549e6d45`.
=======
**Status snapshot:** 26 December 2026
**Release line:** VolatilisOS **2.2 Beta — “Navy Horizon”**
**Current ISO source reference:** `chanatun-volatilis/VolatilisOS-source-code` `main` at `d20c47fed1ab9c588544539c1bdf2f16754ee856`
**Scope:** Full i386 editions plus an experimental native x86-64 kernel image; **not** physical-hardware certification.

> **Current downloads:** the [26 December downloads](../downloads/2.2-beta-2026-12-26/) contain the combined 64+32-bit master, the 64-bit and 32-bit discs (both with an installer), standalone i386 GUI and CLI ISOs and ARM64 developer images, with checksums and source provenance. See the [verification record](RELEASE_2026-12-26.md). The three ISO files tracked in the repository root are older 24 November builds from `549e6d45`.
>>>>>>> eebed5bcbe9c3a2d58ef2702c91b9db6ed9d118a

> **Important distinction:** This public repository distributes prebuilt ISO files and screenshots. The separately maintained source repository is currently private. Its development status can move ahead of the prebuilt ISOs here. A capability described below is **not automatically guaranteed** to work on physical hardware; verify the particular artifact and machine.

## Full i386 system

The table below describes the established GUI/CLI system. The current i386 ISO is a later build than the 24 November archive; the table does not imply that every feature has been tested on every machine.

| Area | Source-tree status | Caveat |
| --- | --- | --- |
| Core architecture | Two independently bootable 32-bit x86 GUI/CLI kernels; core mechanisms, services, userspace, versioned syscall ABI | One CPU is used; these editions are not x86-64 or SMP kernels. Services are still privileged/ring 0, **not** a microkernel |
| Desktop | Native GUI, window management, compositing, Settings, Files, Terminal, Text Editor, many built-in utilities | Feature coverage varies by boot edition and graphics device |
| CLI | Text-first shell, commands, storage and recovery tooling | Different kernel from the GUI edition; not merely a launch option within one shared kernel |
| Storage | VFS, VLFS2, FAT16/FAT32 read/write, partition discovery and block-device layer | VLFS2 newly installed volumes may lack a journal until enabled; use throwaway disks for testing |
| Filesystem readers | ext2/3/4, exFAT, NTFS and ISO 9660 (`.iso` images) read-only paths | Do **not** rely on write support; filesystem and file-size limits apply |
| Disk interfaces | IDE/ATA, AHCI, NVMe, USB xHCI Bulk-Only mass storage and removable-media compatibility | Device support and capacity limits are driver-specific |
| USB input | USB keyboards and mice on xHCI and EHCI (USB 2.0), PS/2 mice and Synaptics packet handling; post-USB i8042 resynchronization protects installed boots | Real-laptop coverage is limited; UHCI/OHCI and unusual receivers may still need firmware compatibility paths |
| Install and recovery | BIOS installed-disk flow, GUI Setup, `vos-install --cli`, MBR/GPT inspection, alongside/erase plans, checks and boot repair | **Not certified safe for real-user disks**; UEFI installation is gated off |
| UEFI | IA32 and x64 UEFI live-boot paths have OVMF/QEMU evidence | UEFI **installation** unavailable; Secure Boot not supported |
| Networking | IPv4/IPv6, ARP, DHCP, DNS, TCP/UDP, socket and TLS implementations; multiple Ethernet drivers | Networking features are incremental; no claim of support for arbitrary physical NICs |
| Wi-Fi | Network manager, UI, security groundwork and early chipset-driver work | **Cannot currently scan/join Wi-Fi networks with the implemented hardware support** |
| Applications | Built-in editor/system tools; package-supported NetSurf browser; DoomGeneric/Freedoom and other ports | Port packaging, device support and runtime completeness vary; Doom audio and saves remain open |
| Appearance | MOD7 default plus Vista, Modern VOS, Native and Android icon themes; shared desktop/application/file icon routing | Vista and MOD7 derive from user-supplied Windows artwork with no supplied open licence; see the release notice |
| Development tooling | VScript compiler/interpreter, C/C++ components, native SDK, VPK packages, third-party port recipes; Linux/macOS Make builds and a Windows WSL 2 bridge | Not full compatibility with desktop Linux apps or their dependencies; native MSVC builds are unsupported |
| Testing | Host core/package/icon/render checks; QEMU smoke, ISO-menu, installed-input and eight-scenario installed-disk verification in the 24 November archive | The current images have separate local checks in the 5 December release notes; QEMU evidence is not physical-hardware certification |

## Native x86-64 integration

As of the 12 December build (and still in the 21 December build), the experimental x86-64 ISO boots the shared VolatilisOS desktop in long mode on both BIOS and UEFI (QEMU-tested: Files, Text Editor typing and saving, window moving). Native 64-bit ELF64 apps run in ring 3 under draft syscall ABI 1, with read-only code, a non-executable stack, per-process file descriptors and file calls (open/read/write/seek/unlink); a fault ends only the faulting app. 32-bit programs are not run on the default 64-bit disc.

The 21 December build adds: desktop widgets drawn by ring-3 programs, native programs that can start, wait for and stop their own child programs (spawn/wait/kill), a display server that restarts after a crash and supports F11 full screen, and argc/argv for programs built for draft ABI 2.

<<<<<<< HEAD
Still missing on x86-64: the installer, a native libc and sockets, environment export, fork/exec and signals, package installs, and the 32-bit-only features such as virtual terminals. It has not been tested on real hardware. See the source's `docs/architecture/x86_64/MIGRATION_STATUS.md` for the detailed migration ledger.
=======
The 26 December build adds: an installer for BIOS and UEFI (tested in QEMU), a Firefox-based web browser and 64-bit NetSurf, a native libc (musl) with sockets, VScript 3D, and MP3, AAC and `.mov` playback.

Not certified on x86-64: real hardware, Secure Boot and Wi-Fi.
>>>>>>> eebed5bcbe9c3a2d58ef2702c91b9db6ed9d118a

## Development since the 24 November archive

Source commit `df2cc1110983fc69296b5ceb2afd68665d92dcdd` was an intermediate
milestone ahead of the archived 24 November images and before the current
`3dcd4bf6` release source. The table below records that milestone's scope;
individual features still require their own runtime verification.

| Area | Later source development | Limits |
| --- | --- | --- |
| VOSCast | Opt-in browser desktop viewing over HTTP; session token, pause/stop and bounded frame rate | View-only, one client, isolated network only; no TLS or remote input |
| Device diagnostics | Settings displays PCI driver binding/probe state; live firmware USB-mouse fallback | Physical input retest remains necessary |
| Third-party apps | Native DoomGeneric/Freedoom via ABI-3 surfaces, VPK and separate WAD; see [port notes](THIRD_PARTY_SOFTWARE.md) | No complete Doom audio, multiplayer or save/load |
| Build portability | Apt-based dependency setup, pinned i686-elf cross build, C++11 host bootstrap | Full new Kali ISO build not independently verified here |
| VM display integration | Existing virtual graphics drivers and manual mode changes | Automatic host-window resizing and guest additions are not claimed |

## Boot and release readiness

Source documentation distinguishes **working emulator paths** from **verified physical hardware**. It describes BIOS/GRUB boot and disk-only BIOS installation in QEMU, and both UEFI loader variants in OVMF. An installed UEFI disk is **not** a supported installation workflow. Secure Boot is **off/unsupported**.

The source release gate reports one of:

- **NO-GO:** required evidence is missing, blocked, failed, stale or skipped;
- **PRERELEASE (VM ONLY):** required checks pass but physical hardware certification is missing or gated hardware issues remain;
- **RELEASE CANDIDATE:** required checks and real-machine preflight evidence exist, with no remaining hardware-gated defects.

For the archived 24 November upload, the required core, package, dual-kernel and smoke targets passed; ISO verification passed four scenarios, and installed-disk verification passed eight scenarios including persistence, GPT-neighbour preservation, repair, backup-kernel boot and non-target disk protection. A formal physical-hardware release-candidate claim is still not made for any image here.

## Important known limitations from the source release ledger

- **RG-1:** Fresh installed VLFS2 volumes are created without journaling by default.
- **RG-3:** Installation to, and boot from, a USB stick have not been verified.
- **RG-5:** A GPT disk extending beyond driver reachability can be reported as invalid rather than partly inaccessible; the installer refuses unsafe use.
- **RG-6:** Read-only NVMe devices may be presented as writable before the write is rejected.
- **RG-12:** The GUI's removable-file size display can show a negative size for files of 2 GiB or more.
- **Physical retest still required:** QEMU now proves independent BIOS installed boot and post-install pointer movement/clicks, but the reported HP ProBook trackpad/mouse case still needs a new real-machine retest.

These are **documented source-development issues**, not a claim that each is reproducible in the public prebuilt ISO files. No defect is considered fixed just because a patch prompt exists.

## Links and status sources

- [Public release README](../README.md) and [download/safety guide](RELEASE_AND_SAFETY.md)
- [Architecture overview](ARCHITECTURE.md)
- [Build, testing and contributor entry points](BUILD_AND_TEST.md)
- [Source repository](https://github.com/chanatun-volatilis/VolatilisOS-source-code) (access currently restricted)
- Source references for maintainers: `docs/RELEASE_GATE.md`, `docs/STORAGE_RELEASE_NOTES.md`, `docs/WIFI.md`, `docs/UEFI_BOOT_MATRIX.md`, `docs/USB_STORAGE_MATRIX.md`, and `docs/DOOM_PORT.md`.

**Please treat these status descriptions as versioned documentation, not a live capability detector.**
