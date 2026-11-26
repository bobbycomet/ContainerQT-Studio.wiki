# Health, compatibility and Fix

Three tools catch problems at different moments.

| Tool | When | Looks at |
|---|---|---|
| **Compatibility check** | Before creating an environment | Your computer and the chosen settings |
| **Health check** | Any time, per environment | A running environment |
| **Fix** | When something is broken | Docker and every environment |

## Compatibility check

Press **Check compatibility**, or just **Create environment** (it runs automatically). **Errors** block creation;
**warnings** explain a risk and let you choose **Create anyway**; **info** is for your awareness.

Host checks:

- Docker missing, unreadable or Podman instead of Docker.
- Docker installed as a **snap** (it can only see your home folder, so persistent environments on `/mnt` or `/media` fail).
- **Docker Desktop** (runs in a VM; other drives must be shared with it and the desktop view goes through the VM).
- **Rootless** Docker or **user-namespace remapping** (file ownership and some mounts behave differently).
- A kernel that cannot enforce CPU or memory limits.
- Unusual CPU architecture; ARM hosts get a note about x86-only tools.
- Little free space where Docker stores images.
- No embedded desktop view (the WebEngine component is missing), in which case the desktop opens in your browser.

Settings checks:

- A desktop, display server or compositor that cannot work with this Linux (the same rules that grey options out).
- A persistent environment whose storage folder is unusable, not mounted, too small, or out of reach of snap Docker.
- FUSE requested but `/dev/fuse` is missing.
- A busy desktop port.
- Resource choices that leave the host starved, or give a desktop too little memory.
- A note for Alpine (musl) and for which KDE Plasma series a release ships.

## Health check

Select an environment and press **Health check**. It checks:

- the **storage drive** (first: a missing drive explains everything else),
- the container exists and is running (offers **Start it** or **Recreate it**),
- commands can run inside it, DNS is configured, `/etc/hosts` has `localhost`,
- a C compiler exists when build tools were requested,
- for desktop environments: the VNC server, noVNC, the desktop session and the X display,
- the container disk is not nearly full.

Each problem has a button where an automatic fix exists: **Start**, **Restart**, **Restart desktop**, **Rebuild** or **Repair**.

## Fix

The orange **Fix** button (and *Tools > Fix everything*) checks Docker and every environment and repairs what it can:

- installs or starts Docker, and restarts it if starting fails,
- adds you to the `docker` group (see [Security and limits](Security-and-Limits.md)); you may need to log out and in,
- checks each persistent environment's **drive** and stops with an explanation if it is missing,
- rebuilds a missing image, recreates a missing or unstartable container, and starts a stopped one,
- moves the desktop view to another port when its port is taken,
- restarts a desktop session that is not responding.

A one-time environment that is simply not running is reported as normal, not as a fault.

Administrator actions go through a small root-owned helper and a polkit prompt (`pkexec`), asking once. *Tools > Install / repair privileged helper*
and *Remove privileged helper* manage it. The helper runs a fixed whitelist of actions and never runs commands passed to it.

**Fix this one** (Environments tab) repairs only the selected environment.