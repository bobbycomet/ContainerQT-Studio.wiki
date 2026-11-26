# Workflows

End-to-end recipes. Each uses features described in the other wiki pages.

## 1. Ship an AppImage that runs on older distributions

An AppImage runs on systems with the same or newer glibc than where it was built.

1. Create an **Ubuntu 22.04 LTS** environment (glibc 2.35). Leave **Compilers** and **Packaging tools** ticked. A desktop is optional.
2. **Files** tab: drag in your project.
3. **Build** tab: pick *AppImage - CMake project + linuxdeploy* (or *Python app* / *from a prepared AppDir*). Set name, version, folders.
4. **Run**, watch the log, fix errors in the editor, run again.
5. **Files** tab: **Export** `/workspace/dist`.
6. **Save profile...** as `MyApp-AppImage` so the next release is one click.

For a lower baseline use Ubuntu 20.04 (glibc 2.31). Build on the *oldest* system you want to support.

## 2. Test a KDE app on Plasma 5 and Plasma 6

1. Create environment A from the built-in **Ubuntu 24.04 · KDE Plasma 5 · Qt5** template.
2. Create environment B from **Fedora · KDE Plasma 6 · Qt6** (or Debian 13).
3. Import your source into each, build with the matching toolkit, and start each **Desktop** tab to run and look at it.
4. Save your tweaked setups as your own templates (`MyApp-Plasma5`, `MyApp-Plasma6`) to recreate them later.

## 3. Build `.deb`, `.rpm` and Arch packages from one project

1. One environment per format: Debian 12 (`.deb`), Rocky 9 (`.rpm`), Arch (`makepkg`), headless to save memory.
2. Import the same project into each.
3. Run *Debian package - debhelper*, *RPM package - rpmbuild*, *Arch package - makepkg*.
4. Save a **build profile** for each, and export all three to one folder.

Alternative: *fpm* converts one staging directory to deb, rpm, pacman and apk from a single environment.

## 4. Quick, disposable test

1. Create an environment with **Persistent** unticked (or use the **One-time · Debian 12 quick test** template).
2. Import the file or app to test; run it from the terminal or the desktop.
3. **Export** anything you want to keep, then stop it. Its own data is gone.
4. Remember that Docker keeps the image and layers ([Storage](Storage.md#what-still-uses-disk-space-both-kinds)).

Use trusted software only. See [Security and limits](Security-and-Limits.md).

## 5. A long-lived dev box on a second drive

1. Mount your second drive (ext4/xfs/btrfs).
2. Create a **persistent** environment and choose that drive in **Store on**.
3. Install what you need with the terminal (`apt install ...`). It is kept.
4. Keep the drive connected. If you reboot without it mounted, ContainerQT Studio refuses to start the environment; mount and press Start.
5. Move to another drive later with **Clone...** (choose a folder on the other drive), then delete the original.

## 6. Reproducible team setup

1. Build a known-good environment, then **Save as template...**.
2. **Export...** the template and share the JSON file (or commit it to your repo).
3. Teammates **Import...** it and press **Use template**. Share your build **profile** the same way.

## 7. Compare a desktop's compositors

1. Create two XFCE (or MATE) environments, one with xfwm4 and one with KWin or Mutter.
2. Compare behaviour in the Desktop tab. Compositors that cannot work are greyed out, with the reason on hover.

## 8. Resize when a build runs out of memory

1. Select the environment, **Resources...**.
2. Raise memory (the panel shows recommended and absolute maximum) and CPU, press OK. It applies immediately, with no restart.
3. Re-run the build.