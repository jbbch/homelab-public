# Homelab Blueprint

A blueprint for a single-node Proxmox homelab with mirrored ZFS storage, private DNS, HTTPS reverse proxying, a media automation stack, Plex, Komga, Glance, AdGuard Home, and Tailscale.

Use [`VARIABLES.md`](./VARIABLES.md) to replace placeholders with values for your environment.

## Current architecture

| Layer | Component |
|---|---|
| Virtualization | Single Proxmox VE node |
| Workload model | LXC containers; Docker runs inside the media LXC |
| Storage | Two mirrored ZFS pools: `vault` for bulk media, `forge` for active/fast media |
| Networking | Static LAN addresses on one bridge, `vmbr0` |
| DNS | AdGuard Home with local rewrites for `home.example.com` and `*.home.example.com` |
| Reverse proxy | Caddy with Cloudflare DNS-01 certificates |
| Dashboard | Glance |
| Remote access | Tailscale node |
| Media | Plex, Komga, Overseerr, qBittorrent, SABnzbd, Sonarr, Radarr, Prowlarr, Lidarr, Calibre-Web-Automated, OpenBooks, Kapowarr, FlareSolverr, Recyclarr |

## Documentation

- [`ARCHITECTURE.md`](./ARCHITECTURE.md) - detailed inventory and service map.
- [`SETUP_FROM_SCRATCH.md`](./SETUP_FROM_SCRATCH.md) - rebuild guide for the same style of stack.
- [`STORAGE_GUIDE.md`](./STORAGE_GUIDE.md) - ZFS layout and media path conventions.
- [`OPERATIONS.md`](./OPERATIONS.md) - common checks and safe change workflows.
- [`VARIABLES.md`](./VARIABLES.md) - placeholders to customize.
- [`PUBLICATION_CHECKLIST.md`](./PUBLICATION_CHECKLIST.md) - safety checklist before making a repo public.

## Config examples

- [`docker/media-server/docker-compose.yml`](./docker/media-server/docker-compose.yml) - media Docker Compose stack.
- [`docker/media-server/.env.example`](./docker/media-server/.env.example) - environment variables for Compose.
- [`caddy/Caddyfile.example`](./caddy/Caddyfile.example) - private HTTPS reverse proxy routes.
- [`adguard/rewrites.example.yaml`](./adguard/rewrites.example.yaml) - local DNS rewrites.

## Intended use

1. Install Proxmox on a small x86 host.
2. Create the ZFS pools in [`STORAGE_GUIDE.md`](./STORAGE_GUIDE.md).
3. Create LXCs from [`SETUP_FROM_SCRATCH.md`](./SETUP_FROM_SCRATCH.md).
4. Deploy Docker Compose in the media LXC.
5. Configure AdGuard rewrites and Caddy routes.
6. Validate using [`OPERATIONS.md`](./OPERATIONS.md).

This repo is a blueprint, not a secrets store. Keep real secrets in a password manager or local-only `.env` files ignored by git.
