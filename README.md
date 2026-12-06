# scx-scheds-biglinux

The [sched_ext](https://docs.kernel.org/scheduler/sched-ext.html) schedulers
and tools from [sched-ext/scx](https://github.com/sched-ext/scx), built as
Arch Linux builds `scx-scheds`, with patches to `scx_cosmos`, the scheduler
BigLinux starts through scx_loader (`scx-tools`). It replaces the `scx-scheds`
package and leaves `scxtui` out, since `scx-tools` 1.1, still in Manjaro stable,
installs its own; with `scx-tools` 1.2 no package installs `scxtui`.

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

To update: rebase the branch onto the new upstream tag, regenerate the patches
with `git format-patch`, then update `pkgver`, `source` and `sha256sums`
(`makepkg -g`).
