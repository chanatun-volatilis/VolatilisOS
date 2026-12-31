# VolatilisOS architecture overview

<<<<<<< HEAD
This is a short, public-facing tour of the source layout at `VolatilisOS-source-code` commit `3dcd4bf69c243cb9969828808574c6beb9f29798` (5 December 2026). Source access may be restricted. Paths refer to the **source repository**, not the prebuilt-binary repository you are reading.

## Two editions, two kernels

VolatilisOS builds separate **GUI** and **CLI** i686/ELF32 kernels. They share selected implementation code, a versioned user ABI and common subsystems, but have different entrypoints, private adapters and boot initialization. They are two boot personalities, **not** one kernel toggling the desktop on and off.

The source also builds a **separate experimental native x86-64 kernel** in `kernel/arch/x86_64/`. It has its own BIOS ISO, early memory and interrupt paths, ring-3 ELF64 probes, draft syscalls and a small staged SDK. It does **not** yet run the GUI/CLI desktop editions, a general installed system or Linux applications. The `make` default on source `main` selects this x86-64 kernel; `make ARCH=i386 ...` selects the full GUI/CLI system.

```text
boot/ (BIOS, GRUB/Multiboot, UEFI experiments)
    |
    +-- kernel/core/init/gui/ ---> GUI kernel
    |
    +-- kernel/core/init/cli/ ---> CLI kernel
                                    |
                     common ownership layers
             kernel/core/ + kernel/services/
                         /             \
                  drivers/       domain libraries
                           filesystem/
                           networking/
                           graphics/
                           libraries/
                                    |
                           userspace/ + vscript/
=======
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
>>>>>>> eebed5bcbe9c3a2d58ef2702c91b9db6ed9d118a
```

The arrows indicate source responsibilities, not an exact boot or memory-initialization sequence.

### Privilege model

<<<<<<< HEAD
`kernel/core/` owns privileged CPU, interrupts, memory, process and scheduler behavior. `kernel/services/` provides storage, console, device, networking, app and other coordination. **These services currently run in the privileged kernel address space**; the naming is an organizational refactor, not a microkernel or isolated userspace-service design.
=======
`src/kernel/core/` owns CPU, interrupt, memory, process and scheduler behavior.
`src/kernel/services/` coordinates storage, consoles, devices, networking and
applications in the privileged kernel address space.
>>>>>>> eebed5bcbe9c3a2d58ef2702c91b9db6ed9d118a

Userspace programs use ELF loading, a shared/versioned system-call ABI and the supported libc/SDK. Not every GUI built-in app is a ring-3 userspace program.

## Where source files live now

| Source directory | Responsibility |
| --- | --- |
<<<<<<< HEAD
| `boot/` | BIOS/Multiboot, GRUB and experimental UEFI loaders |
| `kernel/core/` | CPU, interrupts, memory, tasks, processes, syscalls and IPC |
| `kernel/services/` | Service orchestration, console, storage, applications, device manager |
| `kernel/interfaces/`, `include/vos/` | Kernel contracts, headers and user-facing ABI |
| `drivers/` | Storage, display, input, audio, networking and other devices |
| `filesystem/` | VFS, VLFS2, FAT, partition handling and additional readers |
| `networking/` | IP, TCP/UDP, DHCP, DNS, sockets, TLS and wireless layers |
| `graphics/` | Rendering, compositor, fonts, widgets and desktop window manager |
| `libraries/` | Cryptography, codecs and shared helpers |
| `userspace/` | Programs and authoritative libc/runtime code |
| `vscript/` | VScript interpreter, compiler and runtime |
| `installer/` | Shared installer engine, disk layout and edition frontends |
| `config/`, `editions/cli/` | Build policy and edition graphs |
| `tools/`, `tests/`, `scripts/`, `ports/` | QA, SDK, utilities, external ports and packaging |

**Do not use the historical** `src/desktop.c`, `src/kernel.c`, `common/vfs.c` or `volatilis cli/src/install.c` paths for new source instructions. Earlier documentation described an older layout.
=======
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
>>>>>>> eebed5bcbe9c3a2d58ef2702c91b9db6ed9d118a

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
