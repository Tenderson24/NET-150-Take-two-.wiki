In this lab we learned how to ARP and filter for ARPs in Wireshark.
  
A very helpful command was "sudo ip -s -s neigh flush all" as it allowed the ARPs to show up in Wireshark. "ping" was also used again.
  
I faced no issues this lab besides the command "arp -d" not working, which is why the sudo one had to be used.
  
Dumping the ARP means that the system will have to send out new ARP requests to the surrounded PCs, allowing us to see these new requests in Wireshark.