# MAC Address Table & ARP Lab

Packet Tracer lab where I pinged between PCs on two switches to watch ARP and see how switches learn MAC addresses. I used simulation mode to follow the traffic, checked the MAC tables with `show mac address-table`, then cleared them.

Main takeaway: the first ARP request is a broadcast that gets flooded everywhere, but once the switches learn the MACs, the reply and the pings go straight to the right port.

**Devices:** SW1, SW2 (2960), PC1–PC4

![Topology](images/topology.png)
