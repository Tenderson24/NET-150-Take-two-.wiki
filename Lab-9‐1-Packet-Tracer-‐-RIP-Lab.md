In this lab we learned how to use the RIP protocol in Packet Tracer.
  
We used the "router rip" command which would get our routers in the correct mode, "version 2" which made sure we were using RIP version 2 as opposed to RIP version 1, and "network" followed by the IPs of the ports or networks we wanted the router to be aware of for our pinging purposes.
  
I had no trouble with any part of this lab.
  
To configure RIPv2 first you have to get the router in the config mode, then like I said above you use "router rip", then specify that you want to use version 2, then "network". For example, 
  
<img width="195" height="21" alt="{D7A553C6-14A1-4BD4-91AF-565B3764D7DE}" src="https://github.com/user-attachments/assets/218d1a05-791e-4d0e-86e9-082283b412df" />
  
Then if you go into simulation mode and you filter for the RIPv2 packets, you can view what's being sent between the routers, and various information on a table.
  
<img width="562" height="355" alt="{D4B29206-717E-4D92-B471-4A1DAA1CB923}" src="https://github.com/user-attachments/assets/103f4fea-6c7f-4f34-925f-a6c4329eaa7f" />
  
