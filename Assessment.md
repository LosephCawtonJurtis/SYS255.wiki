SYS-250 Quiz Fuckshit


Notes Alex took from class:	1
Resources:	2
Assessment:	2
Tips:	2
Criteria:	3
How to redo 5 weeks of work:	4
LAB 01	4
LAB 02	5
LAB 03	6
LAB 04	7
Linux File Permissions Assignment	8
Securing SSH Assignment	8
LAB 05	9
Notes Alex took from class:
Order of downloads/ things you can download: firewall (fw; free), cent (dhcp; free), server (ad; trial), client(wks; trial) -- download isos; use in VMware Workstation
Virtual Network Editor
Bridge WAN on net1, bridge LAN on 10.0.5.0 (VM1-VMnet5) 
We need to create a network, so install firewall first
VM1 = fw01
create NIC1 (WAN, DHCP) and NIC2 (LAN, “10.0.0.0/24”)
Change Net Adapter to Bridged [WAN]
Add Network Card > NAT (Custom VMnet5) [LAN]
VM2 = wks01
NIC1 (LAN)
VM3 = ad01
on LAN
VM4 = dhcp01
on LAN
avoid using live snapshots (perhaps take snapshot after shutting down machine in after completing each part)
Have several things to do at a time… time management to work on other things while something is installing or being stupid
I should screenshot all the configs for the ad01 and the ipconfig info for each other machine
Resources:
LAB 01 - Win10 config
LAB 02 - Server 2019, ADDS, DNS
LAB 03 - Linux Config
LAB 04 - DHCP
LAB 05 - ADDS/GP
Assessment:
Configure a firewall
Domain Controller -- configure ADDS
DHCP Server
Join a workstation to the domain and network via DHCP
Tips:
Allow RFC 1918 on OpnSense after configuration
DHCP and ADDS  can be build in parallel
In all cases, the netmask is 255.255.255.0
10.0.5.x/24 nmtui
systemctl restart service
firewall-cmd permanent and reload
vSphere Network Adapters
Close all windows ip configuration windows for changes to take effect
PTR records, refresh the page

Default Passwords for Downloaded things:
CentOS: you configure it
OPNsense/Firewall: root / opnsense
Windows 10: you configure it
Win Server 2016: you configure it
Criteria:

How to redo 5 weeks of work:
AD : install the things
LAB 01
To add the firewall (fw01):
Open Actions > Edit settings > Set the adapters to the correct LAN and WAN
Assign the first network adapter to WAN, second network adapter to LAN-yourname
 The default username and password for opnsense is root/Ch@mpl@1n!19
Reassign Interfaces: 
Select option 1 
Do not configure VLANs now
The WAN interface name should be changed to em0
The LAN interface name should be changed to em1
When prompted for an optional interface, just select <ENTER>
Set Interface IP address
WAN interface
Select 2 to Set interface IP Address
Select 2 again to pick the WAN interface
no DHCP to configure WAN IPv4
Enter an address that is described here (10.0.17.x/24)
set subnet mask to 24
set upstream gateway to 10.0.17.2
use gateway as IPv4 name server
no IPv6 or DHCP of it, bypass IPv6 configuration
no to HTTP for GUI
LAN interface
Select 2 to configure other interface’s IP address
Select 1 to pick LAN interface
not using DHCP
LAN IP address: 10.0.5.2, 24-bit submask
no upstream LAN gateway, no DHCP
bypass IPv6 configuration
do not enable DHCP, do not revert HTTP
Configure Win10 machine
Network Adapter 1 = LAN-yourname
IPv4 Properties:
IP address: 10.0.5.100
Sub: 255.255.255.0
DG: 10.0.5.2
Preferred DNS: 10.0.5.2
rename the hostname to wks01-yourname (may need to restart)

Navigate to fw01's IP LAN IP address through web browser … 10.0.5.2
Use the same password you used when logging into the OpnSense console
The following are screens where you need to change the default.
System Wizard: General Information
Hostname: fw1-yourname
Domain: yourname.local
System Wizard:  Configure WAN Interface
RFC1918 Networks:  Uncheck "Block private networks from entering via WAN"
System Wizard:  Set Root Password
Up to you.  If you set it you need to remember it.
test… you should now be able to ping fw01 to champlain.edu through option 8
test… workstation should also be able to ping to the internet
LAB 02
Server 2019 set Network adapter 1 to be LAN
Skip the product key, windows will continue without it
Create administrator password
Initiate the local server manager, Configure the following:
IP Address 10.0.5.5
Netmask 255.255.255.0
Gateway 10.0.5.2 (fw01 must be running)
DNS 10.0.5.2
If prompted, select yes for the discoverable option
Set time to UTC-5:00 Easter Time
Computer name ad01-yourname
reboot
 Check networking(whoami, ping google)
 In server manager, from the manage menu, select Manage -> add roles and features
 Active Directory Domain Services -> Add Features then select Active Directory Domain Services
Choose restart destination server option, select yes
Promotion
In top right click the flag, click the link that says “promote this server to a domain controller”
This will open a configuration wizard, select add a new forest, name it yourname.local
DNS Error - Don’t give a shit, literally doesn’t matter
After you reboot and log back in you should be domain admin instead of local admin
Adding DNS Records
Open DNS Manager from Server Manager
Expand forward lookup zones
Under ad01-yourname right click and select New Host (A or AAA)
Name: fw01-yourname IPAddress: 10.0.5.2, select Create associated pointer (PTR) Record
Expand Reverse Lookup Zones
Select New Zone…
Network ID : 10.0.5
Create new PTR records for fw01 and ad01 by unchecking, applying, and checking the update PTR record check box in the forward references you previously created for fw01 and ad01
Create Named Users on ad01
Under AD DS select Active Directory Users and Computers from AD01-yourname
Under the “Users” folder add a new User
This user will be “first.lastname-adm” uncheck “this user will have to change password on next login”
Under groups add this previous user to Domain Admins
Add another user
This user will just be “first.lastname”
Preparing wks01 to join yourname.local
Set ws01’s DNS to 10.0.5.5 under the IPv4 properties
Joining wks01 to the domain
Change the hostname to wks01-yourname
When prompted for an admin password use the one you created on ad01
Restart wks01
LAB 03
 In Vsphere environment, configure CentOS/dhcp01 to use LAN-yourname
Default root password for CentOS is root/Ch@mpl@1n!19
Configure the Network
edit interface settings, vim /etc/sysconfig/network-scripts/ifcfg-ens192, note: ifcfg-ens192 might change the specific file name
edit/add the following lines:
BOOTPROTO=none
ONBOOT=yes
IPADDR=10.0.5.3
PREFIX=24
GATEWAY=10.0.5.2
DNS1=10.0.5.5
DOMAIN=yourname.local
restart network: systemctl restart network
Add a user who is member of wheel group
log into root
useradd nameofuser … (yourname)
passwd nameofuser > enter password
usermod -aG wheel nameofuser
test…. should be able to ping google, ad02-yourname, fw02-yourname,
Add an A and PTR record for dhcp01 to DNS config on ad01
In the AD01 machine…
Go to DNS Manager > DNS > ad01-yourname.yourname.local > Forward Lookup Zones > yourname.local > Right-click, New Host (A or AAAA)
add new host dhcp02-yourname, IP address 10.0.5.3, “create associated pointer (PTR) record”
test… ping from wks01 to dhcp02-yourname
test… SSH into yourname@dhcp01-yourname (ssh yourname@dhcp01-yourname)
LAB 04
SSH from ad01 into dhcp01 (ssh yourname@dhcp01-yourname)
Install dhcp
sudo yum install dhcp
Configure dhcp
Enter root (root@dhcp01-yourname): sudo -i
Edit configuration: nano/vim /etc/dhcp/dhcpd.conf
Add the following section to the end of the file:
subnet 10.0.5.0 netmask 255.255.255.0 {
	option routers 10.0.5.2;
	option subnet-mask 255.255.255.0;
	option domain-name “yourname.local”;
	option domain-name-servers 10.0.5.5;
	range 10.0.5.100 10.0.5.150;
}
Start DHCP services from root
systemctl start dhcpd
Enable service to start at boot
systemctl enable dhcpd
Configure firewall to allow incoming DHCP requests
firewall-cmd --list-all
firewall-cmd --add-service=dhcp --permanent
firewall-cmd --reload
firewall-cmd --list-all
Reconfigure networking on WKS01 to use dynamic addressing
Open Ethernet Properties > IPv4 Properties
Check, “Obtain an IP address automatically”
Check, “Obtain DNS server address automatically”
make sure to close all the windows in order for it to apply
Release current DHCP and renew it
ipconfig /release
ipconfig /renew
Linux File Permissions Assignment
Key:
To create user:
useradd username
To add a password:
passwd username
To create group:
groupadd groupname
To put a user in a group:
usermod -aG groupname username
Change folder's owner group
chgrp groupname /filepath
To change permissions:
chmod u+rwx,g+rwx,o-rwx /filepath
u = user, g = group, o = other; (+) adds permissions, (-) removes permissions; filename can be file or directory
chmod 777
u/g/o : 4=read, 2=write, 1=execute
To change owner of a file/directory:
chown username /filepath
What we did in the lab:
create users alice, bob, and charlie
bob should be in marketing and accounting group
alice should be in management and accounting group
charlie should not be in any group
Securing SSH Assignment
How to disable root login of Linux machine:
edit the /etc/ssh/ssdh_config file (vim /etc/ssh/sshd_config)
find "#PermitRootLogin yes" under "#Authentication", change it to "PermitRootLogin no" by removing the comment and changing yes to no
save and exit
start the SSH process by using command: systemctl restart sshd
	LAB 05
OU structure creation
Under Active Directory Users and Computers go to yourname.local, right click, select New -> Organizational Unit
Create one called SYS255
Create a folder under that for “Accounts” “Computers” “Groups”
Under accounts create alice, bob, and charlie
Drag WKS01 from yourname.local\computers to SYS255 OU
Add a global security group called custom-desktop with users alice and bob
Select SYS255 OU and create a new group policy called sys255-desktop the right click and select edit
Add the custom desktop group and  domain computers to the security filter and remove authenticated users
Domain Computers -> Delegation->Advanced(Uncheck Apply Group Policy, Select Deny)
Select edit on the sys255-desktop policy






Cry
Take the 15% hit
Murder Joe eastman and Devin for taking my baby away
cry again
Drop out of Champlain




Connecting Firewall to LAN and WAN in VMware
Right click on firewall in VMware > Settings > Add… > Network Adapter > Finish
Config Network Adapter to be on VMnet8 (or bridged) and Network Adapter 2 to be on VMnet5
Configure the Network adapters of the other VMs to be on VMnet5
Edit > Virtual Network Editor
Setup firewall the same way except in step 5aiv and 5av of Lab01 use the VMnet8 IP instead of 10.0.17.2 and 10.0.17.x
The subnet mask should still be /24
To check VMnet’s IP address in VMware click Edit > Virtual Network Editor…

Configure OPNsense
Increase the ram given to the machine to 1GB as errors will occur with only 256MB with the installation(you haven’t installed it yet, we’ve been running it off of a live image)
Install opnsense. Login with Installer/opnsense instead of root/opnsense if you don’t actually install it and just run it from the live image everytime you reboot all the settings you’ve changed will revert
Select guided install
Next if you haven’t already add a second network adapter
Create a new lan segment in vmware called sys255(or what ever you want) make sure all the machines or on this lan segment instead of anyof the other options except for fw1 which will have one network adapter on your lan segment and one on bridged.

When setting up the interface ip address you will set up the LAN normally as in the lab. When you set up the WAN you will use an ip address on your network(I used 192.168.7.254) as the ipaddress and your computers default gateway(in joyce you’ll use 192.168.7.250 for example) and all the other parts will be the same as in the lab. You’ll then be able to go into wks01 and set up through the gui like in the lab.
For a number of hours I had an issue where the connection would cease after a short period of time I researched it a bit and discovered this as a possible solution “Go to your IPv4 default gateway under System: Gateways: Single and edit it, add e.g. 8.8.8.8 as the monitor IP and uncheck "Disable Gateway Monitoring". Hit "Save" and then on the next page "Apply changes".

That will start the monitoring service. It polls the monitor and will generate events when the Internet is down and automatically restart if it's back up.”
I’m not certain it corrected the issue yet but it seems better also the above text is entered in the gui


Setting up Windows Server 2016
You can do “configure Windows server” by yourself
You can do “date and time settings by yourself”
Company information: 
internal domain name: yourname
server name: ad01-yourname
(full DNS name): yourname.local
