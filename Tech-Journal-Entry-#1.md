[[Home]]

[[Tech Journal]]

* 8/29/2019 Lab 1 Connecting a VM to the internet through [[Vsphere]] with an [[OPNsense]] firewall

# Description
In this lab we were given access to a number of virtual machines through Vsphere. The two we used were [[fw01]] and [[wks01]]. The task at hand was to connect [[wks01]] to the internet and use [[fw01]] to setup [[wks01]]'s firewall to separate my [[LAN]] from the rest of the class.

## Struggles

1) There is a diagram that may not be important enough to warrant the fear it evokes in me that displays the network architecture for this week.
![](https://user-images.githubusercontent.com/54682392/63981250-439b6380-ca8c-11e9-9f90-a3a69dd72817.png)

I can see that the middle network is a WAN which I think my LAN is included in and I guess the red circles are the subnets dividing them(based on what was said in class) and while I can surmise generally what it's trying to say, I couldn't explain it to someone else with any sort of confidence if they asked me to.

2) [[fw01]] seems simple enough. I think that it's just a shell that allows me to configure the [[OPNsense]] firewall but again I'm very uncertain as to what else this has to offer.

3) I had some general difficulties navigating [[Vsphere]]'s UI but that will become easier with more use I assume.

4) The interfaces that the LAN and WAN operate on are called em0 and em1 and this may just be a naming convention but I'd like to know more about what is going on here as right now I'm clueless.

5) Midway through the assignment we define the IPv4 properties of [[wks01]] and the subnet mask, default gateway, and DNS server all have the same information across the class. However the preferred IP address also uses 10.0.5.100 for everyone, this confuses me because shouldn't this cause errors? My specific IP address ended in 143 and this seems like the place where I would input that but I didn't(nor did the two others sitting next to me so I don't believe it was just a lucky error on my end) and I can't even remember where I did.
![](https://user-images.githubusercontent.com/54682392/63981990-3469e500-ca8f-11e9-8cab-4cf8e163f5bd.png)

### Notes
In power shell neither "man" nor "help" will display the information you're looking for add " \\?" after the command to view it's modifiers.



[[Tech Journal Entry #2]]