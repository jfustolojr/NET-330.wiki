# Load Balancing
### Load Balancing Topics
Distribution of workload across multiple computing resources.
## Why Load Balance?
Load balancing can help with:
* Resource management
* Efficiency
* Redundancy/Availability
* Elasticity (scalability)
* Security
  * Resource isolation
  * Zoning
## Network vs. Server Load Balancing
* Network Load-Balancing
  * Occurs most often at the border of the network
  * Balance traffic across network links
  * Provides redundancy
  * Handled with routing and other protocols
* Server/Service Load Balancing (SLB)
  * Provides a single service using multiple servers on the backend
  * Highly customizable and widely used
  * Used for all the popular reasons listed in the **_"Why Load Balance?"_** section

Layer 3 SLB operates using IP addresses. Commonly, multiple IP addresses are given to a single domain name entry within the DNS server to provide load-balanced support to the service provided by each server.
* Called "DNS RoundRobin"

Layer 4 SLB operates using TCP/UDP ports and usually uses dedicated load-balancer system(s). These systems have virtual IPs and ports that a client can use to access the service. The load-balancer then handles which server receives the client data. This models a "frontend" "backend" topology.