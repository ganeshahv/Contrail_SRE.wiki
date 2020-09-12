### Virtualization Fundamentals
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
1. A container image is mapped to a running container in Read-Only mode.
1. The command `docker container commit` creates an on-disk copy of a container’s ephemeral storage.
1. Docker images are versioned with Image Tag.
1. Rkt downloads a container image with `rkt fetch`.
1. Dockerfile is the source of the instructions used by Buildah to create images.
1. There are similarities between Podman commands and Docker. 
1. With Docker, a container can be referred by its name, ID and partial ID.
1. With rkt we can create a Pod from a Docker container image.
1. `docker container inspect` and `podman container inspect` can be used to display detailed information about a container.
1. While creating a container, we create a process on the host running the container runtime.
1. `docker container commit` and `rkt export` help to create a new image from a container or Pod.
1. A container image is not a runtime object.
1. Build from scratch or From a running container or Image conversion are all image creation methods.
1. Containers can be created from images, and images can be created from containers.
1. A container image can be created from a running container, a base container image, a File containing a set of instructions.
1. We can share Containerfiles or Dockerfiles to enable image builds.
1. Dockerfiles and Containerfiles include build time instructions like SHELL, FROM and RUN.
1. Dockerfiles and Containerfiles include run time instructions like CMD and ENTRYPOINT. 
1. Docker uses *bridge* network driver by default to connect containers.
1. Docker uses Container Network Model(CNM). 
1. `docker network inspect` displays network information.
1. Containers can share a network namespace on the same system.
1. ptp, bridge, macvlan, ipvlan are built-in network types of rkt.
1. CRI-O uses Container Network Interface (CNI).
1. If we delete an existing file from a container, the file *does not* get deleted from the base container image storage layer.
1. We use Host volumes to mount a host directory inside a Pod with rkt.
1. `overlayfs` is the default storage driver for CRI-O.

### Kubernetes Fundamentals

1. One or more containers, Shared IP address and One namespace are part of a Pod.
1. Google developed Borg as an internal project.
1. Objects and the state of the cluster are stored in etcd.
1. Watch-loops or controllers interrogate the kube-apiserver or kubelet for a particular object state.
1. *kubeadm* command is used to create a cluster and add nodes.
1. *kubectl* is the main binary for working with objects of a Kubernetes cluster.
1. There can be *one* pod networks per cluster.
1. The kube config file contains Endpoints, SSL keys and Contexts.
1. Pod is the smallest object or unit we can work with in Kubernetes.
1. Only one IP addresses can be configured for a Pod.
1. kube-apiserver is the main configuration agent on a master server.
1. kubelet is the main agent on a worker node.
1. Service connects other resources together and handles Ingress and Egress traffic.
1. Kubernetes uses a RESTful API-driven architecture, accepting standard HTTP verbs.
1. Annotations allow for metadata to be included with an object that may be helpful outside the Kubernetes object interaction.
1. kind, metadata, apiVersion and spec must be included in a pod template.
1. *--all-namespaces* should be appended to the command in order to affect every namespace with kubectl.
1. All API versions should *not* be considered stable.
1. Deployment is the suggested object for deploying and scaling an application.
1. Container, Pod, ReplicaSet, Deployment is the correct order of Kubernetes objects.
1. DaemonSet runs **one** pod on each node.
1. Horizontal Pod Autoscaling scales resources based on CPU usage (50% by default).
1. Jobs and CronJobs belong to the batch api group. 
1. *replicas* is a deployment value which determines the number of duplicate Pods deployed.
1. * selector* is a header value having to do with updating Pods.
1. * label* metadata is used to select an object with kubectl, based on an arbitrary string, regardless of the object type.
1. We pass *history* to the kubectl rollout command to view object revisions.
1. We pass *undo* to the kubectl rollout command in order to return to a previous version.
1. ClusterIP, NodePort, LoadBalancer and ExternalName are Kubernetes service types.
1. kube-proxy watches the API server for configuration changes and iptable updates.
1. LoadBalancer spreads packets among Pods in a Deployment automatically.
1. *kubectl proxy* starts a local proxy, which is useful for development and testing.
1. Applications need not use persistent storage.
1. Deployment uses a Persistent Volume Claim.
1. `persistentVolumeReclaimPolicy` determines what happens to persistent storage upon release.
1. A Secret contains *encoded* and *not encrypted* data.
1. ConfigMaps can be created from Literal values, Individual files or Multiple files in the same directory.
1. Efficiency is the main reason to use an Ingress Controller instead of multiple services.
1. Both L4 and L7 can be configured in Ingress controllers. 
1. Multiple schedulers can be deployed at the same time.
1. When a node has been tainted, a Pod requires **toleration** to be deployed on that node.
1. All taints **do not** cause Pods to stop running on a node.
1. Kubernetes **does not have** built-in cluster-wide logging.
1. If a container does not provide logging, a Sidecar container could be used to generate and handle logging in the Pod.
1. We use Custom Resource Definition when adding a new API object to kube-apiserver.
1. We use Aggregated APIs to add a new API server to the cluster acting as a subordinate to kube-apiserver.
1. Chart is the template that describes the application to deploy, configurations, and dependencies.
1. A chart deployment output tells us about missing dependencies.
1. Tiller is the agent that deploys objects based on a chart.
1. A collection of charts called a Repository.
1. `kube-apiserver`accepts the --authorization-mode option to change the authorization tool in use.