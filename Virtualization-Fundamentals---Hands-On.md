### cgroups

```
root@ubuntu:~# apt install -y cgroup-tools
root@ubuntu:/sys/fs/cgroup/freezer/mycgroup# echo FROZEN > freezer.state 
root@ubuntu:/sys/fs/cgroup/freezer/mycgroup# cat freezer.state
FROZEN
```

### netns

```
root@ubuntu:~# ip netns add namespace1 
root@ubuntu:~# ip netns add namespace2 
root@ubuntu:~# ip link add veth1 type veth peer name veth2
root@ubuntu:~# ip link set veth1 netns namespace1 
root@ubuntu:~# ip link set veth2 netns namespace2
root@ubuntu:~# ip netns exec namespace1 ip link set dev veth1 up 
root@ubuntu:~# ip netns exec namespace2 ip link set dev veth2 up
root@ubuntu:~# ip netns exec namespace1 ifconfig veth1 192.168.1.1 up 
root@ubuntu:~# ip netns exec namespace2 ifconfig veth2 192.168.1.2 up
```

### unionfs

```
root@ganeshahv-instance-1:~# mkdir /root/dir1
root@ganeshahv-instance-1:~# mkdir /root/dir2
root@ganeshahv-instance-1:~# touch /root/dir1/f1
root@ganeshahv-instance-1:~# touch /root/dir1/f1.1
root@ganeshahv-instance-1:~# touch /root/dir2/f2
root@ganeshahv-instance-1:~# touch /root/dir2/f2.1
root@ganeshahv-instance-1:~# ls -l /root/dir2
total 0
-rw-r--r-- 1 root root 0 Jul 30 07:56 f2
-rw-r--r-- 1 root root 0 Jul 30 07:55 f2.1
root@ganeshahv-instance-1:~# mkdir /root/union
root@ganeshahv-instance-1:~# unionfs /root/dir1:/root/dir2/ /root/union/
root@ganeshahv-instance-1:~# ls /root/union/
f1  f1.1  f2  f2.1
```
