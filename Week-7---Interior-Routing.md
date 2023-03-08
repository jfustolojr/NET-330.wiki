## Routing
* Builds Maps
* Gives Directions
## Forwarding

Path information is stored within the Routing Information Base (RIB). Is built by network admins.
* BGP4 Routing Table
* OSPF Link State Database
* Connected Routes - Directly connected networks
* Static Routes - Manually defined networks reachable via an interface*
  * Does not scale well

Interfaces where packets are sent out are stored in the Forwarding Information Base (FIB). Typically handled in hardware and do not need configuration.

## Routing Protocols
### IGP - Interior Gateway Protocol - Routers inside an organizations network
Used to convey routing information within an organization
* RIP
  * Distance Vector
  * On larger areas or regularly changing environment, could lead to high latency or lost traffic, respectively.
  * Constant broadcasts containing connected networks
  * Does not consider important information such as bandwidth of connection or reliability of the connection
* OSPF - Most common IGP
  * Link State
  * Similar to RIP, but only sends updates when changes occur and a much smaller heartbeat packet to let connected devices know that it is still connected.
  * Stores a metric value, including other information the router has available (bandwidth, manual metrics, reliability)
    * Makes decisions based on metrics, rather than strictly hop counts
  * Does not use TCP/UDP. It uses it's own protocol, 89.
* ISIS - Cisco Proprietary

Expectations:
* Automatic Neighbor Discovery
* General Trust
### EGP - Exterior Gateway Protocol - Routers outside an organizations network
Used to convey routing information between organizations, but is de-coupled from the IGP.
* BGP - Only real EGP used. Used entirely on the internet.

Expectations:
* Manual Neighbor Discovery
* Limited Trust

## Configuring OSPF
1. Create an OSPF Instance: The process ID specific to the router
```
#(config) router ospf <instance_number> (usually just 1)
```
2. Add all of the directly connected networks on the router
```
#(config-router) network <network_ip> <wildcard_subnet> area <area_number>
```
Don't confuse Instance and Area.
* Instance - A router can have multiple OSPF instances running. For example, a router connecting two different organizations, both using OSPF
* Area - All routers sharing their databases must have the same area number.