# 🌐 VPS Infrastructure Orchestration

> Automated Docker Compose template for deploying a secure, segmented Linux VPS infrastructure with public/private network isolation via WireGuard VPN.

---

## 🔒 Security Architecture

- **Public Zone (Internet):** Only the static portfolio website is publicly exposed (`80/tcp`, `443/tcp`).
- **Private Zone (VPN Only):** Administrative interfaces (Nginx Proxy Manager, Portainer, Grafana, WG-Easy Web UI) are isolated and accessible **only** via the personal `WireGuard VPN` tunnel (`10.8.0.0/24`).
- **Firewall & Hardening:** Strict `UFW` rules, SSH tunnel bootstrap for initial setup, and Nginx IP-based access control.

```text
Internet
  ├── :80 / :443 (TCP) ──► UFW ──► Nginx Proxy Manager ──► Portfolio Site (Public)
  └── :51820 (UDP)     ──► UFW ──► WireGuard VPN (WG-Easy)
                                          │
                                          ▼ (Private Access Only)
                               NPM Admin / Portainer / Grafana / Prometheus
```

---

## 🛠️ Tech Stack

- **OS & Virtualization:** Ubuntu Server, Docker, Docker Compose v2
- **Networking & Security:** UFW Firewall, Nginx Proxy Manager (SSL / Let's Encrypt), WireGuard VPN
- **Monitoring & Management:** Prometheus, Grafana, Node Exporter, Portainer

---

## 📁 Repository Structure

Each service stack is modularized into its own directory with a dedicated `docker-compose.yml` for easier maintenance and updates:

```text
.
├── proxy/
│   └── docker-compose.yml      # Nginx Proxy Manager (Reverse Proxy & SSL)
├── vpn/
│   └── docker-compose.yml      # WireGuard (WG-Easy + Web UI)
├── portfolio/
│   ├── docker-compose.yml      # Nginx (Static site delivery)
│   └── html/                   # Static web assets (index.html, css, js)
└── monitoring/
    └── docker-compose.yml      # Portainer, Prometheus, Grafana, Node Exporter
```

---

## 🚀 Quick Start

### 1. Server Preparation & Firewall (UFW)
Connect to a clean Ubuntu server via SSH (recommended: non-root user with `sudo` and SSH key authentication):

```bash
# Update system and install Docker
sudo apt update && sudo apt upgrade -y
sudo apt install docker.io docker-compose-v2 -y
sudo systemctl enable --now docker

# Configure UFW firewall
sudo ufw allow ssh          # SSH access
sudo ufw allow 80/tcp       # Public HTTP
sudo ufw allow 443/tcp      # Public HTTPS
sudo ufw allow 51820/udp    # WireGuard VPN
sudo ufw enable
```

### 2. Initialize Docker Network & Directories
Create a shared external Docker network to connect all modular stacks:

```bash
docker network create proxy-net
mkdir -p ~/projects/proxy ~/projects/vpn ~/projects/portfolio/html ~/projects/monitoring
```

### 3. Deploy Modules
Copy the `docker-compose.yml` files (and configure `.env` from `.env.example` where applicable) into the corresponding directories and start each stack:

```bash
# Example for the VPN module (repeat for each module)
cd ~/projects/vpn
docker compose up -d
```

---

## 🔧 Routing & VPN Configuration

1. **Initial NPM Login (via SSH Tunnel):**
   ```bash
   ssh -L 8181:127.0.0.1:81 user@YOUR_VPS_IP
   ```
   Open `http://127.0.0.1:8181` in your browser and change the default credentials immediately.
2. **WireGuard Setup:** Temporarily allow the WG-Easy web interface port (`sudo ufw allow 51821/tcp`), create your client profile, download the `.conf` file, and immediately close the port again (`sudo ufw delete allow 51821/tcp`).
3. **Restricting Admin Panels:** In Nginx Proxy Manager, add the following directives under the **Advanced** tab for all internal Proxy Hosts (Portainer, Grafana, VPN UI):
   ```nginx
   allow 10.8.0.0/24;
   allow 172.16.0.0/12;
   deny all;
   ```
