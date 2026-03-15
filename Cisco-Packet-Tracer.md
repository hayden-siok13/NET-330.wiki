# Overview
This wiki page will contain information relating to Cisco Packet Tracer such as, useful commands, how to do certain tasks, tips, and tricks. 


# Configurations
This section will contain commands and steps to configuring different things in Packet Tracer.

## Configuring Routers

### Method One - CLI
Commands to assign IP addresses to interfaces on routers are as follows. The first set show assigned an IP address to the first interface, and the second shows assigning an IP address to a second interface. 
```
Router> enable
Router# configure terminal
Router(config)# interface fastethernet 0/0
Router(config-if)# ip address 192.168.1.1 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)# exit
```

```
Router(config)# interface fastethernet 0/1
Router(config-if)# ip address 10.0.0.1 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)# exit
Router(config)# end
Router# write memory
```

Some things to note about the commands show above. No shutdown is critical and must be run as interfaces are administratively down by default. This means that the interfaces has been manually disabled by an administrator. It has been explicitly turned off in software regardless of whether a cable is physically connected. It is essentially a deliberate off switch applied through the IOS configurations. 

Interfaces start this way as a security measure. Cisco's philosophy is: "Don't activate anything until an admin consciously decides to." This prevents unconfigured interfaces from accidentally forwarding traffic. Interface statuses can be checked using the command ``` show ip interface brief ```. This will show the two layers of the interface status. It will show the Status and Protocol. The Status showing the Physical/Layer 1 - is the interface enabled? The Protocol will show the Logical/Layer 2 - is there a valid connection. "Administratively Down" will only show up in the Status, and if it does it will bring the protocol down with it. The ``` no shutdown ``` command used above lifts the administrative shutdown. If you wanted to administratively shutdown an interface use the command ``` shutdown ```. 

Another important command to note is the write memory command. This command saves the running configuration to the start up configuration. This will make it so that the configurations will save during a reboot/reload, if the router loses power, or if the router crashes. The same thing can be done using the command ``` copy running-config startup-config ``` or the shorthand ``` wr ```. Also with Packet Tracer any unsaved configs are lost if the file is closed without saving. 


### Method Two - GUI
1. Click the router -> go to the Config tab
2. In the left panel, click desired interface
3. Enter the IP Address and Subnet Mask in the fields
4. Check the Port Status Check Box to turn it on


## Configuring VLANS

### Method One - CLI
Create VLANs on the switch using the following commands:

```
Switch> enable
Switch# configure terminal
Switch(config)# vlan 10
Switch(config-vlan)# name Sales
Switch(config-vlan)# exit

Switch(config)# vlan 20
Switch(config-vlan)# name IT
Switch(config-vlan)# exit
```

Assign Ports to VLANs using the following:

```
Switch(config)# interface fastethernet 0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10
Switch(config-if)# exit

Switch(config)# interface fastethernet 0/2
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 20
Switch(config-if)# exit
```

Configure Trunk Ports using the following:

```
Switch(config)# interface fastethernet 0/24
Switch(config-if)# switchport mode trunk
Switch(config-if)# exit
```

## Configuring DHCP on Servers
To configure DHCP on a server in CISCO Packet Tracer click on the server. Navigate to the Services Tab, from there select DHCP. On the DHCP page select "On" to enable DHCP on the server. After turning DHCP on the Pool Name, Default Gateway, DNS Server, Start IP Address, Subnet Mask, and Maximum number of hosts must be configured for it to work properly. TFTP Server and WLC Address are optional and do not need to be filled out. Once the correct information is filled out save/add the DCHP configurations. 

### DHCP Relay Agent(IP Helper Address)
If the server is handling multiple subnets and is connected to those subnets through a router then a DCHP Relay Agent(IP Helper Address) needs to be configured on the router to allow the server to assign IP addresses in the other subnets. DCHP Relay Agents can be configured on the router using the following:
```
Router> enable
Router# configure terminal
Router(config)# interface [interface-facing-client-subnet]  e.g. GigabitEthernet0/0
Router(config-if)# ip helper-address [IP address of your DHCP server]
Router(config-if)# end
```



## Useful Commands

```
(config)interface range FastEthernet 0/x-y (let's you configure multiple ports at one time)
(config-if-range)switchport access vlan x (defines the vlan for all ports in the range)
```


