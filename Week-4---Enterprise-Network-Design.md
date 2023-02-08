# Network Design Layers
Network design layers are logical groupings of devices on a network for easier designing and management. From The lowest unit to greatest:

## Edge (Switch)
This includes all the end devices and any networking devices (switches) that they immediately connect to.
### Layer 2 - Switches configured with VLANs

## Distribution Area (Router)
Likely, each switch connects to distributed routers (multilayer switches). These may be grouped based on geographical location, though in some scenarios it might make more sense to group them based on usage.
### Layer 3 - Routing mostly occurs here.
_NOTE:_ Datacenters are their own Distribution Areas.

## Core (Switch)
Core switches connect all the distributed routers and serve as the backbone for the greater, private network. They are typically dumb, but fast.
### Layer 2 - Only needs to move packets to the DAs

## Border (Router)
Border routers connect the core switch(es) to an ISP to access the internet.
### Layer 3 - Routing to the internet