## DORA
### Discover
A packet is sent to the broadcast address ```255.255.255.255``` to find the DHCP server. The packet includes the source MAC address, has the destination port of 67 and will listen for responses on port 68.
### Offer
The DHCP server receives the packet as it knows how to handle it. It sets the destination IP address as the "offer" or the IP address that will be assigned to the client. This packet will also include the DHCP options such as the netmask, default gateway, and DNS server. The client is the only one that will receive the packet because the destination MAC address is set to its MAC.
### Request
The client will send a response back to the DHCP server using its new IP address to tell the server that it has accepted the offer. This way, the server will mark the offered IP address as reserved (until the lease ends). If two or more DHCP servers are being used on a network, this will tell them which IP/server was used in the transaction so two different IP addresses will not be reserved. This also inhibits some network attacks such as DHCP/DNS spoofing and DHCP Starvation*

*DHCP Starvation occurs when an attacker creates a script to spoof MAC addresses and request all the available IP addresses that a DHCP server can lease.
### Acknowledge
The DHCP server finally sends an acknowledge packet to confirm the transaction and tell the client that it can begin to communicate on the network using the offered IP address.

## Renewal 
### Lease Time
Meet the demands of the network.

* If there is a dynamic environment, with multiple people coming and going, the time should be shorter to save on IP scheme space.
  * Captive portals (such as signing in to wifi at a hotel) could have lease times as short as a minute.
* If the environment is relatively stable, longer lease times should be used to reduce network traffic.

### Renewal
A renewal request is sent from an existing client when the lease time ends. It attempts to request the same IP address and does not need to follow the full DORA process.

***

### Discover requests are broadcast requests, so if there is no DHCP on the local network and the packet reaches a layer 3 device (router), the packet will be dropped and the client will not receive an IP. How can this be prevented if there is a DHCP on another local network?

## DHCP Relay
Also known as DHCP Helper/DHCP Forwarder/DHCP Listener

DHCP Relay tells the router to forward DHCP requests to the IP address of the DHCP server on another network. The router will change the destination IP address to the DHCP server and add the IP address of the interface that heard the request. The DHCP server uses this source IP address to determine which pool to assign an IP address.
### Layer 2 Changes
The source MAC address changes to match the outgoing interface of the router so the DHCP server knows where to send the offer packet. The router keeps an ARP table and knows which client made the request so it will receive the offer packet successfully. Then, communication can occur through routing like normal.

## Packet Tracer
The following scenario outlines a DHCP lab using VLANs built in previous labs. This section describes the DHCP creation process.

### DHCP Initial Config
To create a DHCP server, drag a new simple server to the scenario, name it, give it an IP address, and create/connect it to the default VLAN 1 (this will be our MGMT VLAN). See [Week 2](https://github.com/jfustolojr/NET-330/wiki/Week-2) for a reminder on creating VLANs and setting them to an interface.

In the server, under the "Services" tab, create new IP pools based on each VLANs requirements. Also, change the last octet of the default "Server Pool" to 100 (for the MGMT network). We do this because it is the default pool and cannot be removed. We do, however, have to change it from the default IP scheme, otherwise clients will receive incorrect addresses. Once complete, a workstation connected directly to the switch should be able to request an IP address. The below image shows the full schemes I created. 

![image](https://user-images.githubusercontent.com/59927884/216134919-3b824638-dcc5-421e-a62d-a4f5a2b9ef92.png)

### DHCP Relay
DHCP Relay, in Packet Tracer, is called DHCP Helper. We will configure this for each VLAN. On the layer 3 device, enter the VLAN interface (i.e. ```interface vlan 100```) and enable DHCP Helper with:
```
Switch(config-if)# ip helper-address <DHCP_IP>
```
