# Which network mode in VirtualBox can be used to emulate unplugging the Ethernet cable from the network?
Not attached network mode.
# Which network mode would be best if you wanted to run a server on a VM that could be fully accessible from your physical local area network?
Bridge Adapter (layer 2 is bridged)
# What are the three options of promiscuous mode and what does each do?
* Deny: Ignores all network traffic on the virtual network that is not destined for the virtual network. 
* Allow VMs: Receives and processes all network traffic on the virtual network, regardless of the destination MAC address.
* Allow all: Includes not only the VM's on the same host but also allows the network interface to process and capture all network traffic on the physical network to which the host machine is connected. 
# What is Port Forwarding?
To redirect network traffic from one IP address and port combination to another. Allow external access to internal resources.
# Connection topology:
* Ring connection- devices connected via ethernet in a circular ring-like circle.
* Bus connection- All devices are connected to one cable and data received by one device is received by all others on that network
* Mesh connection- Every device in the network is interconnected with every other device. 
* Hybrid connection- Combination of different network topologies within a single network infrastructure. 
* Wireless connection- Communication link between devices without the need for physical cables. 
# Wireless topology:
* Infrastructure-All devices communicate through an access point. The most common wireless communication mode
* Ad hoc networking-No Pre-existing network. Devices communicate amongst themselves. 
* Mesh-Ad hoc devices work together to form a mesh cloud. Self form and self heal. 
# Citation:
* https://www.professormesser.com/network-plus/n10-008/n10-008-video/network-switching-overview-n10-008/
* https://www.professormesser.com/network-plus/n10-008/n10-008-video/n10-008-dynamic-routing/
* https://www.professormesser.com/network-plus/n10-008/n10-008-video/routing-technologies-n10-008/
* https://www.professormesser.com/network-plus/n10-008/n10-008-video/network-topologies-5/
* https://www.nakivo.com/blog/virtualbox-network-setting-guide/