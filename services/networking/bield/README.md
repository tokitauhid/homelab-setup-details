# Bield (Tailnet Control Plane & Node Monitor)

Bield (`ghcr.io/manasseh-fikadu/bield:latest`) is a self-hosted control plane and dashboard for monitoring and managing every machine on a Tailscale tailnet. It provides zero-agent round-trip time (RTT) monitoring, node key expiry alerts, automatic HTTPS/HTTP serving over the tailnet, and browser-based Tailscale SSH where permitted by ACLs.

---

## Service Details

| Attribute | Details |
| :--- | :--- |
| **Image** | `ghcr.io/manasseh-fikadu/bield:latest` |
| **Setup / Web UI** | `http://<SERVER_IP>:4700` |
| **Tailnet Hostname** | `bield` |
| **Persistent Volume** | `bield-data:/data` |
| **TrueNAS Dockge Stack** | `/mnt/main_pool/Docker_Configs/stacks/bield/compose.yaml` |

---

## Deployment

1. **Configure Environment**:
   ```bash
   cp .env.example .env
   ```

2. **Start the Stack**:
   ```bash
   docker compose up -d
   ```

3. **Initial Setup**:
   - Open `http://<SERVER_IP>:4700` in your browser to complete onboarding and connect Bield to your tailnet.
   - On TrueNAS, this service is deployed via Dockge at `/mnt/main_pool/Docker_Configs/stacks/bield/compose.yaml`.
