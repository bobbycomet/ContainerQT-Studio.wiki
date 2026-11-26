# Getting started

## Requirements

- Linux with **glibc 2.34 or newer** for the AppImage (Ubuntu 22.04+, Debian 12+, Fedora 35+, RHEL/Rocky/Alma 9+, Arch, openSUSE).
- **Docker Engine.** If it is missing or stopped, ContainerQT Studio's **Fix** button installs and starts it for you.
- **FUSE 2** to run an AppImage (`libfuse2` on Debian/Ubuntu, `fuse-libs` on Fedora). Without it, run
  `./ContainerQT-*.AppImage --appimage-extract-and-run`.
- Disk space: a few GB per environment (more with a big desktop such as KDE).

## First launch

1. Run the AppImage (or `python -m containerqt` from source).
2. A short notice explains that **containers are not virtual machines**. Read it; you can reopen it from **Help**.
3. Look at the top-right status: a green dot with *Docker 27* (or similar) means Docker is ready. If it shows a problem,
   press the orange **Fix** button. It will ask for your administrator password once.
4. If Fix added you to the `docker` group, **log out and back in** (ContainerQT Studio also works around this with `sg docker`
   until you do). Read why that group matters in [Security and limits](Security-and-Limits.md).

## Your first environment

On the **Environments** tab:

1. **Linux**: pick one. *Ubuntu 22.04 LTS* is the recommended baseline for AppImages (glibc 2.35).
2. **Name**: filled in for you; change it if you like.
3. **Desktop** (optional): tick it to get a desktop you can see on the Desktop tab, then choose the desktop,
   display server and compositor. XFCE is light and reliable.
4. **Persistent**: leave ticked to keep installed packages and files on a drive you choose, or untick for a one-time environment.
5. **Compilers & build tools** and **Packaging tools**: leave ticked for building software.
6. Check the **Environment resources** panel. The defaults come from your hardware.
7. Press **Check compatibility** if you want to see problems first, then **Create environment**.

The first build downloads the base image and installs packages, so it takes a few minutes. Progress shows in the
panel at the bottom and on the **Log** tab. When it finishes, the environment is running.

## Then

- **Files** tab: drag your project in.
- **Build** tab: choose a script, press Run.
- **Files** tab again: **Export** the result.
- **Desktop** tab: see and use the desktop.

Continue with [Environments](Environments.md) for every button, or [Workflows](Workflows.md) for complete recipes.