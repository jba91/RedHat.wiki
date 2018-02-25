* http://www.tuxfixer.com/install-and-configure-kvm-qemu-on-centos-7-rhel-7-bridge-vhost-network-interface/
* https://www.linuxtechi.com/install-kvm-hypervisor-on-centos-7-and-rhel-7/

* https://www.linux.com/learn/intro-to-linux/2017/5/creating-virtual-machines-kvm-part-1
* https://www.linux.com/learn/intro-to-linux/2017/5/creating-virtual-machines-kvm-part-2-networking
* https://unix.stackexchange.com/questions/245628/configure-public-ip-addresses-in-kvm-vms

```
### disable this ratshit
$ sudo systemctl stop NetworkManager
$ sudo systemctl disable NetworkManager

$ sudo yum install qemu-kvm qemu-img virt-manager libvirt libvirt-python libvirt-client virt-install virt-viewer bridge-utils
$ sudo systemctl start libvirtd
$ sudo systemctl enable libvirtd

$ sudo yum install "@X Window System" xorg-x11-xauth xorg-x11-fonts-* xorg-x11-utils

$ sudo virsh --connect qemu:///system list
 Id    Name                           State
----------------------------------------------------

### Launch the virt-manager GUI:
$ virt-manager

### Configure the bridge interface
$ cd /etc/sysconfig/network-scripts/
$ sudo cp ifcfg-eno1 ifcfg-br0
$ 
```

Allow permission to KVM group
Add your user to the KVM group in /dev/kvm
