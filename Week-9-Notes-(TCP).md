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
- The third packet in the handshake is the acknowledgment ACK 
> - this is from the client to the server that the server to client session is set up 

<img width="586" height="261" alt="{114022F6-91E2-4D4C-9B30-5E8A96892888}" src="https://github.com/user-attachments/assets/e69577c1-234b-4303-abf7-d10dc9f02f80" />

<img width="470" height="281" alt="{701F9434-B48B-4F7B-8D48-A77DC0E5CF38}" src="https://github.com/user-attachments/assets/b3fa874d-70b4-4d54-8ac3-b8a27205065b" />

***

### Connection Termination 

- An open connection is a security risk if it does not terminate 
- a FIN flag is used to close a connection, a FIN and ACK are sent in both directions to guarantee that all data has arrived before termination

***

### TCP sequence numbers 

- TCP requires each end to generate a 32 bit sequence number that becomes the initial sequence in that direction. 
- The reason Random SEQ #'s is for security to prevent people from guessing the key

- SYN and initial sequence # Client to server 

<img width="790" height="334" alt="{A2B5541D-D5DE-4D4D-AA59-A0BC6EE37562}" src="https://github.com/user-attachments/assets/4af51b88-b6d9-44b4-a042-6850c9c7cb46" />

- SYN/ACK and sequence # server to client 

<img width="858" height="341" alt="{12C782F5-DF15-4498-9BE6-F818A41911ED}" src="https://github.com/user-attachments/assets/cd33fed8-0536-40ce-aaa0-7d787ebd0485" />

***

### TCP SEQ Numbers 

- SEQ and ACK Example 

<img width="780" height="400" alt="{75F77F3B-625E-478B-887A-6C246FFCEC55}" src="https://github.com/user-attachments/assets/91751d82-2f75-4807-b8cb-f25549196f2d" />

- A random sequence number is selected, for each direction of the communication
- The number will then increase from the starting number by the # total of bytes in the session so far This allows the packet to be placed in order 

<img width="271" height="158" alt="{5FE98264-CCF5-4BEC-A995-567E0653F683}" src="https://github.com/user-attachments/assets/a363f6e4-f705-47f0-ae1c-9fc6fa9536ce" />


***

### Acknowledgment numbers 

- Acknowledgement # indicate what has been received so far (the initial sequence plus all the bytes)
- Acknowledgment don't have to be sent for every packet received. 

<img width="803" height="199" alt="{4D86D6B3-BF65-4F75-9A05-0B9FAD5EFC69}" src="https://github.com/user-attachments/assets/ca3e5dbc-fe95-40d4-925e-adb75f5228d9" />

***

- SEQ and ACK can also indicate dropped or missing packets, if a system doesn't receive a proper ACK it can re send 

***
### TCP features 

- Connection orientation, applications request a connection to a destination 
- Point to Point communication 
> - Every TCP connection has exactly 2 endpoints 
- Data sent across TCP will be delivered completely and in order
- full duplex communication allows data to flow in either direction at the same time
-

