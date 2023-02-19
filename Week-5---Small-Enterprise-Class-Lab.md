## Lab 5-1 Small Enterprise Class Lab Notes
### Subnet Table using 10.7.x.x Range
| VLAN Name  | VLAN ID | Required Hosts | Network Address | Subnet Mask   | Host Range            | Default Gateway | DHCP Pool              |
| ---------- | ------- | -------------- | --------------- | ------------- | --------------------- | --------------- | ---------------------- |
| Clinic     | 100     | 300            | 10.7.0.0        | 255.255.254.0 | 10.7.0.1 - 10.7.1.254 | 10.7.0.1        | 10.7.0.50 - 10.7.1.200 |
| Visitor    | 200     | 300            | 10.7.2.0        | 255.255.254.0 | 10.7.2.1 - 10.7.3.254 | 10.7.2.1        | 10.7.2.50 - 10.7.3.200 |
| Office     | 300     | 300            | 10.7.4.0        | 255.255.254.0 | 10.7.4.1 - 10.7.5.254 | 10.7.4.1        | 10.7.4.50 - 10.7.5.200 |
| Counseling | 400     | 150            | 10.7.6.0        | 255.255.255.0 | 10.7.6.1 - 10.7.6.254 | 10.7.6.1        | 10.7.6.25 - 10.7.6.225 |
| Default    | 1       | 150            | 10.7.7.0        | 255.255.255.0 | 10.7.7.1 - 10.7.7.254 | 10.7.7.1        | 10.7.7.25 - 10.7.7.225 |

### South Wing Configuration
South Wing Edge is configured same as North Switch, just with a different hostname.

Counseling Center has a trunk port on FastEther0/24 and uses FastEther0/1-5 as access ports for the Counseling VLAN (400). All the VLANs are stored on the switch.

### Reminders for Future Labs
The VLAN trunk port configuration needs:
```
switchport trunk encapsulation dot1q
switchport mode trunk
```

If using the default VLAN (VLAN 1) for a network, remember to enter ```no shutdown``` on the VLAN 1 interface to allow communication.



