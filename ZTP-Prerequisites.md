Before ZTP ensure there are no conf files and sh files inside the dnsmasq docker

> [root@contrail-controller2 dnsmasq]# cd /etc/dnsmasq

> [root@contrail-controller2 dnsmasq]# ls
> base.conf  <<<< Only this file should be present

> [root@contrail-controller2 /]# cd /etc/tftp/
<<<< No files should be present

Note: The controller should have a IP in the ZTP Management network and the Gateway should point to it. 