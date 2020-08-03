1. A container is a process running on the host system.
1. Namespaces virtualize the container process’s PID, network, root, and users. 
1. Cgroups help set resource usage limits the container process can consume on the host system.
1. A widely used feature of Docker is its capability to build container images out of running containers. With `docker commit`, we can create an image from a container and its most recent configuration.
1. Running as a daemon is not supported by rkt.