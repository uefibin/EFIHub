# EFIHub

[English](README_EN.md)

EFIHub 是一个运行在 UEFI/EFI 环境中的图形化硬件调试与系统工具集合，基于 LVGL 构建，目标是在没有操作系统的环境下，也能提供相对现代、直观的图形界面和常用底层调试能力。

当前版本：**v0.4**（变更记录见 [GitHub Releases](https://github.com/uefibin/EFIHub/releases)）。

## 界面截图

### 主界面
![EFIHub 主界面](docs/images/efihub.png)

### 文件管理器（ISO 挂载与系统镜像启动）
![ISO 挂载与启动弹窗](docs/images/files-iso.png)

### 文件属性
![文件属性弹窗](docs/images/files-properties.png)

### ACPI ASL 反汇编
![ACPI ASL 反汇编](docs/images/acpi-asl.png)

### 显示缩放设置
![显示缩放设置](docs/images/settings-display.png)

## 当前功能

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
- ACPI（详细信息 / ASL 反汇编 / 十六进制）
- Files
  - FAT32 / 内置 NTFS 访问（自动 / 只读 / 禁用）
  - ISO 镜像只读挂载（UDF / ISO 9660 / Joliet / Rock Ridge，支持超过 4 GiB 文件）
  - 系统镜像启动（内存盘启动 / 直启省内存，支持 Windows 10/11 安装镜像自动挂载）
  - 地址栏导航、前进/后退、新建/复制/剪切/粘贴/重命名、固定表头
  - 文件/文件夹属性（递归统计与只读/隐藏属性修改）
- Text Editor
  - 多编码文本识别（ASCII / UTF-8 / UTF-16 BOM / GBK）
  - 文件编辑、搜索与全局拼音输入法
- BCD
- Variables（UEFI 变量管理）
- Settings
  - 显示（自动缩放、250% 挡位、缩放记忆、动画、中英文切换、启动字体状态）
  - 设备（鼠标滚轮与触摸板双指滚动方向）
  - 存储（NTFS 访问策略）

## 设计特点

- 运行于 UEFI/EFI 环境
- 基于 LVGL 8
- 浅色、简约、毛玻璃风格界面
- Mini App 式功能组织
- 统一键鼠导航、右键菜单和状态栏快捷键提示
- 支持鼠标、滚轮与 I2C-HID 精密触摸板自动接管
- 支持软件显示缩放（持久化）与 14 个已启用 Mini App 全屏自适应
- 支持中英文双语界面与全局拼音输入法
- 支持 FAT32 / NTFS / ISO 文件管理与多编码文本编辑
- 支持常见底层硬件寄存器、UEFI 变量与固件数据查看

## 键鼠操作

EFIHub 同时支持键盘、鼠标和精密触摸板操作，底部状态栏会根据当前 Mini App 显示可用快捷键。

常用操作包括：

- `Tab`：切换控件
- `方向键`：移动 / 导航
- `Enter`：进入 / 编辑 / 确认
- `Esc` / `F11`：逐层关闭弹窗或返回
- `F6`：RegTable 位宽切换（支持直接输入十六进制并按 `Enter` 写入）
- `Win + Up/Down` / 空白处双击：切换 Mini App 全屏 / 还原
- `右键` / `Shift + F10` / 长按：打开上下文菜单
- `Ctrl + N` / `Insert`：Files 中新建文件 / 文件夹
- `Ctrl + Space`：全局中英文输入法切换（也可点击任务栏“中 / 英”）
- `Shift + Win + S`：截图，保存到应用所在磁盘的 `\EFIHUB\Screenshots\SHOT0000.BMP`，编号自动递增。

## 下载

请前往 [GitHub Releases](https://github.com/uefibin/EFIHub/releases/latest) 下载最新版本：

- `EH_X64.efi`：X64 UEFI 应用

## 运行

将 `EH_X64.efi` 放入 EFI System Partition 或 U 盘中的 FAT32 分区，然后在 UEFI Shell 中运行：

```text
EH_X64.efi
```

## 注意事项

- 这是直接运行在固件环境中的底层工具，部分功能会访问硬件寄存器、I/O、PCIe、EC 等资源。
- 不同平台的 UEFI/GOP 实现存在差异，显示效果和硬件访问能力可能不同。
- 建议先在测试机上使用。

## 关于

- 名称：EFIHub
- 作者：bin
- 公众号：UEFI那点事
- 博客：https://ay123.net
