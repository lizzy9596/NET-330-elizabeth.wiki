Cisco 1841 router password reset
[source](https://artofrf.com/2019/09/12/password-recovery-cisco-1841-router/)

1. plug serial cord into the console port on router
2. Type `ena`
3. Type `configure terminal`
3. Type `enable secret badpassword`
4. Type `config-register 0x2102`
5. Type `end`
6. Type `write memory`

