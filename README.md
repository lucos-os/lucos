# LucOS

An operating system developed primarily in **C** (~99.9%, with a single Assembly syscall entry file `.s`), featuring UEFI boot (`BOOTX64.EFI` / `sysload.efi`), a case-insensitive MS-DOS-style shell (`case does not matter`), a file manager (`Files`), a text editor (`Text Edit`), a web browser (`NET Browser`) with both GUI window rendering (currently text-mode rendering, capable of reaching sites such as Google over TLS) and a TUI/text mode in the shell, networking support (TCP/IP, DHCP, mDNS, TLS 1.2 / cryptography, SSH-2, and SFTP), and a graphical user interface (`gui`).

> **Disclaimer / Warranty Notice:**
>
> LucOS comes with **ABSOLUTELY NO WARRANTY**, to the extent permitted by applicable law. This software is provided **"as is"**, without warranty of any kind, either expressed or implied, including, without limitation, implied warranties of merchantability, fitness for a particular purpose, or non-infringement. The entire risk as to the quality, performance, and data integrity of the system lies with you. Writing disk images, partitioning, or formatting drives can overwrite or destroy existing data—use at your own risk and always keep backups. See `LICENSE.txt` for full license terms.

---

## Architecture Overview

- **Language:** Written ~99.9% in C, with a single Assembly file (`.s`) for syscall transitions.
- **Boot Flow (`sysload.efi` & `boot.cfg`):** UEFI boot sequence (`BOOTX64.EFI` -> `sysload.efi` / `SYSLOAD`). `sysload` reads `boot.cfg` (`SYSTEM_STORAGE` and `VIDEO` settings) to deterministically preload the configured critical storage stack (such as booting from USB media during installation and switching to `AHCI` or `NVME` after installation) and safely falls back to the framebuffer when dedicated video drivers are not active.
- **Kernel & Modular Libraries:** Lean core kernel supporting legacy PS/2 input (keyboard and mouse) and integrating **xHCI** (including USB Mass Storage / Bulk-Only descriptor handling) and **AHCI** as modular libraries, while **NVMe** (`nvme.drv`) is external to the built-in kernel and can be loaded via `load_driver` in `startup.cmd` or per storage layout.
- **Peripheral Detection & `startup.cmd`:** The shell's `detect [load]` command is scoped to non-critical peripherals—currently **networking** (with **audio** planned)—while manual/deterministic driver loading and environment setup (such as loading `nvme.drv`, configuring static IP or DHCP, and launching services or the GUI) are executed via `startup.cmd`.

---

## File Systems & Storage

- **Active / Supported:**
  - **FAT32** (including Long File Name support) and **NTFS** (including encryption support via `ntfs.drv`).
  - **ext4** (`ext4.drv`).
- **In Development / Planned:**
  - Support for **exFAT** and the native **LFS** (*LucOS File System*).
- **Hardware & Installation Notes:** Storage drives are initialized according to `boot.cfg` (e.g., USB boot media vs. installed `AHCI` or `NVME` storage; dynamic runtime *hot-swap*/*hot-plug* is not guaranteed). Disk images can be written to physical media using tools like Rufus or tested in QEMU. Note that `sys.run` has experienced failures during the partitioning/formatting step on the USB flash drive used for NTFS development testing.

---

## Drivers, Networking & Peripherals

- **Networking & Security:** Supports interfaces including `virtnet`, `rtl8111`, and `rtl8821ce` Wi-Fi (`rtl8821c.drv`), with a network stack featuring **TLS 1.2** and cryptography support, configurable via `net show`, `net dhcp`, `net interface <name>`, `net ip`, `net mask`, `net gateway`, `net dns`, `net wifi`, and `ping`.
- **Browser (`NET Browser`):** Available as a GUI desktop application (rendering content as text without full HTML/CSS layout yet, while capable of connecting over TLS to sites such as Google) as well as a shell/TUI workflow.
- **Remote Access:** Integrated CLI/text-mode **SSH-2** and **SFTP** client and server support (`ssh`, `sftp`, `ssh-keygen`, `ssh-keyshow`, `ssh-keycopy`, `net sshd ...`), following `help` usage.
- **Video & Audio:** Video operates in *fallback framebuffer* mode while dedicated GPU drivers are under development; **no audio driver** is currently implemented.

---

## Core Shell Commands (`help`)

Running `help` in the Shell lists available commands and TUI/GUI tools:

- **Files & Directories:** `dir [/w | /h]`, `cd <path> | cd.. | cd\`, `copy <source> <destination>`, `move <source> <destination>`, `rename <old> <newname>` (`ren`), `del <file>`, `deltree [/y] <folder>`, `mkdir <name> | md <name>`, `rmdir <name> | rd | rmd`, `type <file>`, `label <X:> [name]`, `format <X:> <fat32|ntfs> [label]`, `files [path]`, `emptytrash`.
- **Networking & Remote Access:** `detect [load]`, `net show`, `net dhcp`, `net interface <name>`, `net ip <a.b.c.d>`, `net mask <a.b.c.d>`, `net gateway <a.b.c.d>`, `net dns <a.b.c.d>`, `net wifi`, `ping <a.b.c.d>`, `net mdns ...`, `net open <url>`, `net gui [url] | browser`, `net tui ...`, `ssh ...`, `sftp ...`, `net sshd ...`.
- **System & Utilities:** `gui | shell --gui | shell --console`, `load_driver <file>.drv`, `usb list`, `crypto [status|clear|gui]`, `personalize`, `cls`, `exit`, `<program>.run`.

---

## Planned Architecture & Roadmap (`X272 -> X279`)

The items below describe the **planned** architecture and transition from base `X272` to `X279`—they are not yet implemented in the current release:

### 1. Planned Partition Layout, Drive Letters & File Systems
- **Fixed Shell ABI Drive Mapping:**
  - **EFI Partition (FAT32, no user-exposed letter):** Holds UEFI bootloaders and the rollback trigger from `Slot A` on failure, avoiding duplicate `EFI` directories inside `B:\`.
  - **`A:\` — `rollback` Partition:** Two fixed slots (~16 MB each / ~32 MB total):
    - **Slot A (fixed protection network):** Holds the validated stable recovery image (e.g., `X272`).
    - **Slot B (working / staging area):** Receives `.img.gz` downloads and writes for the new version (e.g., `X279`) while keeping `Slot A` untouched; consolidated via `B -> A` only after successful validation and update.
  - **`B:\` — `sys` Partition (LFS):** System layout comprising `B:\desktop`, `B:\downloads`, `B:\drivers` (signatures required), `B:\LICENSE.txt`, `B:\media`, `B:\programs` (signatures optional), `B:\start`, `B:\startup.cmd`, `B:\system` (including `build.info`), and `B:\trash`.
  - **`C:\` — `dat` Partition (LFS):** User workspace comprising `C:\documents`, `C:\downloads`, `C:\media\imagens`, `C:\media\videos`, `C:\media\audio`, and `C:\programs` (optional signatures; no `drivers` folder on `C:\`).
  - **`D:\+`:** External/removable media such as USB flash drives, mounted ISOs, and auxiliary QEMU disks.
- **File Systems:** Keep **ext4** read support, add **exFAT** read support, and implement initial direct **LFS** read/write support following Shell ABI contracts and magic numbers.

### 2. Planned Visibility, Read-Only Default & Write Protection
- **Read-Only Default at Boot:** `A:\` (`rollback`) and `B:\` (`sys`) mount read-only by default at boot, while `C:\` (`dat`) serves as the user starting point.
- **Visibility Without Hiding:** `A:\`, `B:\`, and `C:\` remain visible in both `Files` and the Shell to allow inspection and safe TUI/Shell usage.
- **Native Shell Elevation & Auto-Revocation:** Temporary write access on `A:\` and `B:\` is granted via a native Shell command (no external modules), with optional automatic revocation when closing the Shell or after an idle timeout.
- **Real-Time Write Blocking:** Unauthorized write attempts on read-only drives are intercepted immediately by the ABI, with `Files` stopping the operation and displaying a block/prohibited cursor/icon.

### 3. Planned Ring 3 Updater (`X272 -> X279`)
- Runs as an independent Ring 3 process in **C without `libc` or Linux abstractions**, using the Shell ABI's network and filesystem services.
- Periodically checks GitHub releases (`https://github.com/lucos-os/lucos/releases`) from `X272`, downloads newer `.img.gz` assets into **Slot B** on `A:\` while keeping **Slot A** intact, validates before applying, copies `B -> A` upon successful update, or rolls back from **Slot A** if power loss or write/boot failure occurs.
- Includes explicit user options to **disable update** and choose **"update not now"**.

### 4. Planned Build Metadata, Authenticity & "About" Panel
- **Build Metadata (`B:\system\build.info`):** Plain `KEY=VALUE` metadata generated by the Debian `.sh` build script (`SYSTEM_NAME`, `BUILD_VERSION`, `BUILD_ID`, `BUILD_DATE`, `LICENSE_FILE`, `SIGNATURE_STATUS`, plus optional `SIGNATURE_REF` and `PUBLIC_KEY_ID` when signed via `Cripto`).
- **"About" Panel (Settings):** Reads `B:\system\build.info` and checks `B:\LICENSE.txt` to show version, build ID, runtime environment (`QEMU` / USB media / installed disk), and signature status (`Cópia genuína / íntegra`, `Build <VERSÃO> — sem assinatura verificada`, `Build <VERSÃO> — assinatura inválida / divergente`, or `Registro da build ausente ou incompleto`) informatively without blocking execution or ads.
- **PKI & Release Pipeline:** Author keeps the private key exclusively; public key can be distributed via system and GitHub. Centralized `Cripto` utility handles NTFS keys, driver signatures (mandatory in `B:\drivers`), optional program signatures, and SSH/SFTP keys across the Debian `.sh` build -> QEMU / Rufus USB -> `sys.run` disk install (copying `LICENSE.txt`, `build.info`, and signature/key files to `B:\`) -> GitHub release flow. See `LICENSE.txt` for full license terms.
