# Broadcom BCM4331 WiFi Fix for Pop!_OS / Ubuntu

## Problem
After a fresh installation of Pop!_OS (or Ubuntu), the Broadcom BCM4331 WiFi adapter is not detected. The system shows "no WiFi" or the wireless interface is missing entirely.

## Symptoms
- `nmcli device status` shows no WiFi device
- `ip link show` displays no `wlp*` wireless interface
- `nmcli radio all` shows `WIFI-HW: missing`
- Only Ethernet (wired) connection works

## Hardware Affected
- **Chip**: Broadcom BCM4331 802.11a/b/g/n
- **PCI ID**: 03:00.0 Network controller

## Solution

### Step 1: Verify the WiFi Hardware
Check if the Broadcom WiFi card is detected by the system:

```bash
lspci | grep -i network
```

Expected output:
```
03:00.0 Network controller: Broadcom Inc. and subsidiaries BCM4331 802.11a/b/g/n (rev 02)
```

### Step 2: Check Current Driver Status
```bash
lspci -k | grep -A 3 -i network
```

If you see `Kernel driver in use: bcma-pci-bridge`, the correct driver is NOT loaded.

### Step 3: Install the Proprietary Broadcom Driver
Connect via Ethernet cable (or use USB tethering from phone), then run:

```bash
sudo apt update
sudo apt install -y bcmwl-kernel-source
```

This installs the `bcmwl-kernel-source` package which contains the proprietary `wl` driver for Broadcom WiFi.

### Step 4: Load the Correct Driver
Unload the incorrect drivers and load the `wl` driver:

```bash
sudo modprobe -r b43 ssb bcma
sudo modprobe wl
```

### Step 5: Verify WiFi is Working
Check that the wireless interface now appears:

```bash
nmcli device status
```

Expected output should show a `wlp*` device with type `wifi`:
```
DEVICE           TYPE      STATE                   CONNECTION         
wlp3s0           wifi      disconnected            --                 
```

### Step 6: Connect to WiFi Network
List available networks:
```bash
nmcli device wifi list
```

Connect to your network:
```bash
nmcli device wifi connect "YOUR_SSID" password "YOUR_PASSWORD"
```

Or use the system Settings → WiFi GUI.

## Alternative: B43 Driver (Open Source)
The open-source `b43` driver may work but often has issues with BCM4331. If you prefer open-source drivers:

```bash
sudo apt install -y firmware-b43-installer
sudo modprobe -r bcma
sudo modprobe b43
```

**Note**: The `b43` driver did not work reliably for BCM4331 in testing. The `bcmwl-kernel-source` (proprietary) is recommended.

## Quick Reference - All Commands

```bash
# 1. Update package list
sudo apt update

# 2. Install Broadcom proprietary driver
sudo apt install -y bcmwl-kernel-source

# 3. Unload old drivers, load new driver
sudo modprobe -r b43 ssb bcma
sudo modprobe wl

# 4. Verify WiFi interface exists
nmcli device status

# 5. List available networks
nmcli device wifi list

# 6. Connect to WiFi
nmcli device wifi connect "SSID" password "PASSWORD"
```

## Troubleshooting

### Check if driver is loaded
```bash
lsmod | grep wl
```

### Check RF kill status
```bash
rfkill list all
```

If WiFi is blocked:
```bash
sudo rfkill unblock wifi
```

### Check kernel messages
```bash
dmesg | grep -i wifi
dmesg | grep -i brcm
```

### Reboot (if needed)
If WiFi still doesn't work after installation, reboot:
```bash
sudo reboot
```

## Why This Happens
Broadcom WiFi chips require proprietary firmware that cannot be included in the default Linux kernel due to licensing restrictions. The `bcmwl-kernel-source` package provides the necessary proprietary driver (`wl`) that must be installed separately after OS installation.

## Notes
- Requires internet connection (use Ethernet or USB tethering)
- Driver must be reinstalled after kernel upgrades
- Works on Pop!_OS 24.04, Ubuntu 24.04, and similar derivatives
