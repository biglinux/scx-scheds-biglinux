# scx-scheds-biglinux

BigLinux's CPU scheduler. It runs `scx_cosmos`, a
[sched_ext](https://docs.kernel.org/scheduler/sched-ext.html) scheduler, from
boot, and sets the kernel's own scheduler for the times none runs. It holds:

- the schedulers and tools from [sched-ext/scx](https://github.com/sched-ext/scx),
  built as Arch Linux builds `scx-scheds`, with patches to `scx_cosmos`;
- [scx_loader](https://github.com/sched-ext/scx-loader), built as Arch builds
  `scx-tools`, whose vendor configuration names `scx_cosmos` as the scheduler
  started at boot;
- `90-biglinux-scheduler.conf`, which turns off linux-big's BORE patch.

It replaces both `scx-scheds` and `scx-tools`, so a newer Manjaro version of
either never holds it back or conflicts with it.

## What it does

`scx_cosmos` hands the processor first to the tasks that run briefly and sleep,
the way a video player, the compositor and a terminal you type in do, so a
build in the background takes the rest without making them wait.

On an 8-core Ryzen laptop, with `cargo build -j16` of a 616-crate workspace
running beside a fullscreen 1080p60 video decoded in software (as Chrome does on
NVIDIA), the video dropped 7-12 frames in a minute under `scx_cosmos`, 77-93
under the kernel's own EEVDF and 227-310 under EEVDF with BORE. A thread waking
every 16 ms was at most 2-4 ms late, against 5-9 ms. The build used the same CPU
time in every case, and idle power did not change. On a 2-core Sandy Bridge
laptop with six compiler loops and swap on its hard disk, the video waited 3-5 s
per minute for the CPU, against 8-9 s under EEVDF.

When no sched_ext scheduler runs (another kernel, the service stopped or a
scheduler the kernel unloaded), the kernel's fair scheduler takes over. On
linux-big that is EEVDF with the BORE patch, which `90-biglinux-scheduler.conf`
turns off: BORE cost the same video three times EEVDF's dropped frames, and none
of its settings closed the gap.

## Choosing another scheduler

scx_loader answers on the system bus (`org.scx.Loader`), so a desktop can switch
schedulers and modes; polkit asks for the administrator password and keeps the
authorization for a few minutes. A switch lasts until the next boot, which
starts the boot default again; `SetDefaultScheduler(name, mode)` makes a
choice the boot default (an empty name for none), kept in
`/var/lib/scx_loader/default.toml`, and `ResetDefaultScheduler` goes back to
the configuration's. That method comes from a patch here, kept in
`pkgbuild/scx-loader-*.patch`.

To change it for good without the desktop, write `/etc/scx_loader.toml`, which
replaces the vendor file, and restart `scx_loader.service`. scx_loader reads
`/etc/scx_loader/config.toml` before it, so where that file exists, edit it
instead. A default saved from
the desktop takes precedence over any config file until `ResetDefaultScheduler`
(or the removal of `/var/lib/scx_loader/default.toml`):

```toml
default_sched = "scx_lavd"
```

To keep the kernel's own scheduler, leave `default_sched` out, for example with
the single line `default_mode = "Auto"`; an empty file stops scx_loader from
starting. Disabling the service is not enough: the desktop starts it again
through D-Bus, and it then loads `default_sched`.

## Install and upgrade

Installing enables `scx_loader.service` and starts it. `scx.service`, which
older versions of this package and Manjaro's `scx-scheds` used, is disabled
first, since only one scheduler can be loaded. Where it is enabled and
`/etc/default/scx` names another scheduler or flags, the administrator's
choice, it stays and scx_loader is not enabled. Later upgrades restart
scx_loader, so the new binaries run without a reboot; it starts the boot
default again.

pacman honors `replaces` only from a repository listed before the one holding
the replaced package, so this package goes to `biglinux-priority`.

## Patches

The patches in `pkgbuild/` come from the `dev-bigbruno` branch of
[biglinux/scx](https://github.com/biglinux/scx), where they are kept on top of
the upstream main branch for submission:

1. A task that keeps running through slice refills gets the highest
   frequency request once it has run 8 ms without sleeping, refreshed every
   tick. Short interactive bursts finish about 40 % sooner on laptops whose
   CPU frequency follows schedutil.
2. The SMT contention check no longer treats every busy core as contended,
   nor a CPU without a sibling: task migrations under mixed load drop by more
   than 90 % with the same work done.
3. The CPU a task was the last runnable one on is kicked to run it again
   instead of going idle.
4. Only wakeups, not affinity, nice or cgroup changes, count as the start of
   a new burst.
5. Cores of a single type keep equal capacity even when the firmware ranks
   them (AMD preferred cores).

To update scx: rebase the branch onto the new upstream tag, regenerate the
patches with `git format-patch`, then update `pkgver`, `source` and
`sha256sums` (`makepkg -g`). To update scx_loader, change `_loaderver` and its
checksum, and rebase `scx-loader-*.patch` onto the new tag.
