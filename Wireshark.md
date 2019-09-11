[[Home]]

[[Networking]]

[[Networking Tools]]

# Wireshark
XWireshark is a tool that allows you to monitor data flowing through a network and view packets being sent back and fourth. During week 2, as a sublab we used it to monitor primarily [[DNS]] packets and recover data about pings made to various destinations from the network.

Wireshark Tips

![](https://user-images.githubusercontent.com/54682392/64667262-43ee1400-d427-11e9-9a73-6f9cae918344.PNG)

In packets you can select a field and use it to filter the packet results. For example in a [[DNS]] packet you could go into the DNS section and right click on the packets ID and use that as a filter. Then wireshark will only show you packets with that ID which is really useful for narrowing down results if your looking for packets from say, a specific ping.

![](https://user-images.githubusercontent.com/54682392/64667268-48b2c800-d427-11e9-8f37-26c0472babfb.PNG)

You can also edit the columns to make the data presented there more specific to the search you are conducting. This sped up the process of sorting through data by a fair margin.