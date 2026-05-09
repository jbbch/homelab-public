# Setup From Scratch

This guide rebuilds the same style of stack from a fresh Proxmox node. Replace placeholders from [`VARIABLES.md`](./VARIABLES.md).

## 0. Assumptions

- Proxmox VE is already installed on the boot disk.
- You have two disks for `vault` and two disks for `forge`.
- You have a DNS zone you control, e.g. `example.com`.
- You can create a Cloudflare API token for DNS-01 certificate issuance.
- You will keep secrets outside git.

## 1. Host baseline

```bash
apt update
apt full-upgrade -y
apt install -y curl git vim htop smartmontools
```

Check bridge/network:

```bash
ip -br addr
ip route
```

## 2. Create ZFS storage

Follow [`STORAGE_GUIDE.md`](./STORAGE_GUIDE.md):

1. Identify disks with `ls -l /dev/disk/by-id/`.
2. Create `forge` and `vault` mirrors.
3. Create `forge/media` and `vault/media` datasets.
4. Add both pools as Proxmox storage backends.

## 3. Create LXCs

You can use Proxmox Community Scripts or equivalent manual LXC creation. The VMIDs below are suggestions.

| VMID | Name | Storage | Rootfs | CPU | RAM | Notes |
|---:|---|---|---:|---:|---:|---|
| `100` | `media-server` | `forge` | 16G | 4 | 8G | Alpine or Debian with Docker |
| `110` | `plex` | `local-lvm` | 8G | 4 | 8G | GPU passthrough optional |
| `111` | `komga` | `local-lvm` | 4G | 1 | 2G | Java service |
| `120` | `glance` | `local-lvm` | 2G | 1 | 512M | Dashboard |
| `197` | `adguard` | `local-lvm` | 2G | 1 | 256M | DNS |
| `198` | `caddy` | `local-lvm` | 4G | 1 | 512M | Reverse proxy |
| `199` | `tailscale` | `local-lvm` | 512M | 1 | 512M | TUN enabled |

Recommended LXC features where needed:

```text
media-server: nesting=1,keyctl=1
plex: nesting=1,keyctl=1 plus GPU device passthrough if transcoding
caddy: nesting=1,keyctl=1
```

## 4. Add bind mounts

On the Proxmox host:

```bash
# media-server
pct set 100 -mp0 /vault/media,mp=/mnt/vault/media
pct set 100 -mp1 /forge/media,mp=/mnt/forge/media

# plex
pct set 110 -mp0 /vault/media,mp=/mnt/vault/media
pct set 110 -mp1 /forge/media,mp=/mnt/forge/media

# komga
pct set 111 -mp0 /vault/media/data/books,mp=/mnt/vault/media/data/books
pct set 111 -mp1 /vault/media/data/comics,mp=/mnt/vault/media/data/comics
pct set 111 -mp2 /forge/media/data/books,mp=/mnt/forge/media/data/books
pct set 111 -mp3 /forge/media/data/comics,mp=/mnt/forge/media/data/comics
```

Restart affected containers after changing mounts:

```bash
pct restart 100
pct restart 110
pct restart 111
```

## 5. Deploy media Docker stack

Inside LXC `100`:

```bash
apk add --no-cache docker docker-cli-compose git || true
# or on Debian/Ubuntu: apt install docker.io docker-compose-plugin

rc-update add docker default 2>/dev/null || true
service docker start 2>/dev/null || systemctl enable --now docker

mkdir -p /root/media-server/config
cd /root/media-server/config
```

Copy the Compose files from this repo:

```bash
scp -r ./docker/media-server/* root@<MEDIA_LXC_IP>:/root/media-server/config/
```

On the media LXC:

```bash
cd /root/media-server/config
cp .env.example .env
vi .env

docker compose config
docker compose up -d
```

## 6. Deploy Plex

Use the Plex LXC script or install manually in LXC `110`.

Manual shape on Ubuntu/Debian:

```bash
curl -fsSL https://downloads.plex.tv/plex-keys/PlexSign.key | gpg --dearmor -o /usr/share/keyrings/plex.gpg
echo "deb [signed-by=/usr/share/keyrings/plex.gpg] https://downloads.plex.tv/repo/deb public main" > /etc/apt/sources.list.d/plexmediaserver.list
apt update
apt install -y plexmediaserver
systemctl enable --now plexmediaserver
```

Add libraries from:

```text
/mnt/forge/media/data/*
/mnt/vault/media/data/*
```

## 7. Deploy Komga

Use a Komga LXC script or install the Java service manually in LXC `111`.

Libraries:

```text
/mnt/forge/media/data/books
/mnt/forge/media/data/comics
/mnt/vault/media/data/books
/mnt/vault/media/data/comics
```

Default port: `25600`.

## 8. Deploy Glance

Use the Glance community script or install the binary in LXC `120`.

Expected endpoint:

```text
http://<GLANCE_LXC_IP>:8080
```

Create dashboard links to your proxied service URLs.

## 9. Deploy AdGuard Home

Install AdGuard Home in LXC `197`.

Configure clients/router to use `<ADGUARD_LXC_IP>` as DNS, then add rewrites from [`adguard/rewrites.example.yaml`](./adguard/rewrites.example.yaml):

```text
home.example.com   -> <CADDY_LXC_IP>
*.home.example.com -> <CADDY_LXC_IP>
```

## 10. Deploy Caddy

Install Caddy with the Cloudflare DNS provider module in LXC `198`.

Create `/etc/caddy/cloudflare.env`:

```bash
install -o caddy -g caddy -m 0600 /dev/null /etc/caddy/cloudflare.env
printf 'CLOUDFLARE_API_TOKEN=%s\n' '<token-from-password-manager>' > /etc/caddy/cloudflare.env
chown caddy:caddy /etc/caddy/cloudflare.env
chmod 0600 /etc/caddy/cloudflare.env
```

Configure systemd to load the env file:

```bash
mkdir -p /etc/systemd/system/caddy.service.d
cat >/etc/systemd/system/caddy.service.d/cloudflare-env.conf <<'EOF'
[Service]
EnvironmentFile=/etc/caddy/cloudflare.env
EOF
systemctl daemon-reload
```

Copy and customize [`caddy/Caddyfile.example`](./caddy/Caddyfile.example):

```bash
cp Caddyfile.example /etc/caddy/Caddyfile
vi /etc/caddy/Caddyfile
```

Validate and reload:

```bash
set -a; . /etc/caddy/cloudflare.env; set +a
caddy validate --config /etc/caddy/Caddyfile
systemctl reload caddy
```

## 11. Deploy Tailscale

Install Tailscale in LXC `199`, ensure `/dev/net/tun` is available, then authenticate:

```bash
tailscale up
```

Optionally configure subnet routing or DNS in the Tailscale admin console.

## 12. Validate

```bash
# Proxmox host
pct list
qm list
zpool status
pvesm status

# media LXC
pct exec 100 -- docker ps -a
pct exec 100 -- sh -lc 'cd /root/media-server/config && docker compose ps'

# Caddy routes, from Caddy LXC or LAN client
curl -k -I https://home.example.com
curl -k -I https://watch.home.example.com
curl -k -I https://plex.home.example.com
```

See [`OPERATIONS.md`](./OPERATIONS.md) for ongoing maintenance commands.
