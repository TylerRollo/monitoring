# Server Monitoring Stack

Self-hosted Linux health monitoring for a Debian server, using Docker Compose.

**Pipeline:** `node_exporter → Prometheus → Grafana → Cloudflared`

| Service | Role | Access |
|---|---|---|
| node-exporter | Exposes host CPU, RAM, disk, network, and load metrics | Host port `9100` |
| Prometheus | Scrapes node-exporter every 15s and stores 30 days of history | `127.0.0.1:9090` |
| Grafana | Dashboards and visualization | `http://localhost:3000` (configurable) |
| Cloudflared | Quick tunnel that publishes Grafana at a public URL | Random `*.trycloudflare.com` address |

## Requirements

- Debian 13 (or any Linux host) with Docker Engine and the Docker Compose plugin
- Your user in the `docker` group: `sudo usermod -aG docker $USER`, then log out and back in
- Outbound internet access (for pulling images and the tunnel)

## Project structure

```
monitoring/
├── docker-compose.yml
├── prometheus.yml
├── .env.example
├── .env            # your real secrets (not committed)
└── .gitignore
```

Prometheus and Grafana data live in Docker named volumes (`prom_data`, `grafana_data`), not in this folder.

## Setup

**1. Clone the repo**

```bash
git clone https://github.com/TylerRollo/monitoring.git
cd monitoring
```

**2. Create your `.env`**

```bash
cp .env.example .env
chmod 600 .env
nano .env
```

`.env.example`:

```bash
GRAFANA_ADMIN_USER=admin
GRAFANA_ADMIN_PASSWORD=change-me
GRAFANA_PORT=3000
```

Generate a strong password with `openssl rand -base64 24`. If it contains a `$`, wrap the value in single quotes. Compose refuses to start if `GRAFANA_ADMIN_PASSWORD` is missing.

**3. Start the stack**

```bash
docker compose up -d
docker compose ps
```

**4. Verify metrics are flowing**

```bash
curl -s localhost:9100/metrics | grep -c '^node_'
```

Any number above 0 is good. Then open `http://localhost:9090/targets`. The `node` target should show **UP**.

**5. Connect Grafana to Prometheus**

1. Open `http://localhost:3000` (or your `GRAFANA_PORT`) and log in with your `.env` credentials.
2. Go to **Connections → Data sources → Add data source → Prometheus**.
3. Set the URL to `http://prometheus:9090` and click **Save & test**.

Use `prometheus`, not `localhost`. Grafana runs in a container, so `localhost` would point at Grafana itself.

**6. Import the dashboard**

Go to **Dashboards → New → Import**, enter ID `1860` (Node Exporter Full), select your Prometheus data source, and click **Import**. Customize panels, time range, and refresh interval, then **Save dashboard**.

**7. Get the public URL**

```bash
docker compose logs cloudflared | grep trycloudflare
```

## Configuration notes

- **How node-exporter sees the real host:** it uses `network_mode: host` (real network interfaces), `pid: host` (host processes), and a read-only mount of `/` at `/host` with `--path.rootfs=/host` (disk and filesystem stats).
- **How Prometheus reaches it:** node-exporter is on the host network, so Prometheus connects through `host.docker.internal`, mapped to the Docker host gateway by `extra_hosts`.
- **Optional hardening:** on a regular Debian host you can change the mount to `/:/host:ro,rslave`. Don't use it on WSL. It fails there with `path / is mounted on / but it is not a shared or slave mount`.
- **Tunnel target:** cloudflared points at `http://grafana:3000`, the container's internal port. This stays `3000` even if you change `GRAFANA_PORT`.
- **Retention:** change `--storage.tsdb.retention.time` in the Prometheus command to keep more or less history.

## Security

- The quick tunnel URL is **publicly reachable**. Use a strong Grafana password and keep anonymous access off.
- node-exporter listens on all interfaces on port `9100`. On shared networks, firewall it from outside devices while allowing Docker's subnet:
  ```bash
  sudo ufw allow from 172.16.0.0/12 to any port 9100 proto tcp
  ```
- Never commit `.env`. It is listed in `.gitignore`.

## Common commands

```bash
docker compose up -d              # start or apply changes
docker compose stop               # stop everything, keep containers
docker compose down               # remove containers and network, keep data
docker compose down -v            # also delete volumes (dashboards and metric history)
docker compose logs -f grafana    # follow a service's logs
```

## Troubleshooting

| Problem | Fix |
|---|---|
| `permission denied ... docker.sock` | Add your user to the `docker` group and re-login |
| Prometheus target shows **DOWN** (timeout) | Host firewall is blocking container to host port 9100; see Security |
| Target shows **DOWN** (connection refused) | node-exporter isn't running; check `docker compose ps` |
| Grafana password change has no effect | `GF_SECURITY_ADMIN_PASSWORD` only applies on first start. Run `docker compose exec grafana grafana cli admin reset-admin-password 'new-password'` |
| Dashboard shows "No data" | Set the **Job** dropdown to `node` and the time range to the last 15 minutes |
| Tunnel URL stopped working | Quick tunnel URLs change on every cloudflared restart; re-run the logs command above |
| Disk fills up | Run `docker builder prune` and check `docker system df` |

## Limitations

Quick tunnels have no uptime guarantee and a changing URL. For a permanent address, switch to a named Cloudflare tunnel (requires a Cloudflare account and a domain) and store its token in `.env` as `TUNNEL_TOKEN`.
