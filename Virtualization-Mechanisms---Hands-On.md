### chroot
```
apt install -y debootstrap
mkdir /mnt/chroot-ubuntu-xenial
debootstrap xenial /mnt/chroot-ubuntu-xenial/
cat /etc/os-release
chroot /mnt/chroot-ubuntu-xenial/ bash
cat /etc/os-release
```
