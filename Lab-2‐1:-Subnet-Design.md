# Overview
The objective of this lab is to practice designing subnets, and deploying said subnet design to packet tracer to ensure that it works and was designed properly. The first steps taken in this lab are to create a subnetting table to meet the requirements of the assignment. 


## Subnet Design Table

| VLAN  | VLAN Name  | Hosts Needed | Network | Netmask | Router Address |
| :---: | :--------: | :------: | :------: | :-----: | :-----: |
| 1 | Management | 250 | 10.30.0.0 | /24 | 10.30.0.1 | 
| 100 | FacStaff | 200 | 10.30.1.0 | /24 | 10.30.1.1 | 
| 110 | Student | 450 | 10.30.2.0 | /23 | 10.30.2.1 |
| 130 | StuLab1 | 35 | 10.30.4.0 | /26 | 10.30.4.1 |
| 140 | StuLab2 | 35 | 10.30.4.64 | /26 | 10.30.4.65 |
| 200 | StuWireless | 900 | 10.30.8.0 | /22 | 10.30.8.1 |
| 210 | FSWireless | 650 | 10.30.12.0 | /22 | 10.30.12.1 |

 
## Configure End Switches
- Add vlans to the vlan database
  - 100 and 110 to all
  - 130 (Lab1) in East-02 switch only
  - 140 (Lab2) in West-02 switch only
- All edge switches assigned VLAN 100 (FacStaff) on ports 4-12 
- All edge switches assigned VLAN 110 (Student) on ports 13-20
- East-Edge-02 assigned VLAN 130 (Lab1) on ports 21-24
- West-Edge-02 assigned VLAN 140 (Lab2) on ports 21-24

The VLANs can be configured on the end switches using the following set of commands:
```
Switch> enable
Switch# configure terminal
Switch(config)# vlan 100
Switch(config-vlan)# name FacStaff
Switch(config-vlan)# exit

Switch(config)# vlan 110
Switch(config-vlan)# name Student
Switch(config-vlan)# exit
```

The 130 and 140 VLANs can be configured using the following commands:
```
Switch> enable
Switch# configure terminal
Switch(config)# vlan 130
Switch(config-vlan)# name Lab1
Switch(config-vlan)# exit


Switch> enable
Switch# configure terminal
Switch(config)# vlan 140
Switch(config-vlan)# name Lab2
Switch(config-vlan)# exit
```

### Configuring VLAN Ports
Now that the VLANs are configured the Ports must be assigned for each VLAN. To assign multiple ports to a VLAN at a time use the command
 
```  
(config)interface range FastEthernet 0/x-y (let's you configure multiple ports at one time)
(config-if-range)switchport access vlan x (defines the vlan for all ports in the range)
```


## Configuring End User devices
- Assign FacStaff PC's IP's from VLAN 100 (make sure netmask and gateway are correct)
- Assign Student PC's IP's from VLAN 110
- Assign Lab PC's appropriate IP's

## Connect Devices to Edge Switch
- Connect devices with Copper-Cross Through Cables to appropriate ports

## Verification That Step One is Complete
- Ping devices on the same VLAN and same switch
- Not able to ping different VLANs or different switch

## Configure Trunking
Configure trunk ports for Core Switches.
- Add VLANs, 100, 110, 130, and 140 to the VLAN database on Core Switches
- Configure FastEthernet 0/1 and 0/2 as trunk ports for the appropriate VLANs

To configure trunking on the Core Switches the following commands were used:
```
enable
configure terminal
interface FastEthernet 0/1
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 100,110,130,140 (This command is not necessary if you want the trunk port to allow all VLANs)
interface FastEthernet 0/2
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 100,110,130,140 (This command is not necessary if you want the trunk port to allow all VLANs)
```




Configure Trunk ports for Edge Switches
- Configure FastEthernet 0/1 as trunk port for the appropriate VLANs

To configure trunking on the Edge switches use the following commands:

```
enable
configure terminal
interface FastEthernet 0/1
switchport mode trunk
```


## Connect Edge Switches to Core
- Create Cross-over cable connection between edge switch and core switch trunk ports

Verification: You should now be able to ping between two systems on the same VLAN on different switches


## Enable Routing
- The Core switches are multi-layer and can route
- We will use the East-Core switch as the Router
- Enable Routing on the East-Core switch
- Assign the router addresses in the table in step 1 to:
  - VLANs 100, 110, 130, 140 to East-Core

Useful Commands:

```
(config)ip routing (turns on routing on multilayer switches)
(config)interface vlan 100 (brings you into vlan interface config mode)
(config-if)ip address 10.25.100.1 255.255.255.0 (set the ip address of 10.25.100.1 for vlan 100 on a routing switch)
NOTE: This only needs to be set on the router-switch acting as the gateway for the VLAN
```

Verification: You should now be able to ping between two systems on different VLANs in the East

## Configure East-West Trunk
- Configure Gigabit Ethernet 0/1 on both East West switches as trunk ports for defined VLANs
- Copper "cross-over" connector to connect those trunk ports

Verification: You should be able to ping between all devices!


## Commands to Navigate Cisco Packet Tracer
- To elevate privileges to Router# use the command ``` enable ```
- To switch to Router(config) use the command ``` configure terminal ``` while in Router#
