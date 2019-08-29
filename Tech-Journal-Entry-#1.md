[[Home]]

[[Tech Journal]]

* 8/29/2019 Lab 1 Connecting a VM to the internet through [[Vsphere]] with an [[OPNsense]] firewall

# Description
In this lab we were given access to a number of virtual machines through Vsphere. The two we used were [[fw01]] and [[wks01]]. The task at hand was to connect [[wks01]] to the internet and use [[fw01]] to setup [[wks01]]'s firewall to separate my [[LAN]] from the rest of the class.

## Struggles

There is a diagram that may not be important enough to warrant the fear it evokes in me that displays the network architecture for this week.
![](https://user-images.githubusercontent.com/54682392/63981250-439b6380-ca8c-11e9-9f90-a3a69dd72817.png)

I can see that the middle network is a WAN which I think my LAN is included in and I guess the red circles are the subnets dividing them(based on what was said in class) and while I can surmise generally what it's trying to say, I couldn't explain it to someone else with any sort of confidence if they asked me to.

[[fw01]] seems simple enough. I think that it's just a shell that allows me to configure the [[OPNsense]] firewall but again I'm very uncertain as to what else this has to offer.

I had some general difficulties navigating [[Vsphere]]'s UI but that will become easier with more use I assume.

The interfaces that the LAN and WAN operate on are called em0 and em1 and this may just be a naming convention but I'd like to know more about what is going on here as right now I'm clueless.

### Notes
In power shell neither "man" nor "help" will display the information you're looking for add " \\?" after the command to view it's modifiers.



[[Tech Journal Entry #2]]