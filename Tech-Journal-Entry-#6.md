# Tech journal pieces for those labs that do not have one yet

## Add FS01 as a DHCP server
First in Active directory add the DHCP role to FS01 through roles and features and complete the setup process
Next go into FS01 and enter the following commands

`netsh dhcp add server <server name> <ip address> sd`

`netsh dhcp server 10.0.5.8`

to begin configuring scopes enter
`netsh dhcp server add scope NETADDR SUBNETMASK <scope name>`

`netsh dhcp server scope 10.0.5.0 add iprange 10.0.5.100 10.0.5.150`

To add the default gate way enter

`netsh dhcp server 10.0.5.8 scope 10.0.5.0 set optionvalue 003 IPADDRESS 10.0.5.2`

Te add the DNS enter

`netsh dhcp server 10.0.5.8 scope 10.0.5.0 set optionvalue 006 IPADDRESS 10.0.5.6`

finally to active the DHCP server enter

`netsh dhcp server 10.0.5.8 scope 10.0.5.0 set state 1`

Then on work station release and renew to make sure everything works


