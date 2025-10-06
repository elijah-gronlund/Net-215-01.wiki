## Notes for the lecture in class reviewing week 2 materials 

- Data link can handle 1500 byte packets 
- Headers are there to provide just enough information for each layer to do there jobs (not that much) 

*** 

Browser will have data put into it, then the App section of TCP will chunk out this data and pass it down to the next layer (TCP/UDP) after that its passed down to IP, IP then does the framing using the Data link layer of the OSI model then it will be able to go to any physical layer/ application 

***

OSI model was made so that different equipment and physical hardware could communicate with each other and work together 
It is what an ideal network should look like (hence why it is called a reference model) 
- switches layer 2
- routers layer 3
- firewall layer 4 
- a layer 3 switch means it can do some jobs of a router but not all 

***

When information is put in a browser it is encapsulated in an application packets once it is it will be sent down to tcp where it becomes a TCP packets by being given a header and a small trailer,

> - (app(packet)) -> (TCP(app(packet))) -> (IP(TCP(app(packet))))

As data goes down the stack information is added, as you go up the stack information is stripped

***

no check sum wrong checksum bye bye packet, it is lost/chucked
communication can only happen with layers next to each other, you cannot skip layers and talk to a layer 2 above/below

There is only really OCI model and TCP model 
- downside of these models is that information gets bigger. However if we didn't have it information would be even bigger and much more complex. 

### Transportation layer and Data link layer are the layers responsible for error checking data,
- data link just chucks data if it is incorrect
- but transportation will check what is incorrect with data and make a request to fix it usually for a request for missing data.


*** 

another benefit of layered model is that you can swap out any part of the model with a different one of the same kind and the other sections of the model will remain unaffected 

ICP data checksum almost always passes because it passed checksum at data link layer, looking for missing data
Every layer can only give 1 header, except for IPv6 which is always the same length (40 bytes) but it sometimes will point to another header 

