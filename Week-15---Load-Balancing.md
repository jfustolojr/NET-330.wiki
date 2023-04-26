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

Layer 7 SLB performs Full-Packet inspection. This can be useful in any number of situations:
  * Decisions based on URL
  * Decisions based on packet headers
  * Decisions based on content types 

Layer 7 services are commonly all tied together. One device may act as a firewall, intrusion detection/prevention device, and load-balancer.

SLB also offers health checks to ensure server/service availability. This can take a variety of forms, from pings, to UDP/TCP connections, to service-specific requests.

### SLB and TLS/SSL
Many load balancers offer SSL/TLS "offload." The Load Balancer handles cryptographic functions and then communicates to backend servers without encryption. Why?
* TLS/SSL can be processor intensive
* Allows servers to focus on primary service
* Backend servers can remain in a segmented network where traffic will not be observed, while LB remains in DMZ
* Certificate management only needs to be configured for the LB
* Encryption is dropped at LB, which also acts as Layer 7 full packet inspector, so malicious web activity can still be monitored.

Uses ASIX chipsets to manage.