
Base Network: 192.168.20.0/24

| Department | Required Hosts | CIDR | Subnet Mask | Network Address | First Host (Gateway) | Last Host | Broadcast |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Staff | 50 | /26 | 255.255.255.192 | 192.168.20.0 | 192.168.20.1 | 192.168.20.62 | 192.168.20.63 |
| Developers | 25 | /27 | 255.255.255.224 | 192.168.20.64 | 192.168.20.65 | 192.168.20.94 | 192.168.20.95 |
| Guests | 10 | /28 | 255.255.255.240 | 192.168.20.96 | 192.168.20.97 | 192.168.20.110 | 192.168.20.111 |

## Packet Tracer Devices (Developers Subnet)
- PC0: 192.168.20.66
- PC2: 192.168.20.67
- PC3: 192.168.20.68
- Server0: 192.168.20.70
- Gateway: 192.168.20.65
- Ping Test: PC0 to Server - 0% loss, Successful
