# TCP IP guide 

***

- TCP is a layer 4 protocol and it must provide the following

> - guarantee prompt and reliable communication 
> - data be delivered in exactly the same order that was sent 
> - no loss or duplication 

<img width="579" height="283" alt="{B2858B10-B3A0-4993-9D8A-87D1A28E8626}" src="https://github.com/user-attachments/assets/25c19455-bf2e-4a2e-ba69-c0e2417609a2" />

- Uses Ip to carry messages, IP treats each TCP message as data to be transferred 

***

TCP provides 

> - Connection orientation 
> - * An application must first request a connection to a destination 
> - Point to point communication 
> - * Each TCP connection has exactly two endpoints
> - Complete reliability 
> - * TCP guarantees that the data sent across a connection will be delivered completely and in order 
> - Full duplex communication
> - * Allows data to flow in either direction at the same time 

***

### Understanding the TCP Header 

- Source and destination Port 
> - 16 Bit numbers (0-65,535)
> - Source port helps identify "Application" sending the packet 
> - Destination Port helps identify "Application" to receive packet

<img width="340" height="181" alt="{4BDF1B31-C876-411D-A2DA-790022CEFCB2}" src="https://github.com/user-attachments/assets/1307e8ce-963c-48d9-9f83-f2f487bc09c4" />

- Sequence and Acknowledgement
> - 32 bit numbers to keep track of communication 
> - Sequence tracking what is being sent in the direction 
> - Acknowledgement is tracking what has been received in that direction  

***

### TCP Flags 

- Found in the TCP Header 
- 1 indicates that a flag is set 
- 0 means that it is not set 
> - URG bit 106 
> - ACK 107
> - PSH 108
> - RST 109
> - SYN 110 
> - FIN 111

<img width="331" height="178" alt="{4D7559CC-EFB7-431D-8122-719CF09CE989}" src="https://github.com/user-attachments/assets/5dba9f4d-1f42-4649-bdea-7512f1535c11" />

***

### TCP Features 

- This has many different features the few most important ones area as follows
> - Connection-Oriented: Establishing connections with the 3-way handshake and session teardown
> - Sequencing: Keeping track of data order in both directions of the TCP communication 
> - Reliability Acknowledging: the receipt of packets- so that missing ones are detected and re-sent

***

### Three way handshake 

- During a 3 way handshake each side sends a control message that specifies an initial buffer size(for flow control) and a sequence number
- TCP's 3 way handshake ensures that the connection will not close until both side ends have agreed 

***

### Three way handshake SYN 

- The first packet in the handshake is a synchronization segment  SYN
- The Second packet in the handshake is a SYN/ACK 
> - The ACK flag acknowledges the session start from the client to server 
> - It then send its own SYN to start the session from the server to client 
- The third packet in
 