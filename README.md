# VolatilisOS v1.4 — ISO Archive

This branch preserves the supplied bootable ISO of VolatilisOS version 1.4. It is a historical binary archive, not an active development branch or a source-code distribution. The image is stored byte-for-byte as provided, without rebuilding, extracting, or modifying it.

## Download

- [volatilis.iso](./volatilis.iso) — original bootable image (25,112,576 bytes; approximately 24 MiB).
- [SHA256SUMS](./SHA256SUMS) — integrity checksum.
- [Archive notes](./ARCHIVE.md) — image metadata and boot information.

On GitHub, open `volatilis.iso` and select **Download raw file**. Alternatively, clone this archive branch:

```sh
git clone --single-branch --branch version-1.4 https://github.com/chanatun-volatilis/VolatilisOS.git
cd VolatilisOS
```

## Verify the image

Linux:

```sh
sha256sum -c SHA256SUMS
```

macOS:

```sh
shasum -a 256 -c SHA256SUMS
```

Expected SHA-256:

```text
fb6cc6f8d3a51c05cde4980b97f45c890a72f063defa36eaefa384c39fe91fc1
```

## Boot in a virtual machine

Start with an emulated x86 PC and no attached writable hard disk. The following is a suggested QEMU configuration, not a verified minimum system requirement:

```sh
qemu-system-i386 -m 256 -cdrom volatilis.iso -boot d
```

On ARM hosts such as Apple Silicon, use x86 system emulation rather than native ARM virtualization. The kernel in this image is a 32-bit x86 ELF executable.

Both BIOS and x86-64 EFI boot structures are present in the ISO, but successful boot on either firmware has not been verified during archival inspection. Use legacy BIOS emulation first. Do not assume physical hardware support or a working installer. This is an experimental historical build.

For current project development, see the [public repository](https://github.com/chanatun-volatilis/VolatilisOS) and the [source-code repository](https://github.com/chanatun-volatilis/VolatilisOS-source-code). The exact source revision corresponding to this ISO has not been established.
