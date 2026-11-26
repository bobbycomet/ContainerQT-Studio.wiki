# Building the AppImage

For packagers and contributors. Users just download the AppImage.

```bash
packaging/build-appimage.sh          # needs Docker (or DOCKER=podman) and internet
# -> dist/ContainerQT-<version>-<arch>.AppImage
```

## Why AlmaLinux 9

The build runs inside **AlmaLinux 9 (glibc 2.34)**. The current Qt 6 wheels on PyPI are tagged `manylinux_2_34`, so 2.34 is
both the lowest glibc they support and the target. The result runs on any distribution with glibc 2.34 or newer: Ubuntu 22.04+,
Debian 12+, Fedora 35+, RHEL, Rocky and Alma 9+, Arch, and openSUSE Tumbleweed or Leap 16.

## What goes in the AppImage

- A relocatable **CPython 3.12** from [python-build-standalone](https://github.com/astral-sh/python-build-standalone), checked against its published SHA-256.
- **PyQt6 and PyQt6-WebEngine**, pruned of Qt modules, plugins and translations ContainerQT Studio does not use.
- A few libraries hosts often lack (`libxcb-cursor`, NSS, xcb helpers). GL, fontconfig, X11 core, libstdc++ and glibc come from the host.
- The app, icons, desktop file, AppStream metadata and the helper resources.

## Safety gates: the build fails rather than ship a broken file

1. **glibc gate** (`packaging/check_glibc.py`): any binary in the AppDir needing glibc newer than 2.34 fails the build (and an empty scan fails too).
2. **Smoke test**: `AppRun --version` must work and Qt, QtWebEngine and ContainerQT Studio must import.
3. A scan for libraries the bundled Qt plugins need but neither the bundle nor the base system provide.

## Options

| Option | Effect |
|---|---|
| `--local` | Build on this machine without a container. Only as portable as this machine's glibc; the gate tells you. |
| `DOCKER=podman` | Use Podman |
| `PYTHON_SERIES=3.12` | Python series to bundle |
| `PBS_URL=<tarball>` | Pin or supply python-build-standalone yourself (offline builds) |

## Files

| File | Role |
|---|---|
| `packaging/Dockerfile.builder` | The AlmaLinux 9 build image |
| `packaging/in-builder.sh` | The build steps |
| `packaging/AppRun` | Launcher; keeps the host's environment variables so child processes behave |
| `packaging/bundle_libs.py`, `prune_qt.py`, `check_glibc.py` | Library bundling, size pruning, the glibc gate |
| `packaging/*.desktop`, `*.metainfo.xml` | Launcher and AppStream entries |
| `.github/workflows/build.yml` | CI: tests and AppImage builds (release assets on tags) |

## Running an AppImage

It needs FUSE 2 on the host; otherwise `./ContainerQT-*.AppImage --appimage-extract-and-run`.

## Notes

- The app is named ContainerQT Studio and the package/command is `containerqt`; settings, data folders, the helper and the polkit action keep their original `dockerqt` names so existing environments keep working.
- Set `project_license` in the metainfo file once you choose a license.

## Building on GitHub Actions

`.github/workflows/build.yml` runs `packaging/build-appimage.sh` for you.

| Trigger | Result |
|---|---|
| Push to `main`, pull request, or *Run workflow* in the Actions tab | Tests, then an AppImage for x86_64 and aarch64 saved as workflow artifacts (with SHA-256 checksums) |
| Push a tag such as `v1.2.1` | The same, and the AppImages plus checksums are attached to a GitHub Release with generated notes |

```bash
git tag v1.2.1 && git push origin v1.2.1
```

The build job runs the same AlmaLinux 9 (glibc 2.34) container build as on your machine, then runs the AppImage with
`--version` as a last check. The AppImage is built only if the tests pass. The aarch64 job uses GitHub's Arm runner
(`ubuntu-24.04-arm`); remove that matrix line if your repository cannot use it.