# Overview
This page will cover the Small Enterprise class lab. It will cover steps taken, useful or new commands used, and any issues faced while completing the lab.

## Design
Plan for IP Addresses/Subnet Scheme
- 10.X.0.0/8 where X is our workstation number
- Table of IP subnets
   - Table includes: Network address, Subnet Mask, VLAN ID, Host Ranges, Default Gateway, and DHCP Pool Ranges
- The following subnets will be included
   - Default subnet (VLAN 1) used for networking services such as DHCP and DNS (150 IPs)
   - "Clinic" VLAN used for Dr's and Nurses (300 IPs)
   - "Visitor" VLAN used by patients and guests (300 IPs)
   - "Office" VLAN used for administrative staff (300 IPs)
   - "Counseling" VLAN used by mental health practice (150 IPs)

### Subnet Table
