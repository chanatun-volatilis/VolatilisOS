# ARM64 foundation acceptance

The foundation is implemented in source commit aa8a190e and the architecture
leaf is selected in commit 122cb83b. Source docs/architecture/arm64/FOUNDATION.md
records the real tested hardware/feature matrix and deferred subsystems.

A bootable UEFI ISO/raw installation image, firmware map, MMU, GIC/timer IRQ,
storage, persistent filesystem, EL0 isolation, native apps and fresh installed
boot remain later acceptance gates. A raw Image must never be renamed .iso.
No main distribution file or release is changed by this branch.
