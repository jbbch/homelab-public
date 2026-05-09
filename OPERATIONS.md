# Operations Runbook

Common read-only checks and safe change workflows.

## Read-only checks

```bash
# Host and Proxmox
ssh homelab 'hostname; pveversion; uname -a'

# Guests
ssh homelab 'pct list; qm list'

# Storage
ssh homelab 'pvesm status; zpool list; zpool status; zfs list -o name,used,avail,refer,mountpoint'

# Network/listeners
ssh homelab 'ip -br addr; ip route; ss -ltnup'
```

## Inspect services

```bash
# Media Docker stack
ssh homelab 'pct exec 100 -- docker ps -a'
ssh homelab 'pct exec 100 -- sh -lc "cd /root/media-server/config && docker compose ps"'
ssh homelab 'pct exec 100 -- sh -lc "cd /root/media-server/config && docker compose config"'

# Plex
ssh homelab 'pct exec 110 -- systemctl status plexmediaserver --no-pager'

# Komga
ssh homelab 'pct exec 111 -- systemctl status komga --no-pager'

# Glance
ssh homelab 'pct exec 120 -- systemctl status glance --no-pager'

# AdGuard
ssh homelab 'pct exec 197 -- sh -lc "rc-service adguardhome status || systemctl status AdGuardHome --no-pager"'

# Caddy
ssh homelab 'pct exec 198 -- systemctl status caddy --no-pager'
ssh homelab 'pct exec 198 -- cat /etc/caddy/Caddyfile'

# Tailscale
ssh homelab 'pct exec 199 -- sh -lc "tailscale ip -4; tailscale status --self"'
```

## Validate Caddy

When Caddy uses an environment variable for DNS-01, validate with the env file loaded and do not print the token:

```bash
ssh homelab 'pct exec 198 -- sh -lc "set -a; . /etc/caddy/cloudflare.env; set +a; caddy validate --config /etc/caddy/Caddyfile"'
```

Reload only after successful validation:

```bash
ssh homelab 'pct exec 198 -- systemctl reload caddy'
```

## Safe Caddy edit workflow

```bash
ssh homelab 'pct exec 198 -- cp /etc/caddy/Caddyfile /etc/caddy/Caddyfile.bak.$(date +%Y%m%d-%H%M%S)'
# edit /etc/caddy/Caddyfile
ssh homelab 'pct exec 198 -- sh -lc "set -a; . /etc/caddy/cloudflare.env; set +a; caddy validate --config /etc/caddy/Caddyfile"'
ssh homelab 'pct exec 198 -- systemctl reload caddy'
```

## Safe media Compose workflow

```bash
# Backup
ssh homelab 'pct exec 100 -- cp /root/media-server/config/docker-compose.yml /root/media-server/config/docker-compose.yml.bak.$(date +%Y%m%d-%H%M%S)'

# Validate
ssh homelab 'pct exec 100 -- sh -lc "cd /root/media-server/config && docker compose config"'

# Apply one service
ssh homelab 'pct exec 100 -- sh -lc "cd /root/media-server/config && docker compose up -d SERVICE_NAME"'

# Logs
ssh homelab 'pct exec 100 -- sh -lc "cd /root/media-server/config && docker compose logs --tail=100 SERVICE_NAME"'
```

## Storage checks

```bash
zpool status
zpool list
zfs list -o name,used,avail,refer,mountpoint
df -hT -x tmpfs -x devtmpfs
```

## Publication rule

Never paste or commit:

- Real `.env` files.
- Cloudflare API tokens.
- Tailscale auth keys.
- Passwords or app API keys.
- Private keys/certificates.
- Machine-specific disk IDs if you consider them private.
