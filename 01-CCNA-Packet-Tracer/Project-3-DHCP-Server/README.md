
DHCP Server Configuration
Cisco Packet Tracer | Router 2911 • Switch 2960 • 2 PCs
1. Objective
Configure a Cisco 2911 router to provide Dynamic Host Configuration Protocol (DHCP) services to client PCs on a single LAN. The router supplies IP addresses, subnet mask, default gateway, and DNS information automatically.
2. Lab topology
Devices used: 1 × Cisco 2911 router (R1), 1 × Cisco 2960 Layer 2 switch, and 2 × PCs (PC1 and PC2). The planned third PC was not added; the completed lab and test results therefore cover two DHCP clients.
Connection	Interface
R1 to Switch	R1 GigabitEthernet0/0 → Switch GigabitEthernet0/1
PC1 to Switch	PC1 → Switch FastEthernet0/1
PC2 to Switch	PC2 → Switch FastEthernet0/2

3. IP addressing plan
Parameter	Configuration
LAN network	192.168.40.0/24
Subnet mask	255.255.255.0
Router LAN interface / default gateway	192.168.40.1
Excluded / reserved range	192.168.40.1 – 192.168.40.20
DHCP pool name	OFFICE-LAN
DHCP client range available	192.168.40.21 – 192.168.40.254
DNS server supplied by DHCP	8.8.8.8

4. Router configuration
Configure the router LAN interface:
enable
configure terminal
interface gigabitEthernet 0/0
ip address 192.168.40.1 255.255.255.0
no shutdown
exit
Exclude the reserved addresses and create the DHCP pool:
ip dhcp excluded-address 192.168.40.1 192.168.40.20
ip dhcp pool OFFICE-LAN
network 192.168.40.0 255.255.255.0
default-router 192.168.40.1
dns-server 8.8.8.8
exit
The router interface was verified with show ip interface brief and reported GigabitEthernet0/0 as up/up with address 192.168.40.1.
5. DHCP client configuration
On each PC, open Desktop → IP Configuration and select DHCP. Both PCs successfully received their network settings automatically.
Client	Assigned IP address	Subnet mask	Default gateway	DNS
PC1	192.168.40.21	255.255.255.0	192.168.40.1	8.8.8.8
PC2	192.168.40.22	255.255.255.0	192.168.40.1	8.8.8.8

6. Verification
The router DHCP binding table showed two automatic leases:
show ip dhcp binding

IP address       Client-ID/Hardware address   Type
192.168.40.21    000B.BED2.EA7E                Automatic
192.168.40.22    0001.C79C.DE81                Automatic
The router DHCP pool was also checked with show ip dhcp pool. It showed pool OFFICE-LAN, 254 total addresses, and 2 clients were subsequently leased.
Note: The initial Packet Tracer pool display showed 'Excluded addresses: 1' even though the running configuration confirmed the full excluded-address command for .1 through .20. The actual client leases began at .21 and .22, confirming that the reserved range was respected in this lab.
7. Connectivity test results
Test	Result
PC1 → Router (192.168.40.1)	PASS
PC2 → Router (192.168.40.1)	PASS
PC1 → PC2 (192.168.40.22)	PASS
PC2 → PC1 (192.168.40.21)	PASS

8. Commands used for verification
show ip interface brief
show ip dhcp pool
show ip dhcp binding
show running-config | include dhcp
9. Learning outcomes
•	Configured a router LAN interface with a static IPv4 address.
•	Created a DHCP pool and defined its network, default gateway, and DNS server.
•	Excluded a reserved IP address range from DHCP allocation.
•	Configured PCs to obtain IPv4 settings automatically.
•	Verified DHCP leases and tested end-to-end LAN connectivity.
10. Conclusion
The DHCP server lab was completed successfully. Router R1 dynamically assigned 192.168.40.21 to PC1 and 192.168.40.22 to PC2. Both clients reached the router and communicated with each other successfully. All four connectivity tests passed.
