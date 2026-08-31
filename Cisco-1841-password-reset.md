Cisco 1841 router password reset
[source](https://community.spiceworks.com/t/cisco-1841-password-recovery/324554)

1. plug serial cord into the console port on router
2. Type `ena`
3. Type `configure terminal`
3. Type `enable secret badpassword`
4. Type `config-register 0x2102`
5. Type `end`
6. Type `write memory`

Troubleshooting:
Make sure to find the correcxt documentation on the router, the first guide I found didn't have good documentation