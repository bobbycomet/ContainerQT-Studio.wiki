# Environments

An **environment** is a Docker container (plus, for persistent ones, a folder of saved files) with a Linux distribution,
optional desktop, build tools and your projects. The Environments tab has the creation form on the left and the list
with action buttons on the right.

## The creation form

| Field | What it does |
|---|---|
| **Linux** | Ubuntu 20.04/22.04/24.04/latest, Debian 11/12/13, Kali, Fedora, Rocky 9, AlmaLinux 9, Amazon Linux 2023, Arch, openSUSE Tumbleweed/Leap, Alpine, or **Custom image** (any Docker image; you say which package family it uses). |
| **Name** | Shown in lists and used for the container and folder names. Must be unique. |
| **Desktop** | Install a desktop so you can use the environment like a VM. See [Desktops and compositors](Desktops-and-Compositors.md). |
| **Persistent / Store on** | Keep your changes on a drive you pick. See [Storage](Storage.md). |
| **Project folder** | Optional. Defaults to a `workspace` folder inside the storage folder. |
| **Compilers & build tools** | gcc, cmake, meson and friends. |
| **Packaging tools** | dpkg, rpm, squashfs, fakeroot and so on. |
| **Allow FUSE mounts** | Lets AppImages run with FUSE inside the container. Adds the `SYS_ADMIN` capability and relaxes AppArmor for that container, so leave it off unless you need it. (AppImages also work without it; ContainerQT Studio sets them to extract-and-run.) |
| **Desktop size** | Resolution of the environment's desktop. |
| **Toolkits** | Qt 5, Qt 6, KDE Frameworks 5/6, GTK 3/4 development packs, installed with the right package names for the chosen distribution. |
| **Extra packages** | Space-separated package names for the distribution's package manager. Only plain package names are accepted (no shell characters). |
| **Environment resources** | See [Resources](Resources.md). |

Two buttons sit beside **Create environment**:

- **Check compatibility** runs the pre-flight checks without building. See [Health, compatibility and Fix](Health-Compatibility-and-Fix.md).
- **Save as template...** stores these settings. See [Templates](Templates.md).

Creating also runs the compatibility check. Errors block creation; warnings let you choose **Create anyway**.

## The list and its buttons

Select an environment in the table (or in the **Environment** drop-down at the top of the window, which every tab uses).

| Button | What it does |
|---|---|
| **Start / Stop / Restart** | Control the container. Stopping a **one-time** environment discards everything inside it. |
| **Terminal** | Opens a shell in the environment on your computer. |
| **Workspace folder** | Opens the project folder on your computer (persistent environments). |
| **Snapshot** | Saves the container's current state as a Docker image. For environments that are not persistent. It uses Docker storage. Persistent environments do not need it: their files already live on their drive. |
| **Restore...** | Recreates a non-persistent environment from one of its snapshots. |
| **Rebuild** | Replaces the system files from a fresh image (for example after changing desktop or packages). Persistent environments **keep home and projects**. |
| **Resources...** | Change CPU and memory. Applies at once to a running environment (`docker update`). |
| **Clone...** | Copies an environment's setup and, if persistent, its saved data to a new name, on the same drive or another. |
| **Health check** | Looks for a broken desktop, missing components, a missing drive. Offers one-click fixes. |
| **Fix this one** | Repairs this environment. |
| **Delete** | Removes the container. For a persistent environment you choose whether to keep or erase its saved data. |

Buttons are greyed out when they do not apply (for example, Clone is unavailable for one-time environments, and Snapshot/Restore are not offered for persistent ones). Restart is not offered for one-time environments, because they are discarded when they stop.

## Adding a desktop later

On the **Desktop** tab, **Add a desktop to this environment (rebuild)** adds a desktop to an environment created without
one. A persistent environment keeps your home folder and projects through the rebuild.

## Where the status lives

The top bar shows Docker's state and a **Fix** button. The strip at the bottom of the window shows the live output of the
current task; the **Log** tab keeps the full history.