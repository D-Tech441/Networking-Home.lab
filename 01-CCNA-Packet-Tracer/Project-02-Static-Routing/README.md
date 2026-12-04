# Project 02 – Static Routing Between Two Routers

## Project Information
- **Category:** Cisco Networking / Network Fundamentals
- **Platform:** Cisco Packet Tracer
- **Level:** Beginner
- **Status:** Successfully Completed

## 1. Project Objective
Build a network connecting two separate LANs through two Cisco routers.

Configure IP addressing, router interfaces, and static routes to enable communication between devices on different networks.

## 2. Network Topology
PC1 → R1 → R2 → PC2

**Network Segments:**
- IT Department: `192.168.10.0/24`
- Router Transit Network: `10.0.0.0/30`
- Finance Department: `192.168.20.0/24`

**Equipment Used:**
- 2 × Cisco 2911 Routers (R1 and R2)
- 2 × PCs (PC1 and PC2)
- Ethernet cables
- Cisco Packet Tracer
- No switches used

## 3. IP Addressing Plan

| Device | Interface | IP Address | Subnet Mask |
|---|---|---|---|
| PC1 | FastEthernet0 | 192.168.10.10 | 255.255.255.0 |
| R1 | G0/0 | 192.168.10.1 | 255.255.255.0 |
| R1 | G0/1 | 10.0.0.1 | 255.255.255.252 |
| R2 | G0/1 | 10.0.0.2 | 255.255.255.252 |
| R2 | G0/2 | 192.168.20.1 | 255.255.255.0 |
| PC2 | FastEthernet0 | 192.168.20.10 | 255.255.255.0 |

**Default Gateways:**
- PC1: `192.168.10.1`
- PC2: `192.168.20.1`

## 4. Static Routing Configuration

### R1 – Route to Finance Network

```bash
enable
configure terminal
ip route 192.168.20.0 255.255.255.0 10.0.0.2
end
write memory
```

### R2 – Route to IT Network

```bash
enable
configure terminal
ip route 192.168.10.0 255.255.255.0 10.0.0.1
end
write memory
```

## 5. Verification Commands

```bash
show ip interface brief
show ip route
show running-config
```

Connectivity tests:
```bash
ping 10.0.0.1
ping 192.168.20.10
ping 192.168.10.10
```

## 6. Routing Table Findings

**R1**
```text
C 10.0.0.0/30
C 192.168.10.0/24
S 192.168.20.0/24 via 10.0.0.2
```

**R2**
```text
C 10.0.0.0/30
C 192.168.20.0/24
S 192.168.10.0/24 via 10.0.0.1
```

Route classifications:
- C = Connected route
- L = Local route
- S = Static route

## 7. Troubleshooting Experience

During configuration, the Finance LAN was initially assigned to the wrong router interface.

The correct physical interface was identified as GigabitEthernet0/2.

**Resolution:**
- Identified the correct physical interface.
- Removed the duplicate IP configuration from G0/0.
- Configured `192.168.20.1/24` on G0/2.
- Verified interface status using `show ip interface brief`.

## 8. Key Learning Outcomes
- Configuring two Cisco routers.
- Configuring LAN and transit networks.
- Understanding /30 subnetting.
- Understanding next-hop addresses.
- Configuring static routes.
- Reading routing tables.
- Troubleshooting physical and logical connectivity.
- Testing end-to-end communication.

## 9. Testing Results
- ✅ Router-to-router connectivity
- ✅ PC1 to default gateway
- ✅PC2 to default gateway
- ✅ PC1 to PC2 communication
- ✅ PC2 to PC1 communication
- ✅ Static routing verification

## 10. Project Conclusion
Successfully implemented static routing between two separate LAN networks using two Cisco routers.

Both PCs communicated successfully across the routers after configuring static routes in both directions.

The project demonstrated how routers use routing tables and next-hop addresses to forward packets between remote networks.

## 11. Project Files
- `Documentation/` – Original project documentation (.docx)
- `Packet-Tracer/` – Original Packet Tracer topology (.pkt) and screenshot (.png)
