# RustDesk Server (`hbbs` & `hbbr`)

Self-hosted RustDesk ID/rendezvous server (`hbbs`) and relay server (`hbbr`) running on the Azure Cloud VPS with host networking.

---

## Service Details

| Attribute | Details |
| :--- | :--- |
| **Image** | `rustdesk/rustdesk-server:latest` |
| **Containers** | `hbbs` (ID/Rendezvous), `hbbr` (Relay) |
| **Network Mode** | `host` |
| **Dockge Stack Path** | `/opt/stacks/rust-app/compose.yaml` |
| **Persistent Data** | `./data:/root` (contains `id_ed25519` and `id_ed25519.pub`) |

---

## Required Azure NSG Firewall Ports

| Port(s) | Protocol | Service |
| :--- | :--- | :--- |
| `21115` | `TCP` | `hbbs` NAT type test |
| `21116` | `TCP` & `UDP` | `hbbs` ID registration, heartbeat & hole punching |
| `21117` | `TCP` | `hbbr` relay traffic |
| `21118` | `TCP` | `hbbs` WebSocket support |
| `21119` | `TCP` | `hbbr` WebSocket support |

---

## Client Configuration

1. Open RustDesk client **Settings → Network → ID/Relay Server**.
2. Set **ID Server** to `<AZURE_VPS_IP>`.
3. Set **Relay Server** to `<AZURE_VPS_IP>`.
4. Set **Key** to the contents of `./data/id_ed25519.pub` on the Azure VPS.
