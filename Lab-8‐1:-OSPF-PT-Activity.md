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



