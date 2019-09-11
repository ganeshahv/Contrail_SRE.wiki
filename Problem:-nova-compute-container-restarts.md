### Problem
nova_compute and nova_libvirt containers continuously restart in a compute node
### Symptom
libvirt is not listening on tcp port 16509

`[root@server5 ~]# systemctl start libvirtd.service`

Job for libvirtd.service failed because the control process exited with error code. See "systemctl status libvirtd.service" and "journalctl -xe" for details.

### Solution
[Libvirt help](https://wiki.libvirt.org/page/The_daemon_cannot_be_started)

[Redhat solution](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/6/html/virtualization_host_configuration_and_guest_installation_guide/app_tcp_ports)

