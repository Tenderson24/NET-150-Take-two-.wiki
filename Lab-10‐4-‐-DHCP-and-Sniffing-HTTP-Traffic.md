In this lab we set up DHCP in Packet Tracer, and then let packets run through Sniffers.
  
The commands we used were "ip dhcp excluded-address" to exclude IP addresses, or a range of addresses, "default-router" to assign our gateway, and "show ip dhcp pool" to see if we successfully set up our DHCP.
  
I faced no trouble this lab.
  
To configure a DHCP pool, you go into the routers CLI and use the "ip dhcp excluded-address" followed by the range of IP addresses you want to exclude, because you want them to bypass the checks. Once you have set up the ranges, you can use "show ip dhcp pool" to check in a table. Then you go to the connected devices and go into the IP configuration app on the desktop, and switch from "static" to "dhcp" where it will then automatically connect and set up a connection to the router.
  
To set up a pair of sniffers you connect them to a switch and a router with copper straight through, and then to each other with copper cross over. You can then filter what kind of packets you want to see the same way you would in simulation mode.
  
A reason why companies would want sniffers is because it automatically comes packets that go in and out of devices, and tells you who they are going to and from. If a filter is set up, you can mark specific kinds of packets as they come and go without someone having to sit there and do it themselves.
  
Another reason is that they can be used to see where packets go wrong, so they can be also caught automatically without having someone have to just sit there.