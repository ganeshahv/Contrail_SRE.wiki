1. The Runtime Specification defines how to run a "filesystem bundle" that is unpacked on disk. 
1. The Image Specification helps with the development of compatible tools to ensure consistent container image conversion into containers.
1. A container bundle includes configuration data and root filesystem information required to load and run the container.
1. The container runtime extracts the container image content and stores it on an overlay filesystem, that utilizes the Copy-on-Write mechanism for virtual file integrity. 