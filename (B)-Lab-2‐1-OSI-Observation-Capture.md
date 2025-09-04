# Intro 

In this lab I am going to be analyzing packets on Wireshark in order to better understand the role that MAC addresses play. As well as pinging a neighbor to see if there PC allows pings, if not we need to understand why. 

*** 

## Observe a simple capture - pining the default gateway 

- I first used the command ipconfig /all to find out my default gateway 
- I proceeded to start a capture on Wireshark on my Ethernet and then I pinged the default gateways IP address that I was given from ipconfig
- Then analyzed the the request packet for its Source and Destination MAC addresses 
- Then analyzed the the response packet for its Source and Destination MAC addresses
