# B Default Settings and Specifications

> Source: `Netgear-GS510TPP/GS510TPP_UserManual_EN.pdf` (pages 486-506)
> Model: GS510TPP (8-Port Gigabit PoE+ Smart Switch, 190W)

---

486B
BDefault Settings and Specifications
This appendix contains the following sections:
•Access default set tings for the switch device UI
•System fe atures default set tings
•Switching fe atures default set tings
•Routing and multicast fe atures default set tings
•QoS fe atures default set tings
•Security fe atures default set tings
•Monitoring fe atures default set tings
•Hardwar e technical specifica tions
Note: Settings that you cannot change in the device UI are not included in 
the tables in this appendix but might be included in the data sheet, which you can download by visiting 
netge ar.com/suppor t/download .

 Default Settings and Specifications Access default settings for the switch 
device UI
The following table describes the default settings for access to the switch device UI.
Table 102. Default settings for access to the switch device UI 
Feature Default
Management mode Directly Connected To Web Browser Interface
(Local LAN Only)
IP address 192.168.0.239
Subnet mask 255.255.255.0
Default gateway 192.168.0.254
Management VLAN ID 1
Protocol DHCP (client enabled)
User name admin
Password password (with lower case p)Upon first login, the admin user must set a new password.
Minimum length for password Eight characters
Encryption type for the password SHA512
IPv6 network global configuration Enabled
IPv6 address auto configuration Disabled
DHCPv6 Disabled
System features default settings
The following table describes the default settings for the system features that you can 
configure.
Table 103. System features default settings 
Feature Name/Setting Default
Time, Global
Clock source SNTP
SNTP client mode Unicast

 Default Settings and Specifications Port 123
Source interface VLAN 1
Unicast poll interval 6
Broadcast poll interval 6
Unicast poll timeout 5
Unicast poll retry 1
Offset hours 0
Offset minutes 0
Time, SNTP Server
Server type DNS (for each default server)
Address time-a.netgear.com
time-b.netgear.com
0.openwrt.pool.ntp.org
Note: Other servers might be default servers.
Port 123 (for each default server)
Priority 1 (for each default server)
Version 4 (for each default server)
Time, Daylight Saving
Daylight saving Disabled
Denial of Service
Auto-DoS Configuration Disabled
Denial of Service minimum TCP header size 20
Denial of Service ICMPv4 Disabled
Denial of Service maximum ICMPv4 packet size 512 (if maximum ICMPv4 packet size is enabled)
Denial of Service ICMPv6 Disabled
Denial of Service maximum ICMPv6 packet size 512 (if maximum ICMPv6 packet size is enabled)
Denial of Service first fragment Disabled
Denial of Service ICMP fragment Disabled
Denial of Service SIP=DIP Disabled
Denial of Service SMAC=DMAC DisabledTable 103. System features default settings (continued)
Feature Name/Setting Default

 Default Settings and Specifications Denial of Service TCP FIN & URG & PSH Disabled
Denial of Service TCP Flag & Sequence Disabled
Denial of Service TCP fragment Disabled
Denial of Service TCP offset Disabled
Denial of Service TCP Port Disabled
Denial of Service TCP SYN Disabled
Denial of Service TCP SYN & FIN Disabled
Denial of Service UDP port Disabled
DNS
DNS status Enabled
DNS server 8.8.8.8
Note: Another server might be the default server.
Switch Discovery
UPnP Administrative Mode Enabled
Green Ethernet, Global
Auto Power Down mode Disabled
EEE mode Disabled
Green Ethernet, Interface
Auto Power Down mode Disabled
EEE mode Disabled
Green Ethernet LPI History
Sampling interval 3600
Maximum samples to keep 168
Green Ethernet Detail
Energy Detect Admin Mode Disabled (for all interfaces)
EEE Admin Mode Disabled (for all interfaces)
EEE Transmit Idle Time 600
EEE Transmit Wake Time 17Table 103. System features default settings (continued)
Feature Name/Setting Default

 Default Settings and Specifications PoE Configuration
System usage threshold 95
Power management mode Dynamic
PoE traps Enabled
PoE Port Configuration
Port power Enabled
Port priority Low
Power mode 802.3at
Power limit type User
Power limit (W) 30.00
Detection type IEEE 802
Timer schedule None configured, none assigned
SNMPv1/v2
Community configuration None
Trap configuration None
SNMPv1/v2 Trap Flags
Authentication Enabled
Link up/down Enabled
Spanning tree Enabled
ACL Disabled
PoE Enabled
SNMPv3
User name admin
SNMPv3 access mode Read/Write
Authentication protocol SHA512
Authentication key password
Encryption protocol AES128
Encryption key passwordTable 103. System features default settings (continued)
Feature Name/Setting Default

 Default Settings and Specifications LLDP, Global
TLV advertised interval 30
Hold multiplier 4
Reinitializing delay 2
Transmit delay 5
LLDP, Interface
Admin Status TX and Rx
Management IP address Auto Advertise
Notification Disabled
Optional TLVs Enabled
LLDP-MED, Global
Fast start duration 3
LLDP-MED, Interface
LLDP-MED status Enabled
Notification Enabled
Transmit optional TLVs, MED capabilities Enabled
Transmit optional TLVs, Network policy Enabled
DHCP L2 Relay, Global
Admin mode Enabled
DHCP L2 Relay, Interface
Admin mode Disabled
82 Option Trust mode Disabled
DHCP Snooping, Global
DHCP snooping mode Disabled
MAC address validation Enabled
DHCP Snooping, Interface
Trust mode Disabled
Invalid packets Disabled
Rate limits NoneTable 103. System features default settings (continued)
Feature Name/Setting Default

 Default Settings and Specifications Switching features default settings
The following table describes the default settings for the switching features that you can 
configure. Burst interval N/A
DHCP Snooping, Persistent Configuration
Store Local
Remote IP address None
Remote file name None
Write delay 300
Dynamic ARP Inspection, Global
Validate source MAC Disabled
Validate destination MAC Disabled
Validate IP Disabled
Dynamic ARP Inspection, VLAN
Admin mode Disabled
Invalid packets Enabled
ARP ACL name None
Static flag Disabled
Dynamic ARP Inspection, Interface
Trust mode Disabled
Rate limit (pps) 15
Burst interval (secs) 1
Table 104. Switching features default settings 
Feature Name/Setting Default
Ports
Admin mode Enabled
Autonegotiation EnabledTable 103. System features default settings (continued)
Feature Name/Setting Default

 Default Settings and Specifications Speed Auto
Duplex mode Auto
Link trap Enabled
Frame size 1500
Flow control Disabled
LAGs
Admin mode Enabled
Hash mode 3 Src/Dest MAC, VLAN, EType, incoming port
STP mode Enabled
Link trap Enabled
LAG type Static
LACP Configuration
LACP System Priority 32768
LACP Port Priority
LACP priority 128
Timeout Long
VLANs, Global
Internal VLAN allocation base 1 to 4093
Default VLANs 1, Default (All ports are members)
4088, Auto-VoIP (no ports are members)
4089, Auto-Video (no ports are members)
Port PVIDs, Interface
PVID 1
VLAN member 1
VLAN tag None
Acceptable Frame Admit All
Ingress filtering Disabled
Port priority 0
Voice VLAN, Global
Admin mode DisabledTable 104. Switching features default settings (continued)
Feature Name/Setting Default

 Default Settings and Specifications Voice VLAN, Interface
Interface mode Disabled
Value 0
Cos override mode Disabled
Authentication mode Enabled
DSCP value 0
GVRP, Global
GVRP mode Disabled
GVRP, Interface
GVRP mode Disabled
Join timer 20
Leave timer 60
Leave All timer 1000
Auto-VoIP Protocol-Based, Global
Prioritization type Traffic Class
Class value 7
Auto-VoIP Protocol-Based, Interface
Auto-VoIP mode Disabled
Auto-VoIP OUI-Based, Global
Auto-VoIP VLAN ID 4088
OUI-based priority 7
Auto-VoIP OUI-based, Interface
Auto-VoIP mode DisabledTable 104. Switching features default settings (continued)
Feature Name/Setting Default

 Default Settings and Specifications OUI table 00:01:E3 SIEMENS
00:03:6B CISCO1
00:12:43 CISCO2
00:0F:E2 H3C
00:60:B9 NITSUKO
00:D0:1E PINTEL
00:E0:75 VERILINK
00:E0:BB 3COM
00:04:0D A VAYA1
00:1B:4F A VAYA2
00:04:13 SNOM
STP, Global
Spanning tree state Enabled
STP operation mode RSTP
Configuration name MAC address
Configuration revision level 0
Forwarding of BPDUs while STP is disabled Disabled
CST, Global
Bridge priority 32768
Bridge maximum age 20
Bridge forward delay 15
Spanning tree maximum hops 20
CST, Interface
STP status Enabled
Fast link Disabled
BPDU forwarding Disabled
Auto edge Enabled
Path cost 0
Priority 128
External port path cost 0
MST, Global
MST ID 0
Priority 32768Table 104. Switching features default settings (continued)
Feature Name/Setting Default

 Default Settings and Specifications VLAN ID 1, 4088-4089
Auto-Video Configuration
Auto-Video status Disabled
IGMP Snooping, Global
IGMP snooping status Disabled
Validate IGMP IP header Enabled
IGMP Snooping, Interface
Admin mode Disabled
Host timeout 260
Maximum response time 10
Mrouter timeout 0
Fast leave mode Disabled
IGMP Snooping, VLAN
VLAN ID 1, 4088, 4089
Admin mode Disabled
Fast leave mode Disabled
Host timeout 260
Maximum response time 10
Mrouter timeout 0
Report suppression mode Disabled
Query mode Disabled
Query interval 60
IGMP Snooping, Multicast Router, Interface
Multicast router Disabled
IGMP Snooping, Querier, Global
Querier admin mode Disabled
Snooping querier address None
IGMP version 2
Query interval 60Table 104. Switching features default settings (continued)
Feature Name/Setting Default

 Default Settings and Specifications Querier expiry interval 125
IGMP Snooping, Querier, VLAN
VLAN ID None
Querier Election Participate mode Disabled
Querier VLAN address None
MLD Snooping, Global
MLD snooping admin mode Disabled
MLD Snooping, Interface
Admin mode Disabled
Membership interval 260
Maximum response time 10
Expiration time 0
Fast leave Disabled
MLD Snooping, Multicast Router, Interface
Multicast router Disabled
MLD Snooping, Querier, Global
Querier admin mode Disabled
Querier address None
Query interval 60
Querier expiry interval 60
MVR, Global
MVR running Disabled
MVR multicast VLAN 1
MVR global query response time 5
MVR mode Compatible
MVR, Interface
Admin mode Disabled
Type None
Immediate leave DisabledTable 104. Switching features default settings (continued)
Feature Name/Setting Default

 Default Settings and Specifications Routing and multicast features default 
settings
The following table describes the default settings for the routing and multicast features that 
you can configure.Address Table
Address aging timeout 300
 L2 Loop Protection Configuration, Global
Admin mode Disabled
TLV Advertised Interval 5
Max PDU Receive 1
Recovery Timer 0
 L2 Loop Protection Configuration, Interface
Keep alive Disabled
RX action Disabled
Table 105. Routing and multicast features default settings 
Feature Name/Setting Default
IP, Global
Routing mode Disabled
ICMP redirects Disabled
IPv6, Global Configuration
IPv6 unicast routing Disabled
Hop limit 64
ICMPv6 rate limit error interval 1000
ICMPv6 rate limit burst size 100Table 104. Switching features default settings (continued)
Feature Name/Setting Default

 Default Settings and Specifications IPv6, VLAN Configuration
IPv6 VLAN An IPv6 VLAN configuration is automatically added 
after you add a routing VLAN, but the IPv6 mode is disabled for the routing VLAN.
IPv6 mode Disabled
DHCPv6 client mode Disabled
Stateless Address AutoConfig mode Disabled
Admin mode Enabled
MTU 1500
Duplicate address detection transmits 1
Life time interval 1800
Adv NS interval 0
Adv reachable interval 0
Adv interval 600
Adv managed config flag Disabled
Adv other config flag Disabled
Router preference Medium
Adv suppress flag Disabled
Destination unreachables Enabled
IPv6, Prefix Configuration
IPv6 prefix None configured
IPv6, Static Route Configuration
IPv6 route None configured
IPv6, Route Preference
Static 1
ARP, Global
Age time 1200
Response time 1
Retries 4Table 105. Routing and multicast features default settings (continued)
Feature Name/Setting Default

 Default Settings and Specifications QoS features default settings
The following table describes the default settings for the QoS features that you can configure. Cache size 479
Dynamic renewal Enabled
Table 106. QoS features default settings 
Feature Name/Setting Default
CoS, Global
Global trust mode 802.1p
CoS, Interface
Interface trust mode 802.1p
Interface shaping rate 0
CoS, Interface Queue
Queue ID 0
Minimum bandwidth 0
Scheduler type Weighted
Queue management type Taildrop
CoS, 802.1p Queue Mapping
802.1p priority (802.1p -> queue) 0 -> 1
1 -> 0
2 -> 0
3 -> 1
4 -> 2
5 -> 2
6 -> 3
7 -> 3
CoS, DSDCP to Queue Mapping
See the device UITable 105. Routing and multicast features default settings (continued)
Feature Name/Setting Default

 Default Settings and Specifications Security features default settings
The following table describes the default settings for the security features that you can 
configure.DiffServ, Global
No default classes, policies, and services configured
DiffServ admin mode Enabled
Table 107. Security features default settings 
Feature Name/Setting Default
Management Security, User Password
Encryption type SHA512
Password minimum length 8
Lockout attempts 5
Unlock time 5
Unlock timer mode Enabled
Management Security, RADIUS, Global
No RADIUS servers configured
Maximum number of retransmits 4
Timeout duration 5
Accounting mode Disabled
Management Security, TACAS+, Global
No TACACS+ servers configured
Connection timeout 5
Management Security, Authentication List
httpList Option 1 is Local, options 2 through 4 are N/A
httpsList Option 1 is Local, options 2 through 4 are N/A
dot1xList Disabled
Access, HTTP
HTTP access EnabledTable 106. QoS features default settings (continued)
Feature Name/Setting Default

 Default Settings and Specifications HTTP session soft timeout (minutes) 15
HTTP session hard timeout (hours) 24
Maximum number of HTTP sessions 4
Access, HTTPS
HTTPS access Disabled
HTTPS port 443
HTTPS session soft timeout (minutes) 15
HTTPS session hard timeout (hours) 24
Maximum number of HTTPS sessions 4
Access, Access Control, Access Profile
No access profile configured
Port Authentication, 802.1X, Global
Port-based authentication state Disabled
VLAN assignment mode Disabled
Dynamic VLAN Creation mode Disabled
EAPOL flood mode Disabled
Port Authentication, 802.1X, Interface
Port control Auto
Guest VLAN ID 0
Guest VLAN Period 90
Unauthenticated VLAN ID 0
Periodic reauthentication Disabled
Reauthentication period 3600
Quiet period 60
Resending EAP 30
Maximum EAP requests 2
Supplicant timeout 30
Server timeout 30
Traffic Control, MAC Filter
No MAC filters configuredTable 107. Security features default settings (continued)
Feature Name/Setting Default

 Default Settings and Specifications Traffic Control, Storm Control, Global
Ingress control mode Disabled
Traffic Control, Storm Control, Interfaces
Status Disabled
Threshold 5
Control action None
Traffic Control, Port Security, Global
Port security mode Disabled
Traffic Control, Port Security, Interface
Port security Disabled
Maximum learned MAC addresses 4096
Maximum static MAC addresses 48
Enable violation shutdown No
Enable violation traps No
Protected Port
None configured
Private VLANs
None configured
All VLANs in General port VLAN mode
ACL
Total number of supported ACLs 100. This total number applies to all MAC ACLs, 
IPv4 ACLs, and IPv6 ACLs together.
MAC ACLs None configured
IP ACLs None configured
IPv6 ACLs None configuredTable 107. Security features default settings (continued)
Feature Name/Setting Default

 Default Settings and Specifications Monitoring features default settings
The following table describes the default settings for the monitoring features that you can 
configure.
Table 108. Monitoring features default settings 
Feature Default
Logs, Memory Log
Admin status Enabled
Behavior Wrap
Severity filter Informational
Logs, FLASH Log
Admin status Disabled
Severity filter Alert
Logs to be displayed Current logs
Logs, Server Log
Admin status Disabled
Local UDP port 514
Mirroring, Global
Admin mode False
Destination port None
Mirroring, Interface
Direction None

 Default Settings and Specifications Hardware technical specifications
The following table describes the main hardware technical specifications.
For additional hardware specifications, see the data sheet, which you can download by 
visiting netge ar.com/suppor t/download/ .
Table 109. Hardware technical specifications 
Feature Descriptions
Network interfaces Eight 10/100/1000BASE-T RJ-45 PoE+ copper ports
Two dedicated 100/1000BASE-X fiber SFP ports
PoE+ power budget 190W
Maximum power 
consumption225W with PoE
12.5W without PoE
Dimensions (W x D x H) 12.9 x 6.7 x 1.7 in.
(328 x 169 x 43 mm
Weight 4.03 lb (1.83 kg)
Operating temperature 32º to 122ºF (0° to 50°C)
Operating humidity 90% maximum relative humidity, noncondensing
Maximum operating altitude 10,000 ft (3,000 m)
Storage temperature –4° to 158°F (–20º to 70ºC)
Storage humidity 95% maximum relative humidity, noncondensing
Maximum storage altitude 10,000 ft (3,000 m)
Electromagnetic certifications and compliance CE: EN 55032:2012+AC:2013/CISPR 32:2012, EN 61000-3-2:2014,
Class A, EN 61000-3-3:2013, EN 55024:2010
VCCI: VCCI-CISPR 32:2016, Class A
RCM: AS/NZS CISPR 32:2013 Class A
CCC: GB4943.1-2011; YD/T993-1998; GB/T9254-2008 (Class A)
FCC: 47 CFR FCC Part 15, Class A, ANSI C63.4:2014
ISED: ICES-003:2016 Issue 6, Class A, ANSI C63.4:2014
BSMI: CNS 13438 Class A

 Default Settings and Specifications Safety certifications CB report / certificate IEC 60950-1:2005 (ed.2) + A1:2009 + A2:2013
UL listed (UL 1950)/cUL IEC 950/EN 60950
CE LVD: EN 60950-1: 2006 + A11:2009 + A1:2010 + A12:2011 + A2:2013
RCM (AS/NZS) 60950.1:2015
CCC (China Compulsory Certificate): GB4943.1-2011; YD/T993-1998;
GB/T9254-2008 (Class A)
BSMI: CNS 14336-1Table 109. Hardware technical specifications (continued)
Feature Descriptions