# Storage Guide

This stack uses two mirrored ZFS pools.

- `forge`: fast active storage on SSD/NVMe.
- `vault`: bulk/archive storage on HDDs.

Use stable disk IDs from `/dev/disk/by-id/` instead of `/dev/sdX` names.

## Create pools

> Destructive: only run these on blank disks you intend to erase.

```bash
# Fast/active pool
zpool create \
  -o ashift=12 \
  -O compression=on \
  -O atime=on \
  -O xattr=sa \
  -O acltype=posixacl \
  -O mountpoint=/forge \
  forge mirror <FORGE_DISK_1> <FORGE_DISK_2>

# Bulk/archive pool
zpool create \
  -o ashift=12 \
  -O compression=on \
  -O atime=off \
  -O xattr=sa \
  -O acltype=posixacl \
  -O mountpoint=/vault \
  vault mirror <VAULT_DISK_1> <VAULT_DISK_2>
```

## Create media datasets

```bash
zfs create -o mountpoint=/forge/media forge/media
zfs create -o mountpoint=/vault/media vault/media
```

## Add pools to Proxmox storage

You can add these through the Proxmox UI or with `pvesm`:

```bash
pvesm add zfspool forge --pool forge --content rootdir,images --mountpoint /forge
pvesm add zfspool vault --pool vault --content rootdir,images --mountpoint /vault
```

Example `/etc/pve/storage.cfg` shape:

```text
dir: local
    path /var/lib/vz
    content vztmpl,backup,iso

lvmthin: local-lvm
    thinpool data
    vgname pve
    content images,rootdir

zfspool: forge
    pool forge
    content rootdir,images
    mountpoint /forge

zfspool: vault
    pool vault
    content images,rootdir
    mountpoint /vault
```

## Directory layout

```bash
mkdir -p /forge/media/{data,downloads}
mkdir -p /vault/media/{data,downloads}

mkdir -p /forge/media/data/{movies,tv,music,books,comics,private}
mkdir -p /forge/media/downloads/{movies,tv,music,books,comics,private,incomplete}

mkdir -p /vault/media/data/{movies,tv,music,books,comics,private}
mkdir -p /vault/media/downloads/{movies,tv,music,books,comics,private,incomplete}
```

## LXC bind mounts

### media-server LXC

Expose both pools to Docker:

```text
/vault/media -> /mnt/vault/media
/forge/media -> /mnt/forge/media
```

Example Proxmox config lines:

```text
mp0: /vault/media,mp=/mnt/vault/media
mp1: /forge/media,mp=/mnt/forge/media
```

### Plex LXC

```text
/vault/media -> /mnt/vault/media
/forge/media -> /mnt/forge/media
```

### Komga LXC

```text
/vault/media/data/books  -> /mnt/vault/media/data/books
/vault/media/data/comics -> /mnt/vault/media/data/comics
/forge/media/data/books  -> /mnt/forge/media/data/books
/forge/media/data/comics -> /mnt/forge/media/data/comics
```

## Docker path conventions

Inside media containers:

```text
/mnt/forge/media/data/<category>
/mnt/forge/media/downloads/<category>
/mnt/vault/media/data/<category>
/mnt/vault/media/downloads/<category>
```

Keep app root folders and download client paths consistent so hardlinks/imports work within each pool.

## Routine checks

```bash
zpool list
zpool status
zfs list -o name,used,avail,refer,mountpoint
pvesm status
df -hT -x tmpfs -x devtmpfs
lsblk -o NAME,SIZE,MODEL,FSTYPE,TYPE,MOUNTPOINTS
```

## Backup reminder

Mirrors are not backups. Back up irreplaceable config and data to separate media or offsite storage.
