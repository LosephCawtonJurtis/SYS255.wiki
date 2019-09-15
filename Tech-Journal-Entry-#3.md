[[Home]]

[[Tech Journal]]

# Cent os Linux configuration

The first part of configuring the linux system is configuring the network scripts file located under **/etc/sysconfig/network-scripts**. To do this you will use the change directory command _cd_ to go to the aforementioned directory where you will find the file ifcfg-ens192. You will open this file with your preferred text editor, I used VIM to edit/add the following properties:

|item|value|
|----|-----|
|BOOTPROTO|none|
|ONBOOT| yes|
|IPADDR|10.0.5.3|
|PREFIX|24|
|GATEWAY|10.0.5.2|
|DNS1|10.0.5.5|
|DOMAIN| joseph.local|

I ran into an issue here where I kept changing one item then leaving and having to comeback to add in the other values. it wasn't so much like an error as much as just being forgetful and intimidated by the situation on my part. 

After all of this is completed you will restart your network using the command _systemctl restart network_ finally you set your host name with _hostnamectl set-hostname dhcp01-joseph_


Make section about vim and how much you struggled with it





sudojoseph is the username for the sudo user of cent os