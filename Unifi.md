After installing KVM,
Created a Ubuntu Server VM 

https://websiteforstudents.com/configuring-static-ips-ubuntu-17-10-servers/
For Ubuntu Version 17, instead of going to /etc/network/interfaces to configure the ip address you go to /etc/netplan/ and edit the .yaml file.


Note in /home/user/.ssh/knownhosts - you may have a VM that used the same exact ip addr. Just go to the line where it is placed and you can ssh into the new VM.

Install Openssh-server

[Install Unifi](https://help.ubnt.com/hc/en-us/articles/220066768-UniFi-How-to-Install-Update-via-APT-on-Debian-or-Ubuntu) 
_Refer to link and follow the instructions_

sudo apt-get install unifi
Check that unifi is active 

Go to https://ipaddressofhost:8080 or :8443 which redirected me to the unifi.

Choose the device you want to configure
set admin, admin email and password.





