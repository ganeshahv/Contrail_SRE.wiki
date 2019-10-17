## Problem
vhost0 interface is not created

## Symptom
agent containers restarting

## Solution
Credits: https://www.thegeekdiary.com/centos-rhel-7-change-default-kernel-boot-with-old-kernel/

> uname -a

> awk -F\' '$1=="menuentry " {print $2}' /etc/grub2.cfg

> grub2-set-default <correct_kernel index number>

> grub2-mkconfig -o /boot/grub2/grub.cfg

> reboot -h now