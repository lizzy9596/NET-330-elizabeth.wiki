# Lab 2-1 Subnet Design

## Table of Contents:

* [Network Table setup](https://github.com/lizzy9596/NET-330-elizabeth/wiki/Lab-2-1-Subnet-Design/_edit#subnet-mask) 

* [VLAN configuration](https://github.com/lizzy9596/NET-330-elizabeth/wiki/Lab-2-1-Subnet-Design/_edit#configure-vlan)

* [Configure Trunking](https://github.com/lizzy9596/NET-330-elizabeth/wiki/Lab-2-1-Subnet-Design/_edit#configure-trunking)

## Subnet Mask

Before I started the subnet mask table I sorted the Vlans by the amount of hosts needed. I then found the closest power of 2 and added one to find the subnet. (For example, 1024 is 2 to the 11). i then subtracted the exponent from 32. For example, 1024 is 2 to the 11, you then subtract 32-11, to get /21 or 255.255.248.

To get the IP addresses I subtracted the subnet netmask number from 256. Using the previous example, I subtracted 256-248 to get 8, meaning the next network starts at 10.9.8.0

<img width="609" height="221" alt="image" src="https://github.com/user-attachments/assets/ece5d474-6d9f-475c-8b03-f9aa9c4f1bb3" />

## Configure VLAn

To add the Vlans I used the configuration tool, but to do it manually use these commands:
<img width="351" height="172" alt="image" src="https://github.com/user-attachments/assets/50f7e0e2-4ae5-400a-a242-691a221df66f" />

For the switches:
* All edge switches assigned VLAN 100 (FacStaff) on ports 4-12 
<img width="513" height="48" alt="image" src="https://github.com/user-attachments/assets/e8763bfe-646d-4e0c-b844-886949005588" />

* All edge switches assigned VLAN 110 (Student) on ports 13-20
<img width="491" height="53" alt="image" src="https://github.com/user-attachments/assets/66d569eb-2874-403b-81ad-eb76500339a7" />


* East-Edge-02 assigned VLAN 130 (Lab1) on ports 21-24
<img width="531" height="68" alt="image" src="https://github.com/user-attachments/assets/0ca5c77e-ef87-4487-bc3b-db83dec33f69" />


* West-Edge-02 assigned VLAN 140 (Lab2) on ports 21-24
<img width="488" height="48" alt="image" src="https://github.com/user-attachments/assets/3c6c275c-c832-45a2-a30d-94adb4feb04a" />

## Configure Trunking

<img width="666" height="81" alt="image" src="https://github.com/user-attachments/assets/757d6ff8-e96f-4c8f-8942-0a8424d77cdc" />

(I accidently did it on the edge switch, but this is for the core switch.)


## Enable routing on the the East-Core Switch
<img width="697" height="157" alt="image" src="https://github.com/user-attachments/assets/8c39afe1-551a-4ea5-9928-6f3d0e3614b3" />


