## Lab 4-1 Small Enterprise Lab Simulation

Here is my packet tracer set up:
<img width="1074" height="588" alt="image" src="https://github.com/user-attachments/assets/67e7f305-8b4b-4f42-b38b-86843a104f56" />

On the MLS I needed to set the escapulation before:

`interface fastEthernet 0/1 ` \
 `switchport trunk encapsulation dot1q ` \
`switchport mode trunk ` \
`end ` \
`write memory` 

Port Routing:
 
interface gigabitEthernet 0/1 \
 no switchport \
 ip address 10.0.12.2 255.255.255.252 \
 no shutdown \
interface gigabitEthernet 0/2 \
 no switchport \
 ip address 10.0.23.1 255.255.255.252 \
 no shutdown \

Router Rip:

router rip \
 version 2 \
 no auto-summary \
 network 10.0.0.0 \
