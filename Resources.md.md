# Resources: CPU and memory

The **Environment resources** panel (on the creation form, and later through **Resources...**) sets how much of your
computer an environment may use. ContainerQT Studio **explains what is reasonable and lets you decide**. It never stops you
from choosing a value.

## What is detected

| CPU | Memory |
|---|---|
| Physical cores | Total RAM |
| Logical threads (SMT / hyper-threading) | Currently available RAM |
| Current CPU utilisation | Memory pressure (when the kernel reports it) |
| System load averages | Swap total and free |
| Threads/cores you are actually allowed to use (affinity) | Memory already promised to your other running environments |

## Recommended vs absolute maximum

Each slider shows two numbers:

- **Recommended up to**: a comfortable upper bound that leaves the host room to breathe.
- **Absolute maximum**: the most the machine has. You can go there, with a warning.

The host **reserve is calculated automatically** from your hardware (a share of threads and memory stays free for your
own system). Both numbers adapt: a 64-core machine gets far more headroom than a 4-core laptop.

For example, on an 8-core, 16-thread CPU the CPU choices are 2, 4, 6, 8, 12 and 16 threads, labelled from *Lightweight
tasks* up to *Maximum allocation*. On a 32 GB machine the memory ladder runs 2, 4, 8, 12, 16 and 24 GB, from *Minimal environment*
up to *High-memory workloads*. These are **examples, not universal limits**: the real choices come from the machine
you are on.

## Presets

**Lightweight, Balanced, Development, Heavy builds** and **Custom**. Presets are computed from the detected hardware, never
hard-coded amounts. Moving a slider switches to Custom. If you chose a desktop, the panel also warns when memory is below what that desktop needs (KDE needs more than XFCE).

## Spikes do not remove options

A momentary spike in CPU use does **not** make options disappear. Utilisation and memory pressure are **advisory
signals**. The recommendation uses static safety margins and a small, bounded nudge from sustained load. Available memory
is used for the recommendation, not just installed RAM.

## What the limits really do

- **CPU is a quota, not a reservation.** Docker lets the container use up to *N* CPUs' worth of processing time. Allocating
  8 CPUs does **not** set aside eight cores; unused time stays available to the host and other programs.
- **Memory** is a hard limit (`--memory`) plus a soft reservation at 75% (`--memory-reservation`). A process that exceeds
  the hard limit can be killed by the kernel. Without a swap limit configured, swap behaves as Docker's defaults.
- **Shared memory** (`/dev/shm`) is set to 1 GB, or less if the whole container is capped lower. Browsers and Qt apps need it.
- You can untick **Limit CPU** or **Limit memory** to remove a limit. The panel notes the environment may then use as much as the machine has.
- If the kernel cannot enforce a limit (no cgroup memory or CPU support), the compatibility check warns that the setting may be ignored.

## Changing limits later

Select an environment, press **Resources...**, choose new values. For a running environment they apply immediately.

## For developers

- Detection: `containerqt/hardware/cpu.py`, `memory.py`.
- Recommendations: `containerqt/hardware/resource_advisor.py` (pure functions, no GUI).
- Translation to Docker flags: `containerqt/docker/resource_limits.py`.
- Tests: `tests/test_resources.py` feed fabricated hardware to the advisor, so every size of machine is covered.