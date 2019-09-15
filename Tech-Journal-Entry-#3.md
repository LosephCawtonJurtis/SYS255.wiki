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

the next step involves creating a privileged user by using _adduser username_ followed by _passwd username_. After setting the password you'll use _usermod_ to add the user to the _wheel_ group looking like this _usermod -aG wheel username_. In CentOS members of wheel automatically have sudo privileges. The user name I chose was sudojoseph

The final step is to SSH into the linux system from AD01. To do this you write _ssh sudojoseph@dhcp01-joseph_ this is the user at the host computer you want to remote as. From here you can now access the shell as you would from that computer.

One final struggle that I have yet to mention took place earlier in the assignment when editing the ifcfg-ens192 file. The text editor I used was VIM. I chose this because I was at the cyber security night where they showed it to us and made it sound great. I want to learn how to use it but for now holy hell was this a struggle. I had no clue how to interact with the editor and it definitely exaggerated all the issues I ran into with this step.


sudojoseph is the username for the sudo user of cent os