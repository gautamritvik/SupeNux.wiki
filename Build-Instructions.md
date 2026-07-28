# Build Instructions

SupeNux is built by remastering Ubuntu. This page describes how to build a custom SupeNux ISO from scratch.

## Prerequisites

- Ubuntu 26.04 ISO
- Cubic (Custom Ubuntu ISO Creator) or live-build
- A working Linux system with at least 30 GB of free space

## Building with Cubic

### 1. Install Cubic

```bash
sudo apt update
sudo apt install cubic -y
```

### 2. Start a New Project

1. Launch Cubic from the application menu
2. Select a project directory for the SupeNux build
3. Select the Ubuntu ISO as the source
4. Choose a custom ISO filename

### 3. Customize the System

Inside the Cubic chroot environment:

```bash
# Set the OS name
echo "SupeNux 1.0.0" > /etc/hostname

# Update os-release
cat > /etc/os-release << 'EOF'
PRETTY_NAME="SupeNux 1.0.0"
NAME="SupeNux"
VERSION_ID="1.0.0"
VERSION="1.0.0"
ID=supenux
ID_LIKE=ubuntu
HOME_URL="https://github.com/gautamritvik/SupeNux"
SUPPORT_URL="https://github.com/gautamritvik/SupeNux/issues"
BUG_REPORT_URL="https://github.com/gautamritvik/SupeNux/issues"
PRIVACY_POLICY_URL="https://github.com/gautamritvik/SupeNux/blob/main/LICENSE"
LOGO=supenux-logo
EOF

# Install Plymouth theme
apt install plymouth plymouth-themes -y
```

### 4. Add Branding Assets

Copy your custom Plymouth boot splash and wallpaper into the chroot:

```bash
cp background.png /usr/share/plymouth/themes/supenux/
cp wallpaper.jpg /usr/share/backgrounds/supenux-wallpaper.jpg
```

### 5. Generate the ISO

1. Exit the chroot
2. Configure your GRUB and installer settings in Cubic
3. Generate the ISO

## Manual ISO Remastering

Alternatively, you can use `live-build`:

```bash
sudo apt install live-build -y
mkdir supenux-live && cd supenux-live
lb config --distribution resolute
# Customize config/
sudo lb build
```

## After Building

- The resulting `.iso` file can be written to a USB drive
- It can be booted on any x86_64 computer
- Share it on the [Releases](https://github.com/gautamritvik/SupeNux/releases) page
