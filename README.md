========================================
BGP (eBGP) CONFIGURATION
CISCO PACKET TRACER
========================================

TOPOLOGY
PC1 ---- R1 (AS 65001) ---- R2 (AS 65002) ---- PC2

========================================
IP ADDRESSING
========================================
PC1 : DHCP / Static (192.168.1.10/24)
PC2 : DHCP / Static (192.168.2.10/24)

R1 G0/0 : 192.168.1.1/24
R1 G0/1 : 10.10.10.1/30

R2 G0/0 : 10.10.10.2/30
R2 G0/1 : 192.168.2.1/24

========================================
ROUTER 1 CONFIGURATION (AS 65001)
========================================
enable
configure terminal
hostname R1

interface g0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
exit

interface g0/1
 ip address 10.10.10.1 255.255.255.252
 no shutdown
exit

router bgp 65001
 neighbor 10.10.10.2 remote-as 65002
 network 192.168.1.0 mask 255.255.255.0
exit

end
write memory

========================================
ROUTER 2 CONFIGURATION (AS 65002)
========================================
enable
configure terminal
hostname R2

interface g0/0
 ip address 10.10.10.2 255.255.255.252
 no shutdown
exit

interface g0/1
 ip address 192.168.2.1 255.255.255.0
 no shutdown
exit

router bgp 65002
 neighbor 10.10.10.1 remote-as 65001
 network 192.168.2.0 mask 255.255.255.0
exit

end
write memory

========================================
PC CONFIGURATION
========================================
PC1 :
 IP Address      : 192.168.1.10
 Subnet Mask     : 255.255.255.0
 Default Gateway : 192.168.1.1

PC2 :
 IP Address      : 192.168.2.10
 Subnet Mask     : 255.255.255.0
 Default Gateway : 192.168.2.1

========================================
VERIFICATION
========================================
R1# show ip bgp
R1# show ip bgp summary

R2# show ip bgp
R2# show ip bgp summary

========================================
TESTING
========================================
PC1> ping 192.168.2.10
