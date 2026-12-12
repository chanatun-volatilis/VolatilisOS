# VolatilisOS

**VolatilisOS** is an independently developed, experimental operating system. The full system (desktop **GUI**, command line **CLI** and installer) runs on **32-bit x86**. A native **64-bit x86-64** version now boots the same desktop and runs native 64-bit apps, but it is still experimental and has no installer yet. The project began when I was 12, out of an interest in low-level programming, kernels and operating systems.

The current **published download line** is **VolatilisOS 2.2 Beta — “Navy Horizon”**. Download the current images from the [12 December 2026 release](https://github.com/chanatun-volatilis/VolatilisOS/releases/tag/vos-build-ea43e8a4869e527e0a2e70b232a60179e5a1e66c). The ISO files in the root of this repository remain the **24 November 2026 archive**. Prebuilt images do not update automatically when the source changes.

| | |
| --- | --- |
| **Published version** | 2.2 Beta — *Navy Horizon* |
| **Current ISO source** | Private source commit `ea43e8a4869e527e0a2e70b232a60179e5a1e66c` (12 December 2026) |
| **Current images** | i386 master ISO (GUI + CLI + installer), standalone i386 GUI and CLI ISOs, experimental x86-64 ISO (BIOS + UEFI) |
| **CPU architecture** | Full system: i386; experimental: native x86-64; ARM64 (Raspberry Pi): kernel foundation only, no download |
| **Recommended first boot** | QEMU or a virtual machine |
| **Release readiness** | Experimental/beta; **not certified safe for installation on real-user disks** |
| **Development source** | [VolatilisOS-source-code](https://github.com/chanatun-volatilis/VolatilisOS-source-code) (currently private) |

**Current technical status:** [What works and what's unfinished](docs/CURRENT_STATUS.md) · [Architecture](docs/ARCHITECTURE.md) · [Build and test](docs/BUILD_AND_TEST.md) · [Download & installation safety](docs/RELEASE_AND_SAFETY.md)

The release includes a `BUILD-INFO` file and SHA-256 checksums for the exact image bytes. See the [12 December release notes](docs/RELEASE_2026-12-12.md) for the test results and limits. The historical notes and screenshots below are not evidence of a feature in a particular download. Physical-hardware installation is still not certified.

## Download — 2.2 Beta “Navy Horizon” (12 December 2026)

The current images are GitHub Release assets, built from source commit `ea43e8a4869e527e0a2e70b232a60179e5a1e66c`. Every disc ships with factory settings: no creator account, password, settings or files.

| Download | What it boots | Size |
| --- | --- | --- |
| [VolatilisOS-i386.iso](https://github.com/chanatun-volatilis/VolatilisOS/releases/download/vos-build-ea43e8a4869e527e0a2e70b232a60179e5a1e66c/VolatilisOS-i386.iso) | **Recommended.** Master disc: try the desktop or command line, or install to disk (legacy BIOS) | 306 MiB |
| [VolatilisOS-i386-gui.iso](https://github.com/chanatun-volatilis/VolatilisOS/releases/download/vos-build-ea43e8a4869e527e0a2e70b232a60179e5a1e66c/VolatilisOS-i386-gui.iso) | Desktop only, standalone rescue disc (legacy BIOS) | 127 MiB |
| [VolatilisOS-i386-cli.iso](https://github.com/chanatun-volatilis/VolatilisOS/releases/download/vos-build-ea43e8a4869e527e0a2e70b232a60179e5a1e66c/VolatilisOS-i386-cli.iso) | Command line only, small rescue disc (legacy BIOS) | 18 MiB |
| [VolatilisOS-x86_64-experimental.iso](https://github.com/chanatun-volatilis/VolatilisOS/releases/download/vos-build-ea43e8a4869e527e0a2e70b232a60179e5a1e66c/VolatilisOS-x86_64-experimental.iso) | **Experimental** native 64-bit desktop and 64-bit apps, BIOS and UEFI; no installer | 17 MiB |
| [SHA256SUMS](https://github.com/chanatun-volatilis/VolatilisOS/releases/download/vos-build-ea43e8a4869e527e0a2e70b232a60179e5a1e66c/SHA256SUMS) · [BUILD-INFO](https://github.com/chanatun-volatilis/VolatilisOS/releases/download/vos-build-ea43e8a4869e527e0a2e70b232a60179e5a1e66c/BUILD-INFO) | Verify downloaded bytes and inspect their source commit | |

```text
ac1a8b0d59022604bfa89ac5ccf5718aed766885c9140b4cd4a07e00586072c5  VolatilisOS-i386.iso
70f6b0907f3b428a7d997fb682266e696778fe6c6f1f2949cd22996d38ac1cf7  VolatilisOS-i386-gui.iso
cf1f7563c90e9b995c57f10f5a68dfb87ed4768f4339bd7b6953c38222a9d1ea  VolatilisOS-i386-cli.iso
a274d9c0a30c8014e85db61c36624326fbde0058d8b226ed42376b055443fd3d  VolatilisOS-x86_64-experimental.iso
```

Run `sha256sum -c SHA256SUMS` on Linux, or `shasum -a 256 -c SHA256SUMS` on macOS, in the directory containing the images. A checksum detects unexpected changes relative to the release; it is not a signature.

The previous [5 December 2026 release](https://github.com/chanatun-volatilis/VolatilisOS/releases/tag/vos-build-3dcd4bf69c243cb9969828808574c6beb9f29798) stays available.

## What's new in the 12 December 2026 build

- **Virtual terminals, like Linux** (32-bit system). Ctrl+Alt+F2 … F12 open full-screen text consoles, Ctrl+Alt+F1 returns to the desktop, and the desktop keeps running while hidden. `stopgui`, `startgui` and `restartgui` stop, start and redraw the desktop. Each console has its own login, folder, variables and history.
- **One kernel for desktop and command line** on the 32-bit master disc and on installed systems.
- **64-bit desktop.** The experimental x86-64 disc now boots the real VolatilisOS desktop (Files, Text Editor, widgets) on both BIOS and UEFI computers.
- **Native 64-bit apps** (experimental, draft ABI 1). 64-bit programs run in ring 3 with read-only code and a non-executable stack, open their own windows and use files. Faults in an app end only that app.
- **Safer image loading.** PNG and JPEG files are decoded in a separate protected worker, and program code is read-only in both 32-bit editions.
- **Disk and developer tools.** `fdisk`, `mkfs`, `fsck` and `dumpfs`; Developer Mode; packaged app bundles; System Frameworks with SDK headers; `/Volumes/<device>` mounts; a boot log in `/var/log/boot.log`; `diskbench` and `fsbench`.
- **Honest system identity.** `uname`, `vfetch` and About report the architecture that is really running.

**Tested in QEMU (Linux host):** the clean-disc check passed on all four ISOs. 32-bit: 4 of 4 disc boot tests, 8 of 8 install tests and 20 of 20 virtual-terminal checks. 64-bit: desktop boot, typing, saving and moving windows, and a native 64-bit app, each on BIOS and UEFI. Not tested on real hardware.

**ARM / Raspberry Pi:** the `ARM64-VOS` source branch builds a Raspberry Pi 3/4 `kernel8.img` that passed its QEMU `raspi3b` tests, but it is a serial-only kernel foundation (no desktop, no disc image), so there is no ARM download yet. It has not been booted on a real Raspberry Pi.

### Archived 24 November images

These older files are still tracked in the repository and come from source commit `549e6d454157675664eeb416975f50d8742b29f4`:

| Download | Description | Approximate size |
| --- | --- | --- |
| [`volatilis-gui.iso`](volatilis-gui.iso) | Standalone graphical desktop | 50 MB |
| [`volatilis-cli.iso`](volatilis-cli.iso) | Standalone text-first edition | 14 MB |
| [`volatilis-master.iso.zip`](volatilis-master.iso.zip) | Both editions with graphical and command-line installation choices; **unzip before booting** | 76 MB ZIP, about 146 MB uncompressed |

**Archived SHA-256 checksums** (24 November 2026):

```text
e9fa4c3a9adf76bc0c8fdfdc0edc54034991fc9731e93c4e8a8ba265b3bc5f02  volatilis-gui.iso
876b32699a01517cb2f377dbf773f4708ed1bdbf6a28e78ccf31ac24638c192a  volatilis-cli.iso
78e9e014cc35fae4aa53b80f150db0018c46707f4b6d02df908ca0383442d62a  volatilis-master.iso.zip
fb173047c58080f2a1bd060efea458b7c246b6df13a92caed5f4f02d23e5385b  volatilis.iso (inside ZIP)
```

To calculate a downloaded file's checksum, use `sha256sum <filename>` on Linux or `shasum -a 256 <filename>` on macOS and compare it with the corresponding published value. A checksum is **not** a digital signature.

**Older release:** VolatilisOS 2.1 (without the newer installer flow) is archived on the [`version-2.1` branch](https://github.com/chanatun-volatilis/VolatilisOS/tree/version-2.1).

## What's new in the 24 November 2026 build

The archived 24 November rebuild included:

- **Command-line installation mode.** The boot menu now offers graphical or keyboard-only installation. The text installer can also be opened with `vos-install --cli`; guided and advanced flows reuse the same checked installer backend, target protection, write fences and installed-system verification. See [CLI installer](docs/CLI_INSTALLER.md).
- **Installed-boot pointer recovery.** The kernel re-synchronizes the PS/2/Synaptics path after firmware USB ownership is released and native EHCI/xHCI initialization completes. This addresses laptops where an external USB mouse left the trackpad out of phase, and where both pointers appeared dead after installation.
- **Five selectable icon themes.** MOD7 is the factory default, with Vista, Modern VOS, Native and Android choices in Settings. Desktop, application, folder, storage and file-type icons use the same theme manager. Editable source/document formats share the ordinary text-document icon.
- **Host build portability.** Linux and macOS use the existing Make pipeline. Windows hosts use the documented WSL 2 PowerShell bridge so the same GNU cross-toolchain, GRUB and xorriso build runs rather than an incompatible MSVC build.

- **Clean, factory-fresh discs.** The ISOs no longer carry any of the creator's own settings, accounts or files. Every disc now boots into factory settings, and the build refuses to finish if any personal state slips onto the disc.
- **USB mouse fix on older laptops.** VolatilisOS can now drive **EHCI (USB 2.0)** controllers and **USB hubs**, so a USB mouse that sits behind a hub works. Combined keyboard-and-mouse wireless receivers now have both halves (keyboard *and* mouse) working.
- **Setup opens as a desktop window.** On the live desktop, *Install VolatilisOS* now opens Setup as a normal window instead of taking over the whole screen, and it is drawn in the same style as Settings and the other redesigned apps.
- **Modernized on-screen keyboard.** The screen keyboard was rebuilt with a full layout, bigger keys and the system theme's look. Keys now have 3D depth and visibly push in when pressed.
- **New "3D buttons" setting.** An optional setting gives buttons a keyboard-key look with a short press animation. It is off by default.
- **Read-only `.iso` support.** VolatilisOS can now open ISO 9660 disc images (`.iso` files) and browse the files inside them. This is **read-only**: you can look at and copy files out, but not change the image.

The archived 24 November images passed package, dual-kernel, smoke, ISO-menu and installed-disk QEMU verification. All images remain experimental: please begin in a virtual machine, as described below.

## Run it safely

The simplest test is an **isolated QEMU virtual machine**:

```sh
# Current i386 release: choose GUI or CLI in the boot menu.
qemu-system-i386 -m 1024 -cdrom VolatilisOS-i386.iso -boot d

# Experimental native x86-64 desktop (no installer).
qemu-system-x86_64 -m 512 -cdrom VolatilisOS-x86_64-experimental.iso -boot d
```

The commands above do not attach a host hard drive. In VirtualBox, start with an “Other / Unknown” 32-bit guest, **BIOS firmware**, one CPU, and 1 GB RAM. If you want to explore the installer, use a **new disposable virtual disk**, never a drive holding important data. Please read [installation and release-safety guidance](docs/RELEASE_AND_SAFETY.md) first.

## What's in VolatilisOS 2.2 Beta

The 2.2 *Navy Horizon* release description includes a GRUB edition-selection menu, redesigned boot splash, windowed installer, Settings app, sign-in/lock screens, system tools, updated file manager and graphical applications.

The **current source tree** also contains a substantially expanded architecture:

- **Two separate kernels:** GUI and CLI build/boot independently, sharing selected components and versioned userspace interfaces.
- **System software:** scheduling, ELF programs, file descriptors, VScript, C/C++ toolchain/SDK work, VPK packages and a selection of third-party ports.
- **Storage:** VFS, VLFS2, FAT read/write, read-only ext-family/exFAT/NTFS adapters, BIOS installer workflows and QEMU storage safety tests.
- **Graphics and applications:** desktop compositor, text editor, system utilities, media/image viewers, scalable rendering/font work, package-supported NetSurf browser and DoomGeneric/Freedoom.
- **Networking and devices:** IPv4/IPv6, TCP/UDP, DNS, TLS, Ethernet and several virtual hardware drivers.

**Not finished / not certified:** Wi-Fi cannot currently scan or join networks using the implemented radio driver; UEFI installation and Secure Boot are unsupported; broad real-GPU acceleration and SMP are not implemented; installer safety on physical drives has not been certified. Some library/port features are partial, and hardware-specific behavior varies. See the [status matrix](docs/CURRENT_STATUS.md) for evidence and limits.

## Native applications and third-party ports

VolatilisOS uses its own C/C++ cross-development SDK, ELF loader, versioned
ABI and VPK package manager to run native applications. The development tree
includes the NetSurf browser, Calculator and DoomGeneric/Freedoom integration.

**DoomGeneric and Freedoom:** the native i386 ELF engine runs in userspace,
not in a DOS or Linux emulator. A C backend presents 320 × 200 indexed-color
frames to the VOS compositor, with windowed and fullscreen rendering,
keyboard input and relative mouse capture. Freedoom 0.13.0 Phase 2 supplies
the freely licensed game resources separately at `/share/freedoom2.wad`.
Doom sound, multiplayer and reliable save/load remain unfinished.

```text
exec doomgeneric.elf -iwad /share/freedoom2.wad -nosound
```

See [Third-party software](docs/THIRD_PARTY_SOFTWARE.md) for the packaging,
test evidence and limitations.

## Source development since the archived root ISOs

The source progressed beyond the 24 November root images: experimental VOSCast
view-only browser streaming on isolated test networks, improved device and
pointer diagnostics, desktop/menu rendering changes, and Linux ISO bootstrap
improvements. The apt-based setup uses the pinned i686-elf toolchain and
explicit C++11 host compilation for GCC 14.2.0's libcody. See
[Build and test](docs/BUILD_AND_TEST.md) for updated instructions. The current
release is built from a later source commit; individual features in this
historical section need their own runtime checks. Automatic VM window resizing
is not claimed as implemented.

## Screenshots

These pictures show GUI builds and desktop applications. Screenshots may represent a different development snapshot from the published ISO and are not evidence that every feature is present in that download.

### 25–27 November 2026 development screenshots

All seven supplied screenshots appear below. They show development builds, not necessarily the [published ISO](#download--22-beta-navy-horizon). The Settings image shows a save error; the All Apps image shows duplicate entries. NetSurf is displaying its local welcome page, not proof of a live website load.

<table>
  <tr>
    <td width="50%" align="center" valign="top"><a href="screenshots/2026-11-27-desktop-app-menu.png"><img src="screenshots/2026-11-27-desktop-app-menu.png" alt="Desktop with cascading application menus and system widgets" width="400"></a><br>Desktop and cascading application menus</td>
    <td width="50%" align="center" valign="top"><a href="screenshots/2026-11-27-settings-overview.png"><img src="screenshots/2026-11-27-settings-overview.png" alt="Settings overview with a visible Could not save settings error" width="400"></a><br>Settings overview (save error visible)</td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top"><a href="screenshots/2026-11-27-files-netsurf-folder-menu.png"><img src="screenshots/2026-11-27-files-netsurf-folder-menu.png" alt="Desktop context menu browsing the NetSurf folder" width="400"></a><br>Desktop folder browsing and NetSurf files</td>
    <td width="50%" align="center" valign="top"><a href="screenshots/2026-11-27-system-menu.png"><img src="screenshots/2026-11-27-system-menu.png" alt="Desktop system application menu and widgets" width="400"></a><br>System application menu</td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top"><a href="screenshots/2026-11-26-all-apps.png"><img src="screenshots/2026-11-26-all-apps.png" alt="All Apps window with installed applications and visible duplicate entries" width="400"></a><br>All Apps (duplicate entries visible)</td>
    <td width="50%" align="center" valign="top"><a href="screenshots/2026-11-26-netsurf.png"><img src="screenshots/2026-11-26-netsurf.png" alt="NetSurf rendering its local welcome page in a desktop window" width="400"></a><br>NetSurf local welcome page</td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top"><a href="screenshots/2026-11-25-clock-calendar-system-monitor.png"><img src="screenshots/2026-11-25-clock-calendar-system-monitor.png" alt="Clock Calendar and System Monitor windows on the desktop" width="400"></a><br>Clock, Calendar, and System Monitor</td>
    <td width="50%"></td>
  </tr>
</table>

[Captions and full-size image list](docs/SCREENSHOTS_2026-11.md).

<!-- BEGIN VOS NOVEMBER 24 DEMOS -->
### November 24, 2026 — desktop and native software demos

These are development screenshots supplied by the project creator. They are not a certification of a specific downloadable ISO.

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="screenshots/freedoom-desktop-system-monitor.png"><img src="screenshots/freedoom-desktop-system-monitor.png" alt="Freedoom running with System Monitor, Calendar and Clock" width="400"></a><br>
      Native DoomGeneric/Freedoom and desktop utilities
    </td>
    <td width="50%" align="center" valign="top">
      <a href="screenshots/setup-and-cascading-folder-menu.png"><img src="screenshots/setup-and-cascading-folder-menu.png" alt="VolatilisOS Setup and cascading folder menus" width="400"></a><br>
      Windowed Setup and hierarchical file navigation
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="screenshots/freedoom-skill-selection-and-folder-menu.png"><img src="screenshots/freedoom-skill-selection-and-folder-menu.png" alt="Freedoom difficulty selection and cascading desktop menus" width="400"></a><br>
      Freedoom in a movable desktop window
    </td>
    <td width="50%" align="center" valign="top">
      <a href="screenshots/system-monitor-and-terminal.png"><img src="screenshots/system-monitor-and-terminal.png" alt="Text Editor, Terminal, System Monitor and desktop folder menu" width="400"></a><br>
      Full desktop workspace
    </td>
  </tr>
</table>

<!-- END VOS NOVEMBER 24 DEMOS -->

### Desktop and menus

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="screenshots/desktop-folder-menu.png"><img src="screenshots/desktop-folder-menu.png" alt="Right-click folder menu on the desktop" width="400"></a><br>
      Right-click a desktop folder menu
    </td>
    <td width="50%" align="center" valign="top">
      <a href="screenshots/start-menu-applications.png"><img src="screenshots/start-menu-applications.png" alt="Start menu with Applications" width="400"></a><br>
      Applications in the launcher
    </td>
  </tr>
</table>

### Settings and file management

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="screenshots/settings-overview.png"><img src="screenshots/settings-overview.png" alt="Settings overview" width="400"></a><br>
      Settings overview
    </td>
    <td width="50%" align="center" valign="top">
      <a href="screenshots/storage-settings-and-folder-menu.png"><img src="screenshots/storage-settings-and-folder-menu.png" alt="Storage settings and folder menu" width="400"></a><br>
      Storage settings and the folder menu
    </td>
  </tr>
</table>

### Files and system monitor

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="screenshots/files-and-system-monitor.png"><img src="screenshots/files-and-system-monitor.png" alt="Files and System Monitor" width="400"></a><br>
      Files and System Monitor
    </td>
    <td width="50%" align="center" valign="top">
      <a href="screenshots/text-editor-terminal-and-start-menu.png"><img src="screenshots/text-editor-terminal-and-start-menu.png" alt="System Monitor and terminal" width="400"></a><br>
      Launcher, Text Editor and Terminal
    </td>
  </tr>
</table>

### Text editor and terminal

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="screenshots/text-editor.png"><img src="screenshots/text-editor.png" alt="Text Editor" width="400"></a><br>
      Tabbed Text Editor with syntax highlighting
    </td>
    <td width="50%" align="center" valign="top">
      <a href="screenshots/terminal-vfetch-and-folder-menu.png"><img src="screenshots/terminal-vfetch-and-folder-menu.png" alt="Terminal running vfetch" width="400"></a><br>
      Terminal with <code>vfetch</code> and <code>meminfo</code>
    </td>
  </tr>
</table>

### Redesigned apps: Image Viewer, Video Player, Calendar and Clock

These two pictures show the redesigned media and time apps from the **development source**. A redesign shown here may not be in the published 2.2 ISO yet.

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="screenshots/apps-redesign-1.png"><img src="screenshots/apps-redesign-1.png" alt="Redesigned apps, picture 1" width="400"></a><br>
      Redesigned apps (1 of 2)
    </td>
    <td width="50%" align="center" valign="top">
      <a href="screenshots/apps-redesign-2.png"><img src="screenshots/apps-redesign-2.png" alt="Redesigned apps, picture 2" width="400"></a><br>
      Redesigned apps (2 of 2)
    </td>
  </tr>
</table>

## Source code and documentation

The authoritative development source is maintained in [`VolatilisOS-source-code`](https://github.com/chanatun-volatilis/VolatilisOS-source-code). It is **currently private**: a GitHub 404 is possible if you do not have access. This public repository is for distributable images, screenshots and user-facing documentation.

The old single-file `src/desktop.c`-style source layout is outdated. Current code has `kernel/core/`, `kernel/services/`, `drivers/`, `graphics/`, `filesystem/`, `networking/`, `userspace/` and `vscript/`. Read the [architecture overview](docs/ARCHITECTURE.md) before following historical build instructions.

## Project links

- [Volatilis on TikTok](https://www.tiktok.com/@alpha300332)
- [Volatilis on itch.io](https://volatilis-2033.itch.io/)

## Copyright and licensing

The source repository states **Copyright (C) 2025–2026 Chanatun Volatilis Poolcharuansin. All rights reserved.** This public repository has no root `LICENSE` file as of this documentation update. **Do not assume the VolatilisOS source is MIT-licensed or freely redistributable.** Third-party ports, fonts, tools and packaged assets have their own license terms; consult their notices. The selectable Vista and MOD7 themes are derivatives of user-supplied Windows icon archives that arrived without an open-source licence or redistribution notice. They are identified for provenance and are not claimed as original VolatilisOS artwork. Being able to download an ISO is not a blanket licence to redistribute its constituent code or artwork.
