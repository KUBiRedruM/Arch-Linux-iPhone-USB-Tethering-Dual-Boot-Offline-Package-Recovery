# Arch Linux iPhone USB Tethering & Dual-Boot Offline Package Recovery Guide

A comprehensive, step-by-step troubleshooting guide documenting every issue, diagnostic failure, misstep, and ultimate resolution encountered while setting up iPhone USB tethering on a fresh Arch Linux installation alongside Parrot OS.

---

## 📋 Table of Contents
1. [Overview & Initial Problem State](#overview--initial-problem-state)
2. [Complete Problem & Solution Log](#complete-problem--solution-log)
3. [Final Working Step-by-Step Procedure](#final-working-step-by-step-procedure)
4. [PDF Export Instructions](#pdf-export-instructions)

---

## 1. Overview & Initial Problem State

* **Goal:** Enable internet connectivity on a newly installed Arch Linux system using iPhone USB Tethering (Personal Hotspot).
* **System Environment:** Dual-booting Arch Linux (`sda2`) and Parrot OS (`sda7`) on an `x86_64` laptop.
* **Initial Symptom:** The iPhone charges when connected to the laptop via USB, but no tethered network interface appears in `ip link` or `nmcli device status`.

---

## 2. Complete Problem & Solution Log

### ❌ Problem 1: iPhone Charges but Tethering Interface Doesn't Appear
* **Symptom:** iPhone shows charging icon, but Arch Linux does not establish a USB network connection.
* **Root Cause:** Missing `usbmuxd` service (USB Multiplex Daemon), which is required for Apple devices to handle data pairing and create the `ipheth` ethernet link on Linux.
* **Solution:** Install `usbmuxd` on Arch Linux and start the service.

---

### ❌ Problem 2: Arch Linux Has No Internet to Install `usbmuxd`
* **Symptom:** Running `pacman -S usbmuxd` fails because the system is offline.
* **Root Cause:** Catch-22 situation—internet is needed to install the tethering driver, but the tethering driver is needed to get internet.
* **Solution:** Boot into the second OS (Parrot OS), which has working internet, download the required Arch package `.pkg.tar.zst`, and transfer it to the Arch partition.

---

### ❌ Problem 3: Downloaded Arch Package via pkgs.org (Wrong Architecture / Distro)
* **Error / Misstep:** Attempted to download `389-ds-base...aarch64.rpm` from AlmaLinux 8 and OpenSUSE package lists on `pkgs.org`.
* **Root Causes:**
  1. `.rpm` files are for Red Hat / Fedora / OpenSUSE, not Arch Linux.
  2. `aarch64` is ARM architecture (e.g., Raspberry Pi or Apple Silicon), whereas the laptop uses `x86_64` (Intel/AMD).
* **Solution:** Navigated to the Arch Linux section on `pkgs.org` (or directly via `archlinux.org/packages/extra/x86_64/usbmuxd/`) and downloaded **`usbmuxd-1.1.1-4-x86_64.pkg.tar.zst`**.

---

### ❌ Problem 4: `cp: cannot stat '/home/kubi/Downloads/...': No such file or directory`
* **Command Attempted in Parrot OS:** 
  ```bash
  sudo cp ~/Downloads/usbmuxd-1.1.1-4-x86_64.pkg.tar.zst /mnt/arch/tmp/
  ```
* **Error:** File not found in `~/Downloads`.
* **Root Cause:** Firefox downloaded the `.pkg.tar.zst` file into `~/Documents` instead of `~/Downloads`.
* **Solution:** Corrected the source file path to `~/Documents/usbmuxd-1.1.1-4-x86_64.pkg.tar.zst`.

---

### ❌ Problem 5: `error: '/tmp/usbmuxd-...pkg.tar.zst': could not find or read package` on Arch
* **Symptom:** Rebooted into Arch and ran `sudo pacman -U /tmp/usbmuxd-1.1.1-4-x86_64.pkg.tar.zst`.
* **Error:** Package file missing from `/tmp`.
* **Root Cause:** 
  1. Linux clears the `/tmp` directory on reboot.
  2. The partition mounted as `/mnt/arch` inside Parrot OS was `sda2`, but the file was left on Parrot's home filesystem.
* **Solution:** Mount the Parrot OS partition directly from inside Arch to access the downloaded file.

---

### ❌ Problem 6: Syntax Error on `sudo mount /dev/parrot -name "usbmuxd*"`
* **Command Attempted:** `sudo mount /dev/parrot -name "usbmuxd*"`
* **Error:** Mount invalid argument / syntax error.
* **Root Cause:** The `mount` command requires a block device path (e.g., `/dev/sda7`) and a mount directory (e.g., `/mnt/parrot`), not search parameters like `-name`.
* **Solution:** Used `lsblk` to identify disk partitions, then mounted the correct partition properly:
  ```bash
  sudo mount /dev/sda7 /mnt/parrot
  ```

---

### ❌ Problem 7: Mounting Wrong Partition (`sda5` vs `sda7`)
* **Symptom:** Running `sudo find /mnt/parrot -name "*usbmuxd*.pkg.tar.zst"` returned no results when `sda5` was mounted.
* **Root Cause:** `sda5` was a separate storage/swap/system partition; Parrot OS home filesystem was actually residing on `sda7`.
* **Solution:** Unmounted `sda5` and mounted `sda7`:
  ```bash
  sudo umount /mnt/parrot
  sudo mount /dev/sda7 /mnt/parrot
  ```
  Result of search: `/mnt/parrot/home/kubi/Documents/usbmuxd-1.1.1-4-x86_64.pkg.tar.zst` **Found!**

---

### ❌ Problem 8: `The unit files have no installation config` Warning when Enabling Service
* **Command Run:** `sudo systemctl enable --now usbmuxd`
* **Warning Message:** `The unit files have no installation config (WantedBy=, RequiredBy=... settings in [Install] section)...`
* **Root Cause:** Normal behavior in Arch Linux. `usbmuxd` is a socket/udev-activated service and does not contain an `[Install]` block, so it cannot be permanently enabled via `systemctl enable`.
* **Solution:** Started the daemon directly:
  ```bash
  sudo systemctl start usbmuxd
  ```

---

## 3. Final Working Step-by-Step Procedure

Here is the exact sequence of commands that successfully got iPhone USB tethering online:

1. **Mount the partition containing the downloaded package (from Arch):**
   ```bash
   sudo mkdir -p /mnt/parrot
   sudo mount /dev/sda7 /mnt/parrot
   ```

2. **Install the `usbmuxd` package offline using `pacman`:**
   ```bash
   sudo pacman -U /mnt/parrot/home/kubi/Documents/usbmuxd-1.1.1-4-x86_64.pkg.tar.zst
   ```

3. **Start the `usbmuxd` service:**
   ```bash
   sudo systemctl start usbmuxd
   ```

4. **Connect iPhone & Activate:**
   * Plug the iPhone into the laptop via USB.
   * Unlock the iPhone and select **Trust This Computer**.
   * Turn **Personal Hotspot** **ON** in iPhone Settings.

5. **Result:**
   `NetworkManager Applet` pops up: **"Connection Established: You are now connected to 'Wired connection 1'"**.

---

## 4. PDF Export Instructions

### Method 1: Using Pandoc & XeLaTeX (Directly in Arch/Linux Terminal)
If you'd like to build the PDF locally on your machine, install Pandoc and compile this file:
```bash
sudo pacman -S pandoc texlive-bin texlive-latexextra
pandoc README.md -o Arch_iPhone_Tethering_Guide.pdf --pdf-engine=xelatex
```

### Method 2: Convert in Browser
1. Open this file in VS Code or GitHub.
2. Use **Print > Save as PDF** in your web browser.
