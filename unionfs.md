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