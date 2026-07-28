# Installation Guide

## System Requirements

- **CPU:** x86_64 (64-bit) processor
- **RAM:** 4 GB minimum (8 GB recommended)
- **Storage:** 30 GB minimum
- **Bootable USB drive** (8 GB or larger)

## Installation Steps

### 1. Download the ISO

Download the latest SupeNux ISO from the [Releases](https://github.com/gautamritvik/SupeNux/releases) page.

### 2. Create a Bootable USB

Use [Balena Etcher](https://www.balena.io/etcher/), Rufus (Windows), or `dd` (Linux/Mac) to write the ISO to a USB drive:

```bash
# On Linux/Mac (replace /dev/sdX with your USB device)
sudo dd if=SupeNux-1.0.0.iso of=/dev/sdX bs=4M status=progress
```

### 3. Boot from USB

1. Insert the USB drive into your computer
2. Restart and enter the boot menu (usually F12, F2, or Del)
3. Select the USB drive
4. Choose **Install SupeNux** from the boot menu

### 4. Install

Follow the on-screen installer:

1. Select your language and keyboard layout
2. Connect to the internet (optional)
3. Choose installation type (Erase disk or manual partitioning)
4. Create a user account
5. Wait for the installation to complete
6. Reboot when prompted

### VirtualBox Installation

1. Create a new VM with:
   - Type: Linux
   - Version: Ubuntu (64-bit)
   - RAM: 4096 MB minimum
   - Hard disk: 30 GB VMDK (dynamically allocated)
2. Attach the SupeNux ISO to the optical drive
3. Boot and follow the normal installation steps
4. After install, remove the ISO from the optical drive and reboot
