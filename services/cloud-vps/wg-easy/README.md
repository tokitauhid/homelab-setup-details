# wg-easy (Archived / Stopped)

> **Status:** Stopped (`Exited`) on the Azure Cloud VPS — superseded by the **Tailscale** mesh VPN (`azure-watchdog`). Preserved here as an archived template.

WireGuard VPN server with a web management UI (`ghcr.io/wg-easy/wg-easy`).

---

## Service Details

| Attribute | Details |
| :--- | :--- |
| **Image** | `ghcr.io/wg-easy/wg-easy` |
| **WireGuard Port** | `51820/udp` |
| **Web UI Port** | `51821/tcp` |
| **Dockge Stack Path** | `/opt/stacks/wireguard/compose.yaml` |
| **Config Volume** | `./.wg-easy:/etc/wireguard` |

---

## Deployment

```bash
cp .env.example .env
docker compose up -d
```
