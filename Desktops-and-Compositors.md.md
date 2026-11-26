# Desktops and compositors

Tick **Desktop** when creating an environment and you choose three things. The desktop shows up in the **Desktop** tab
through the same window whichever you pick (noVNC, embedded; or **Open in browser**).

| Choice | Meaning |
|---|---|
| **Desktop environment** | The desktop software: KDE Plasma, GNOME, Cinnamon, MATE, XFCE, LXQt, i3, Openbox, Sway or labwc |
| **Display server** | **X11** (through Xvnc) or **Wayland** (headless wlroots compositor plus wayvnc) |
| **Compositor / WM** | The window manager or compositor that runs the desktop: KWin, Mutter, Muffin, Marco, xfwm4, Openbox and so on |

## What works with what

| Desktop | Display server | Compositor / window manager |
|---|---|---|
| XFCE | X11 | xfwm4 (native), KWin, Mutter, Marco, Openbox, Muffin |
| KDE Plasma | X11 | KWin (native), Openbox, xfwm4, Marco |
| GNOME (experimental) | X11 | Mutter |
| Cinnamon (experimental) | X11 | Muffin |
| MATE | X11 | Marco (native), xfwm4, Openbox, Mutter, Muffin |
| LXQt | X11 | Openbox (native), xfwm4, KWin, Marco, Mutter, Muffin |
| i3, Openbox | X11 | their own |
| Sway, labwc | Wayland | their own |

### Greyed-out options

Anything that cannot work with the current selection is **greyed out, and hovering explains why**. Examples:

- A Linux that does not package a desktop (some minimal or rolling releases) disables that desktop for that distribution.
- **KDE and GNOME on Wayland** are listed but disabled. Those sessions need a GPU and a login-session seat that an
  unprivileged container does not have. Sway and labwc are the Wayland options that work.
- **GNOME 49 and newer** dropped the X11 session, so GNOME only works on older releases.
- Changing the desktop resets the compositor to that desktop's own, so you never keep a stale choice.

The rules are encoded in `containerqt/desktops.py` (the `DISTRO_BLOCKS`, `FAMILY_BLOCKS` and `WAYLAND_BLOCKED` tables). They come from
knowledge of which distributions package what, not from testing every combination, so if one is wrong for you,
the Compatibility check and the Log will show the real package-manager error and the tables are easy to adjust.

## KDE Plasma 5 vs Plasma 6

You do not pick the Plasma version directly. It is decided by the **distribution release**:

| Release | Ships |
|---|---|
| Ubuntu 20.04, 22.04, 24.04, Debian 11/12 | Plasma 5 |
| Ubuntu (latest LTS tag), Debian 13, Kali, Fedora, Arch, openSUSE Tumbleweed/Leap, Alpine | Plasma 6 |

The form and the compatibility check show a note such as *"KDE Plasma 5.x"* for the release you picked. To test both,
make two environments (or two [templates](Templates.md)) on releases that ship each. The release-to-series table is `PLASMA_SERIES` in `containerqt/desktops.py`; custom images show no series. Pair them with the Qt 5 and Qt 6
toolkit packs.

## Tips

- **XFCE** is the lightest full desktop and the safest default. **i3/Openbox** are lighter still.
- **KDE and GNOME** want 4 GB or more of memory; the [resource advisor](Resources.md) warns you when you give a desktop too little.
- If a desktop session breaks, use **Health check**, then **Restart desktop**.
- The desktop is only reachable from your own computer (it is published on `127.0.0.1`).