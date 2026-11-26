# Templates

A **template** remembers a known-good environment setup so you can recreate it whenever you need it.

It stores: the Linux, the desktop, display server and compositor, compilers and packaging options, FUSE, desktop
size, toolkit packs, extra packages, CPU/memory and whether it is persistent. It does not store your files or a particular drive.

## Using a template

1. Open the **Templates** tab and select one. The right side describes it and warns if it cannot be used here.
2. Press **Use template** (or double-click). The Environments form fills in. Change anything you like.
3. Press **Create environment**. A new environment is made with a unique name.

## Built-in templates

| Template | Good for |
|---|---|
| Ubuntu 24.04 · KDE Plasma 5 · Qt5 | The long-supported Plasma 5.27 baseline |
| Ubuntu 24.04 · KDE Plasma 5 · Qt6 | Plasma 5 desktop with Qt 6 development |
| Ubuntu 22.04 · KDE Plasma 5 · Qt5 | Older Plasma 5 and an older glibc |
| Debian 13 · KDE Plasma 6 · Qt6 | Plasma 6 on a stable base |
| Fedora · KDE Plasma 6 · Qt6 | Current Plasma 6 |
| Arch · KDE Plasma 6 · Qt6 (rolling) | Newest Plasma and Qt |
| Ubuntu 22.04 · XFCE · AppImage builder | Broadly compatible AppImages |
| Ubuntu 22.04 · headless build box | Builds with no desktop |
| Rocky 9 · headless RPM builder | RPM packaging |
| Ubuntu 24.04 · GNOME · GTK4 | Testing GTK 4 apps |
| One-time · Debian 12 quick test | A throw-away test |

Built-ins cannot be deleted or edited, but you can base your own on them.

## Saving your own

1. Set up the form the way you want it (you do not need to create anything).
2. Press **Save as template...**.
3. Enter a name such as `Ubuntu-24.04-KDE-Qt6` and an optional description.

Saving under an existing name asks before replacing. Names may not contain path characters.

### Plasma 5 and Plasma 6 variants

To test an app on both, save two templates, for example `Ubuntu-24.04-KDE-Qt5` (Plasma 5.27, Qt 5 pack) and
`Fedora-KDE-Qt6` (Plasma 6, Qt 6 pack). The Plasma series follows the release; see
[Desktops and compositors](Desktops-and-Compositors.md#kde-plasma-5-vs-plasma-6).

## Sharing

**Export...** writes a template to one JSON file; **Import...** reads one. Import checks the file is really a ContainerQT Studio
template (and not one from a newer version) before accepting it. User templates are stored in
`~/.config/dockerqt/templates/`.

## Templates and build profiles

Templates describe an **environment**; [build profiles](Build-Window.md#build-profiles) describe a **build**. Use both to
get repeatable work: the template recreates the machine, the profile re-runs the build.