
# Project 3 – DHCP Server Configuration

*Cisco Packet Tracer | Router 2911 • Switch 2960 • 2 PCs*

# 1. Objective

Configure a Cisco 2911 router as a DHCP server to automatically assign IP addresses, subnet masks, default gateways, and DNS server information to client PCs on a single LAN.

# 2. Lab Topology

**Devices Used:**
- 1 × Cisco 2911 Router (R1)
- 1 × Cisco 2960 Switch
- 2 × PCs (PC1 and PC2)

**Network Connections**

| Connection | Interface |
|---|---|
| Router to Switch | R1 GigabitEthernet0/0 → Switch GigabitEthernet0/1 |
| PC1 to Switch | PC1 → Switch FastEthernet0/1 |
| PC2 to Switch | PC2 → Switch FastEthernet0/2 |

**Topology Screenshot:**

[Insert Packet Tracer topology screenshot]

# 3. IP Addressing Plan

| Parameter | Configuration |
|---|---|
| LAN Network | 192.168.40.0/24 |
| Subnet Mask | 255.255.255.0 |
| Router Interface | 192.168.40.1 |
| Default Gateway | 192.168.40.1 |
| DHCP Pool Name | OFFICE-LAN |
| Excluded IP Range | 192.168.40.1–192.168.40.20 |
| DHCP Allocation Range | 192.168.40.21–192.168.40.254 |
| DNS Server | 8.8.8.8 |

# 4. Router Configuration

## Step 1 – Configure Router LAN Interface

```cisco
enable
configure terminal
interface gigabitEthernet 0/0
ip address 192.168.40.1 255.255.255.0
no shutdown
exit
```

## Step 2 – Exclude Reserved IP Addresses

```cisco
ip dhcp excluded-address 192.168.40.1 192.168.40.20
```

## Step 3 – Create DHCP Pool

```cisco
ip dhcp pool OFFICE-LAN
network 192.168.40.0 255.255.255.0
default-router 192.168.40.1
dns-server 8.8.8.8
exit
```

**Configuration Screenshots:**

[Insert router interface and DHCP configuration screenshots]

# 5. DHCP Client Configuration

On each PC:

1. Open Desktop.
2. Select IP Configuration.
3. Select DHCP.
4. Verify automatically assigned network settings.

**DHCP Allocation Results**

| Device | Assigned IP | Subnet Mask | Gateway | DNS |
|---|---|---|---|---|
| PC1 | 192.168.40.21 | 255.255.255.0 | 192.168.40.1 | 8.8.8.8 |
| PC2 | 192.168.40.22 | 255.255.255.0 | 192.168.40.1 | 8.8.8.8 |

# 6. DHCP Verification

## Step 1 – Verify Router Interface

```cisco
show ip interface brief
```

Expected result:

GigabitEthernet0/0 – 192.168.40.1 – up/up

## Step 2 – Verify DHCP Pool

```cisco
show ip dhcp pool
```

Pool name: OFFICE-LAN

Total addresses: 254

## Step 3 – Verify DHCP Bindings

```cisco
show ip dhcp binding
```

Actual DHCP leases:

| IP Address | Client MAC / Client ID | Type |
|---|---|---|
| 192.168.40.21 | 000B.BED2.EA7E | Automatic |
| 192.168.40.22 | 0001.C79C.DE81 | Automatic |

## Step 4 – Verify DHCP Configuration

```cisco
show running-config | include dhcp
```

**Verification Screenshots:**

[Insert DHCP pool, binding and running configuration screenshots]

# 7. Connectivity Test Results

| Test | Result |
|---|---|
| PC1 → Router (192.168.40.1) | PASS |
| PC2 → Router (192.168.40.1) | PASS |
| PC1 → PC2 (192.168.40.22) | PASS |
| PC2 → PC1 (192.168.40.21) | PASS |

All four connectivity tests were successful.

**Connectivity Test Screenshot:**

[Insert PC command prompt ping screenshots]

# 8. Commands Used for Verification

```cisco
show ip interface brief
show ip dhcp pool
show ip dhcp binding
show running-config | include dhcp
```

# 9. Learning Outcomes

- Configured a Cisco router as a DHCP server.
- Configured router LAN interface addressing.
- Created and managed a DHCP address pool.
- Configured excluded IP address ranges.
- Assigned IP addresses dynamically to client PCs.
- Distributed default gateway and DNS information.
- Verified DHCP bindings and client connectivity.
- Performed basic network troubleshooting.

# 10. Conclusion

The DHCP server configuration was completed successfully using a Cisco 2911 router and Cisco 2960 switch.

Both client PCs received their IPv4 configurations automatically from the router. DHCP bindings were verified, and all four connectivity tests passed.

The lab successfully demonstrated dynamic IP address allocation and basic DHCP server management.

**Project Status:** COMPLETED AND TESTED

---

**GitHub Project:** Project-3-DHCP-Server

**Files:**
- README.md
- Project-3-DHCP-Server.docx
- DHCP-Server.pkt
- screenshots/
