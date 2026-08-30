# NAS-side configuration (TrueNAS SCALE)

Same NAS as the `plex` and `immich` deployments, separate dataset.

## ZFS dataset: `Share/vaultwarden`

Unlike the Plex/Immich datasets, this one uses a general-purpose recordsize rather than
one tuned for large sequential media — Vaultwarden's file-based data (attachments, Sends)
is a mix of small-to-medium files, not large media, so ZFS's default is the better fit here.

| Property | Value | Notes |
|---|---|---|
| `recordsize` | `128K` | ZFS default — general purpose, not tuned for large media like the `plex`/`immich` datasets. |
| `aclmode` | `passthrough` | |
| `acltype` | `nfsv4` | |
| `xattr` | `on` | |
| `atime` | `off` | |
| `compression` | `lz4` | Inherited from parent `Share` dataset. |

Created via the TrueNAS middleware API:

```json
{
  "name": "Share/vaultwarden",
  "recordsize": "128K",
  "aclmode": "PASSTHROUGH",
  "acltype": "NFSV4",
  "atime": "OFF"
}
```

## NFS export

| Field | Value |
|---|---|
| Path | `/mnt/Share/vaultwarden` |
| Hosts | `<DOCKER_HOST_IP>` |
| Read-only | No |
| `maproot_user` / `maproot_group` | `root` / `root` |

Set explicitly at creation time this round — see the `immich` repo's
`nas/dataset-and-export.md` for why leaving these unset (`null`) squashes root and causes
confusing permission-denied errors on an export created via the API rather than the WebUI.

Created via `midclt call sharing.nfs.create`:

```json
{
  "path": "/mnt/Share/vaultwarden",
  "comment": "vaultwarden - docker host",
  "hosts": ["<DOCKER_HOST_IP>"],
  "ro": false,
  "maproot_user": "root",
  "maproot_group": "root"
}
```

## Directory structure under the mount

Only `attachments/` and `sends/` are exposed to the container — Vaultwarden's SQLite
database and RSA signing keys stay on local disk (see main README). This mount ends up
mostly empty for typical personal/family use, since most vault content (passwords, notes,
TOTP seeds) lives as rows in the database, not as files — it's here for consistency with
the "data on the SAN" pattern and in case attachments/Sends see real use later, not because
it's carrying much data day one.

```
/mnt/Share/vaultwarden/
├── attachments/
└── sends/
```
