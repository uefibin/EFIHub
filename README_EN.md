# EFIHub

[中文](README.md)

EFIHub is a graphical hardware debugging and system utility suite designed to run directly in UEFI/EFI environments. It is built with LVGL and aims to provide a modern, intuitive interface for low-level diagnostics without requiring an operating system.

Current version: **v0.3**.

## Screenshot

![EFIHub main screen](docs/images/efihub.png)

## Changes in v0.3

- Add the **Variables** UEFI variable manager with enumeration, search, editable filter, creation, chunked editing (up to 1 MiB in 512-byte segments), raw import/export, deletion, and `BootOrder` reordering.
- Add mouse, scroll wheel, and precision touchpad support: automatically detects and enables I2C-HID precision touchpads on startup (bottom-right press and two-finger tap right-click, two-finger vertical scrolling, palm rejection, and clean restore on exit), with concurrent relative and absolute pointer reporting.
- Add built-in NTFS filesystem support with session-scoped *Auto*, *Read-only*, and *Disabled* policies (dirty, hibernated, and read-only volumes are restricted automatically); Files assigns display drive letters starting from `C:` and shows volume capacity.
- Add a global Chinese Pinyin IME (continuous full-pinyin, common phrases, first-character correction, and suffix continuation), toggled via the taskbar indicator or `Ctrl+Space`.
- Expand **Settings**: add a **Devices** page (mouse wheel and touchpad two-finger scroll directions); add software display scaling, global animations toggle, session-scoped English/Chinese switching, and boot font status to **Display**; add NTFS policy control to **Storage**.
- Enhance **Files** and **Text Editor**: clickable breadcrumb path bar, back/forward history, create file/folder, copy/cut/paste, rename, and properties with recursive folder statistics and read-only/hidden attribute editing; automatic ASCII / UTF-8 / UTF-16 BOM / GBK text decoding.
- Unify right-click and `Shift+F10` context menus, modal confirmation dialogs, and layered `Esc`/`F11` dismissal; expand SMBIOS Type 0–46 field decoding.
- Rework software display scaling to keep the native physical GOP mode locked after boot, dynamically offer valid scale steps (`100%`–`200%`), relayout desktop/focus highlight/status bar/active & fullscreen windows, and remap pointer coordinates proportionally.
- Cover all 3,500 Level-1 common Simplified Chinese characters (3,502 Han glyphs total) in the built-in font, and fix blurry Chinese rendering when Windows boot fonts are present (built-in font takes priority; boot font serves as fallback for rare characters).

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
- ACPI
- Files
  - Built-in NTFS access (Auto / Read-only / Disabled)
  - Breadcrumb navigation, back/forward history, file operations
  - Properties dialog with recursive counts and read-only/hidden attributes
- Text Editor
  - Auto encoding detection (ASCII / UTF-8 / UTF-16 BOM / GBK)
  - File editing, search, and global Pinyin IME
- BCD
- Variables (UEFI variable manager)
- Settings
  - Display (scaling, animations, language switch, boot font status)
  - Devices (mouse wheel and touchpad scroll directions)
  - Storage (NTFS access policy)

## Design Highlights

- Runs directly in UEFI/EFI
- Built with LVGL 8
- Clean, light, glass-style UI
- Mini App based organization
- Unified keyboard/mouse navigation, context menus, and shortcut hints
- Mouse, wheel, and automatic I2C-HID precision touchpad support
- Software display scaling and fullscreen-adaptive layouts across all 14 enabled Mini Apps
- Bilingual UI (English / Simplified Chinese) and global Pinyin IME
- FAT32 / NTFS file management and multi-encoding text editor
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
- `F12` / `Print Screen`: save a screenshot to `\Screenshots\Screenshot-0001.bmp` on the application's drive. File numbers increase automatically. Print Screen requires firmware support for the SysRq key state.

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

