# Hom# Homelab Monitoring (Netdata)

This repository contains the Infrastructure as Code (IaC) for the monitoring stack of my self-hosted homelab environment. 

I deployed Netdata to provide real-time, high-resolution metrics for my Ubuntu server and all running Docker containers.

## 🏗️ Architecture

My homelab follows a secure, internal-only networking model. Services are not exposed directly to the internet. 

The traffic flow for this monitoring dashboard is:
1. **Cloudflare DNS** (`monitoring.ritikkumar.dev`)
2. **Cloudflare Zero Trust Tunnel** (`cloudflared` container)
3. **Caddy Reverse Proxy** (Routes traffic on the internal `frontend` Docker network)
4. **Netdata Container** (Serves the dashboard on port `19999`)

## 🛠️ Technologies Used
- **Netdata**: Real-time performance monitoring.
- **Docker & Docker Compose**: Containerization and deployment.
- **Caddy**: Reverse proxy with automatic HTTPS.
- **Cloudflare Tunnels**: Secure, port-forwardless external access.

## 🚀 Deployment

1. **Clone the repository:**
   ```bash
   git clone https://github.com/yourusername/Homelab-Monitoring.git
   cd Homelab-Monitoringelab Monitoring (Netdata)

This is the setup I use to monitor my homelab — an Ubuntu server running a bunch of Docker containers. I wanted real-time, high-resolution metrics without paying for or trusting a third-party monitoring service with access to my machine, so I run Netdata locally and expose it only to myself.

## Architecture

Everything in my homelab stays off the public internet by default — nothing is directly exposed, no ports forwarded on the router. For this dashboard specifically, traffic gets to me like this:

1. **Cloudflare DNS** (`monitoring.ritikkumar.dev`)
2. **Cloudflare Zero Trust Tunnel** (a `cloudflared` container) — this is what lets me reach the dashboard from outside without opening any ports.
3. **Caddy**, acting as a reverse proxy on the internal `frontend` Docker network.
4. **Netdata**, serving the actual dashboard on port `19999`.

I went with a tunnel instead of port forwarding mainly because I didn't want to deal with keeping a firewall rule and a public IP in sync — the tunnel handles that and I get HTTPS for free through Caddy.

## Stack

- **Netdata** — the actual monitoring, real-time metrics per container and per host.
- **Docker & Docker Compose** — how everything's deployed and wired together.
- **Caddy** — reverse proxy, handles HTTPS automatically so I don't have to think about certs.
- **Cloudflare Tunnels** — gets me remote access without forwarding a single port.

## Deployment

1. Clone the repo:
   ```bash
   git clone https://github.com/yourusername/Homelab-Monitoring.git
   cd Homelab-Monitoring
   ```
