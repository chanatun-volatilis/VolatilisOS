# VolatilisOS 2.2 Beta "Navy Horizon", 21 December 2026

Every image is a plain file: nothing to unzip. The three biggest files are stored with Git LFS, so download them from GitHub's file page ("Download raw file"); a plain `git clone` without Git LFS gets only small pointer files.

| File | CPU | What it is |
| --- | --- | --- |
| `VolatilisOS-master.iso` | x86-64 + 32-bit x86 | One PC disc with both: starts the 64-bit desktop (BIOS or UEFI) and has a 32-bit menu to try, install or recover |
| `VolatilisOS-i386.iso` | 32-bit x86 | 32-bit only master disc: desktop, command line and installer (legacy BIOS). Best choice for installing |
| `VolatilisOS-i386-gui.iso` | 32-bit x86 | Desktop only rescue disc (legacy BIOS) |
| `VolatilisOS-i386-cli.iso` | 32-bit x86 | Command line only rescue disc (legacy BIOS) |
| `VolatilisOS-x86_64-experimental.iso` | x86-64 | Experimental 64-bit desktop and native 64-bit apps, BIOS and UEFI; no installer |
| `VolatilisOS-RaspberryPi4-arm64.img` | ARM64 | Raspberry Pi 4 SD-card image. **Developer test only:** serial-only kernel, no desktop |
| `VolatilisOS-RaspberryPi3-arm64.img` | ARM64 | Raspberry Pi 3 SD-card image. **Developer test only:** serial-only kernel, no desktop |
| `VolatilisOS-arm64-virt.Image` | ARM64 | Kernel for QEMU's `virt` machine. **Developer test only:** serial-only |

Check the files with `sha256sum -c SHA256SUMS` (Linux) or `shasum -a 256 -c SHA256SUMS` (macOS). `BUILD-INFO` names the source commit. Test results and known problems are in [the release notes](../../docs/RELEASE_2026-12-21.md).

ARM images: write the Pi image to an SD card (for example with Raspberry Pi Imager, "Use custom") and watch the serial port (UART, 115200 baud); the screen stays blank. Try the virt kernel with:

```sh
qemu-system-aarch64 -machine virt -cpu cortex-a72 -m 256M -kernel VolatilisOS-arm64-virt.Image -nographic
```

None of these images is certified for real hardware. Start in a virtual machine.
