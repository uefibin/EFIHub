# EFIHub

[中文](README.md)

EFIHub is a graphical hardware debugging and system utility suite designed to run directly in UEFI/EFI environments. It is built with LVGL and aims to provide a modern, intuitive interface for low-level diagnostics without requiring an operating system.

Current version: **v0.4** (see [GitHub Releases](https://github.com/uefibin/EFIHub/releases) for changelogs).

## Screenshots

### Main Desktop
![EFIHub main screen](docs/images/efihub.png)

### Files (ISO Mount & Boot)
![ISO mount and boot modal](docs/images/files-iso.png)

### File Properties
![File properties dialog](docs/images/files-properties.png)

### ACPI ASL Disassembly
![ACPI ASL disassembly](docs/images/acpi-asl.png)

### Display Scaling Settings
![Display scaling settings](docs/images/settings-display.png)

## Current Features

- I/O Index
- I/O Space
- Memory
- PCIe
- EC
- SMBIOS
- CPU
  - Overview
  - MSR
  - CPUID
- USB
- ACPI (Details / ASL Disassembly / Hex)
- Files
  - FAT32 / built-in NTFS access (Auto / Read-only / Disabled)
  - Read-only ISO image mounting (UDF / ISO 9660 / Joliet / Rock Ridge, including `>4 GiB` files)
  - UEFI ISO boot (RAM Disk / Direct Boot, automatic Windows 10/11 installer ISO mounting in WinPE)
  - Breadcrumb navigation, back/forward history, file operations, pinned table headers
  - Properties dialog with recursive counts and read-only/hidden attributes
- Text Editor
  - Auto encoding detection (ASCII / UTF-8 / UTF-16 BOM / GBK)
  - File editing, search, and global Pinyin IME
- BCD
- Variables (UEFI variable manager)
- Settings
  - Display (auto-scaling, `250%` option, persisted scale, animations, language switch, boot font status)
  - Devices (mouse wheel and touchpad scroll directions)
  - Storage (NTFS access policy)

## Design Highlights

- Runs directly in UEFI/EFI
- Built with LVGL 8
- Clean, light, glass-style UI
- Mini App based organization
- Unified keyboard/mouse navigation, context menus, and shortcut hints
- Mouse, wheel, and automatic I2C-HID precision touchpad support
- Persisted software display scaling and fullscreen-adaptive layouts across all 14 enabled Mini Apps
- Bilingual UI (English / Simplified Chinese) and global Pinyin IME
- FAT32 / NTFS / ISO file management and multi-encoding text editor
- Low-level hardware register, UEFI variable, and firmware data inspection

## Keyboard & Pointer Navigation

EFIHub supports keyboard, mouse, and precision touchpad input. The bottom status bar displays shortcuts for the currently active Mini App.

Common shortcuts include:

- `Tab`: switch controls
- `Arrow Keys`: move / navigate
- `Enter`: open / edit / confirm
- `Esc` / `F11`: dismiss popups layer by layer or go back
- `F6`: switch RegTable access width (supports direct hex entry + `Enter` to write)
- `Win + Up/Down` / double-click blank area: toggle fullscreen
- `Right-click` / `Shift + F10` / long-press: open context menu
- `Ctrl + N` / `Insert`: create a new file / folder in Files
- `Ctrl + Space`: toggle global English / Chinese Pinyin IME (also clickable in the taskbar)
- `Shift + Win + S`: save a screenshot to `\EFIHUB\Screenshots\SHOT0000.BMP` on the application's drive. File numbers increase automatically.

## Download

Download the latest build from [GitHub Releases](https://github.com/uefibin/EFIHub/releases/latest):

- `EH_X64.efi`: X64 UEFI application

## Run

Copy `EH_X64.efi` to an EFI System Partition or a FAT32 USB drive, then launch it from UEFI Shell:

```text
EH_X64.efi
```

## Notes

- EFIHub is a low-level firmware utility and some features access hardware registers, I/O ports, PCIe configuration space, EC resources, and other platform-specific interfaces.
- UEFI and GOP implementations vary across platforms, so display behavior and hardware access capabilities may differ.
- Testing on non-production hardware is recommended.

## About

- Name: EFIHub
- Author: bin
- WeChat Official Account: UEFI那点事
- Blog: https://ay123.net
