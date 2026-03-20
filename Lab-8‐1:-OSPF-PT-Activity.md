# Overview
In this lab we are working with a simple packet tracer file to configure OSPF among the four routers provided in the file.

## Configure Interfaces
Before OSPF is configured on the routers the interfaces must first be started and configured with IP addresses. 

## How to Configure OSPF

1. Enter Global Configuration Mode
```
Router> enable
Router# configure terminal
```

2. Enable OSPF with a Process ID
```
Router(config)# router ospf 1
```

3. Set the router ID
```
Router(config-router)# router-id 1.1.1.1
```

4. Advertise Networks
```
Router(config-router)# network IP-Address WildcardMask area 0
Router(config-router)# network IP-Address WildcardMask area 0
```

5. Exit and Save
```
Router(config-router)# end
Router# write memory
```

6. Repeat on Each Router
Each router needs the same steps, advertising its own directly connected network. 


### Useful Verification Commands

- ``` show ip ospf neighbor ``` View OSPF neighbor adjacencies 
- ``` show ip ospf ``` Show OSPF process details
- ``` show ip route ospf ``` Show OSPF-learned routes
- ``` show ip ospf interface ``` Check OSPF on each interface
- ``` debug ip ospf events ``` Live OSPF event debugging

## How to Configure OSPF Authentication
To configure a plaintext authentication use the following:
```
Router(config)# interface GigabitEthernet0/0
Router(config-if)# ip ospf authentication
Router(config-if)# ip ospf authentication-key YourPassword
```

The above commands need to be run on all interfaces using OSPF for authentication to work properly. The password must be the same on all interfaces. 


To configure MD5 authentication use the following:
```
Router(config)# interface GigabitEthernet0/0
Router(config-if)# ip ospf message-digest-key 1 md5 YourPassword
Router(config-if)# ip ospf authentication message-digest
```

The commands above need to be run on all interfaces running OSPF. The key and password must be the same across all interfaces for authentication to work properly. 

Note: Authentication cannot be set up on only some interfaces and not all of them. Any interface with authentication set up will not work with interfaces that are using OSPF without authentication. 


### Verification Commands
- ``` show ip ospf interface ``` Confirms auth type on interfaces
- ``` show ip ospf interface g0/0 ``` To confirm specific interface auth type
- ``` debug ip ospf adj ``` Will show auth failures in real time 
- ``` show ip ospf neighbor ``` Neighbors should still show full state
