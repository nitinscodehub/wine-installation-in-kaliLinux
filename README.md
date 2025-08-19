# 🍷 Wine Installation in Kali Linux / Ubuntu

This repo provides a **simple, student-friendly guide** to install and use [Wine](https://www.winehq.org/) on **Kali Linux / Ubuntu / Debian-based systems**.  
Wine ( **W**ine **I**s **N**ot an **E**mulator ) is a compatibility layer that lets you run **Windows applications (.exe / .msi)** on Linux without needing a full Windows OS or a heavy virtual machine.

---

## ✨ Why Use Wine?
- Run popular Windows software on Linux (e.g., **Notepad++**, **7-Zip**, some games/tools).
- No Virtual Machine needed → lighter on **CPU/RAM**.
- Integrates well with Linux file system & desktop.

---

## 🖥 Requirements
- Debian/Ubuntu-based Linux distro (Kali, Ubuntu, Mint, Pop!_OS, etc.)
- Internet connection
- Recommended: **64-bit OS**
- A normal user account with `sudo` access

---

## ⚡ Installation Steps

### 1. Enable 32-bit architecture
```bash
sudo dpkg --add-architecture i386
sudo apt update
