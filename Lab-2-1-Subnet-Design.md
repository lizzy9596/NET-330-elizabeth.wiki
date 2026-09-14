# Lab 2-1 Subnet Design

Table of Contents:

* [Network Table setup](https://github.com/lizzy9596/NET-330-elizabeth/wiki/Lab-2-1-Subnet-Design/_edit#subnet-mask) 

Commands to navigate different modes on a Cisco Switch/Router (enable, config t...) and how you know what mode you are in

Commands to create VLANS on switch

Setting access and trunk ports on switch

Configure interfaces in "ranges"

## Subnet Mask

Before I started the subnet mask table I sorted the Vlans by the amount of hosts needed. I then found the closest power of 2 and added one to find the subnet. (For example, 1024 is 2 to the 11). i then subtracted the exponent from 32. For example, 1024 is 2 to the 11, you then subtract 32-11, to get /21 or 255.255.248.

To get the IP addresses I subtracted the subnet netmask number from 256. Using the previous example, I subtracted 256-248 to get 8, meaning the next network starts at 10.9.8.0

<img width="609" height="221" alt="image" src="https://github.com/user-attachments/assets/ece5d474-6d9f-475c-8b03-f9aa9c4f1bb3" />

Configure VLAn

To add the Vlans I used the configuration tool, but to do it manually use these commands:
<img width="351" height="172" alt="image" src="https://github.com/user-attachments/assets/50f7e0e2-4ae5-400a-a242-691a221df66f" />



