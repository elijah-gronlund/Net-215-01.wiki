# Intro 

In this lab I am going to be analyzing packets on Wireshark in order to better understand the role that MAC addresses play. As well as pinging a neighbor to see if there PC allows pings, if not we need to understand why. 

*** 

## Pining the default gateway 

1. I first used the command ipconfig /all to find out my default gateway 
2. I proceeded to start a capture on Wireshark on my Ethernet and then I pinged the default gateways IP address that I was given from ipconfig
3. Then analyzed the the request packet for its Source and Destination MAC addresses 
4. Then analyzed the the response packet for its Source and Destination MAC addresses

***

## Ping outside LAN IP addresses

1. I reopened Wireshark and start a new capture on Ethernet 
2. Open CMD and ping the Ip address 34.174.229.22
3. After this ping stop the Wireshark capture and inspect the packet
4. Then analyze the request and response packet. 

***

5. After this I was instructed to Ping my neighbors IP address 
6. I opened a Wireshark capture and ran it on the Ethernet
7. I then proceeded to Ping my neighbors IP address 
8. Then analyze any packets that I received from it 

*** 

## Review the packet headers and relate to the OSI reference model

***

1. In the bottom left of the Wireshark capture it shows information about the packet 
    * Frame n: This provides general info on the packet
    * Ethernet: This contains the decode of the bits in the Ethernet Header (Layer 2)
    * Internet Protocol Version 4: Contains the decode of the IP v4 Header (Layer 3)
    * Internet Control Message Protocol: Contains the decode of the ICMP Header 
2. When identifying the field in Ethernet header that can indicate the next layers Header look at the Type 

<img width="206" height="113" alt="{C21D32CD-640A-49F9-BE33-634AB2E7B67F}" src="https://github.com/user-attachments/assets/9d8f7e9a-7c3d-4a7c-b75d-a0242c906d8a" />

3. When identifying the field in the IPv4 header that indicates the next layers header type look at the Protocol 

<img width="423" height="227" alt="{94473CD8-FE11-4A88-8773-7D85C3AC7ADD}" src="https://github.com/user-attachments/assets/ce2f5ca3-5060-4881-96ce-ded5c870a727" />

4. The first 6 bytes of a packet are the destination MAC address 

