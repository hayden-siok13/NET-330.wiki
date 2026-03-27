# Overview
This lab was an introduction to configuring static NAT on routers. This packet tracer set up had a simple configuration of two routers, a server, one switch, and three PCs. The routers are connected to each other through a serial port, while all other connections are done through fastethernet ports. 

## Setting Static NAT Interfaces
There are a few steps to setting a Static NAT on a router. The first step is to configure the inside interface (LAN side), and this can be done using the following set of commands.

```
Router> enable
Router# Configure Terminal
Router(config)# interface GigabitEthernet 0/0 (Can be serial or fastethernet depending on router connection)
Router(config-if)# ip address IPADDRESS SUBNETMASK
Router(config-if)# ip nat inside
Router(config-if)# no shutdown
Router(config-if)# exit
```

The next step is to configure the outside interface (WAN side). This can be done using the following set of commands.

```
Router> enable
Router# Configure Terminal
Router(config)# interface GigabitEthernet 0/1 (Can be serial or fastethernet depending on router connection)
Router(config-if)# ip address IPADDRESS SUBNETMASK
Router(config-if)# ip nat outside
Router(config-if)# no shutdown
Router(config-if)# exit
```

The last step is to configure the NAT translation. For this we are using static NAT so we will be mapping one private IP to a public IP. The NAT translation can be configured using the following command. 

```
Router(config)#ip nat inside source static LAN-IP WAN-IP(or desired public IP)
```

## Command Breakdown
``` ip nat inside ``` - Marks the interface as the LAN/private side

``` ip nat outside ``` - Marks interface as the WAN/public side

``` ip nat inside source static ``` - Enables static nat


### Useful Verification Commands
```
Router# show ip nat translation
```
 This command will show any nat translations that have been configured on the router.

```
Router# show ip nat statistics
```
 This command will show statistics on the nat translations. 

