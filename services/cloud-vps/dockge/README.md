# Dockge (Azure VPS Stack Manager)

Dockge (`louislam/dockge:1`) manages all Docker Compose stacks on the Azure Cloud VPS from `/opt/stacks`.

---

## Service Details

| Attribute | Details |
| :--- | :--- |
| **Image** | `louislam/dockge:1` |
| **Web UI** | `http://<AZURE_VPS_IP>:5001` |
| **Stacks Directory** | `/opt/stacks` |
| **Compose Path** | `/opt/dockge/compose.yaml` |

---

## Deployment Notes

- The `/opt/stacks:/opt/stacks` bind mount **must** use identical host and container paths so Dockge resolves relative volume mounts (such as `./data`) inside each stack directory accurately.
- Start or update Dockge from `/opt/dockge`:
  ```bash
  docker compose up -d
  ```
