1. System resources like mnt, pid and network can be virtualized with namespaces.
1. On Linux we can limit process resources with Control Groups.
1. We can transparently overlay two or more directories, stacked one over another with UnionFS.
1. With chroot we change the root directory of a process and its children started with chroot.
1. FreeBSD jails may prevent a chroot type attack.
1. OpenVZ containers run Linux.
1. Cgroup, multiple Linux hosts in namespaces for isolation are not supported by LXC.
1. Systemd manages containers created with systemd-nspawn.
1. The App Container standard specifies App Container Image, App Container Pod, App Container Image Discovery, App Container Executor.
1. The Open Container Initiative includes specifications for Runtime and Image Format.
1. Running a container with runc does not require a daemon process.
1. Docker daemon manages runc containers through containerd.
1. Docker client communicates with Docker daemon using REST APIs.
1. A rkt pod can point to one or more applications
1. Docker Desktop on Mac and Windows allows the mounting of a host directory inside a container.
1. Docker Desktop installs Docker Compose, Command Line Client and Docker Engine. 
1. Docker Client is capable of communicating with a remote Docker Daemon. 
