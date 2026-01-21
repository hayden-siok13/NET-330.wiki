# Overview
The objective of this lab is to work with CISCO Packet Tracer to build a simple network setup consisting of a router, two switches, a laptop, and a server. After properly wiring and configuring this network so that the laptop and server can ping the router as well as ping each other. After getting this working properly in CISCO Packet Tracer the next step was to work with hardware to replicate the network we built in Packet Tracer. For this we used a router, two NETGEAR switches, and two kali systems acting as the laptop and server. 

## Hardware Setup
The hardware was setup by connecting the switches and the router to power sources. Then the switches were connected to the router, the switch for the laptop was connected to FastEthernet 0/0 and the server switch was connected to the FastEthernet 0/1. Afterwards the kali systems were connected to their respective switches. The router to switch and switch to kali connections were all done through ethernet cables. 

## Commands Used
The following set of commands were commands that had to be used to set up the interfaces on the router:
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
- There was an issue with Putty where the session was configured but the session had to be switched to serial mode before the connection would work.
- The second issue we ran into was trying to run the copy running config startup-config from Router(config)#. This issue was resolved by exiting from (config) and running the command from Router#. 
- Third issue we ran into was an inability to ping the router from either machine. This issue was due to not turning on the ports for the ethernets on the router. After configuring the FastEthernets on the router, they then needed to be turned on. Without turning them on the router considers them as being administratively down.
- The final issue we ran into was that we could not ping 192.168.3.10(kali machine acting as the laptop). This issue was due to cabling. The ethernet between the switch and the laptop was not properly connected. The ethernet cable was not fully pushed into the switch. Fixing the cabling solved this issue.  

## Useful CISCO Tips/Commands
### Reset Startup to default
1. From putty press ctrl-break while router starts booting
2. At rommon prompt type ```confreg 0x2142```
3. At rommon prompt type ```reset``` to restart the router
4. When the router offers to go through setup type ```no```
5. At Router> prompt type ```enable``` to enter the privileged enable mode
6. At Router# prompt type ```copy running-config startup-config```
7. At Router# prompt type ```config t```
8. At the config prompt type ```config-register 0x2102```
9. Type ```exit``` to leave config mode
10. Type ```write memory``` to create a configuration
11. Type ```reload``` to reload

CICSO documentation for the process above can be found [Here](https://www.cisco.com/c/en/us/support/docs/switches/catalyst-2950-series-switches/12040-pswdrec-2900xl.html)

### How to reset a CISCO Router Password
- Have Putty or some other terminal program running on port connected to the router console cable. 
- As the router starts to boot send a break signal (ctrl-break on Putty).
- This should put the router in ROMMON mode.
- Type confreg 0x2142. This sets a bit in the router to bypass the startup configuration. 
- Type reset to reboot the router.
- Respond no to all startup questions. Type enable to get into privileged mode.
- Get the startup configuration into memory: copy startup-config running-config
- Enter configuration mode by typing: configure terminal
- Set a password by typing enable secret aSecretPassword
- Put the configuration register back to boot from startup: config-register 0x2102
- Save your password: copy running-config startup-config
- You can now reboot or restart your router.

## Screenshots
<img width="610" height="260" alt="image" src="https://github.com/user-attachments/assets/c9f2069c-8dd6-4cad-a342-9c516f2afc26" />
