# Overview
For this lab we will be using Champlain and the CNCS labs as an example for implementing NAT. We will be using a starting packet tracer file provided to us. 

## Goals
1. Configure IP addressing/gateways on all PC's and servers using the IP subnet table provided.
2. Configure PAT on CC Border Router so that Foster and Skiff PC's can ping the BT server.
   - Remember: Foster and Skiff are using private IP addresses (192.168....) - so they can use a shared public IP to access Internet      services (such as the Burlington Telecom Server)
   - Must demonstrate that NAT is working by showing ip nat translation table.  You will need to ping the server from CC pc's to generate      entries in the table
   - Hint: access lists can have more than one network in them - just enter a "access-list 1 permit..." line for each network that is      allowed (Skiff and Foster)
   - Remember: make sure to use an IP from the Champlain Public Network as the PAT pool address
3. Configure Static NAT on Border Router so that BT Server can access the Ireland Pub Web Server.
   - You want Internet users to be able to access your internal Public web server - but it is using a private address
   - Pub Web Server is assigned a 192.168.7.0/24 address - but needs to be reached on a 219.93.144.0 address by BT server