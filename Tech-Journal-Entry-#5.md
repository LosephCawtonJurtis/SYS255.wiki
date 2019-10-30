# Notes for joining a linux system to an ADDS 

* Be certain that time is consistent across machines
* To prompt the machine for the process enter `sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd`

* To join the machine to the domain enter `realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local`

* To check the connection enter `realm list`

Having Linux be part of ADDS allows us to simplify credential management as we no longer have to have separate stores of account information for different systems

I don't have much else to write here as everything worked correctly the first time through.

# Notes for installing Apache

to install httpd enter `sudo yum install httpd`

after this, to correct firewall permissions enter `firewall-cmd --add-service=http/https`(enter this entire command once for each http and https)` --permanent`

next  enter `firewall-cmd --reload`

you can now check and make sure the setup went correctly by entering `firewall-cmd --list-all` and you should now see http and https in services

finally enter `systemctl restart network`

The firewall should now be setup. The only issue I had with this was that I wasn't sure about the commands relating to the firewall so I had to go back and check lab 4