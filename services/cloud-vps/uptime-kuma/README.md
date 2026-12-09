# Uptime Kuma v2 (External Homelab Watchdog)

Uptime Kuma v2 (`louislam/uptime-kuma:2`) runs on the Azure Cloud VPS as an independent off-site watchdog for public endpoints, Azure VPS services, and internal TrueNAS LAN services (reached over Tailscale).

---

## Service Details

| Attribute | Details |
| :--- | :--- |
| **Image** | `louislam/uptime-kuma:2` |
| **Web UI** | `http://<AZURE_VPS_IP>` (port `80` → `3001/tcp`) |
| **Dockge Stack Path** | `/opt/stacks/uptime-kuma/compose.yaml` |
| **Database** | `/opt/stacks/uptime-kuma/data/kuma.db` |
| **Tailscale Node** | `azure-watchdog` (`--accept-routes --accept-dns=false`) |

---

## Tailscale Routing & DNS Isolation

The Azure VPS joins Tailscale as `azure-watchdog` with:

```bash
tailscale up --accept-routes --accept-dns=false
```

- `--accept-routes` enables direct monitoring of `192.168.0.0/24` LAN services via the TrueNAS subnet router.
- `--accept-dns=false` ensures the VPS keeps Azure's DNS if the home network or AdGuard Home goes down, allowing Uptime Kuma to continue resolving public hosts and sending external alerts.

---

## Configured Monitor Groups (6 Groups, 30 Monitors)

| Group | Count | Monitored Targets |
| :--- | :---: | :--- |
| **Public Services** | 4 | `yourdomain.com`, `yourdomain.me`, `vaultwarden.yourdomain.me`, `jellyfin.yourdomain.me` *(SSL cert expiry alerts enabled)* |
| **Azure VPS** | 3 | Dockge (`http://<AZURE_VPS_IP>:5001`), RustDesk ID (`<AZURE_VPS_IP>:21116` TCP), RustDesk Relay (`<AZURE_VPS_IP>:21117` TCP) |
| **Homelab Heartbeat** | 1 | TrueNAS Home Heartbeat (Push monitor, `120s` interval: `http://<AZURE_VPS_IP>/api/push/<PUSH_TOKEN>?status=up&msg=OK&ping=`) |
| **Homelab Core** | 6 | TrueNAS Web UI (`:8448`, `ignore_tls=1`), Nginx Proxy Manager (`:81`), AdGuard Home (`:8080`), Dockge (`:31014`), Homepage (`:3000`), Vaultwarden LAN (`:8222`, `ignore_tls=1`) |
| **Media & Arr Stack** | 9 | Jellyfin (`:8096`), Seerr (`:5055`), qBittorrent (`:8090`), Qui (`:7476`), Radarr (`:7878`), Sonarr (`:8989`), Prowlarr (`:9696`), Bazarr (`:6767`), Profilarr (`:6868`) |
| **Utilities & Gaming** | 7 | Syncthing (`:8384`), Dozzle (`:8888`), Speedtest Tracker (`:8440`), Crafty Controller (`:8443`, `ignore_tls=1`), Firefox (`:3001`), QDirStat (`:3010`), VS Code (`:3020`, accepts `401`) |
