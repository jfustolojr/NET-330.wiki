# IPSEC
Operates at Layer 3. Commonly used in VPNs
### IPSEC is not a protocol, but a protocol suite.
First edition/version was IETF in 1995.
### Implementations:
* Host-to-Host
* Host-to-Firewall
* Firewall-to-Firewall

IPSEC requires a lot of configuration on both ends of a connection.
## IPSEC Concepts
### Two main protocols:
* AH (Authentication Header) **_Discontinued, not encrypted_** - Authentication, Integrity, and Non-repudiation
* ESP (Encapsulating Security Payload) - Confidentiality, Authentication, Integrity, and Non-repudiation
### Two modes:
* Transport - Encrypts Layer 4+
* Tunnel - Encrypts Layer 3+
## Security Association (SA)
Two IPSEC devices, with an agreed upon set of IPSEC parameters, in communication with each other.

The set of algorithms/keys used to encrypt and authenticate **_one direction_** of traffic flow. Therefore, normal bi-directional traffic requires a pair of SAs.

Devices keep track of SA's in a Security Association Database (SADB).
* Each SA is given a unique, 32-bit index ID called the Security Parameter Index (SPI)
* The SPI plus the destination IP uniquely identifies the SA for a packet
## SA's and ISAKMP
### The Inernet Key Exchange (IKE) - Set of protocols used to set up an SA
### Internet Security Association and Key Management Protocol (ISAKMP) - REVISIT
ISAKMP separates negotiation in two phases:
1. "Main Mode"
    * Creates a secure channel for IKE
    ```
    crypto ikev1 policy 10
    authentication pre-share
    encryption aes-256
    hash sha
    group 2
    lifetime 86400
    ```
2. "Quick Mode"
    * Uses the first channel to exchange keys
    * Creates the tunnel that protects the actual data
    ```
    crypto ipsec ikev1 transform-set ESP-AES-256-SHA
    ```