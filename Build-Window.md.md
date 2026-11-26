# Build window and profiles

The **Build** tab runs packaging scripts **inside the current environment**, so the result is built against that Linux's
libraries. Scripts run as the `dev` user and appear in an editor you can change before running.

## Choosing a script

The list shows only scripts that make sense for the environment's package family (for example `.deb` scripts for apt
distributions, `makepkg` for Arch).

| Script | Family | What it does |
|---|---|---|
| AppImage - from a prepared AppDir | apt, dnf, pacman, zypper | Packs an AppDir you already prepared |
| AppImage - CMake project + linuxdeploy | same | Builds with CMake and bundles with linuxdeploy |
| AppImage - Python app | same | Bundles a Python app using the environment's `python3` |
| Debian package - dpkg-deb | apt | Builds a `.deb` from a staging tree |
| Debian package - debhelper | apt | Builds a project that has a `debian/` folder |
| RPM package - rpmbuild | dnf, zypper | Builds from a `.spec` |
| Arch package - makepkg | pacman | Builds from a `PKGBUILD` |
| Alpine package - abuild | apk | Builds from an `APKBUILD` |
| fpm | any | Converts a directory to deb, rpm, pacman, apk or tar |
| Single binary - PyInstaller | apt, dnf, pacman, zypper | Freezes a Python app |
| Compile - CMake/Ninja | any | Release build plus a tarball |
| Archive - tar.gz | any | Archives the project |
| Blank script | any | An empty script with the variables ready |

## The variables

| Field | Variable | Default |
|---|---|---|
| Application name | `APP_NAME` | App |
| Version | `APP_VERSION` | 0.0.1 |
| Project folder | `SRC_DIR` | `/workspace` |
| Output folder | `OUT_DIR` | `/workspace/dist` |
| Extra variables | any `NAME=value` pairs, separated by `;` | none |

`APP_NAME`, `APP_VERSION`, `SRC_DIR` and `OUT_DIR` are reserved: set them with the fields, not as extra variables.
Variable names must be valid shell names.

## Running

1. Select the environment (top of the window); it must be running.
2. Put your project in `SRC_DIR`, using the [Files](Files.md) tab.
3. Choose a script, adjust the fields, edit the script if you wish.
4. Press **Run**. Output streams live; **Stop** cancels.
5. Open **Files** and **Export** from `OUT_DIR`.

For persistent environments, **Open workspace** shows the project folder on your computer. One-time environments have no
host folder: use the Files tab.

## Your own scripts

Edit any script, then **Save as my script...**. Your scripts are plain `.sh` files in `~/.config/dockerqt/scripts/` and appear in the list
for every environment.

## Build profiles

A **build profile** saves a whole build setup so you can reuse it across environments: the script, application name,
version, source and output folders, and extra variables.

- **Save profile...** stores the current settings under a name (asks before replacing).
- Pick a profile in the **Build profile** drop-down to load it.
- A profile remembers which script it came from. Loading it into an environment whose package family that script does
  not support is refused, with the reason (for example, a `.deb` profile in a Fedora environment).
- **Delete** removes a profile. Profiles live in `~/.config/dockerqt/profiles/` as JSON files.

Pair profiles with [templates](Templates.md): the template recreates the machine, the profile repeats the build.

## Notes on AppImages

- The glibc of the **build environment** sets the oldest system your AppImage runs on. Build on the oldest distribution
  you want to support (Ubuntu 22.04 gives glibc 2.35).
- Alpine uses musl, not glibc. Build there when the target is Alpine; for glibc hosts build in a glibc environment.
- Some scripts download tools (linuxdeploy, appimagetool), so the environment needs internet access.