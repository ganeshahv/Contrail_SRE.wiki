## Problem
vhost0 interface is not created

## Symptom
agent containers restarting

## Solution1
Credits: https://www.thegeekdiary.com/centos-rhel-7-change-default-kernel-boot-with-old-kernel/

> uname -a

> awk -F\' '$1=="menuentry " {print $2}' /etc/grub2.cfg

> grub2-set-default <correct_kernel index number>

> grub2-mkconfig -o /boot/grub2/grub.cfg

> reboot -h now

## Solution2(upgrade the kernel and bring up the agent docker afresh)

> yum upgrade kernel

> init 6

> docker stop vrouter_vrouter-agent_1

> docker rm vrouter_vrouter-agent_1
 
> cd /etc/contrail/vrouter/

> docker-compose up -d

> ifconfig

> contrail-status