# Storage: persistent vs one-time

Each environment is either **persistent** or **one-time**. You choose when creating it.

## Persistent (default)

Installed packages, settings, your home folder and your projects survive restarts and even **deleting the container**.

- The system folders (`/etc /usr /var /opt /home /root /srv`) and a `workspace` folder are stored as **plain folders on a
  drive you pick**, at `<drive>/DockerQT/<environment name>/`. The folder keeps its original name so environments made by
  earlier versions are still found.
- Different environments can live on **different drives**. This keeps one disk from filling up.
- The **Store on** list shows drives with their free space. **Folder...** picks any folder; **Rescan** refreshes the list.
- Choose a Linux filesystem: ext4, xfs, btrfs and similar. FAT, exFAT, NTFS and network shares are listed but disabled
  with the reason, because they cannot hold Linux permissions and ownership correctly.
- The first creation copies the system files onto the drive (about 1 to 6 GB, more with a big desktop).

### The drive must be mounted

This protects you from a nasty mistake. If a persistent environment's drive is not mounted, ContainerQT Studio **refuses to start
it** instead of silently creating an empty copy on your system drive (which would look like your data had vanished and fill
the wrong disk).

Guardrails:

- The drive is **remembered** when the environment is created and **checked before every start**.
- Choosing a folder under `/mnt`, `/media` or `/run/media` where **nothing is mounted** is **blocked**, with an explanation.
  Mount the drive first or pick it from the list.
- The **Store on** control has a tooltip explaining this, and the Health check reports a missing drive first.
- Keep the drive connected while the environment is in use. If you unplug it, reconnect and press **Start**.

### Persistent operations

| Action | Effect |
|---|---|
| **Rebuild** | Replaces system files with a fresh image; keeps home and projects |
| **Clone** | Copies the saved data to a new folder on the same drive or another |
| **Delete** | Removes the container; you choose whether to keep or erase the saved data |

## One-time

Untick **Persistent** for a disposable environment. Nothing of its own is kept on your computer.

1. Bring files in on the Files tab.
2. Build or test.
3. **Export** what you want to keep.
4. When the environment stops, everything inside it is discarded.

**Snapshot** and **Restore** are available for these if you want to save a state as a Docker image.

## What still uses disk space (both kinds)

"One-time" describes the environment's **own data** only. Docker still keeps:

| Kept by Docker or ContainerQT Studio | Where | Free it with |
|---|---|---|
| Base images and downloaded layers | Docker's data root, usually `/var/lib/docker` | `docker image prune`, `docker system prune` |
| Build cache | the same | `docker builder prune` |
| Container logs | the same | removed with the container |
| Snapshots you made | the same | `docker image rm dockerqt/<name>:snap-...` |
| ContainerQT Studio's own log and settings | `~/.local/share/dockerqt/`, `~/.config/dockerqt/` | Tools > Open log folder |

`docker system df` shows how much space Docker is using. The **Compatibility check** warns when Docker's own storage is nearly full.

## Disposable data vs retained data, at a glance

| | Persistent | One-time |
|---|---|---|
| Installed packages and settings | kept on your drive | discarded |
| Your projects | kept on your drive | discarded unless exported |
| Docker image and layers | kept by Docker | kept by Docker |
| Docker logs | kept by Docker | kept by Docker |