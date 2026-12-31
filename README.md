# VolatilisOS

<<<<<<< HEAD
**VolatilisOS** is an independently developed, experimental operating system. The full system (desktop **GUI**, command line **CLI** and installer) runs on **32-bit x86**. A native **64-bit x86-64** version now boots the same desktop and runs native 64-bit apps, but it is still experimental and has no installer yet. The project began when I was 12, out of an interest in low-level programming, kernels and operating systems.

The current **published download line** is **VolatilisOS 2.2 Beta — “Navy Horizon”**. Download the current images from the [`downloads/2.2-beta-2026-12-21`](downloads/2.2-beta-2026-12-21/) folder in this repository. The ISO files in the root of this repository remain the **24 November 2026 archive**. Prebuilt images do not update automatically when the source changes.
=======
**VolatilisOS** is an independently developed, experimental operating system. The full system (desktop **GUI**, command line **CLI** and installer) runs on **32-bit x86**. A native **64-bit x86-64** version has the same desktop, native 64-bit apps, a Firefox-based web browser and its own installer, and is still experimental. The project began when I was 12, out of an interest in low-level programming, kernels and operating systems.

The current **published download line** is **VolatilisOS 2.2 Beta — “Navy Horizon”**. Download the current images from the [`downloads/2.2-beta-2026-12-26`](downloads/2.2-beta-2026-12-26/) folder in this repository. The ISO files in the root of this repository remain the **24 November 2026 archive**. Prebuilt images do not update automatically when the source changes.
>>>>>>> eebed5bcbe9c3a2d58ef2702c91b9db6ed9d118a

| | |
| --- | --- |
| **Published version** | 2.2 Beta — *Navy Horizon* |
<<<<<<< HEAD
| **Current ISO source** | Private source commit `fc4d9d6d75ce19c99fa4d428a042c6585d9d470b` (21 December 2026) |
| **Current images** | Combined 64+32-bit master ISO, 32-bit-only master ISO (GUI + CLI + installer), standalone i386 GUI and CLI ISOs, experimental x86-64 ISO (BIOS + UEFI), Raspberry Pi 3/4 and ARM64 virt developer images. All plain `.iso` files, nothing zipped |
=======
| **Current ISO source** | Private source commit `d20c47fed1ab9c588544539c1bdf2f16754ee856` (26 December 2026) |
| **Current images** | Combined 64+32-bit master ISO, 32-bit-only master ISO (GUI + CLI + installer), standalone i386 GUI and CLI ISOs, x86-64 ISO with installer (BIOS + UEFI), Raspberry Pi 3/4 and ARM64 virt developer images. All plain `.iso` files, nothing zipped |
>>>>>>> eebed5bcbe9c3a2d58ef2702c91b9db6ed9d118a
| **CPU architecture** | Full system: i386; experimental: native x86-64; ARM64 (Raspberry Pi 3/4 and QEMU virt): serial-only developer images |
| **Recommended first boot** | QEMU or a virtual machine |
| **Release readiness** | Experimental/beta; **not certified safe for installation on real-user disks** |
| **Development source** | [VolatilisOS-source-code](https://github.com/chanatun-volatilis/VolatilisOS-source-code) (currently private) |

**Current technical status:** [What works and what's unfinished](docs/CURRENT_STATUS.md) · [Architecture](docs/ARCHITECTURE.md) · [Build and test](docs/BUILD_AND_TEST.md) · [Download & installation safety](docs/RELEASE_AND_SAFETY.md)

<<<<<<< HEAD
The release includes a `BUILD-INFO` file and SHA-256 checksums for the exact image bytes. See the [21 December release notes](docs/RELEASE_2026-12-21.md) for the test results, known problems and limits. The historical notes and screenshots below are not evidence of a feature in a particular download. Physical-hardware installation is still not certified.

## Download — 2.2 Beta “Navy Horizon” (21 December 2026)

The current images are in [`downloads/2.2-beta-2026-12-21`](downloads/2.2-beta-2026-12-21/), built from source commit `fc4d9d6d75ce19c99fa4d428a042c6585d9d470b`. Every disc ships with factory settings: no creator account, password, settings or files. Click a file, then **Download raw file**. The three largest files are stored with Git LFS, so a `git clone` without Git LFS gets small pointer files instead of the images.

| Download | What it boots | Size |
| --- | --- | --- |
| [VolatilisOS-master.iso](downloads/2.2-beta-2026-12-21/VolatilisOS-master.iso) | **New.** One disc with both: starts the 64-bit desktop (BIOS or UEFI) and has a 32-bit menu to try, install or recover | 389 MiB |
| [VolatilisOS-i386.iso](downloads/2.2-beta-2026-12-21/VolatilisOS-i386.iso) | **Recommended for installing.** 32-bit-only master disc: try the desktop or command line, or install to disk (legacy BIOS) | 319 MiB |
| [VolatilisOS-i386-gui.iso](downloads/2.2-beta-2026-12-21/VolatilisOS-i386-gui.iso) | Desktop only, standalone rescue disc (legacy BIOS) | 131 MiB |
| [VolatilisOS-i386-cli.iso](downloads/2.2-beta-2026-12-21/VolatilisOS-i386-cli.iso) | Command line only, small rescue disc (legacy BIOS) | 21 MiB |
| [VolatilisOS-x86_64-experimental.iso](downloads/2.2-beta-2026-12-21/VolatilisOS-x86_64-experimental.iso) | **Experimental** native 64-bit desktop and 64-bit apps, BIOS and UEFI; no installer | 84 MiB |
| [VolatilisOS-RaspberryPi4-arm64.img](downloads/2.2-beta-2026-12-21/VolatilisOS-RaspberryPi4-arm64.img) · [Pi 3](downloads/2.2-beta-2026-12-21/VolatilisOS-RaspberryPi3-arm64.img) | **ARM developer test only.** Raspberry Pi SD-card image: serial-only kernel, no desktop, never booted on a real board | 65 MiB |
| [VolatilisOS-arm64-virt.Image](downloads/2.2-beta-2026-12-21/VolatilisOS-arm64-virt.Image) | **ARM developer test only.** Kernel for QEMU's `virt` machine (serial-only) | 13 KiB |
| [SHA256SUMS](downloads/2.2-beta-2026-12-21/SHA256SUMS) · [BUILD-INFO](downloads/2.2-beta-2026-12-21/BUILD-INFO) | Verify downloaded bytes and inspect their source commit | |

```text
e6c2643c185cc86473d6a997904824d8404d3672089331669077efa18dd9c4df  VolatilisOS-i386.iso
c6f943a34f4f3471d6f4b82bca16d6f4725144ff68df9b7c3fabd4ee9364ec2e  VolatilisOS-i386-gui.iso
be303523f7112a1cb74b619e737bf494a09829bb926fbff18736590c07cd88dd  VolatilisOS-i386-cli.iso
90d77691c42d78df7abee3ee5504ffa1cbffa27647a13aee0784af5e04213c18  VolatilisOS-x86_64-experimental.iso
89b99acee9a3bbf9eb82b421bb732072b961da20027b5a780faf4dacd535b505  VolatilisOS-master.iso
bb6f73ce957f46da0cef30df77bdfefbc217e9ca71f158cc26d378d3c900bed7  VolatilisOS-RaspberryPi3-arm64.img
1f8c0ba8caf00b3249147470827dc32981deb93b33c2cba634bce4f0fb7c8b36  VolatilisOS-RaspberryPi4-arm64.img
5b2ccf069889696328faf8ae867ea665a5ec22086b427aa05131679a0e31ee1c  VolatilisOS-arm64-virt.Image
=======
The release includes a `BUILD-INFO` file and SHA-256 checksums for the exact image bytes. See the [26 December release notes](docs/RELEASE_2026-12-26.md) for the test results, known problems and limits. The historical notes and screenshots below are not evidence of a feature in a particular download. Physical-hardware installation is still not certified.

## Download — 2.2 Beta “Navy Horizon” (26 December 2026)

The current images are in [`downloads/2.2-beta-2026-12-26`](downloads/2.2-beta-2026-12-26/), built from source commit `d20c47fed1ab9c588544539c1bdf2f16754ee856`. Every disc ships with factory settings: no creator account, password, settings or files. Click a file, then **Download raw file**. The four largest files are stored with Git LFS, so a `git clone` without Git LFS gets small pointer files instead of the images.

| Download | What it is | Size |
| --- | --- | --- |
| [VolatilisOS-master.iso](downloads/2.2-beta-2026-12-26/VolatilisOS-master.iso) | **One PC disc with both.** Starts the 64-bit desktop (BIOS or UEFI) and has a 32-bit menu to try, install or recover | 711 MiB |
| [VolatilisOS-x86_64.iso](downloads/2.2-beta-2026-12-26/VolatilisOS-x86_64.iso) | **64-bit.** Desktop, web browser, native 64-bit apps and installer (BIOS or UEFI). Experimental | 427 MiB |
| [VolatilisOS-i386.iso](downloads/2.2-beta-2026-12-26/VolatilisOS-i386.iso) | **32-bit.** Try the desktop or command line, or install to disk (legacy BIOS) | 295 MiB |
| [VolatilisOS-i386-gui.iso](downloads/2.2-beta-2026-12-26/VolatilisOS-i386-gui.iso) | 32-bit desktop only, standalone rescue disc (legacy BIOS) | 113 MiB |
| [VolatilisOS-i386-cli.iso](downloads/2.2-beta-2026-12-26/VolatilisOS-i386-cli.iso) | 32-bit command line only, small rescue disc (legacy BIOS) | 27 MiB |
| [VolatilisOS-RaspberryPi4-arm64.img](downloads/2.2-beta-2026-12-26/VolatilisOS-RaspberryPi4-arm64.img) | **ARM developer test only.** Raspberry Pi 4 SD-card image: serial-only kernel, no desktop, never booted on a real board | 65 MiB |
| [VolatilisOS-RaspberryPi3-arm64.img](downloads/2.2-beta-2026-12-26/VolatilisOS-RaspberryPi3-arm64.img) | **ARM developer test only.** The same for Raspberry Pi 3 | 65 MiB |
| [VolatilisOS-arm64-virt.Image](downloads/2.2-beta-2026-12-26/VolatilisOS-arm64-virt.Image) | **ARM developer test only.** Kernel for QEMU's `virt` machine (serial-only) | 13 KiB |
| [SHA256SUMS](downloads/2.2-beta-2026-12-26/SHA256SUMS) · [BUILD-INFO](downloads/2.2-beta-2026-12-26/BUILD-INFO) | Verify downloaded bytes and inspect their source commit | |

**Memory:** give the 64-bit and combined discs at least 1 GB (with 512 MB some desktop widgets do not start), and 4 GB to use the web browser.

```text
d95532500f8baab5de3b82511c95f7ab426c70cb8939b71c2be57bc7954a5f67  VolatilisOS-RaspberryPi3-arm64.img
0508d337c4510f6e68769accf5cdb0e45ea227a444353fc8a331e875805b60da  VolatilisOS-RaspberryPi4-arm64.img
5b2ccf069889696328faf8ae867ea665a5ec22086b427aa05131679a0e31ee1c  VolatilisOS-arm64-virt.Image
7c6f2585046a8278538742d9251d16a580a5566ddffb86886c9ea5f12df6cbb8  VolatilisOS-i386-cli.iso
895edb09c0f28c986375dc5f26933050ca64295c7751926a51941854d7c50caa  VolatilisOS-i386-gui.iso
36d3bc430bb199fd1401686dc38a88f298606ff39c16d1caf45a5848da98803c  VolatilisOS-i386.iso
e1ab823f41871328614f4e87d98786c49fa35063376cb88e040206cc3ca6dccd  VolatilisOS-master.iso
d4707c59be942f4ba79e2afbbe32fcac5624bb918d5445607ac9f5ed6c9157c9  VolatilisOS-x86_64.iso
>>>>>>> eebed5bcbe9c3a2d58ef2702c91b9db6ed9d118a
```

Run `sha256sum -c SHA256SUMS` on Linux, or `shasum -a 256 -c SHA256SUMS` on macOS, in the directory containing the images. A checksum detects unexpected changes relative to the release; it is not a signature.

<<<<<<< HEAD
The previous [5 December 2026 release](https://github.com/chanatun-volatilis/VolatilisOS/releases/tag/vos-build-3dcd4bf69c243cb9969828808574c6beb9f29798) stays available. The 12 December build was tested ([its record](docs/RELEASE_2026-12-12.md)) but its GitHub Release was never published.

<p align="center"><a href="screenshots/22desktop.png"><img src="screenshots/22desktop.png" alt="The 21 December 2026 master disc booted in QEMU: desktop icons, analog clock, calendar and system widgets" width="600"></a><br><em>The 21 December master disc, booted in QEMU (800 × 600, default settings).</em></p>
=======
Older builds stay available: [21 December](downloads/2.2-beta-2026-12-21/) ([notes](docs/RELEASE_2026-12-21.md)) and [5 December](https://github.com/chanatun-volatilis/VolatilisOS/releases/tag/vos-build-3dcd4bf69c243cb9969828808574c6beb9f29798).

## New screenshots: web browser, VScript and sound (26 December 2026)

> Unedited screens of the 64-bit system running in QEMU at 1280 × 800. They were taken a few hours before the release, from source commit `06d427a`. Everything shown is in the 26 December downloads above.

### Browse the web with Firefox

The 64-bit system can run **Web Browser**, an unbranded build of the Firefox ESR 153.9 source code, as a native VolatilisOS program. It has tabs, menus and its own windows on the desktop. It needs a virtual machine with about 4 GB of memory when started from the disc.

<p align="center"><a href="screenshots/2026-12-26-firefox.png"><img src="screenshots/2026-12-26-firefox.png" alt="The Firefox-based web browser showing the VolatilisOS documentation, with its main menu open and Settings behind it" width="900"></a><br><em>The VolatilisOS documentation site open in the browser, loaded over the virtual network from a local copy, with the browser menu open.</em></p>

### Make apps with VScript

VScript is the programming language built into VolatilisOS. A program can now draw solid 3D shapes in its own window, and `vsc` can compile it into a native program.

<p align="center"><a href="screenshots/2026-12-26-vscript-3d.png"><img src="screenshots/2026-12-26-vscript-3d.png" alt="demo3d.vs open in the Text Editor, the 3D Demo it makes running in front, and the desktop menu showing the games folder" width="900"></a><br><em>The code of <code>demo3d.vs</code> in the Text Editor, and the same program running as 3D Demo.</em></p>

You can also type VScript straight into the Terminal, with no file and no setup. Tetris and Minesweeper are VScript programs too.

<p align="center"><a href="screenshots/2026-12-26-vscript-terminal-games.png"><img src="screenshots/2026-12-26-vscript-terminal-games.png" alt="VScript typed in the Terminal, with VScript Tetris and VScript Minesweeper windows in front" width="900"></a><br><em>VScript lines and their answers in the Terminal, with two VScript games.</em></p>

### Play music and choose your sound settings

The Audio Player plays MP3, WAV and MP4/M4A (AAC) files and shows the sound as moving bars. **Settings > Devices > Audio** has the output device, volume, mute, a test sound and recording.

<p align="center"><a href="screenshots/2026-12-26-sound.png"><img src="screenshots/2026-12-26-sound.png" alt="Audio Player playing demo.mp3 with moving bars, the audio settings behind it, and the desktop menu showing the Music folder" width="900"></a><br><em>An MP3 playing in the Audio Player, in front of the audio settings.</em></p>

## What's new in the 26 December 2026 build

- **Web browser based on Firefox (64-bit).** *Web Browser* is an unbranded build of the Firefox ESR 153.9 source code. It has tabs, sound and several languages' fonts. Started from a disc, it forgets its data at restart; on an installed system it keeps it.
- **NetSurf is a 64-bit program too**, as a second, much lighter browser.
- **VScript 3D and typed VScript.** VScript programs can draw solid 3D shapes, `vsc` compiles them into programs, and you can type VScript straight at the Terminal prompt.
- **Music and video.** The players open MP3, MP4/M4A (AAC) and `.mov` files with sound.
- **The 64-bit disc has an installer now**, for BIOS and UEFI computers.
- **Desktop.** Drag files between windows, sort them, scroll with the mouse wheel, and use the middle button. Calculator, Chess, Tetris and Minesweeper have a new look. Markdown (`.md`) files open as formatted pages in the Text Editor.

**Tested in QEMU (Linux host, no hardware acceleration):**

- **Every PC disc:** the check for personal files passed.
- **64-bit disc:** desktop on BIOS and UEFI; installing to an empty virtual disk and starting from it, on BIOS and on UEFI; the web browser opened and loaded a page over the network; VScript 3D, run and compiled; MP3, MP4, M4A and `.mov` sound, checked in a recording. All passed.
- **Combined disc:** the 64-bit desktop starts on BIOS and UEFI, and the 32-bit desktop starts from its 32-bit menu.
- **32-bit discs:** start test passed, install tests 8 of 8 passed, disc start tests 3 of 4 passed (see below).
- **ARM:** the `virt` and Pi 3 images passed in QEMU. QEMU has no Raspberry Pi 4, so that image only had its structure checked.

One 32-bit test reports a failure because the test is out of date; see [known problems](docs/RELEASE_2026-12-26.md#known-problems). Not tested on real hardware.
>>>>>>> eebed5bcbe9c3a2d58ef2702c91b9db6ed9d118a

## What's new in the 21 December 2026 build

- **One master disc for both architectures.** `VolatilisOS-master.iso` starts the 64-bit desktop and keeps the full 32-bit system (try, install, recovery) in a submenu. Every disc is now published as a plain `.iso`, with nothing to unzip.
- **Two desktop styles.** *Modern-Native* is the usual desktop. *Retro-Lite* is a lighter classic look with its own desk bar, a menu strip in every window, outline window dragging, no animations and a plain navy desktop. Switch while the desktop runs with `vde switch retro` and `vde switch classic`, or **Settings > Desktop > Use now**. Open windows and unsaved text are kept. `vde set-default` chooses the one used at the next start.
- **Widgets drawn outside the kernel** (64-bit system). The analog and digital clocks, Calendar, World clock, System status, Processor, Memory & storage, Drawing and Battery widgets are painted by normal ring-3 programs. If one crashes, the desktop draws that widget itself.
- **More for native 64-bit programs** (experimental). They can start, wait for and stop their own child programs, wait for messages and window events together, and return memory they do not use. The display server restarts itself after a crash and can use the whole screen with F11.
- **Boot screens that are no longer black.** Recovery, Safe Graphics and safe-graphics installs keep the screen the boot loader set up. Screens whose memory sits above 4 GiB (newer PCs) and 15/16-bit screens now work, and a kernel panic is drawn on screen.
- **Large files.** Files bigger than 4 GiB can be read on ext, exFAT and NTFS disks (read-only).

**Tested in QEMU (Linux host, no hardware acceleration):** the clean-disc check passed on all five ISOs; the combined master boots the 64-bit desktop on BIOS and UEFI; 4 of 4 disc boot tests and the GUI/CLI smoke test passed on the published files; install tests passed 8 of 8 and 7 of 7; the 64-bit desktop passed on BIOS and UEFI. Three tests failed (two of them are out of date), see [known problems](docs/RELEASE_2026-12-21.md#known-problems). Not tested on real hardware.

**ARM / Raspberry Pi:** the ARM64 downloads are serial-only kernel foundations for developers (no desktop, no installer). The Pi 3 image and the virt kernel passed their QEMU tests; QEMU cannot emulate a Pi 4, so that image is only structure-checked. None has been booted on a real board.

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

<<<<<<< HEAD
# Experimental native x86-64 desktop (no installer).
qemu-system-x86_64 -m 512 -cdrom VolatilisOS-x86_64-experimental.iso -boot d
=======
# 64-bit desktop. 4 GB of memory lets the web browser run.
qemu-system-x86_64 -m 4G -cdrom VolatilisOS-x86_64.iso -boot d
>>>>>>> eebed5bcbe9c3a2d58ef2702c91b9db6ed9d118a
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
