# Overview
The goal of this lab is to work in a group with internal VLANs that should be able to access a public web server.

## Goals
The goals for this assignment are:
- Configure edge switch with appropriate VLANs
- Use bootable kali thumb drives for PCs
- Configure MLS as distribution router and to act as a default gateway for the local VLANs
- Configure MLS with a default route to send traffic to 153.104.1.1 (border router)
- Internal PCs should be able to access the public web server

**This lab was meant to do in class. I was not in class for this lab so I will be completing it through Cisco Packet Tracer. The following steps and commands will be how I completed the assignment in packet tracer.**

## Completing The Lab
1. The first step to completing the lab was to build the environment in packet tracer. The environment that I built can be seen in the following screenshot.

<img width="266" height="499" alt="Screenshot 2026-04-02 at 10 09 33 AM" src="https://github.com/user-attachments/assets/e7e6d546-331c-4ec8-943b-7d8c2d15bc56" />

2. Once my environment was built I the next steps was to configure all of my systems. The IP and VLAN configurations for this setup were taken from the table given in the assignment. 

3. The first thing I configured was the edge switch. The configurations done on this switch were to set up the VLANs, assign them to interfaces, and assign trunk interface/port. The following commands show how this was done.

```
Router(config)# vlan 100
Router(config-if)# name Admin
Router(config-if)# exit
Router(config)# vlan 110
Router(config-if)# name Staff
Router(config-if)# exit
Router(config)# interface fa0/2
Router(config-if)# switchport mode access
Router(config-if)# switchport access plan 100
Router(config-if)# exit
Router(config)# interface fa0/3
Router(config-if)# switchport mode access
Router(config-if)# switchport access plan 110
Router(config-if)# exit
Router(config)# interface gig0/2
Router(config-if)# switchport mode trunk
Router(config-if)# exit
```

4. The next thing I moved on to configuring was the multilayer switch, Multilayer DR 1. This multilayer switch was configured using the following set of commands.

```
Router> enable
Router# configure terminal
Router(config)# ip routing
Router(config)# vlan 100
Router(config-if)# name Admin
Router(config-if)# exit
Router(config)# vlan 110
Router(config-if)# name Staff
Router(config-if)# exit
Router(config)# interface vlan 100
Router(config-if)# ip address 172.16.10.1 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)# exit
Router(config)# interface vlan 110
Router(config-if)# ip address 172.16.11.1 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)# exit
Router(config)# interface gig0/2
Router(config-if)# switchport mode trunk
Router(config-if)# exit
Router(config)# interface gig0/1
Router(config-if)# no switchport
Router(config-if)# ip address 153.104.1.2 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)# exit
Router(config)# ip route 0.0.0.0 0.0.0.0 153.104.1.1
Router(config)# end
```

5. After configuring the multilayer switch, I moved on to configure the Router. The router was configured using the following set of commands. 

```
Router(config)# interface fa0/1
Router(config-if)# ip address 153.104.1.1 255.255.255.0
Router(config-if)# ip nat inside
Router(config-if)# no shutdown
Router(config-if)# exit
Router(config)# interface fa0/2
Router(config-if)# ip address 153.104.5.1 255.255.255.0
Router(config-if)# ip nat outside
Router(config-if)# no shutdown
Router(config-if)# exit
Router(config)# access-list 1 permit 192.168.10.0 0.0.0.255
Router(config)# access-list 1 permit 192.168.11.0 0.0.0.255
Router(config)# ip nat inside source list 1 interface fa0/2 overload
Router(config)# ip route 0.0.0.0 0.0.0.0 153.104.5.10
Router(config)# ip route 172.16.10.0 255.255.255.0 153.104.1.2
Router(config)# ip route 172.16.11.0 255.255.255.0 153.104.1.2
Router(config)# end
```

6. The final configurations that I did for the lab were to configure both of the PCs. On the PCs I configured the default gateway, DNS server, IPv4 address, and subnet mask. The configurations for each looked like the following.

VLAN 100 PC:
   - Default Gateway: 172.16.10.1
   - DNS Server: 172.16.10.1
   - IPv4 Address: 172.16.10.2
   - Subnet: 255.255.255.0

VLAN 110 PC: 
   - Default Gateway: 172.16.11.1
   - DNS Serer: 172.16.11.1
   - IPv4 Address: 172.16.11.2
   - Subnet: 255.255.255.0

7. After configuring all of my machines I tested that everything was working properly by trying to browse to the web page of the server on the public network. Confirming that both PCs could navigate to the web page. 