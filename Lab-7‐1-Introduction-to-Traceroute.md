1. 
Source Ip: 192.168.1.83
Destination Ip: 132.198.255.246
TTL: 1
2.
Source Ip: 10.0.2.2
Destination Ip: 192168.1.83

3.
I got 3 TTL packets

4.
I'm only going to include the ttls I haven't mentioned
I Had 11 successful TTLs exceeded  
5.
The Ip address of the successful reply's 132.198.255.246 with 252 ttl packets 
6.
<img width="1274" height="1030" alt="{71A187F7-B2A4-42E1-A214-03A20F45B7D3}" src="https://github.com/user-attachments/assets/4ea0b022-b6c3-4ec3-9aa1-4a30fb8968b0" />


7. The way trace route found a path with in the TTLs (Time To Live) and was jumping through 4 different Hops to get a successful ping on 132.198.255.246. and we basically used different routers and a limited number of them to take the shortest route to the ping request and reply.  