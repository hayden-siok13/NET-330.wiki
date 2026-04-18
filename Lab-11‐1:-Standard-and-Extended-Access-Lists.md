# Overview
This page will contain steps needed and commands used to configure standard and extended access lists. It will also cover any potential issues that were run into while completing the lab and how those issues were fixed. 

## Configuring Standard Access Lists
To configure a Standard Access List on a router the access list must first be created then assigned to an interface. When assigned to an interface it is specifically assigned to inward or outbound traffic. The following commands show the process of creating a Standard Access List. 

```
Router> en
Router# conf t
Router(config)# ip access-list standard <NAME or NUMEBR>
Router(config-std-nacl)# permit <network> <wildcard> #used to permit desired networks
Router(config-std-nacl)# deny <network> <wildcard> #used when setting desired networks to be denied
Router(config-std-nacl)# permit any #most commonly used when denying specific networks and allowing all others
Router(config-std-nacl)# exit
Router(config)# interface <interface>
Router(config-if)# ip access-group <NAME> in/out #in or out is used to indicate outbound or inbound traffic
```

The access list can be verified using the commands ``` show access-lists ``` and ``` show ip interface <interface> ```. 


## Configuring Extended Access Lists
The following commands walk through the configuration and interface assignment of Extended Access Lists. 

```
Router> en
Router# conf t
Router(config)# ip access-list extended <NAME or NUMEBR>
Router(config-ext-nacl)# permit tcp any host 129.168.1.10 eq 80
Router(config-ext-nacl)# deny ip <network> <wildcard> host <destination_ip>
Router(config-ext-nacl)# permit ip any any
Router(config-ext-nacl)# exit
Router(config)# interface <interface>
Router(config-if)# ip access-group <NAME> in/out
```

These access lists can be verified using the same verifications commands given above. For Extended Access Lists the most common protocols are ip, tcp, ump, and imp. The most common ports used are eq 80, eq 443, eq 25, and eq 23. 