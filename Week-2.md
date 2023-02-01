# Cisco Switch/Router
## Navigating a router
* When entering a router, you will be in:
  * User Exec mode: Basic monitoring and status commands. Identified by **>**
* Then, type "enable" at the prompt to access:
  * Privileged Exec mode: Administrative access. Identified by **#**
* To make changes to the router, type "config terminal" to enter:
  * Global Config mode: Device-wide configuration. Identified by **(config)**
* Finally, enter "interface" followed by the interface name to enter:
  * Interface Config mode: Interface-specific configuration. Identified by **(config-if)**
### Setting an IP on a router interface
Below are useful commands for setting an IP address on a multilayer switch that will serve as a router:
```
(config)# ip routing (turns on routing on multilayer switches)
(config)# interface vlan 100 (brings you into vlan interface config mode)
(config-if)# ip address 10.25.100.1 255.255.255.0 (set the ip address of 10.25.100.1 for vlan 100 on a routing switch)
(config-if)# no shutdown (enable the interface. NOTE: This may only be necessary for VLAN 1)
```
## Creating VLANs on a switch
1. Before configuring any interfaces, it's good practice to give names to the VLANs in use.
    ```
    Switch(config)# vlan <vlan_number>
    Switch(config-vlan)# name <vlan_name>
    ```
2. Then, configure the interfaces that should belong to the VLAN
    ```
    Switch(config)# interface range <range_of_interfaces> -----> For Example: f0/0-5
    Switch(config-if-range)# switchport access vlan <vlan_number>
    ```
3. To connect the switch to a device where multiple VLANs should be able to communicate to, create a trunk port to said device
    ```
    Switch(config)# interface <interface_name>
    Switch(config-if)# switchport mode trunk
    ```