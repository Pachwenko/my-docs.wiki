Put this in /etc/fstab once you configure the Unraid GUI for the `unraid` Mount Tag.


`unraid        /mnt/unraid            9p         trans=virtio,version=9p2000.L,_netdev,rw 0 0`