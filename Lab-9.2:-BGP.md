# Overview
This page will contain the steps and commands needed to configure BGP on routers. This work was done in Cisco Packet Tracer. 

## What is BGP?
Border Gateway Protocol (BGP) is the standardized Exterior Gateway Protocol (EGP) that enables the internet to function by exchanging routing and reachability information between different Autonomous Systems (AS). Acting as a sort of "postal service" of the internet, BGP find the most efficient, policy-compliant path for data packets to travel between networks. BGP is a path-vector protocol that analyzes available paths (a list of ASNs to traverse) to choose the best route to a destination. BGP manages the entire internets routing table and allows network administrators to enforce policies on traffic flow. BGP uses TCP port 179 for establishing reliable, connection oriented peering between routers. BGP provides high redundancy by allowing multiple, multi-homed paths between networks in case of failure. 


## Configuring BGP
There are a few steps that must be done to configure BGP on a router. The first step is to set the routers BGP Autonomous System Number (ASN). This identifies the AS to the entire BGP world. When routers advertise their networks every route will carry the AS number assigned in its AS-PATH. Once the ASN is assigned the next step is to configure a BGP router-id. For good practice the network administrator should assign the router-id, typically assigned as the IP address of the BGP connection. If a router-id is not manually BGP will auto-select the highest IP on any active interface. Which is not predictable. Afterwards the next step is to configure the neighboring routers. The neighboring routers should be all routers that are connected to the router BGP is currently being configured on. Next is to set all networks that need to be advertised. Finally if the router is a border router and running OSPF for the internal network then a default route must be added into OSPF so that the internal hosts/routers can reach the internet. The commands to do all of this are as follows:
```
Router> en
Router# conf t
Router(config)# router bgp ####
Router(config-if)# bgp router-id X.X.X.X
Router(config-if)# neighbor X.X.X.X remote-as ####(Neighbor ASN)
Router(config-if)# network X.X.X.X mask X.X.X.X
Router(config-if)# network X.X.X.X mask X.X.X.X 
```

If OSPF is also configured on the router the commands below must be run to allow communication between OSPF and BGP.
```
Router(config)# router ospf 1
Router(config-if)# default-information originate
```


### Notes
- If a router being configured for BGP has multiple BGP neighbors each neighbor must be assigned. Each one will need its own ``` neighbor X.X.X.X remote-as ####(Neighbor ASN) ``` command. 
- All networks connected to the router must be assigned using the ``` network X.X.X.X mask X.X.X.X ``` command. 
