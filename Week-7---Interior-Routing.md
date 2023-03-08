## Routing
* Builds Maps
* Gives Directions
## Forwarding

Path information is stored within the Routing Information Base (RIB). Is built by network admins.
* BGP4 Routing Table
* OSPF Link State Database
* Connected Routes - Directly connected networks
* Static Routes - Manually defined networks reachable via an interface*

*Does not scale well

Interfaces where packets are sent out are stored in the Forwarding Information Base (FIB). Typically handled in hardware and do not need configuration.

## Routing Protocols
### IGP - Interior Gateway Protocol - Routers inside an organizations network
Used to convey routing information within an organization
* OSPF - Most common IGP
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