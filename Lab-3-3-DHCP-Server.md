You will need to set up DHCP in future labs so it is important to record the steps in your Tech Journal

Create an entry for "DHCP in Packet Tracer" and include the steps and commands you need to set it up such as:
<img width="596" height="250" alt="image" src="https://github.com/user-attachments/assets/aea7c974-af6e-4c8d-bd48-7e182b285609" />

How to create the Pool:
1. Click the server, go to the Services tab, then DHCP in the left menu.
2. Set the Service toggle to On.
3. Fill in the pool fields
4. click add and save 

On Each router or switch add (you only need on different subnets then the interface):
`interface <interface or vlan>`

 `ip helper-address <DHCP server IP>`