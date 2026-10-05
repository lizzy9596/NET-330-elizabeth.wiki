Setting NAT interfaces
commands for static NAT with example

## Configure interfaces on Router 1 (R1):

`Router>enable` \
`Router#configure terminal` \
`Router(config)#hostname R1` \
`R1(config)#interface fastethernet 0/0` \
`R1(config-if)#ip address 10.0.0.1 255.0.0.0` \
`R1(config-if)#no shutdown` \
`R1(config-if)#exit` \
`R1(config)#interface serial 0/0/0` \
`R1(config-if)#ip address 20.0.0.2 255.0.0.0` \
`R1(config-if)#no shutdown` \
`R1(config-if)#exit` \

## Configure Interfaces on Router 0 (R0)

`Router>enable` \
`Router#configure terminal` \
`Router(config)#hostname R0` \
`R0(config)#interface fastethernet 0/0` \
`R0(config-if)#ip address 30.0.0.1 255.0.0.0` \
`R0(config-if)#no shutdown` \
`R0(config-if)#exit` \
`R0(config)#interface serial 0/0/0` \
`R0(config-if)#ip address 20.0.0.1 255.0.0.0` \
`R0(config-if)#clock rate 64000` \
`R0(config-if)#bandwidth 64` \
`R0(config-if)#no shutdown` \
`R0(config-if)#exit` 

## Router configuration

<img width="435" height="34" alt="image" src="https://github.com/user-attachments/assets/2640f80b-b207-4aad-8740-2f9b753722e2" />

## Configure Static NAT on Router 1

1. Define "Inside" and "Outside" on your NAT interfaces:

`R1(config)#interface fastEthernet 0/0` \
`R1(config-if)#ip nat inside` \
`R1(config-if)#exit` \
`R1(config)#interface serial 0/0/0` \
`R1(config-if)#ip nat outside` \
`R1(config-if)#exit` \

2. Create the Static Rule: 

`R1(config)#ip nat inside source static 10.0.0.2 50.0.0.1` 

