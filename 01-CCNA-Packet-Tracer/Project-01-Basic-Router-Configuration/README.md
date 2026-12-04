# Project 01 – Basic Router Configuration & Inter-Network Communication

## Project Information
- Category: Network Fundamentals
- Platform: Cisco Packet Tracer
- Level: Beginner
- Status: Completed and Verified

## 1. Project Objective
Configure one Cisco router to connect two separate IP networks and enable communication between two PCs.

## 2. Network Topology
- 1 × Cisco 2911 Router (R1)
- 2 × PCs (PC1 and PC2)
- Ethernet connections
- No switches used

## 3. IP Addressing

| Device     |   Interface    |     IP Address       |    Subnet Mask |     Gateway |

| R1         |   G0/0         |     192.168.20.1     | 255.255.255.0            | — |
| R1         |   G0/1         |     192.168.10.1     | 255.255.255.0            | — |
| PC1        |   Ethernet     |     192.168.10.10    | 255.255.255.0            | 192.168.10.1 |
| PC2        | Ethernet       |     192.168.20.10    | 255.255.255.0            | 192.168.20.1 |

## 4. Router Configuration

```bash
enable
configure terminal
hostname R1

interface gigabitEthernet 0/0
ip address 192.168.20.1 255.255.255.0
no shutdown
exit

interface gigabitEthernet 0/1
ip address 192.168.10.1 255.255.255.0
no shutdown
exit

end
write memory
```

## 5. Verification Commands

```bash
show ip interface brief
show ip route
```

PC testing:
```bash
ipconfig
ping 192.168.10.1
ping 192.168.20.1
ping 192.168.20.10
tracert 192.168.20.10
```

## 6. Key Learning Outcomes
- IPv4 addressing and subnet masks
- Default gateway configuration
- Router interface configuration
- Connected and local routes
- Inter-network communication
- Basic network troubleshooting

## 7. Testing Checklist
- ✅ Router interfaces configured
- ✅ Router interfaces operational
- ✅  PC IP addresses configured
- ✅ Default gateways configured
- ✅  Inter-network communication tested

## 8. Project Conclusion
Successfully configured a Cisco router to connect two separate networks and verified communication between the two PCs.

This project introduced the fundamentals of router configuration, IP addressing, default gateways, and routing between directly connected networks.

## 9. Project Files
- Documentation: Original project documentation (.docx)
- Packet-Tracer: Original Cisco Packet Tracer topology (.pkt)
