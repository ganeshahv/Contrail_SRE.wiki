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