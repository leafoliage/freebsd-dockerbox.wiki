- Default config

```
# /usr/local/etc/dockerbox/dockerbox.conf
cpu=1
memory=1024M
ext_if=auto
nat_ip=10.0.0.254
nat_mask=24
console=yes
start_wait_timeout=30
shared_folder=/dockerbox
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
- start_wait_timeout
  - Timeout for `dockerbox start` command. After timeout the command shows a warning of dockerbox daemon not yet fully up.
- shared_folder
  - The path for bind mount 9p shared folder. It is mounted in dockerbox at `/host`. Utilize this shared folder for docker bind mounts.

> The ip address of dockerbox is currently fixed to 10.0.0.1