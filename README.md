[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Proxmox%20LXC-orange)](#)
[![Tested](https://img.shields.io/badge/Tested-Proxmox%208.x-blue)](#)

# How to Turn Your Flashdisk Into Cloud Storage

Turn any USB flash drive into a personal, anywhere-accessible cloud storage. Plug it into your server, access it via a web browser, and unplug it anytime to use as a regular USB drive on your laptop.

![Architecture](assets/architecture.svg)

## Features

- **Web access** — Upload and download files from any device via File Browser UI
- **Plug and play** — Stays accessible through the browser while plugged into the server
- **Hot-unplug safe** — Sync mode writes data directly to the physical drive, safe to remove anytime
- **Works as a normal USB** — exFAT format works on any Windows, macOS, or Linux laptop without extra software
- **Auto-reconnect** — Plug it back in and the server detects it within 30 seconds
- **Secure tunnel** — Cloudflare Tunnel provides access without opening firewall ports

## Requirements

- A physical server with USB ports (dedicated server, Proxmox VE 8.x, or any Linux host)
- A USB flash drive (any size; will be formatted to exFAT)
- A domain managed by Cloudflare (for the tunnel)
- Basic familiarity with the Linux command line

This guide assumes you are running **Proxmox VE** with **LXC containers**. If you are on a bare Linux server, you can skip the container sections and run File Browser directly on the host.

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
           ▼
    https://your-domain.com
```

## Setup Guide

### Step 1: Prepare the Flash Drive

Plug in your USB flash drive and identify it:

```bash
lsblk -o NAME,SIZE,MODEL,FSTYPE
```

You will see output similar to:

```
sdb                           14.9G Cruzer Blade
└─sdb1                        14.9G
```

Note the device name (e.g. `/dev/sdb1`) and get the UUID:

```bash
blkid /dev/sdb1
# Example output: /dev/sdb1: UUID="4EB3-F964" TYPE="exfat"
```

Save the UUID — you will need it later.

Format to exFAT (**warning:** erases all data on the drive):

```bash
sudo mkfs.exfat -n MYFLASH /dev/sdb1
```

### Step 2: Mount with Sync Mode

```bash
sudo mkdir -p /mnt/myflash
sudo mount -t exfat -o sync,uid=0,gid=0,umask=000 /dev/sdb1 /mnt/myflash
```

> **Why sync?** The `sync` option writes data directly to the flash drive without caching. When File Browser says "upload complete", the data is physically on the drive and safe to unplug immediately.

#### Persist Mount Across Reboots

Add the mount to `/etc/fstab` so it re-mounts automatically after a server reboot:

```bash
# Replace "4EB3-F964" with your actual UUID from Step 1
echo 'UUID=4EB3-F964  /mnt/myflash  exfat  sync,uid=0,gid=0,umask=000,nofail  0  0' | sudo tee -a /etc/fstab
```

The `nofail` flag is important — it allows the system to boot normally even when the flash drive is not plugged in.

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

Replace `<CT_ID>` with your container ID and `10.10.10.X` with an available IP on your network.

Add the bind mount to the container configuration:

```bash
pct set <CT_ID> -mp0 /mnt/myflash,mp=/mnt/flashdisk
```

Start the container:

```bash
pct start <CT_ID>
```

### Step 4: Install File Browser

Enter the container and install File Browser:

```bash
pct enter <CT_ID>
```

Download and install File Browser (always fetches the latest release):

```bash
# Install File Browser using the official script
curl -fsSL https://raw.githubusercontent.com/filebrowser/filebrowser/master/get.sh | bash
```

If the automatic script is not available, download manually from the [releases page](https://github.com/filebrowser/filebrowser/releases):

```bash
cd /tmp
# Check https://github.com/filebrowser/filebrowser/releases for the latest version
curl -fsSL https://github.com/filebrowser/filebrowser/releases/download/v2.63.15/linux-amd64-filebrowser.tar.gz -o fb.tar.gz
tar xzf fb.tar.gz
sudo mv filebrowser /usr/local/bin/
sudo chmod +x /usr/local/bin/filebrowser
```

Initialize and configure the File Browser database:

```bash
sudo filebrowser config init --database=/etc/filebrowser.db
sudo filebrowser config set \
  --address=0.0.0.0 \
  --port=8080 \
  --root=/mnt/flashdisk \
  --database=/etc/filebrowser.db \
  --branding.name='My Flash'
```

Create the admin user (change the password):

```bash
sudo filebrowser users add admin YourPassword123 --perm.admin=true
```

Create a systemd service so File Browser starts automatically:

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

Verify it is running:

```bash
curl -s -o /dev/null -w "%{http_code}" http://localhost:8080
# Should return: 200
```

Exit the container:

```bash
exit
```

### Step 5: Setup Cloudflare Tunnel

Cloudflare Tunnel provides secure remote access without opening any firewall ports.

#### Get a Tunnel Token

1. Log in to the [Cloudflare Zero Trust dashboard](https://one.dash.cloudflare.com)
2. Go to **Networks** → **Tunnels**
3. Click **Create a tunnel**
4. Select **Cloudflared** as the connector type
5. Name your tunnel (e.g. `myflash`)
6. Copy the token shown on the next screen (it looks like `eyJhIjoi...`)

#### Install and Configure Cloudflared

Inside the container:

```bash
# Download cloudflared
cd /tmp
curl -fsSL https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64 -o cloudflared
chmod +x cloudflared
sudo mv cloudflared /usr/local/bin/
```

Create the systemd service:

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
```

Replace `YOUR_TOKEN_HERE` with the token you copied from the dashboard.

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now cloudflared
```

#### Configure DNS

In your Cloudflare dashboard:

1. Go to **Networks** → **Tunnels**
2. Click your tunnel
3. Under **Public Hostname**, add:
   - **Subdomain**: `flash` (or your preference)
   - **Domain**: your domain (e.g. `example.com`)
   - **Service type**: HTTP
   - **URL**: `localhost:8080`

Your flash drive will be accessible at `https://flash.example.com`.

### Step 6: Auto-Reconnect Watchdog (Host)

USB devices can change names when unplugged and replugged (for example, `sdb` may become `sdd`). This watchdog monitors the flash drive by UUID and automatically remounts and rebinds it inside the container.

Create the watchdog script on the **Proxmox host**:

```bash
sudo tee /usr/local/bin/flashdisk-watchdog.sh > /dev/null << 'SCRIPT'
#!/bin/bash
# Flashdisk watchdog — auto-mount + auto-reboot CT on replug
# Runs every 30 seconds via systemd timer

FLASH_UUID="YOUR_UUID_HERE"
CT_ID=YOUR_CT_ID_HERE
HOST_MOUNT="/mnt/myflash"

if blkid -U "$FLASH_UUID" >/dev/null 2>&1; then
  # Device detected by UUID — ensure host mount is alive
  if ! ls "$HOST_MOUNT" >/dev/null 2>&1; then
    umount -l "$HOST_MOUNT" 2>/dev/null
    mount UUID="$FLASH_UUID" "$HOST_MOUNT" -t exfat -o sync,uid=0,gid=0,umask=000 2>/dev/null
    logger "FlashDisk: Remounted on host"
  fi

  # Check CT bind mount is alive
  if ! pct exec "$CT_ID" -- ls /mnt/flashdisk >/dev/null 2>&1; then
    logger "FlashDisk: CT $CT_ID bind mount stale, rebooting..."
    pct reboot "$CT_ID" 2>/dev/null
    sleep 15
  fi
fi
SCRIPT

sudo chmod +x /usr/local/bin/flashdisk-watchdog.sh
```

Replace `YOUR_UUID_HERE` (the UUID from Step 1) and `YOUR_CT_ID_HERE` (the container ID from Step 3) in the script.

Create the systemd service and timer:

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

### Step 7: Verify the Setup

Run these checks to confirm everything is working:

```bash
# Check File Browser inside the container
pct exec <CT_ID> -- curl -s -o /dev/null -w "%{http_code}" http://localhost:8080
# Should return: 200

# Check the bind mount is accessible
pct exec <CT_ID> -- ls /mnt/flashdisk

# Check the tunnel status
pct exec <CT_ID> -- systemctl status cloudflared --no-pager | grep Active

# Test from outside
curl -s -o /dev/null -w "%{http_code}" https://flash.example.com
# Should return: 200
```

Open `https://flash.example.com` in your browser and log in with the credentials you set in Step 4.

## Usage

| What you want | How |
|--------------|-----|
| Upload files | Open the web UI, drag and drop files |
| Download files | Click any file in the web UI |
| Use as normal USB | Unplug from server, plug into any laptop — exFAT works everywhere |
| Plug it back in | Wait about 30 seconds for the watchdog to detect and remount |
| Check storage usage | The sidebar shows used space at the bottom |

> **Important:** Do not unplug the flash drive while a file upload is in progress. When the browser shows "complete", the data is physically on the drive because of sync mode — safe to remove.

## Troubleshooting

### "Something really went wrong" in File Browser

The bind mount between the host and container is stale. The watchdog should detect and fix this within 30 seconds. If it does not:

```bash
# Force reboot the container manually
pct reboot <CT_ID>
```

### Device name changed after replug

This is expected. The watchdog identifies the drive by UUID, not by its device name (`sdb`, `sdd`, etc.). As long as the UUID matches, the drive will be found and mounted.

### Permission denied when accessing files

Ensure the flash drive is mounted with `umask=000`:

```bash
sudo mount -t exfat -o remount,umask=000 /mnt/myflash
```

### Container won't start

Check if the bind mount path exists on the host:

```bash
ls -la /mnt/myflash
```

If the directory does not exist, create it:

```bash
sudo mkdir -p /mnt/myflash
```

### Tunnel not connecting

Verify the cloudflared service status inside the container:

```bash
pct exec <CT_ID> -- systemctl status cloudflared --no-pager
```

Common issues:
- The tunnel token is incorrect — recheck the token from the Cloudflare dashboard
- The domain DNS is not pointing to Cloudflare — ensure your nameservers are set to Cloudflare

## Notes

- **exFAT** is used for maximum compatibility (Windows, macOS, Linux, Android via OTG)
- **Sync mode** trades write speed for safe hot-unplug capability
- **LXC bind mounts** become stale when the underlying device is removed and replugged — this is expected LXC behavior; the watchdog handles it automatically
- For production use, consider setting up automated backups for important data on the flash drive
