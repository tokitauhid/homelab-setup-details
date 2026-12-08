# Nginx Proxy Manager (NPM)

Nginx Proxy Manager provides a web-based interface for managing reverse proxy hosts, redirect hosts, streams, and automated SSL certificate acquisition via Let's Encrypt.

---

## Service Details

| Attribute | Details |
| :--- | :--- |
| **Image** | `jc21/nginx-proxy-manager:latest` |
| **Admin Web UI** | `http://<SERVER_IP>:81` |
| **HTTP Traffic** | `http://<SERVER_IP>:80` |
| **HTTPS Traffic** | `https://<SERVER_IP>:443` |
| **Default Login** | Email: `admin@example.com` <br> Password: `changeme` |

---

## Directory Structure

```plaintext
nginx-proxy-manager/
├── docker-compose.yml
├── .env.example
├── README.md
├── data/              # SQLite database and Nginx virtual host configurations
└── letsencrypt/       # Let's Encrypt SSL certificates and renewal keys
```

---

## Deployment Instructions

1. **Free Ports `80` and `443` on TrueNAS**:
   - TrueNAS Web UI binds `80` and `443` by default. Move it under **System → General Settings → GUI → Settings** (for example, HTTPS port `8448`) so NPM can serve clean portless HTTPS URLs.

2. **Configure Environment**:
   ```bash
   cp .env.example .env
   ```

3. **Start the Stack**:
   ```bash
   docker compose up -d
   ```

4. **Initial Configuration**:
   - Navigate to `http://<SERVER_IP>:81`.
   - Log in with the default credentials (`admin@example.com` / `changeme`) and immediately change the admin email and password.

5. **Wildcard SSL via Let's Encrypt + Cloudflare DNS-01**:
   - Create a scoped Cloudflare API token (`Zone:DNS:Edit` for your domain).
   - Under **SSL Certificates → Add SSL Certificate → Let's Encrypt**, add `*.home.yourdomain.com`, enable **Use a DNS Challenge → Cloudflare**, and paste `dns_cloudflare_api_token=<YOUR_TOKEN>`.
   - Point `*.home.yourdomain.com` to `<SERVER_IP>` via local DNS rewrite (AdGuard Home / Pi-hole) or an unproxied DNS-only `A` record.

6. **Configured Local Proxy Hosts (`*.home.yourdomain.com`)**:
   All hosts use the wildcard Let's Encrypt certificate with **Force SSL** and **Websockets Support** enabled:

   | Subdomain | Upstream Target |
   | :--- | :--- |
   | `jellyfin.home.yourdomain.com` | `http://<SERVER_IP>:8096` |
   | `truenas.home.yourdomain.com` | `https://<SERVER_IP>:8448` |
   | `dockge.home.yourdomain.com` | `http://<SERVER_IP>:31014` |
   | `npm.home.yourdomain.com` | `http://<SERVER_IP>:81` |
   | `adguard.home.yourdomain.com` | `http://<SERVER_IP>:8080` |
   | `homepage.home.yourdomain.com` | `http://<SERVER_IP>:3000` |
   | `vaultwarden.home.yourdomain.com` | `https://<SERVER_IP>:8222` |
   | `qbit.home.yourdomain.com` | `http://<SERVER_IP>:8090` |
   | `qui.home.yourdomain.com` | `http://<SERVER_IP>:7476` |
   | `radarr.home.yourdomain.com` | `http://<SERVER_IP>:7878` |
   | `sonarr.home.yourdomain.com` | `http://<SERVER_IP>:8989` |
   | `prowlarr.home.yourdomain.com` | `http://<SERVER_IP>:9696` |
   | `bazarr.home.yourdomain.com` | `http://<SERVER_IP>:6767` |
   | `profilarr.home.yourdomain.com` | `http://<SERVER_IP>:6868` |
   | `seerr.home.yourdomain.com` | `http://<SERVER_IP>:5055` |
   | `syncthing.home.yourdomain.com` | `http://<SERVER_IP>:8384` |
   | `dozzle.home.yourdomain.com` | `http://<SERVER_IP>:8888` |
   | `speedtest.home.yourdomain.com` | `http://<SERVER_IP>:8440` |
   | `crafty.home.yourdomain.com` | `https://<SERVER_IP>:8443` |
   | `firefox.home.yourdomain.com` | `http://<SERVER_IP>:3001` |
   | `qdirstat.home.yourdomain.com` | `http://<SERVER_IP>:3010` |
   | `vscode.home.yourdomain.com` | `http://<SERVER_IP>:3020` |
