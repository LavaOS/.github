# 🌋 LavaOS

[![Architecture](https://img.shields.io/badge/Architecture-x86__64%20(64--bit%20only)-red)](https://github.com/LavaOS)
[![Language](https://img.shields.io/badge/Language-C-orange)](https://github.com/LavaOS)
[![License](https://img.shields.io/badge/License-GPLv3-brightgreen)](https://github.com/LavaOS)
[![Status](https://img.shields.io/badge/Status-Active%20Development-yellow)](https://github.com/LavaOS)

> *"Every bit has a story."*

---

## 🧠 What is LavaOS?

LavaOS is a **modern, 64-bit monolithic kernel** forked from [MinOS](https://github.com/Dcraftbg/MinOS) with a revolutionary architecture:

- **Very lightweight** - You can run LavaOS with just 64MiB of RAM (512MiB or more is ideal) and a very weak processor.
- **Fully open source** - No bloatware included.
- **No Legacy Support** - Pure 64-bit, no 16-bit DOS baggage.

---

## 🚀 Features

| Feature | Status |
|---------|--------|
| UEFI Boot (via Limine) | ✅ |
| 64-bit Monolithic Kernel | ✅ |
| Multitasking | ✅ |
| VFS (Virtual File System) | ✅ |
| Shared Memory IPC | ✅ |
| Window Manager (Pluto) | ✅ |
| Graphics (Lava2D Library) | ✅ |
| Terminal Emulator | ✅ |
| Custom Shell (Lash) | ✅ |
| Userspace LibC | ✅ |
| PS2 Keyboard/Mouse Driver | ✅ |
| RTC Clock Driver | ✅ |
| USB 3.0 Keyboard/Mouse Driver | 📝 |
| Networking Stack | 📝 |
| Audio Driver | 📝 |

---

## 📦 Submodules

LavaOS is modular by design. Core components:

| Module | Description | Language |
|--------|-------------|----------|
| [libc](https://github.com/LavaOS/libc) | Standard C Library | C |
| [lash](https://github.com/LavaOS/lash) | Lava Shell | C |
| [tree](https://github.com/LavaOS/tree) | Directory tree utility | C |
| [doomgeneric](https://github.com/Dcraftbg/doomgeneric) | DOOM (because why not) | C |

---

## 📊 Project Stats

![C](https://img.shields.io/badge/Top%20Language-C-00599C?logo=c)
![HTML](https://img.shields.io/badge/Top%20Language-HTML-E34F26?logo=html5)

> *"Yes, our top 2 languages are C and HTML. The kernel is C. The website is HTML. Problem?"*

---

## 🤝 Contributing

LavaOS is developed in the open. Feel free to:

1. Fork the repository

2. Create a feature branch

3. Submit a Pull Request

Areas that need help:

- Networking stack

- Audio driver

- Filesystem and disk drivers (ext2, FAT32, AHCI, NVME, etc...)

- Real hardware compability

- Write documentation

---

Thanks for reading!
