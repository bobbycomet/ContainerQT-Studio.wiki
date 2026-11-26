# Architecture

For contributors. The GUI is deliberately thin: logic lives in plain modules with tests that need no Docker and no display.

## Layout

```
containerqt/
  client.py          wrapper around the docker CLI (run, info, container state, ...)
  runner.py          Step / Runner: ordered, cancellable steps with live output
  models.py          EnvSpec (one environment) and EnvStore (saved in ~/.config/dockerqt)
  distros.py         catalogue of Linux images and their package families
  desktops.py        desktop x display server x compositor matrix and availability rules
  storage.py         drive discovery, filesystem validation, mount guardrails
  builder.py         Dockerfile rendering and `docker run` arguments
  env_ops.py         step factories: create, start, stop, rebuild, snapshot, clone, import, export
  toolkits.py        Qt / KDE Frameworks / GTK package packs per package family
  templates.py       environment templates (built-in + user), import/export
  profiles.py        build profiles
  buildscripts.py    packaging script templates, user scripts
  compat.py          pre-creation compatibility checks (pure, over a HostFacts snapshot)
  health.py          environment health checks (pure, over a Probe)
  findings.py        shared result type for checks
  fixer.py           the Fix button
  privilege.py       pkexec + polkit helper installation
  hardware/          cpu.py, memory.py, resource_advisor.py
  docker/            resource_limits.py (selected values -> docker arguments)
  gui/               main window, context, dialogs, resource panel, pages/
  resources/         entrypoint, desktop session, seed/purge/clone scripts, helper, polkit policy, icons
packaging/           AppImage build
tests/               pytest suite
```

## Principles

- **Detection and advice are separate from the GUI.** `hardware/` reads the machine; `resource_advisor.py` computes
  recommendations from a plain `HostResources` value; `resource_limits.py` turns choices into Docker flags. Tests feed
  fabricated hardware, so every machine size is covered.
- **Checks are pure.** `compat.check_*` takes a `HostFacts`; `health.diagnose` takes a `Probe`. The real implementations
  (`gather_facts`, `DockerProbe`) are thin.
- **Everything slow is a list of `Step`s** run by `Runner` on a worker thread, so the UI stays responsive and cancellable.
- **Advise, don't restrict.** Resource and compatibility code produces warnings; only genuinely impossible things are errors.
- **Never silently use the wrong disk.** Persistent environments carry a marker file and a remembered mount; every start verifies both.

## Persistent storage design

A persistent environment is seeded by copying the image's `etc usr var opt home root srv` (plus `workspace`) to
`<drive>/DockerQT/<name>/` with a throw-away root container (`seed.sh`), then bind-mounting those folders back over the
container. Containers are recreated freely; the folders are the state. `purge.sh` and `clone.sh` run the same way
because the files are root-owned. `--init` is omitted for persistent environments (Docker's init binary mounts under
`/sbin`, which the `/usr` bind hides on usr-merged distributions).

## Desktop

Each container runs an entrypoint and a desktop session script (`resources/`). X11 uses Xvnc; Wayland uses a headless
wlroots compositor with wayvnc. noVNC/websockify bridges it to a port published on `127.0.0.1`, which the Desktop tab
embeds with QtWebEngine.

## Tests

```bash
pip install -e '.[desktop,dev]'
pytest          # headless Qt (QT_QPA_PLATFORM=offscreen is set by the tests)
```

Unit tests cover the desktop matrix, storage, resource advisor, templates, profiles, compatibility and health checks.
GUI tests drive the real windows offscreen with Docker calls replaced. A real-Docker end-to-end check used a locally
imported minimal root filesystem, so it needs no registry.

## Adding things

- **A distribution**: add to `CATALOG` in `distros.py`; add desktop blocks to `desktops.py` if it lacks packages; add its Plasma series to `PLASMA_SERIES`.
- **A desktop or compositor**: extend the tables in `desktops.py` and the session script in `resources/`.
- **A build script**: add to the list in `buildscripts.py` with the families it supports.
- **A built-in template**: add to `BUILTIN` in `templates.py` (the tests require every built-in to validate).
- **A toolkit pack**: add to `toolkits.py` with its per-family packages.