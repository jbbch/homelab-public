# Proxmox Notes

This stack is intended for a single-node Proxmox VE host.

## Suggested VMIDs

| VMID | Name | Role |
|---:|---|---|
| `100` | `media-server` | Docker media stack |
| `110` | `plex` | Plex Media Server |
| `111` | `komga` | Komga |
| `120` | `glance` | Dashboard |
| `197` | `adguard` | DNS |
| `198` | `caddy` | Reverse proxy |
| `199` | `tailscale` | Tailscale node |

## Useful commands

```bash
pct list
qm list
pct config <vmid>
pct status <vmid> --verbose
pvesm status
zpool status
```

## Bind mount examples

```bash
pct set 100 -mp0 /vault/media,mp=/mnt/vault/media
pct set 100 -mp1 /forge/media,mp=/mnt/forge/media
```

Use unprivileged containers where possible. Enable `nesting=1,keyctl=1` for Docker-in-LXC workloads.
