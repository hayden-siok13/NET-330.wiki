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
- 
