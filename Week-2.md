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