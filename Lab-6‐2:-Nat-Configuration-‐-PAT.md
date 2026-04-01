# Overview
This page will cover configuring PAT on a router. This page will go over how to set up PAT and the commands needed to do so. It will also contain any errors ran into while completing the lab and how they were remedied. 

## Configuring PAT
PAT can be configured on a router using the following steps:

1. Define inside and outside interfaces

```
Router>en
Router#conf t
Router(config)#interface fastethernet 0/0
Router(config-if)#ip nat inside
Router(config-if)#exit
Router(config)#interface serial 0/0/0
Router(config-if)#ip nat outside
Router(config-if)#end
Router#write memory
```

2. Create address pool named "test" for the public IP addresses that 192.168 clients can use. This pool will only have 1 IP address (30.0.0.120)

```
Router(config)#ip nat pool test 30.0.0.120 30.0.0.120 net mask 255.0.0.0
```

3. Create an access list that defines which internal IPs can use the Public IP pool test 

```
Router(config)#access-list 1 permit 192.168.0.0 0.0.0.255
```

4. Assign pool and access rule to interface with nat statement - basically saying that access-list 1 (192.168 addresses) can be translated to the PAT IP' from pool "test" when going from the "inside" to "outside". Overload states that the IP can be used by many (up to 64,000) clients.

```
Router(config)#ip nat inside source list 1 pool test overload
```


### To Verify PAT
To make sure that PAT is working correctly showing the IP nat translation table will show how the ports are being used and if PAT is working correctly. The command to see this table is ``` show ip nat translation ```. 

