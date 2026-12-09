# Cloudflare Tunnel (`cloudflared`)

Cloudflare Tunnel creates an encrypted outbound-only tunnel between your local environment and Cloudflare's edge network, exposing services without opening router firewall ports or sharing public IP addresses.

---

## Service Details

| Attribute | Details |
| :--- | :--- |
| **Image** | `cloudflare/cloudflared:latest` |
| **Outbound Connection** | Port `443/tcp` and `7844/udp` (QUIC) |
| **Public Ports Required** | **None** (Fully ingress firewalled) |

---

## Setup Guide

1. Log into your [Cloudflare Zero Trust Dashboard](https://one.dash.cloudflare.com/).
2. Navigate to **Networks** > **Tunnels** > **Create a tunnel** (Select **Cloudflared**).
3. Assign a name (e.g. `homelab-gateway`).
4. Copy the tunnel token provided in the Docker command modal.
5. Create your `.env` file:
   ```bash
   cp .env.example .env
   ```
6. Paste the token into `CLOUDFLARE_TUNNEL_TOKEN` inside `.env`.
7. Start the container:
   ```bash
   docker compose up -d
   ```
8. In the Cloudflare dashboard, add **Public Hostnames** pointing to your local services (e.g. `jellyfin.yourdomain.com` -> `http://192.168.1.100:8096`).

---

## Android Gateway Tunnel (Rooted OnePlus 6T / Magisk)

A secondary remotely-managed `cloudflared` tunnel (`OnePlus-6T`) runs directly on the rooted OnePlus 6T Tailscale gateway (`aarch64`, Android 14) as a Magisk module so the gateway dashboard remains reachable even if TrueNAS is offline.

### Module Layout & Runtime Paths

| Path | Purpose |
| :--- | :--- |
| `/data/adb/modules/cloudflared/bin/cloudflared` | Static `cloudflared-linux-arm64` binary |
| `/data/adb/modules/cloudflared/system/etc/resolv.conf` | Magisk systemless DNS resolver overlay (`1.1.1.1`, `8.8.8.8`) |
| `/data/adb/modules/cloudflared/service.sh` | Boot service waiting for `sys.boot_completed=1` and `tailscale0` IPv4 |
| `/data/adb/cloudflared/token` | Tunnel token file (`chmod 600`) |
| `/data/adb/cloudflared/cloudflared.log` | Runtime log output |

### Android Runtime Notes

- Run with `--no-autoupdate` and `SSL_CERT_DIR=/apex/com.android.conscrypt/cacerts` so Go's TLS client uses Android's system CA bundle.
- Static Linux Go binaries require `/etc/resolv.conf`, which Android omits by default. The Magisk `system/etc/resolv.conf` overlay supplies it cleanly on boot.
- **Self-Healing Watchdog (`gateway-watchdog`):** A companion Magisk module monitors LAN/WAN/daemon health via a 7-state machine, maintains kernel policy-route guards (`pref 12900` for local LAN and `pref 30500` fallback if Android drops `29998`, alongside `captive_portal_mode=0`), uses `usb/present` to distinguish real mains outages from ACCA charging coasting, and caps guarded reboots at 3 per 24 hours.

### Ingress, Cloudflare Access & Homepage

- **Public Hostname:** `oneplus.<YOUR_DOMAIN>` -> `http://<TAILSCALE_IP>:8080` (`tailscale-dash`, bound strictly to `tailscale0`).
- **Zero Trust Access Policy:** Protected by a Cloudflare Access self-hosted application (`24h` session, One-Time PIN email allow policy for the owner's email).
- **Homepage Link:** Listed under **Network & Security** -> **Phone Gateway** in Homepage's `services.yaml` pointing to `https://oneplus.<YOUR_DOMAIN>`.
- **Dashboard Watchdog & Logs:** `tailscale-dash` exposes a read-only `gateway-watchdog` status card and a full Phone Logs viewer (`logcat`, `dmesg`, `magisk`, daemon logs, Copy/Download/Bundle with automatic token redaction).
