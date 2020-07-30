1]. Install 

`root@ubuntu:~# apt install -y cgroup-tools`

2]. cgroups are listed under `/sys/fs/cgroup/`

3]. Processes can be frozen or thawed by setting the freezer.state under `/sys/fs/cgroup/freezer/` accordingly.

```
root@ubuntu:/sys/fs/cgroup/freezer/mycgroup# echo FROZEN > freezer.state 
root@ubuntu:/sys/fs/cgroup/freezer/mycgroup# cat freezer.state
FROZEN
```
