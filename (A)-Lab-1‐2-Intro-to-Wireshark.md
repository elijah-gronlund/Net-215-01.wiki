This will be my entry for my second lab in my NET-215 class  taking place on 8/28/25

For this lab I am going over a Wireshark capture that has information from browsing history

<img width="574" height="59" alt="{119072B7-EC8D-45A6-A402-BC5F7CA4F061}" src="https://github.com/user-attachments/assets/497f0ea6-7a80-481e-ae85-33c8a41e5acf" />

In this image you can see the source IP (Browser) and it is 145.254.160.237

You can also see the Destination IP (Webserver) which is 65.208.228.223

You can then see the protocol TCP and the length 62

Another handy thing you can see with wire shark is the length of each section (Ethernet2, Internet protocol Version 4, Transmission Control Protocol) 

<img width="1280" height="320" alt="{2C9B01E8-F9CC-42A1-9D72-8398A67C0CAA}" src="https://github.com/user-attachments/assets/b2be281d-6b66-4316-9a2f-eab622bde710" />

In this screen shot you can see all of these. You can also see in the bottom left the byte length of each section 

One thing you can do with wire shark is put on a conversation filter. In doing this it can limit the packets displayed. For this example we put on a TCP filter. 

This can be done by right clicking on a packet going to conversation filter and selecting the desired option

<img width="746" height="708" alt="{2E89A10B-3F06-47E9-9E30-CD49E7E733C5}" src="https://github.com/user-attachments/assets/4f29aed8-2158-4975-8111-69068493faa4" />

In this image you can see an example of this filter being put in place

The next thing to note is how to see the captured files properties, this can show you things like the average captured packets/second, average captured packet size, average bits/second and more. 

<img width="844" height="675" alt="{2495A463-2E8D-49D3-B77E-B809B6CF0FE9}" src="https://github.com/user-attachments/assets/a76884b1-05fa-46a4-a5d0-a6adc5325aa5" />

The statistics tab can also provide much more information by going to protocol hierarchy instead of capture file properties 






