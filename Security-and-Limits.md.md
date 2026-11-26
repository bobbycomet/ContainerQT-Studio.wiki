# Security and limits

## Containers are not virtual machines

A container shares your computer's **kernel** with everything else. A virtual machine has its own kernel and a much
harder boundary. Therefore:

- Do **not** use ContainerQT Studio to examine malware, run untrusted binaries, or open questionable files.
- Use **trusted sources and apps** only. A hostile program inside a container has a far smaller barrier to escape than in a VM.
- Desktop access is published only on `127.0.0.1` (your computer), not your network.
- ContainerQT Studio shows a notice about this at first start. **Help > Containers are not virtual machines** shows it again.

ContainerQT Studio's value is convenient, disposable or persistent Linux development environments without maintaining several
full operating systems. It is not a sandbox.

## The `docker` group is root-equivalent

Anyone who can talk to the Docker daemon can start a container that mounts your whole filesystem as root. So **membership
of the `docker` group effectively grants root-level control of the host.** That is inherent to Docker, not a flaw in ContainerQT Studio.

- The **Fix** button adds you to the group, using a polkit-authorised helper. Do this only on a computer where you accept that trade.
- **Rootless Docker** avoids it, with some limits (ports below 1024, some mounts).
- Keep the Docker socket off shared or multi-user machines unless every user is trusted.

## The privileged helper

For installing or starting Docker, ContainerQT Studio installs `/usr/libexec/dockerqt/dockerqt-helper` and a polkit policy.

- One administrator prompt, then a **fixed whitelist** of actions; it never runs commands handed to it.
- Remove it any time: *Tools > Remove privileged helper*.

## Other things worth knowing

- **FUSE** (optional per environment) adds the `SYS_ADMIN` capability and disables AppArmor confinement for that container. Leave it off unless required.
- **Extra packages** accept plain package names only; anything with shell characters is rejected.
- **Persistent environments** are ordinary folders owned by root inside (it is a Linux root filesystem). Treat them like any system directory.
- Environments have normal internet access. Software inside can reach the network.
- Imported **templates** and **profiles** are data files, but a build profile contains a script that will run when you press Run. Read profiles from other people before running them.

## What it does not do

- It does not isolate GPUs, USB or other hardware (no access is granted either).
- It cannot hard-limit disk use; storage figures are advisory.
- KDE and GNOME **Wayland** sessions are unavailable (they need hardware access an unprivileged container lacks).