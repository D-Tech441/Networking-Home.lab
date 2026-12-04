# Project 01 – Basic Router Configuration & Inter-Network Communication

**Category:** Network Fundamentals / Cisco Packet Tracer  
**Level:** Beginner  
**Status:** Completed / Practical Verification

## 1. Project Objective

Build a basic network using one Cisco 2911 router and two PCs connected directly to separate router interfaces.

Understand IPv4 addressing, subnetting, router interface configuration, default gateways, routing tables and communication between two different networks.

## 2. Network Topology

**Equipment:**
- 1 × Cisco 2911 Router (R1)
- 2 × PCs (PC1 and PC2)
- Ethernet connections
- Cisco Packet Tracer
- No switches used

## 3. IP Addressing Plan

| Device | Interface | IP Address | Subnet Mask |
|---|---|---|---|
| R1 | G0/0 | 192.168.20.1 | 255.255.255.0 |
| R1 | G0/1 | 192.168.10.1 | 255.255.255.0 |
| PC1 | Ethernet | 192.168.10.10 | 255.255.255.0 |
| PC2 | Ethernet | 192.168.20.10 | 255.255.255.0 |

### Default Gateways
- PC1: 192.168.10.1
- PC2: 192.168.20.1

## 4. Router Configuration

```cisco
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

| Command | Purpose |
|---|---|
| show ip interface brief | Check interface IPs and status |
| show ip route | View routing table |
| ipconfig | Check PC IP configuration |
| ping | Test connectivity |
| tracert | Trace network path |

## 6. Routing Table – Key Findings

The router automatically identifies directly connected networks.

```text
C 192.168.20.0/24
L 192.168.20.1/32

C 192.168.10.0/24
L 192.168.10.1/32
```

- C = Connected network
- L = Router's own interface IP

## 7. Network Testing

- Both router interfaces configured.
- Both interfaces verified up/up.
- PC1 can ping its default gateway.
- PC2 can ping its default gateway.
- PC1 can ping PC2.
- PC2 can ping PC1.
- Routing table verified.
- Traceroute tested.

## 8. Key Networking Concepts Learned

1. IPv4 addressing and subnet masks.
2. Private IP addresses and network separation.
3. Default gateway functionality.
4. Router interfaces and no shutdown.
5. Inter-network communication.
6. Connected routes (C) and Local routes (L).
7. Basic network troubleshooting.
8. Understanding the router's routing table.

## 9. Security & Network Design Understanding

Separate IP networks can be used for different departments, such as IT and Finance.

Network segmentation helps organize and isolate traffic. Additional security controls, such as ACLs or firewall rules, are needed to control communication between networks.

## 10. Project Conclusion

Successfully configured a basic two-network environment using one Cisco 2911 router and two PCs without switches.

Understood how a router forwards traffic between directly connected networks and how default gateways allow devices to communicate outside their local subnet.

## 11. Tools Used

- Cisco Packet Tracer

**Author:** Networking & IT Support Engineer  
**Portfolio:** Networking Home Labs  
**Project:** 01
**Author:** Networking & IT Support Engineer  
**Portfolio:** Networking Home Labs
