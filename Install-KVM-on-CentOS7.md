https://www.linuxtechi.com/install-kvm-hypervisor-on-centos-7-and-rhel-7/
```
$ sudo yum install qemu-kvm qemu-img virt-manager libvirt libvirt-python libvirt-client virt-install virt-viewer bridge-utils
$ sudo systemctl start libvirtd
$ sudo systemctl enable libvirtd

$ sudo yum install "@X Window System" xorg-x11-xauth xorg-x11-fonts-* xorg-x11-utils

#Launch the virt-manager GUI:
$ virt-manager

```