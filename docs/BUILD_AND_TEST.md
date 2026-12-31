# Building and testing VolatilisOS

This public repository contains **prebuilt images and screenshots**, not the authoritative current kernel source. The build commands on this page apply to the separate [VolatilisOS source repository](https://github.com/chanatun-volatilis/VolatilisOS-source-code), which is currently private; a GitHub 404 or failed clone may simply mean you do not have access.

**Current ISO source baseline:** `3dcd4bf69c243cb9969828808574c6beb9f29798` (5 December 2026); see its [local build and test record](RELEASE_2026-12-05.md). The ISO files tracked at the repository root are an older 24 November snapshot from `549e6d45`. Recheck build targets if working from another commit.

## Quick start without source access

Download the images from [README.md](../README.md) and boot them in a VM. For example:

```sh
qemu-system-i386 -m 1024 -cdrom VolatilisOS-i386.iso -boot d
qemu-system-x86_64 -m 256 -cdrom VolatilisOS-x86_64-experimental.iso -boot d
```

Download the current images from the [5 December release](https://github.com/chanatun-volatilis/VolatilisOS/releases/tag/vos-build-3dcd4bf69c243cb9969828808574c6beb9f29798). These examples start an optical-image guest with no host physical disk attached. The i386 image has the full GUI/CLI selection; x86-64 is a native kernel preview without a desktop. QEMU must already be installed; commands assume they are run from the directory containing the downloaded images.

For installed-disk experiments, create a **new disposable QEMU image** and explicitly confirm the target inside the guest; never attach a host disk or a valuable disk image. See [Release and safety](RELEASE_AND_SAFETY.md).

## Developer prerequisites

If you have source access, use Linux or macOS with GNU Make, Python 3, NASM, QEMU i386, GRUB tools and xorriso. Windows is supported through WSL 2, which runs that same Linux build pipeline; native MSVC compilation is not supported. The full ISO requires a genuine bare-metal `i686-elf` C/C++ compiler and binutils, including target libgcc. Linux GCC with working `-m32`/multilib may be used for kernel-only targets, not the full SDK and bundled applications. Installed-disk QEMU tests additionally need `qemu-img`. Extra checks may need mtools, sgdisk, exfat tools and related utilities. Missing dependencies are **blocked or not tested**, not successful checks.

## Updated Linux build procedure (development source)

For Kali, Debian, Ubuntu and apt-based WSL 2, run from the **source** repository:

```sh
git pull origin main
./build.sh --setup-linux
# Subsequent ISO builds:
./build.sh
```

For a fresh checkout, clone the private source repository first. Setup installs
host packages with apt, builds pinned binutils 2.44/GCC 14.2.0 if needed,
and verifies the Freedoom archive. The host GCC bootstrap explicitly uses
GNU C++11 for compatibility with GCC 14's bundled libcody. On machines with
limited RAM, set `VOS_TOOLCHAIN_JOBS=2` before setup. Do not run the whole
build as root.

For direct Make or SDK targets, if installed at the default location:

```sh
export PATH="${VOS_TOOLCHAIN_DIR:-$HOME/i686-elf}/bin:$PATH"
make toolchain
```

On macOS follow the source's Homebrew instructions and fetch the pinned
Freedoom archive before building the full ISO. WSL users should run the Linux
setup inside the distribution. See the source's `docs/build/BUILDING.md` for
current build dependencies and targets.

## Building from the source checkout

```sh
git clone https://github.com/chanatun-volatilis/VolatilisOS-source-code.git
cd VolatilisOS-source-code

make architecture-targets-check
make kernels            # both independent i386 edition kernels
make ARCH=i386 iso      # i386 master ISO + standalone rescue ISOs
make ARCH=x86_64 kernel # native 64-bit experimental kernel
make iso64              # experimental BIOS ISO
make iso-all            # stage both release images under dist/
make check64            # x86-64 QEMU regression cases
make ARCH=i386 check-iso QA_TIMEOUT=90
make check-iso64        # x86-64 ISO entries and framebuffer pixels
```

On Windows PowerShell with WSL 2 installed:

```powershell
.\scripts\development\build-windows.ps1 -Target toolchain
.\scripts\development\build-windows.ps1 -Target rebuild-all
```

<<<<<<< HEAD
Generated files include `build/kernel-gui`, `build/kernel-cli`, `build/volatilis-master.iso`, `build/backups/volatilis-gui.iso`, `build/backups/volatilis-cli.iso`, `build/x86_64/volatilis-x86_64.iso`, and the two `dist/VolatilisOS-*.iso` release images. The source checkout may also have persistent VM images; **do not run two writable VMs against the same image**.
=======
PC images are written under `build/ISO/`. ARM64 developer builds use the
board-specific `image` target. Use one writable VM per persistent disk image.

Current development source provides these edition commands:

```sh
make iso-editions
make iso-plan ARCH=x86_64 EDITION=full
make iso ARCH=x86_64 EDITION=minimal
make build-default
```

Named editions write an ISO and a JSON report containing its SHA-256 and byte
count. The default combined installer builds the full x86-64 and i386 payloads
and boots x86-64 first on capable PCs. It requires the full offline sources,
the Firefox kit or its supported local source build, and the genuine i686-elf
toolchain. The release notes identify the commands and tests used for each
published download. [26 December release notes](RELEASE_2026-12-26.md)
>>>>>>> eebed5bcbe9c3a2d58ef2702c91b9db6ed9d118a

For a clean release reconstruction, source documentation also describes `make rebuild-all`. Consult the source's `docs/build/BUILDING.md` and `Makefile` for the exact current targets.

## Testing and release evidence

```sh
python3 tools/qa/host_check.py       # host test matrix; status can be pass/fail/blocked
make smoke-iso                       # standalone GUI/CLI rescue ISO boots
make check-iso QA_TIMEOUT=90         # master ISO selects both editions
make check-installed QA_TIMEOUT=90   # BIOS disk-only install/persistence checks
make mouseinstalledguest             # pointer movement/clicks after installed boot
make touchpadcheck                    # Synaptics pressure/motion/tap/scroll packets
make check-two-disk                  # nontarget disk safety fixtures
make qa-report                       # summarize provenance and results
make release-gate                    # decide NO-GO / PRERELEASE / RELEASE CANDIDATE
```

The older 24 November root artifacts passed `run-core`, `vpkcheck`, both kernels, smoke, standalone ISO smoke, the four-scenario ISO suite, the eight-scenario installed suite, installed pointer checks, icon/theme checks and rendering checks. The current images have their own source commit and release checksums. Availability still varies with the host toolchain. A linked kernel is not proof of a successful boot; an emulator pass is not proof of safe physical-hardware installation. `make release-gate` does not publish a build.

Useful source references (if you have permission): `docs/QA_REPORT.md`, `docs/RELEASE_GATE.md`, `docs/HARDWARE_PREFLIGHT.md`, `docs/INSTALLER_STATE_MACHINE.md`, and `docs/development/CONTRIBUTING.md`.

## Development contributions

The source is not automatically open-source just because it is browsable to some accounts. The source's `COPYRIGHT` and third-party licenses control redistribution; do not assume MIT licensing. Ask the repository owner for access and applicable permission before redistributing or publishing source changes.

## Keep release artifacts honest

The public ISOs are **uploaded snapshots**, not synchronized to every source commit. Before replacing downloads, build and test the intended source commit, compute the new SHA-256 hashes for every artifact, verify the ZIP's inner ISO name and hash, and then update [README.md](../README.md), [Current status](CURRENT_STATUS.md), and any release notes together.
