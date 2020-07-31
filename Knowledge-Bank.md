1. System resources like mnt, pid and network can be virtualized with namespaces.
1. On Linux we can limit process resources with Control Groups.
1. We can transparently overlay two or more directories, stacked one over another with UnionFS.
1. With chroot we change the root directory of a process and its children started with chroot.
1. FreeBSD jails may prevent a chroot type attack.
1. OpenVZ containers run Linux.
1. Cgroup, multiple Linux hosts in namespaces for isolation are not supported by LXC.
1. Systemd manages containers created with systemd-nspawn.
