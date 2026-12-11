# VolatilisOS x86_64 — experimental port

This architecture branch tracks the native x86_64 edition. The historical
public main ISO files and releases are preserved on main; inherited i386
images are excluded from this branch to avoid presenting them as native media.

Source: [x86_64 branch](https://github.com/chanatun-volatilis/VolatilisOS-source-code/tree/x86_64).
Shared 64-bit family: [VolatilisOS-64bit](https://github.com/chanatun-volatilis/VolatilisOS-source-code/tree/VolatilisOS-64bit).
ARM foundation: [ARM64-VOS](https://github.com/chanatun-volatilis/VolatilisOS/tree/ARM64-VOS).

The kernel and applications execute native AMD64/Intel 64 code. The current
milestone preserves the shared VOS desktop, defaults to native ELF64 programs,
validates ELF segments and permissions, and contains native task faults.
An explicit COMPAT32=1 build provides legacy testing separately.

Verified in Cloud under QEMU BIOS and OVMF: graphical default boot, desktop
file editing/save/reopen, native ring-3 application launch/click/close,
read-only code and NX stack enforcement, high-address/I/O fault containment,
noncanonical-return rejection and 64-bit register preservation.
The actual EFI test image's El Torito entry and BOOTX64.EFI PE32+ machine
were inspected. Cloud BIOS and EFI images were built separately.

Reproduce from source:

```sh
make run64
make check64
make ARCH=x86_64 check-native64 check-desktop64
make ARCH=x86_64 check-compat64
make -C tools/elf64check run
```

No new downloadable release asset is published by this metadata milestone.
Actual local images, SHA256 and source manifests are generated under
build/x86_64; make ARCH=x86_64 manifest64 records clean-source provenance.
The draft ABI lacks native libc/file/socket APIs and a complete SDK.
Native installation, fresh installed-disk boot and hardware acceptance remain
unfinished. This branch does not claim a stable installable x86_64 release.

[Validation artifact manifest](docs/ports/BUILD-MANIFEST.json) records the
actual source commit and local kernel/ISO/initramfs SHA256 values. The BIOS
and EFI images are separate validation artifacts, not a new published release.
