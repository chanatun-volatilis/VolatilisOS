# ARM64 VOS — foundation only

This architecture branch is reserved for the genuine AArch64 VolatilisOS
port. Source: [ARM64-VOS](https://github.com/chanatun-volatilis/VolatilisOS-source-code/tree/ARM64-VOS).
The shared 64-bit family keeps [native x86_64 development](https://github.com/chanatun-volatilis/VolatilisOS-source-code/tree/x86_64)
as the implementation focus. ARM work is deliberately limited to a foundation.

Implemented and tested on QEMU virt / Cortex-A72, one CPU:

- Actual ELF64 EM_AARCH64 kernel and Linux-protocol Image.
- EL1 entry and EL2-to-EL1 transition, aligned stack and BSS clearing.
- PL011 serial and the common versioned 64-bit boot interface.
- Generic counter frequency/progress and fatal BRK exception diagnostics.
- Boot at 128 MiB and 256 MiB RAM.

Reproduce from the source branch:

```sh
make
make run
make check
```

This is direct QEMU Image boot. It is not UEFI boot media, an ISO, or a usable
ARM desktop. MMU/allocator, interrupts/scheduler, storage, userspace, GUI/input,
BOOTAA64.EFI and installation are not implemented. Raspberry Pi, Apple Silicon
and physical ARM machines are not supported by this milestone.

No ARM release image or download link is published. Actual local foundation
artifacts and source/SHA256 manifests are under build/arm64 in the source
checkout. The inherited public i386 ISOs are excluded from this branch; main's
historical files and existing releases remain untouched.

[Validation artifact manifest](docs/ports/BUILD-MANIFEST.json) records the
actual source commit and local Image/ELF SHA256 values. It is evidence for
the foundation build, not a downloadable ARM release.
