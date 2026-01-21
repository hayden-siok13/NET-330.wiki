# Overview
The objective of this lab is to work with CISCO Packet Tracer to build a simple network setup consisting of a router, two switches, a laptop, and a server. After properly wiring and configuring this network so that the laptop and server can ping the router as well as ping each other. After getting this working properly in CISCO Packet Tracer the next step was to work with hardware to replicate the network we built in Packet Tracer. For this we used a router, two NETGEAR switches, and two kali systems acting as the laptop and server. 

## Hardware Setup
The hardware was setup by connecting the switches and the router to power sources. Then the switches were connected to the router, the switch for the laptop was connected to FastEthernet 0/0 and the server switch was connected to the FastEthernet 0/1. Afterwards the kali systems were connected to their respective switches. The router to switch and switch to kali connections were all done through ethernet cables. 

## Commands Used
The following set of commands were commands that had to be used to set up the interfaces on the router.
``` 
Router> enable
Router# configure terminal
Router(config)# interfaces [interface-name]
Router(config-if)# ip address [ip-address] [subnet-mask]
Router(config-if)# no shutdown
Router(config-if)# end
Router# write memory
```

## Issues Faced


## Useful CISCO Tips/Commands
