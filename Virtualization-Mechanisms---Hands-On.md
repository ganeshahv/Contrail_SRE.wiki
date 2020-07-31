### chroot
```
apt install -y debootstrap
mkdir /mnt/chroot-ubuntu-xenial
debootstrap xenial /mnt/chroot-ubuntu-xenial/
cat /etc/os-release
chroot /mnt/chroot-ubuntu-xenial/ bash
cat /etc/os-release
```

### lxc
```
ganeshahv_juniper_net@ganeshahv-instance-1:~$ grep $USER /etc/subgid
ganeshahv_juniper_net:951968:65536
ganeshahv_juniper_net@ganeshahv-instance-1:~$ grep $USER /etc/subuid
ganeshahv_juniper_net:951968:65536
ganeshahv_juniper_net@ganeshahv-instance-1:~$ cat .config/lxc/default.conf 
lxc.net.0.type = veth
lxc.net.0.link = lxcbr0
lxc.net.0.flags = up
lxc.net.0.hwaddr = 00:16:3e:xx:xx:xx
lxc.idmap = u 0 951968 65536
lxc.idmap = g 0 951968 65536

ganeshahv_juniper_net@ganeshahv-instance-1:~# lxc-create -t download -n ganeshahv_lxc1
ganeshahv_juniper_net@ganeshahv-instance-1:~# lxc-start -n ganeshahv_lxc1 -d
ganeshahv_juniper_net@ganeshahv-instance-1:~# lxc-ls -f
ganeshahv_juniper_net@ganeshahv-instance-1:~# lxc-info -n ganeshahv_lxc1
ganeshahv_juniper_net@ganeshahv-instance-1:~# lxc-stop -n ganeshahv_lxc1
ganeshahv_juniper_net@ganeshahv-instance-1:~# lxc-destroy -n ganeshahv_lxc1
```

### systemd-nspawn
```
apt install -y systemd-container
debootstrap --arch=amd64 stable ~/DebianContainer
systemd-nspawn -bD ~/DebianContainer/
machinectl list
machinectl show DebianContainer
machinectl status DebianContainer
machinectl terminate DebianContainer
```