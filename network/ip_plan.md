
## 1. Given Network
Network: 192.168.20.0/24
Total Hosts: 254

## 2. Given Network Requirements
| Department | Required Hosts |
| --- | --- |
| Staff | 50 |
| Developers | 25 |
| Guests | 10 |

## 3. VLSM Allocation
| Department | Required Hosts | CIDR | Subnet Mask | Network Address |
| --- | --- | --- | --- | --- |
| Staff | 50 | /26 | 255.255.255.192 | 192.168.20.0 |
| Developers | 25 | /27 | 255.255.255.224 | 192.168.20.64 |
| Guests | 10 | /28 | 255.255.255.240 | 192.168.20.96 |

## 4. Staff Subnet - /26
| Item | Value |
| --- | --- |
| Network Address | 192.168.20.0/26 |
| Subnet Mask | 255.255.255.192 |
| First Host | 192.168.20.1 |
| Last Host |192.168.20.62 |
| Broadcast | 192.168.20.63 |
| Gateway | 192.168.20.1 |

## 5. Developers Subnet - /27
| Item | Value |
| --- | --- |
| Network Address | 192.168.20.64/27 |
| Subnet Mask | 255.255.255.224 |
| First Host | 192.168 .20.65 |
| Last Host | 192.168.20.94 |
| Broadcast | 192.168.20.95 |
| Gateway | 192.168.20.65 |

## 6. Guests Subnet - /28
| Item | Value |
| --- | --- |
| Network Address | 192.168.20.96/28 |
| Subnet Mask | 255.255.255.240 |
| First Host | 192.168.20.97 |
| Last Host | 192.168.20.110 |
| Broadcast | 192.168.20.111 |
| Gateway | 192.168.20.97 |

## 7. Complete IP Addressing Table
| Department | Network Address | First Host | Last Host | Broadcast | Gateway |
| --- | --- | --- | --- | --- | --- |
| Staff | 192.168.20.0/26 | 192.168.20.1 | 192.168.20.62 | 192.168.20.63 | 192.168.20.1 |
| Developers | 192.168.20.64/27 | 192.168.20.65 | 192.168.20.94 | 192.168.20.95 | 192.168.20.65 |
| Guests | 192.168.20.96/28 | 192.168.20.97 | 192.168.20.110 | 192.168.20.111 | 192.168.20.97 |

## 8. Required Devices
- 1x Cisco 2960 Switch
- 3x Desktop PCs
- 1x Server

## 9. Network Connections
All devices connected to Switch0 using Copper Straight-Through cables in Star Topology.

## 10. Developers IP Configuration
| Device | IP Address | Subnet Mask | Gateway |
| --- | --- | --- | --- |
| PC0 | 192.168.20.66 | 255.255.255.224 | 192.168.20.65 |
| PC1 | 192.168.20.67 | 255.255.255.224 | 192.168.20.65 |
| PC2 | 192.168.20.68 | 255.255.255.224 | 192.168.20.65 |
| Server0 | 192.168.20.69 | 255.255.255.224 | 192.168.20.65 |

## 11. Packet Tracer Implementation
The Developers network is implemented in Cisco Packet Tracer using one switch, three PCs, and one server.

### Implementation Steps
1. Open Cisco Packet Tracer.
2. Add one Cisco 2960 switch.
3. Add three desktop PCs and one server.
4. Connect all devices to the switch using Copper Straight-Through cables.
5. Open each PC and server configuration window.
6. Select Desktop and then IP Configuration.
7. Assign the IP addresses according to the Developers IP configuration table.
8. Save the Packet Tracer project as office.pkt.

### Network Diagram - Star Topology
Switch0 connected to PC0 (.66), PC1 (.67), PC2 (.68), Server0 (.69)
Figure 1: Developers Network Star Topology

## 12. Ping Testing
ping 192.168.20.69
Expected result: Successful replies from Server0.
[Insert screenshot of successful ping tests here]

## 13. Observations
1. The given network 192.168.20.0/24 was successfully divided into three subnets using VLSM.
2. The Staff department received a /26 subnet, Developers received a /27 subnet, and Guests received a /28 subnet.
3. The IP addressing plan provides sufficient usable host addresses for all three departments.
4. A star topology was designed for the Developers network using one central switch.
5. All PCs and the server were assigned unique IP addresses from the Developers subnet.
6. Copper Straight-Through cables were selected to connect the end devices to the switch.
7. Ping commands were used to test connectivity between the network devices.

## 14. Conclusion
In this task, an office network was planned using VLSM subnetting. The given network block was divided into three non-overlapping subnets for Staff, Developers, and Guests according to their device requirements.

The Developers network was designed in Cisco Packet Tracer using a star topology. IP addresses were assigned to three PCs and one server, and connectivity was tested using the ping command.
