# How to Turn Your Flashdisk Into Cloud Storage

Turn any USB flash drive into a personal, accessible-from-anywhere cloud storage. Plug it into your server, access it via web browser, and unplug it anytime to use as a regular USB drive on your laptop.

![Architecture](assets/architecture.png)

## Features

- **Web access** — Upload/download files via File Browser UI from any device
- **Plug and play** — Flashdisk stays accessible via browser while plugged into server
- **Hot-unplug safe** — Pull it out anytime, data is written directly (sync mode)
- **Works as normal USB** — exFAT format means you can plug it into any Windows/Mac/Linux laptop
- **Auto-reconnect** — Plug it back in and it's automatically detected within 30 seconds
- **Secure tunnel** — Access via Cloudflare Tunnel, no open ports needed

## Requirements

- **A physical server** with USB ports (dedicated server, Proxmox, or any Linux host)
- **A USB flash drive** (any size, will be formatted to exFAT)
- **A domain** managed by Cloudflare (for tunnel)

This guide assumes you are running **Proxmox VE** with **LXC containers**. If you are on a bare Linux server, you can skip the container parts and run File Browser directly.

## Architecture

```
┌────────────────────────────────────────────┐
│             Proxmox Host                   │
│                                            │
│  USB Flash Drive (exFAT, sync mode)        │
│         │                                  │
│         ▼ mount                            │
│    /mnt/flashdisk-name                     │
│         │                                  │
│         ▼ bind mount (mp0)                 │
│  ┌──────────────────────────┐              │
│  │   LXC Container          │              │
│  │   /mnt/flashdisk         │              │
│  │       │                  │              │
│  │  File Browser :8080      │              │
│  │       │                  │              │
│  │  Cloudflare Tunnel       │              │
│  └───────┬──────────────────┘              │
│          │                                  │
└──────────┼──────────────────────────────────┘
           │
           ▼ Internet
    https://your-flashdisk-domain.com
```

## Setup Guide

### Step 1: Prepare the Flash Drive

Plug in your USB flash drive and identify it:

```bash
lsblk -o NAME,SIZE,MODEL,FSTYPE
```

You'll see something like:
```
sdb                           14.9G Cruzer Blade
└─sdb1                        14.9G
```

Format to exFAT (warning: erases all data):

```bash
sudo mkfs.exfat -n MYFLASH /dev/sdb1
```

### Step 2: Create Mount Point and Mount with Sync

```bash
sudo mkdir -p /mnt/myflash
sudo mount -t exfat -o sync,uid=0,gid=0,umask=000 /dev/sdb1 /mnt/myflash
```

> **Why sync?** The `sync` option writes data directly to the flash drive without caching. This means when File Browser says "upload complete", the data is physically on the drive — safe to unplug.

### Step 3: Create LXC Container (Proxmox)

Create an Ubuntu 24.04 container:

```bash
pct create <CT_ID> local:vztmpl/ubuntu-24.04-standard_24.04-2_amd64.tar.zst \
  --storage local-lvm \
  --rootfs 8 \
  --memory 512 \
  --cores 2 \
  --net0 name=eth0,bridge=vmbr0,gw=10.10.10.1,ip=10.10.10.X/24 \
  --hostname myflash \
  --unprivileged 1 \
  --ostype ubuntu \
  --swap 0 \
  --onboot 1
```

Replace `<CT_ID>` with your container ID and `10.10.10.X` with an available IP.

Add bind mount to container config:

```bash
pct set <CT_ID> -mp0 /mnt/myflash,mp=/mnt/flashdisk
```

Start the container:

```bash
pct start <CT_ID>
```

### Step 4: Install File Browser

Inside the container, install File Browser:

```bash
# Download File Browser
cd /tmp
curl -fsSL https://github.com/filebrowser/filebrowser/releases/download/v2.63.15/linux-amd64-filebrowser.tar.gz -o fb.tar.gz
tar xzf fb.tar.gz
sudo mv filebrowser /usr/local/bin/
sudo chmod +x /usr/local/bin/filebrowser

# Initialize database
sudo filebrowser config init --database=/etc/filebrowser.db
sudo filebrowser config set --address=0.0.0.0 --port=8080 --root=/mnt/flashdisk --database=/etc/filebrowser.db --branding.name='My Flash'

# Create admin user
sudo filebrowser users add admin YourPassword123 --perm.admin=true
```

Create systemd service:

```bash
sudo tee /etc/systemd/system/filebrowser.service > /dev/null << 'EOF'
[Unit]
Description=File Browser - Flash Drive
After=network.target

[Service]
Type=simple
ExecStart=/usr/local/bin/filebrowser -d /etc/filebrowser.db
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now filebrowser
```

### Step 5: Setup Cloudflare Tunnel

Install cloudflared:

```bash
cd /tmp
curl -fsSL https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64 -o cloudflared
chmod +x cloudflared
sudo mv cloudflared /usr/local/bin/
```

Get your tunnel token from Cloudflare Zero Trust dashboard, then create systemd service:

```bash
sudo tee /etc/systemd/system/cloudflared.service > /dev/null << 'EOF'
[Unit]
Description=Cloudflare Tunnel
After=network.target filebrowser.service
Wants=filebrowser.service

[Service]
Type=simple
ExecStart=/usr/local/bin/cloudflared tunnel --no-autoupdate run --token YOUR_TOKEN_HERE
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now cloudflared
```

### Step 6: Auto-Reconnect Watchdog (Host)

USB devices can change names when unplugged and replugged (e.g. `sdb` → `sdd`). This watchdog monitors the flash drive by UUID and remounts + reboots the container automatically if the bind mount becomes stale.

Create the watchdog script on the **host** (Proxmox):

```bash
sudo tee /usr/local/bin/flashdisk-watchdog.sh > /dev/null << 'SCRIPT'
#!/bin/bash
# Flashdisk watchdog — auto-mount + auto-reboot CT on replug
# Runs every 30 seconds via systemd timer

FLASH_UUID="YOUR_UUID_HERE"
CT_ID=YOUR_CT_ID_HERE
HOST_MOUNT="/mnt/myflash"
CT_MOUNT="/mnt/flashdisk"

if blkid -U "$FLASH_UUID" >/dev/null 2>&1; then
  # Device detected — ensure host mount is alive
  if ! ls "$HOST_MOUNT" >/dev/null 2>&1; then
    umount -l "$HOST_MOUNT" 2>/dev/null
    mount -t exfat -o sync,uid=0,gid=0,umask=000 UUID="$FLASH_UUID" "$HOST_MOUNT" 2>/dev/null
    logger "FlashDisk: Remounted on host"
  fi

  # Check CT bind mount is alive
  if ! pct exec "$CT_ID" -- ls "$CT_MOUNT" >/dev/null 2>&1; then
    logger "FlashDisk: CT $CT_ID bind mount stale, rebooting..."
    pct reboot "$CT_ID" 2>/dev/null
    sleep 15
  fi
fi
SCRIPT

sudo chmod +x /usr/local/bin/flashdisk-watchdog.sh
```

Get your flash drive UUID:

```bash
blkid /dev/sdb1
# Example output: UUID="4EB3-F964"
```

Replace `YOUR_UUID_HERE` and `YOUR_CT_ID_HERE` in the script.

Create systemd service and timer:

```bash
sudo tee /etc/systemd/system/flashdisk-watchdog.service > /dev/null << 'EOF'
[Unit]
Description=FlashDisk Auto-Mount Watchdog
After=local-fs.target

[Service]
Type=oneshot
ExecStart=/usr/local/bin/flashdisk-watchdog.sh
EOF

sudo tee /etc/systemd/system/flashdisk-watchdog.timer > /dev/null << 'EOF'
[Unit]
Description=FlashDisk Watchdog Timer (every 30s)

[Timer]
OnBootSec=10
OnUnitActiveSec=30
AccuracySec=1

[Install]
WantedBy=timers.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now flashdisk-watchdog.timer
```

### Step 7: Verify

Check everything is running:

```bash
# File Browser
curl http://localhost:8080

# Cloudflare Tunnel
curl https://your-flashdisk-domain.com

# Bind mount inside container
pct exec <CT_ID> -- ls /mnt/flashdisk
```

Open `https://your-flashdisk-domain.com` in your browser and log in.

## Usage

| What you want | How |
|--------------|-----|
| **Upload files** | Open the web UI, drag & drop files |
| **Download files** | Click any file in the web UI |
| **Use as normal USB** | Unplug from server, plug into laptop — exFAT works everywhere |
| **Plug it back in** | Wait ~30 seconds for watchdog to detect and remount |

> ⚠️ **Important:** Do not unplug the flash drive while a file upload is in progress. Once the upload shows "complete" in the browser, it's safe to unplug (sync mode ensures data is written directly).

## Troubleshooting

### "Something really went wrong" in File Browser

The bind mount between host and container is stale. The watchdog should fix this automatically within 30 seconds. If it doesn't:

```bash
# Force reboot the container
pct reboot <CT_ID>
```

### Device name changed after replug

This is expected and handled by the watchdog. It identifies the drive by UUID, not by device name (`sdb`, `sdd`, etc.).

### Permission denied when accessing files

Ensure the flash drive is mounted with `umask=000`:

```bash
sudo mount -t exfat -o remount,umask=000 /mnt/myflash
```

## Notes

- **exFAT** is used for maximum compatibility (Windows, macOS, Linux, Android via OTG)
- **Sync mode** trades write speed for safe hot-unplug capability
- **LXC bind mounts** become stale when the underlying device is removed and replugged — this is expected LXC behavior, handled by the watchdog
- For production use, consider adding a backup strategy for important data
