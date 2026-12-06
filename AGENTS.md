# Raspberry Pi 4 GitOps Homelab — Agent Context & Engineering Rules

## Overview
**Pi Homelab** (`github.com/nikhilgrover/pi-homelab`) is a declarative, Makefile-driven GitOps edge infrastructure stack for a **Raspberry Pi 4 (256 GB microSD, LAN IP `192.168.68.60`)**. It provides reverse proxying, network-wide DNS ad/telemetry blocking, service uptime monitoring, real-time container log streaming, and a unified dashboard.

## Repository Map
- `Makefile` — Remote management CLI (`copy-key`, `bootstrap`, `sync`, `deploy`, `status`, `logs`, `restart`, `down`, `ssh`) using SSH + `rsync`.
- `scripts/` — Idempotent Pi OS bootstrap scripts (APT update, Docker install, `vm.swappiness=10` microSD endurance tuning, Docker log rotation).
- `services/docker-compose.yml` — 5 containerized services on isolated `homelab_net` bridge network:
  - `homelab_caddy` (`caddy:2-alpine`, ports `80/443`) — Edge reverse proxy & local TLS
  - `homelab_adguard` (`adguard/adguardhome`, ports `53`, `3000`) — Network-wide DNS sinkhole
  - `homelab_homepage` (`ghcr.io/gethomepage/homepage`) — Live dashboard (`HOMEPAGE_ALLOWED_HOSTS` configured)
  - `homelab_uptime` (`louislam/uptime-kuma:1`, port `3001`) — Uptime monitoring (tracks Kindle Weather Display & services)
  - `homelab_dozzle` (`amir20/dozzle`, port `8080`) — Lightweight live Docker log viewer
- `services/caddy/` & `services/homepage/` — Declarative Caddyfile and Homepage YAML configs.

## Key Commands
- Sync config to Pi: `make sync`
- Deploy / pull updates: `make deploy`
- Check Pi CPU temp, memory & container health: `make status`
- Stream container logs: `make logs`

## Architectural Rules & Gotchas
1. **microSD Endurance:** Always keep container log rotation bounded and `vm.swappiness=10` intact; avoid write-heavy databases without log limits on the Pi's microSD card.
2. **Homepage Allowed Hosts:** If adding new LAN hostnames or Tailscale IPs, update `HOMEPAGE_ALLOWED_HOSTS` in `services/docker-compose.yml` or Homepage will reject requests.
3. **Port Collisions:** AdGuard Home setup/UI uses port `3000` (and DNS `53`), Uptime Kuma uses `3001`, Dozzle uses `8080`, and Caddy owns `80/443`. Never bind overlapping host ports.
4. **Ecosystem Links:** Uptime Kuma monitors `kindle-weather-display`, and Homepage exposes links/telemetry for `car-thing-deskthing`.
5. **Secrets:** Never commit SSH private keys, AdGuard password hashes, or Tailscale auth keys.
