# Azure Cloud VPS (Off-Site Watchdog & Relay)

An off-site Microsoft Azure virtual machine running Ubuntu 24.04 LTS (`eastasia`) that hosts external uptime monitoring for the TrueNAS homelab and public services alongside Dockge stack management.

---

## Host Specifications

| Component | Specification | Notes |
| :--- | :--- | :--- |
| **Provider / Region** | Microsoft Azure (`eastasia`) | `Standard_B2ats_v2` |
| **Operating System** | Ubuntu 24.04 LTS | Linux VM |
| **Memory & Swap** | ~843 MiB RAM + 1 GiB `/swapfile` | Lightweight container footprint |
| **Storage** | 29 GB OS Disk | Dockge stacks stored in `/opt/stacks` |
| **Tailscale Node** | `azure-watchdog` | Joined with `--accept-routes --accept-dns=false` |

### Tailscale Routing (`azure-watchdog`)

The VPS joins the Tailscale mesh as `azure-watchdog` using:

```bash
tailscale up --accept-routes --accept-dns=false
```

- `--accept-routes` allows Uptime Kuma v2 to probe internal TrueNAS LAN services (`192.168.0.0/24`) over the Tailscale subnet router.
- `--accept-dns=false` preserves Azure's native DNS resolution so external monitoring and alerts keep working even if the home internet connection or TrueNAS DNS goes offline.

---

## Services on Azure VPS

### Active Services

| Service | Image | Port(s) | Purpose | Guide |
| :--- | :--- | :--- | :--- | :--- |
| **Uptime Kuma v2** | `louislam/uptime-kuma:2` | `80->3001/tcp` | External homelab watchdog & status page (26 monitors across 5 groups) | [View Guide](./uptime-kuma/README.md) |
| **Dockge** | `louislam/dockge:1` | `5001/tcp` | Docker Compose stack manager for `/opt/stacks` | [View Guide](./dockge/README.md) |
