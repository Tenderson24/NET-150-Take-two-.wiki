In this lab we learned how to use OSPF in Packet Tracer.
  
The most important commands were "router ospf 1" "network" "show ip ospf neighbor" "show ip route ospf" and "show ip ospf 1"
  
I faced no difficulties this lab.
  
## Configuring OSPF
  
First in the router you need to enter router config mode using "router ospf 1", which also specifies that you are going to be using OSPF. Next, you use the "network" command again, followed by the IP of the connection you want to make, a subnet of 0.0.0.255, and in this case area 0, since this is a small network. For example:
  
<img width="358" height="23" alt="{AC13A410-4EE5-4DF9-9755-044A038C10D0}" src="https://github.com/user-attachments/assets/78cdb3bb-f5fd-48ff-8695-854ebb877ad0" />
  
Once this was done with each router, you can check the connections by using the command "show ip ospf neighbor" in admin mode.
  
  
In this lab I had to do no troubleshooting.