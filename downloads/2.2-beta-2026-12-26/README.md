# VolatilisOS 2.2 Beta "Navy Horizon", 26 December 2026

Nothing here is zipped. The four biggest files are stored with Git LFS, so download them from GitHub's file page ("Download raw file"); a plain `git clone` without Git LFS gets only small pointer files.

| Download | What it is | Size |
| --- | --- | --- |
| `VolatilisOS-master.iso` (not currently available) | **One PC disc with both.** Starts the 64-bit desktop (BIOS or UEFI) and has a 32-bit menu to try, install or recover | 711 MiB |
| `VolatilisOS-x86_64.iso` (not currently available) | **64-bit.** Desktop, web browser, native 64-bit apps and installer (BIOS or UEFI). Experimental | 427 MiB |
| [VolatilisOS-i386.iso](VolatilisOS-i386.iso) | **32-bit.** Try the desktop or command line, or install to disk (legacy BIOS) | 295 MiB |
| [VolatilisOS-i386-gui.iso](VolatilisOS-i386-gui.iso) | 32-bit desktop only, standalone rescue disc (legacy BIOS) | 113 MiB |
| [VolatilisOS-i386-cli.iso](VolatilisOS-i386-cli.iso) | 32-bit command line only, small rescue disc (legacy BIOS) | 27 MiB |
| [VolatilisOS-RaspberryPi4-arm64.img](VolatilisOS-RaspberryPi4-arm64.img) | **ARM developer test only.** Raspberry Pi 4 SD-card image: serial-only kernel, no desktop, never booted on a real board | 65 MiB |
| [VolatilisOS-RaspberryPi3-arm64.img](VolatilisOS-RaspberryPi3-arm64.img) | **ARM developer test only.** The same for Raspberry Pi 3 | 65 MiB |
| [VolatilisOS-arm64-virt.Image](VolatilisOS-arm64-virt.Image) | **ARM developer test only.** Kernel for QEMU's `virt` machine (serial-only) | 13 KiB |

**Memory:** give the 64-bit and combined discs at least 1 GB (with 512 MB some desktop widgets do not start), and 4 GB to use the web browser.

Check the files with `sha256sum -c SHA256SUMS` (Linux) or `shasum -a 256 -c SHA256SUMS` (macOS). `BUILD-INFO` names the source commit. Test results and known problems are in [the release notes](../../docs/RELEASE_2026-12-26.md).

None of these images is certified for real hardware. Start in a virtual machine.

**Availability note:** The combined master and native x86-64 ISO files are missing from this directory. The checksum manifest records the intended release; it does not establish current availability.
