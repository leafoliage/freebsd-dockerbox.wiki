- Default config

```
# /usr/local/etc/dockerbox/dockerbox.conf
cpu=1
memory=1024M
ext_if=auto
nat_ip=10.0.0.254
nat_mask=24
console=yes
```

- cpu
  - cpu cores for dockerbox
- memory
  - RAM size for dockerbox
- ext_if
  - The network interface used as dockerbox's NAT egress interface
  - value "auto" automatically detects default egress interface
  - or manually set a interface name
- nat_ip
  - The IP address for NAT gateway
  - This IP would be set on interface `dockerbox0` 
- nat_mask
  - Netmask for NAT
- console
  - Controls whether dockerbox should start with a nmdm device or not

> The ip address of dockerbox is currently fixed to 10.0.0.1