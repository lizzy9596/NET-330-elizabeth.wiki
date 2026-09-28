
# Lab 5 1: Small Enterprise Class Lab

## To start I made a subnet table:
<img width="609" height="423" alt="image" src="https://github.com/user-attachments/assets/b93680ed-890b-4bf6-8525-d799ff040c3a" />

## Packet tracer Setup:
<img width="882" height="609" alt="image" src="https://github.com/user-attachments/assets/d39115d3-16f5-429e-bfd7-d5290855d137" />


I configured the North Wing Switch using int range: 
<img width="458" height="58" alt="image" src="https://github.com/user-attachments/assets/e5aa81a4-f9ad-42a0-9c9d-50260ff77bb6" />
I was able to asign:
* 6 ports to Clinic
* 4 ports to Visitor
* 6 ports to Office

## DHCP:
I used DHCP server pool to make the table:
<img width="584" height="252" alt="image" src="https://github.com/user-attachments/assets/c01a716a-5372-44df-b7d6-ca4723a29461" />

I then used the dhcp helper on all the switches:
`ip helper-address 10.20.6.3`

## DNS:
To Start I enabled DNS under the services tab.

<img width="870" height="460" alt="image" src="https://github.com/user-attachments/assets/7daf7d6b-39fd-4d9b-995b-8db677dbb16a" />
I was having difficulty enabling

