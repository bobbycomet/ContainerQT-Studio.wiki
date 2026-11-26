# Troubleshooting

First stops: the **Log** tab (use *failures only*), **Tools > Open log folder**, and the **Health check** button. The log file
is `~/.local/share/dockerqt/logs/dockerqt.log`.

| Symptom | Likely cause and fix |
|---|---|
| Status shows Docker is missing, stopped or "permission denied" | Press **Fix**. If it added you to the `docker` group, log out and back in. |
| The AppImage will not start; mentions FUSE | Install FUSE 2 (`libfuse2` / `fuse-libs`) or run `./ContainerQT-*.AppImage --appimage-extract-and-run`. |
| "Refusing to start: the storage drive is not available" | The persistent environment's drive is not mounted. Mount or connect it, then **Start**. This is deliberate: it prevents an empty copy being created on your system drive. |
| Cannot choose a folder under `/mnt` or `/media` | Nothing is mounted there. Mount the drive first or pick it from the **Store on** list. |
| A drive is listed but disabled | It uses FAT/exFAT/NTFS or a network share. Use a Linux filesystem (ext4, xfs, btrfs). |
| Persistent environment on another drive fails to mount | Docker installed as a **snap** only sees your home folder. Use Docker from your distribution or docker.com. With **Docker Desktop**, share the drive under *Settings > Resources > File sharing*. |
| Creation fails while installing packages | Open the Log. Usually the network, or a package that the chosen release does not have. Try a different release, or fewer **Extra packages**. |
| Desktop option is greyed out | Hover it: the tooltip gives the reason (distribution does not package it, Wayland not possible, and so on). |
| The Desktop tab is blank | Press **Start desktop**, wait, then **Reload view**. Try **Open in browser**. Run **Health check**; **Restart desktop** fixes a stopped session. |
| The desktop is slow or crashes | Give it more memory in **Resources...** (KDE and GNOME want 4 GB or more), or switch to XFCE. |
| Embedded desktop unavailable | PyQt6-WebEngine is missing (source installs). `pip install -e '.[desktop]'`, or use **Open in browser**. The AppImage includes it. |
| A build is killed or "out of memory" | Raise memory in **Resources...**. |
| The AppImage I built will not run on an older system | It was built on a newer glibc. Build on the oldest distribution you support (Ubuntu 22.04 or 20.04). |
| An AppImage built in Alpine fails on Ubuntu | Alpine binaries link to musl, not glibc. Build in a glibc environment for glibc hosts. |
| Port already in use | ContainerQT Studio normally picks a free port; **Fix** moves a busy one. |
| The environment vanished after stopping | It was **one-time**. Those are discarded when they stop. Use **Persistent** to keep changes, or export first. |
| Disk filling up although environments are one-time | Docker keeps images, layers and cache: `docker system df`, then `docker image prune` / `docker system prune`. See [Storage](Storage.md). |
| `pkexec` / polkit prompt does not appear | Install `polkit` and a polkit agent for your desktop. The log tells you the manual steps. |
| Template or profile import is rejected | The file is not a ContainerQT Studio file, is damaged, or is from a newer version. |

## Still stuck?

Collect the log (**Tools > Open log folder**), the exact step that failed, your distribution, and `docker info`
output, and open an issue.