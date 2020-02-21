64GB Memory Example.

* /boot - 1G , ext4 : if using bootloader, it recommend not using lvm
* /swap - 32G, swap : if memory is over 8G, set half size to swap. if using hibernation mode, set x1.5 of memory.
* /root - 50G, ext4(lvm) : Reommend using LVM ex) /dev/mapper/vg_test-vg_root/
* /var - 50G, ext4(lvm) : if using WAS or DB as many IO, separate /var partition. Ex) /dev/mapper/vg_test-vg_var
* /data - left, ext4
