# Network Zoning, Segmentation, and Isolation for Security
### Reasons to Segment a Network
* Security - Least Privilege
* Easier Administration/Organization
* Reduce Traffic and Size of Broadcast Domains
* Conserve Public IP Addresses via NAT
## Firewall Types and Usages
### Layer 3
Controls access via IP addresses
### Layer 4
Controls access via IP/Port pairings
### Layer 7
Full packet inspection, allowing for filtering based on data (i.e. URIs in web traffic)
## Zoning
Places systems with similar security requirements in subnets protected by firewalls. Security requirements can include:
* Services they run
* Who accesses them
* Who maintains them
* Operational criticality
* Data stored/processed
* Regulatory requirements
  * PCIDSS - Any device processing/storing credit cards need to be isolated
    * Create a Separate PCI Zone

The goals of network zoning include:
* Placing data centers behind firewall hardware
* Simplifying rules as much as possible
  * Service-based
  * Administrative access
  * User access
* Quicker troubleshooting/IR
* OTHERS (REVISIT)

### REVISIT - INCLUDE CONTEXT/VLAN TABLE

Cisco routers have Standard and Extended ACLs:
* Standard - Only filters based on layer 3 
  * REVISIT - CODE
  * 
* Extended - Can also filter based on layer 4 information
  * REVISIT - CODE
  * Create ACL
    ```
    deny tcp host x.x.x.x host x.x.x.x eq 80
    deny tcp x.x.x.x 0.0.0.255 
    permit any
    ```

ACLs cannot be reordered, must be deleted and recreated

REVISIT - Pay attention to INs/OUTs