# VolatilisOS architecture overview

Paths refer to the VolatilisOS development source repository, which requires source access. The release notes record what has been tested in the published images. [26 December release notes](RELEASE_2026-12-26.md)

## Kernel and interfaces

The main PC boot paths share kernel facilities across the desktop, console
and recovery sessions. The native x86-64 and i386 targets build their own
kernel binaries. The i386 release build also carries a legacy text rescue
kernel. ARM64 QEMU virt and Raspberry Pi 3/4 have diagnostic kernels with
serial output.

```text
                  Architecture-specific boot
                              |
                             src/
                kernel + drivers + filesystems
                     networking + runtime
                         /          \
                  CLI / VScript      VDE session
                                     /         \
                             Modern-Native    Retro-Lite
```

The arrows indicate source responsibilities, not an exact boot or memory-initialization sequence.

### Privilege model

`src/kernel/core/` owns CPU, interrupt, memory, process and scheduler behavior.
`src/kernel/services/` coordinates storage, consoles, devices, networking and
applications in the privileged kernel address space.

Userspace programs use ELF loading, a shared/versioned system-call ABI and the supported libc/SDK. Not every GUI built-in app is a ring-3 userspace program.

## Where source files live now

| Source directory | Responsibility |
| --- | --- |
| `src/kernel/`, `src/include/vos/` | Kernel internals and public ABI |
| `src/boot/`, `boot/` | Boot code, firmware configuration and GRUB menus |
| `src/drivers/` | Storage, display, input, audio and network devices |
| `src/filesystem/`, `src/networking/` | Filesystems, block I/O and network protocols |
| `src/graphics/`, `src/libraries/` | Rendering, fonts, codecs and shared libraries |
| `src/userspace/`, `src/vscript/` | Programs, libc, VScript compiler and interpreter |
| `src/installer/` | Installer frontends, disk layout and shared installation code |
| `packages/` | Source-package manifests, VDE components and applications |
| `config/build/` | Build policy, architecture targets and ISO edition manifest |
| `tools/`, `tests/`, `scripts/`, `ports/` | QA, SDK, utilities, external ports and packaging |

### VDE and packages

Modern-Native is the default desktop. Retro-Lite is selectable and shares
Modern-Native's window manager and driver stack. From the console,
`vde list` lists both, `vde switch retro` changes the live session, and
`vde set-default retro` stores the next startup choice. Use `classic` for
Modern-Native. The integrated desktop shells still run in the kernel. Native
ring-3 desktop components have separate source-package manifests.

VPK tracks installed packages and dependencies. Offline build profiles stage
architecture-compatible packages and their local index before making a disc.
Source-package manifests also describe target ABI, dependencies and runtime
paths. Integrated facilities, including the boot kernel and its built-in
drivers, ship with the relevant architecture image.

## Subsystem notes

**Boot:** A master ISO selects GUI/CLI live boot and graphical/command-line installation through GRUB. The supported installed-disk path is BIOS-first and has QEMU boot/persistence evidence. UEFI live boot can work under OVMF; UEFI installation and Secure Boot are not release-ready.

**Storage:** The block layer exposes disk capabilities and 512-byte compatibility sector operations; partition code validates MBR/GPT and filesystem code provides VFS mounts. Disk writes, cache barriers and installer planning are safety-critical. Larger disks and native 4 KiB media require explicit supported paths and bounds checks.

**Desktop:** The window manager, compositor, graphics/card layers and built-in applications are independently organized. The current desktop is not simply a fixed 640×480 16-colour framebuffer: supported modes and rendering formats vary with virtual graphics adapters and firmware framebuffers. One role-based icon manager serves the desktop and applications across the selectable themes.

**Input:** PS/2, Synaptics, VirtualBox/VMware absolute-pointer and USB HID paths feed the shared pointer state. Firmware USB handoff is followed by an i8042 resynchronization before VM and USB pointer protocols are enabled, preventing partial firmware-emulated packets from poisoning an installed boot.

**Network:** Ethernet/TCP/IP functionality and TLS are present; the request system can schedule compatible work concurrently. Wireless UI and security code do not imply a working radio driver. NetSurf is a third-party browser port packaged through the OS's application system.

**Toolchains:** C and freestanding kernel C++ coexist. VScript has an interpreter and an independent compiler path. The SDK and `ports/` support select third-party programs; they do not amount to binary compatibility with Linux or Windows.

## Boundaries worth preserving

- There is currently **one active CPU** in the supported VM profile, not an SMP kernel.
- Hardware implementations vary by edition and class. One working emulator is not universal hardware support.
- Read-only filesystem adapters should never be described as writable.
- User ABI compatibility requires care when changing shared interfaces.
- Never claim a working UEFI installer, signed Secure Boot, or physical-disk installation safety without matching tests.

For reproducible work and evidence, see [Build and test](BUILD_AND_TEST.md), [Current status](CURRENT_STATUS.md), and the private source's `docs/architecture/` references (for maintainers with access).
