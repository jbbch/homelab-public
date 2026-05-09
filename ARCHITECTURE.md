# Architecture

This document describes the target homelab topology. Replace example IPs and domains with your values from [`VARIABLES.md`](./VARIABLES.md).

## High-level summary

- One Proxmox VE node.
- No QEMU VMs required.
- Services run as LXC containers.
- Docker is isolated to the media-server LXC.
- HTTPS is private-first: local DNS resolves `home.example.com` and `*.home.example.com` to an internal Caddy reverse proxy.
- Certificates are issued by Let's Encrypt using Cloudflare DNS-01, so no public inbound HTTP challenge is required.

## Example network

```text
LAN:             10.0.10.0/24
Gateway:         10.0.10.1
Proxmox host:    10.0.10.10
Bridge:          vmbr0
DNS resolver:    10.0.10.53 (AdGuard Home)
Reverse proxy:   10.0.10.80 (Caddy)
```

## Storage

```text
Proxmox boot/root disk
  local      -> /var/lib/vz for ISOs/backups/templates
  local-lvm  -> small LXC root disks

vault
  mirror of two HDDs
  mountpoint: /vault
  dataset: /vault/media
  role: bulk/archive media

forge
  mirror of two SSD/NVMe drives
  mountpoint: /forge
  dataset: /forge/media
  role: active media, downloads, and media-server rootfs
```

## LXC inventory

| VMID suggestion | Name | Example IP | Purpose |
|---:|---|---|---|
| `100` | `media-server` | `10.0.10.20` | Docker media stack |
| `110` | `plex` | `10.0.10.30` | Plex Media Server |
| `111` | `komga` | `10.0.10.31` | Komga comics/books |
| `120` | `glance` | `10.0.10.40` | Homelab dashboard |
| `197` | `adguard` | `10.0.10.53` | DNS/ad blocking/local rewrites |
| `198` | `caddy` | `10.0.10.80` | HTTPS reverse proxy |
| `199` | `tailscale` | `10.0.10.90` | Tailscale node |

## Reverse proxy routes

| Domain | Backend | Service |
|---|---|---|
| `home.example.com` | `<GLANCE_LXC_IP>:8080` | Glance |
| `watch.home.example.com` | `<MEDIA_LXC_IP>:5055` | Overseerr |
| `read.home.example.com` | `<KOMGA_LXC_IP>:25600` | Komga |
| `torrent.home.example.com` | `<MEDIA_LXC_IP>:8080` | qBittorrent |
| `prowlarr.home.example.com` | `<MEDIA_LXC_IP>:9696` | Prowlarr |
| `radarr.home.example.com` | `<MEDIA_LXC_IP>:7878` | Radarr |
| `sonarr.home.example.com` | `<MEDIA_LXC_IP>:8989` | Sonarr |
| `lidarr.home.example.com` | `<MEDIA_LXC_IP>:8686` | Lidarr |
| `plex.home.example.com` | `<PLEX_LXC_IP>:32400` | Plex |

## Media Docker stack

The Compose project in [`docker/media-server/docker-compose.yml`](./docker/media-server/docker-compose.yml) contains:

| Service | Port | Role |
|---|---:|---|
| Overseerr | `5055` | request management |
| Sonarr | `8989` | TV automation |
| Radarr | `7878` | movie automation |
| qBittorrent | `8080`, `6881` | torrent client |
| SABnzbd | `8090 -> 8080` | Usenet client |
| Prowlarr | `9696` | indexer management |
| Recyclarr | none | TRaSH guide sync; run on demand/schedule |
| Kapowarr | `5656` | comics automation |
| OpenBooks | `9999 -> 80` | book search/download |
| Calibre-Web-Automated | `8083` | book ingest/library web UI |
| Lidarr | `8686` | music automation |
| FlareSolverr | `8191` | Cloudflare challenge helper |

Portainer can be run separately if desired; it is not required by this Compose stack.

## Security model

- Keep management UIs on private LAN/Tailscale only.
- Use Caddy + DNS-01 for trusted HTTPS names.
- Keep Cloudflare token in `/etc/caddy/cloudflare.env` on the Caddy LXC, never in git.
- Put real Compose values in `.env`, never commit `.env`.
- Treat ZFS mirrors as availability, not backup.
