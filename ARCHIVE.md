# Archive record — VolatilisOS 1.4

## Artifact identity

| Field | Value |
| --- | --- |
| Archive branch | `version-1.4` |
| Original filename | `volatilis.iso` |
| Version identification | `VolatilisOS v1.4` in the embedded GRUB configuration |
| Exact file size | 25,112,576 bytes |
| ISO volume identifier | `ISOIMAGE` |
| Filesystem | ISO 9660 |
| ISO creation timestamp | 2026-12-09 14:58:37, UTC offset 0, as recorded in the volume descriptor |
| Kernel format | ELF32, little-endian, Intel 80386 (EM_386) |
| Kernel file size | 70,884 bytes |
| Bootloader | GRUB; embedded GRUB metadata identifies version `2.14-4+kali1` |
| Boot catalog | El Torito, bootable BIOS and EFI entries present |
| SHA-256 | `fb6cc6f8d3a51c05cde4980b97f45c890a72f063defa36eaefa384c39fe91fc1` |
| Git blob SHA-1 | `4142d8bdc502458e6b8ede0fa87f429f3f2af1e2` |

The ISO creation timestamp describes this particular image, not necessarily the date of the original v1.4 release. No original release date or corresponding source commit has been verified.

## Contents inspected

- `/boot/kernel.bin` — the 32-bit x86 kernel.
- `/boot/grub/grub.cfg` — the boot menu configuration.
- `/boot/grub/` — GRUB modules and fonts, including BIOS and x86-64 EFI support files.
- `/boot.catalog` — El Torito boot catalog.
- `/efi/boot/bootx64.efi` and `/efi.img` — EFI boot artifacts.

The GRUB configuration specifies a zero-second timeout, selects the first menu item, and loads the kernel using Multiboot v1:

```cfg
set timeout=0
set default=0

menuentry "VolatilisOS v1.4" {
    multiboot /boot/kernel.bin
    boot
}
```

## Preservation and testing

The archive contains the original binary and documentation, not a modified ISO. Static inspection confirmed the ISO signature, embedded configuration, ELF header, boot catalog entries and checksums. No virtual-machine boot, real-hardware test, installer test or runtime feature audit was performed. The presence of EFI boot files does not guarantee successful UEFI boot, Secure Boot compatibility, or a 64-bit kernel.

A checksum match verifies byte-for-byte identity with the supplied image; it is not a security audit or a digital signature. Treat historical experimental binaries as untrusted until tested in an isolated VM.

The archive branch is intended to contain only `volatilis.iso`, `README.md`, `ARCHIVE.md` and `SHA256SUMS`. Previous Git history may remain for recovery; no other branches are to be changed.
