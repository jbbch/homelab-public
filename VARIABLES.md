# Variables

Replace these placeholders before deploying.

## Network

| Placeholder | Example | Meaning |
|---|---|---|
| `<LAN_CIDR>` | `10.0.10.0/24` | LAN subnet |
| `<GATEWAY_IP>` | `10.0.10.1` | Router/gateway |
| `<PROXMOX_IP>` | `10.0.10.10` | Proxmox host IP |
| `<MEDIA_LXC_IP>` | `10.0.10.20` | Docker media stack LXC |
| `<PLEX_LXC_IP>` | `10.0.10.30` | Plex LXC |
| `<KOMGA_LXC_IP>` | `10.0.10.31` | Komga LXC |
| `<GLANCE_LXC_IP>` | `10.0.10.40` | Glance dashboard LXC |
| `<ADGUARD_LXC_IP>` | `10.0.10.53` | AdGuard Home LXC |
| `<CADDY_LXC_IP>` | `10.0.10.80` | Caddy reverse proxy LXC |
| `<TAILSCALE_LXC_IP>` | `10.0.10.90` | Tailscale LXC |

## Domains

| Placeholder | Example | Meaning |
|---|---|---|
| `<ROOT_DOMAIN>` | `home.example.com` | Dashboard/root homelab name |
| `<WILDCARD_DOMAIN>` | `*.home.example.com` | Caddy wildcard site |
| `<CLOUDFLARE_API_TOKEN>` | stored outside git | Token with DNS edit permissions for the zone |

Suggested service names:

```text
home.example.com          Glance dashboard
watch.home.example.com    Overseerr
read.home.example.com     Komga
torrent.home.example.com  qBittorrent
prowlarr.home.example.com Prowlarr
radarr.home.example.com   Radarr
sonarr.home.example.com   Sonarr
lidarr.home.example.com   Lidarr
plex.home.example.com     Plex
```

## Storage

| Placeholder | Example | Meaning |
|---|---|---|
| `<BOOT_DISK>` | `/dev/sda` | Proxmox boot/root disk |
| `<VAULT_DISK_1>` | `/dev/disk/by-id/...` | First HDD for `vault` mirror |
| `<VAULT_DISK_2>` | `/dev/disk/by-id/...` | Second HDD for `vault` mirror |
| `<FORGE_DISK_1>` | `/dev/disk/by-id/...` | First NVMe/SSD for `forge` mirror |
| `<FORGE_DISK_2>` | `/dev/disk/by-id/...` | Second NVMe/SSD for `forge` mirror |

## Runtime settings

| Variable | Default | Meaning |
|---|---|---|
| `TZ` | `Etc/UTC` | Time zone for containers |
| `PUID` | `1000` | User ID used by LinuxServer containers |
| `PGID` | `1000` | Group ID used by LinuxServer containers |
| `CONFIG_DIR` | `/root/media-server/config` | Media app config directory inside media LXC |
| `FORGE_MEDIA` | `/mnt/forge/media` | Fast/active media mount inside media LXC |
| `VAULT_MEDIA` | `/mnt/vault/media` | Bulk/archive media mount inside media LXC |
