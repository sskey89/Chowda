# 4 Configure Routing

> Source: `Netgear-GS510TPP/GS510TPP_UserManual_EN.pdf` (pages 232-268)
> Model: GS510TPP (8-Port Gigabit PoE+ Smart Switch, 190W)

---

2324
4Configure Routing
This chapter contains the following sections.
•Routing concepts
•Configur e the r outing mode
•Configur e IPv6 r outing
•Configur e VLAN r outing
•Configur e router discovery for a VLAN r outing interface
•Manage r outes and view the r outing table
•Configur e Addr ess R esolution P rotocol

Configure Routing Routing concepts
The switch supports IP routing. When a packet enters the switch, the switch checks the 
destination MAC address to determine if it matches any of the configured routing interfaces. If it does, the switch searches the host table for a matching destination IP address. If a matching entry is found, the packet is routed to the host. If no matching entry is found, the switch performs a longest prefix match on the destination IP address. If a matching entry is found, the packet is routed to the next hop. If no matching entry is found, the packet is routed to the next hop that is specified in the default route. If no default route exists, the packet is are dropped.
The routing table can include static entries that you added manually. The host table can 
include static entries that were manually added and entries that were dynamically added through ARP.
Configure the routing mode
For information about how to configure the routing mode and display IP routing data, see the following sections:
•Manage the global IPv4 r outing set tings on page 233
•View the IP r outing sta tistics on page 234
Manage the global IPv4 routing settings
You can enable routing and configure the routing settings for the switch. 
The switch allows routing through any of its interfaces only after you enable routing on the 
switch. Separately, you can enable routing on VLANs (see Configur e VLAN r outing on 
page 252).
To enable routing on the switch:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.
2. Launch a web browser.
3. In the address field of your web browser, enter the IP address of the switch.
If you do not know the IP address of the switch, see Access the switch on-network and 
connected to the Internet on page 17 or Access the switch of f-network and not 
connected to the Internet on page 22. 
The device UI login page displays.

Configure Routing . Enter one of the following passwords:
•Enter your device admin password.
•If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Routing > IP > IP Configuration .
The IP Configuration page displays.
7. Select the Routing Mode Enable radio button.
You must enable routing for the switch before you can route through any of the interfaces. 
Routing is also enabled or disabled per VLAN interface. 
The default value is Disable.
8. Select the ICMP Redirects Enable or Disable radio button.
The default is Disable. If you enable ICMP Redirects, the switch can forward ICMP 
Redirect messages.
9. Click the Apply button.
Your settings are saved. 
The following table describes the view-only IP configuration information displayed on the 
page. 
Table 59. Global IP status information 
Field Description
Default Time to Live The default value inserted into the Time-To-Live field of the IP header of 
datagrams originated by the switch, if a 
TTL value is not supplied by the 
transport layer protocol. The default value is 64. 
Maximum Next Hops The maximum number of hops supported by the switch. This is a compile-time 
constant. 
The default value is 1. 
View the IP routing statistics
You can view the IP routing statistics as specified in RFC 1213. 
To view the IP routing statistics:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is of
f-network using an Ethernet cable.
2. Launch a web browser .

Configure Routing . In the address field of your web browser, enter the IP address of the switch.
If you do not know the IP address of the switch, see Access the switch on-network and 
connected to the Internet on page 17 or Access the switch of f-network and not 
connected to the Internet on page 22. 
The device UI login page displays.
4. Enter one of the following passwords:
•Enter your device admin password.
•If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Routing> IP > Statistics .
The IP Statistics page displays.
The following table describes the view-only information displayed on the page.
Table 60. IP Statistics information 
Field Description
IpInReceives The total number of input datagrams received from interfaces, including 
those received in error.
IpInHdrErrors The number of input datagrams discarded due to errors in their IP headers, 
including bad checksums, version number mismatch, other format errors, time-to-live exceeded, errors discovered in processing their IP options, and so on.
IpInAddrErrors The number of input datagrams discarded because the IP address in their 
IP header’s destination field was not a valid address to be received at this entity. This count includes invalid addresses (for example, 0.0.0.0) and addresses of unsupported classes (Class E). For entities that are not IP gateways and therefore do not forward datagrams, this counter includes datagrams discarded because the destination address was not a local address.
IpForwDatagrams The number of input datagrams for which this entity was not their final IP 
destination, as a result of which an attempt was made to find a route to forward them to that final destination. In entities that do not act as IP gateways, this counter includes only those packets that were source-routed through this entity, and the source-route option processing was successful.
IpInUnknownProtos The number of locally addressed datagrams received successfully but 
discarded because of an unknown or unsupported protocol.
IpInDiscards The number of input IP datagrams for which no problems were encountered 
to prevent their continued processing, but that were discarded (for lack of buffer space). This counter does not include any datagrams discarded while awaiting re-assembly.

Configure Routing IpInDelivers The total number of input datagrams successfully delivered to IP user 
protocols (including ICMP).
IpOutRequests The total number of IP datagrams that local IP user protocols (including 
ICMP) supplied to IP in requests for transmission. This counter does not include any datagrams counted in ipForwDatagrams.
IpOutDiscards The number of output IP datagrams for which no problem was encountered 
to prevent their transmission to their destination, but that were discarded for reasons such as lack of buffer space. This counter would include datagrams counted in ipForwDatagrams if any such packets met this (discretionary) discard criterion.
IpOutNoRoutes The number of IP datagrams discarded because no route could be found to 
transmit them to their destination. This counter includes any packets counted in ipForwDatagrams that meet this no-route criterion. This includes any datagrams that a host cannot route because all of its default gateways are down.
IpReasmTimeout The maximum number of seconds for which received fragments are held 
while they are awaiting reassembly at this entity.
IpReasmReqds The number of IP fragments received that were reassembled at this entity.
IpReasmOKs The number of IP datagrams successfully reassembled.
IpReasmFails The number of failures detected by the IP reassembly algorithm (for 
whatever reason: timed out, errors, and so on). This is not necessarily a count of discarded IP fragments since some algorithms can lose track of the number of fragments by combining them as they are received.
IpFragOKs The number of IP datagrams that were fragmented at this entity.
IpFragFails The number of IP datagrams that were discarded because they needed to 
be fragmented at this entity but could not be, for reasons such as their Don't Fragment flag was set.
IpFragCreates The number of IP datagram fragments that were generated as a result of 
fragmentation at this entity.
IpRoutingDiscards The number of routing entries that were discarded even though they were 
valid. One possible reason for discarding such an entry could be to free up buffer space for other routing entries.
IcmpInMsgs The total number of ICMP messages that the entity received. This counter 
includes all those counted by icmpInErrors.
IcmpInErrors The number of ICMP messages that the entity received but determined as 
having ICMP-specific errors (bad ICMP checksums, bad length, and so on).
IcmpInDestUnreachs The number of ICMP destination unreachable messages received.
IcmpInTimeExcds The number of ICMP time exceeded messages received.
IcmpInParmProbs The number of ICMP parameter problem messages received.Table 60. IP Statistics information (continued)
Field Description

Configure Routing IcmpInSrcQuenchs The number of ICMP source quench messages received.
IcmpInRedirects The number of ICMP redirect messages received.
IcmpInEchos The number of ICMP echo (request) messages received.
IcmpInEchoReps The number of ICMP echo reply messages received.
IcmpInTimestamps The number of ICMP timestamp (request) messages received.
IcmpInTimestampReps The number of ICMP timestamp reply messages received.
IcmpInAddrMasks The number of ICMP address mask request messages received.
IcmpInAddrMaskReps The number of ICMP address mask reply messages received.
IcmpOutMsgs The total number of ICMP messages that this entity attempted to send. This 
counter includes all those counted by icmpOutErrors.
IcmpOutErrors The number of ICMP messages that this entity did not send due to 
problems discovered within ICMP such as a lack of buffers. This value does not include errors discovered outside the ICMP layer such as the inability of IP to route the resultant datagram. In some implementations there might be no types of error that contribute to this counter's value.
IcmpOutDestUnreachs The number of ICMP destination unreachable messages sent.
IcmpOutTimeExcds The number of ICMP time exceeded messages sent.
IcmpOutParmProbs The number of ICMP parameter problem messages sent.
IcmpOutSrcQuenchs The number of ICMP source quench messages sent.
IcmpOutRedirects The number of ICMP redirect messages sent. For a host, this is always 
zero, since hosts do not send redirects.
IcmpOutEchos The number of ICMP echo (request) messages sent.
IcmpOutEchoReps The number of ICMP echo reply messages sent.
IcmpOutTimestamps The number of ICMP timestamp (request) messages.
IcmpOutTimestampReps The number of ICMP timestamp reply messages sent.
IcmpOutAddrMasks The number of ICMP address mask request messages sent.Table 60. IP Statistics information (continued)
Field Description

Configure Routing Configure IPv6 routing
Note: IPv6 is supported on VLAN interfaces only, not on physical ports.
Configure the global IPv6 routing settings
You can configure the global IPv6 routing settings for the switch.
To enable IPv6 routing on the switch:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.
2. Launch a web browser.
3. In the address field of your web browser, enter the IP address of the switch.
If you do not know the IP address of the switch, see Access the switch on-network and 
connected to the Internet on page 17 or Access the switch of f-network and not 
connected to the Internet on page 22. 
The device UI login page displays.
4. Enter one of the following passwords:
•Enter your device admin password.
•If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Routing> IPv6 > Basic > Global Configuration .
The IPv6 Global Configuration page displays.
7. Click the IPv6 Unicast Routing Enable radio button or the Disable radio button to specify 
whether IPv6 unicast routing is globally enabled.
8. In the Hop Limit field, enter a value for the unicast hop count that is used in IPv6 packets 
originated by the node.
The value is also included in router advertisements. The valid values for hops are 1 to 
255, inclusive. The default is 64.
9. In the ICMPv6 Rate Limit Error Interval field, specify the number of ICMP error packets 
allowed per burst interval.

Configure Routing This value controls the ICMPv6 error packets. The default rate limit is 1000 mseconds. To 
disable ICMP rate limiting, set this field to 0. The valid rate interval must be in the range 0 to 2147483647 mseconds.
10. In the ICMPv6 Rate Limit Burst Size field, specify the number of ICMP error packets 
allowed per burst interval. 
This value controls the ICMP error packets. The default burst size is 100 packets. When 
the burst interval is 0, then the information in this field has not effect. The valid burst size is 1 to 200.
11. Click the Apply button. 
Your settings are saved.
View the IPv6 route table
To view the IPv6 route table: 
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.
2. Launch a web browser.
3. In the address field of your web browser, enter the IP address of the switch.
If you do not know the IP address of the switch, see Access the switch on-network and 
connected to the Internet on page 17 or Access the switch of f-network and not 
connected to the Internet on page 22. 
The device UI login page displays.
4. Enter one of the following passwords:
•Enter your device admin password.
•If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Routing> IPv6 > Basic > Route Table .
The IPv6 Route Table page displays.
7. From the Routes Displayed menu, select one of the following options:
• All Routes . Show all active IPv6 routes.
• Best Routes Only . Show only the best active routes.
• Configured Routes Only . Show only the manually configured routes.
8. To refresh the page with the latest information about the switch, click the Refresh button.

Configure Routing The following table describes the view-only data that is displayed.
Table 61. IPv6 Route Table information 
Field Description
Number of Routes The total number of active routes in the route table. 
IPv6 Prefix The network prefix for the active route.
Prefix Length The prefix length for the active route.
Protocol The type of protocol for the active route.
Next Hop Interface The interface over which the route is active. For a reject route, the next 
hop would be a Null0 interface.
Next Hop IP Address The next hop IPv6 address for the active route. 
Preference The route preference of the configured route.
Configure the IPv6 VLAN interface settings
To configure the IPv6 VLAN interface settings:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is of
f-network using an Ethernet cable.
2. Launch a web browser .
3. In the address field of your web browser , enter the IP address of the switch.
If you do not know the IP address of the switch, see Access the switch on-network and 
connected to the Internet on page 17 or Access the switch of f-network and not 
connected to the Internet on page 22. 
The device UI login page displays.
4. Enter one of the following passwords:
•Enter your device admin password.
•If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Routing> IPv6 > Advanced > VLAN Configuration .
The VLAN Configuration page displays.
7. Select one or more interfaces by taking one of the following actions:

Configure Routing •To configure a single interface, select the check box associated with the port, or type 
the port number in the Go To Interface field and click the Go button. 
•To configure multiple interfaces with the same settings, select the check box 
associated with each interface. 
•To configure all interfaces with the same settings, select the check box in the heading 
row.
8. From the IPv6 Mode menu, select Enable or Disable .
When IPv6 mode is enabled, the interface is capable of IPv6 operation without a global 
address. In this case, an EUI-64-based link-local address is used.
9. From the DHCPv6 Client Mode menu, select to enable or disable the DHCPv6 client mode 
on an interface. 
Only one interface can function as a client.
10. From the Stateless Address AutoConfig Mode menu, select to enable or disable the 
stateless address autoconfiguration mode on an interface.
11. From the Admin Mode menu, select to enable or disable the IPv6 mode.
When the IPv6 mode is enabled, the interface is capable of IPv6 operation without a 
global address. In this case, an EUI-64-based link-local address is used.
12. In the MTU field, specify the maximum transmit unit (MTU) for an interface.
If you do not configure the IPv6 MTU, the switch uses the link MTU as the IPv6 MTU. The 
range of the MTU for the port routing interface is from 1280 to the link MTU. On a VLAN routing interface, you can set the IPv6 MTU as high as the highest-allowed jumbo frame. 
The range of MTU values for a VLAN routing interface is from 1280 to 9198.
If the value is 0, the interface is not enabled for routing. Do not set the value to 0 if routing is enabled. 
13. In the Duplicate Address Detection Transmits field, specify the number of duplicate 
address detection (DAD) transmits on an interface. 
The DAD transmits value must be in the range from 0 to 600.
14. In the Life Time Interval field, specify the router advertisement life time interval that is sent 
from the interface.
This value must be greater than or equal to the maximum advertisement interval. 
0 means do not use the router as the default router. The range of router life time is from 0 
to 9000.
15. In the Adv NS Interval field, specify the retransmission time field of router advertisements 
sent from the interface. 
A value of 0 means the interval is not specified for the router. The range of the neighbor 
solicit interval is from 1000 to 4294967295.
16. In the Adv Reachable Interval field, specify the router advertisement time. 
This is the time allocated to consider the neighbors reachable after ND confirmation. The 
range of reachable time is 0 to 3600000. The default is 0.

Configure Routing . In the Adv Interval field, specify the maximum time allowed between sending router 
advertisements from the interface. 
The range of the maximum advertisement interval is 4 to 1800.
18. From the Adv Managed Config Flag menu, specify the setting for the router advertisement 
managed address configuration flag.
When the selection is Enable, end nodes use DHCPv6. When the selection is Disable, 
end nodes autoconfigure addresses.
19. From the Adv Other Config Flag menu, select to enable or disable the router 
advertisement other stateful configuration flag. 
20. From the Router Preference menu, specify the router preference advertisement on an 
interface. 
21. From the Adv Suppress Flag menu, select to enable or disable the router advertisement 
suppression on an interface.
22. From the Destination Unreachables menu, select to enable or disable the mode for 
sending ICMPv6 destination unreachable messages on this interface.
If this mode is disabled, the interface does not send ICMPv6 destination unreachable messages.
23. Click the Apply button. 
Your settings are saved.
The following table describes the view-only data that is displayed. 
Table 62. IPv6 VLAN Configuration information 
Field Description
Routing Mode The routing mode of an interface. The default is Disable.
Operational Mode The operational state of an interface. The default value is Disable.
Link State Indicates whether the link is up or down.
Configure an IPv6 prefix
For you to be able to configure these settings, you first must have configured a VLAN routing interface. For more information, see 
Create a routing interface with the VLAN Static Routing 
Wizar d on page 253 or Manage a VLAN r outing interface on page 254.
To configure an IPv6 prefix:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is of
f-network using an Ethernet cable.
2. Launch a web browser .
3. In the address field of your web browser , enter the IP address of the switch.

Configure Routing If you do not know the IP address of the switch, see Access the switch on-network and 
connected to the Internet on page 17 or Access the switch of f-network and not 
connected to the Internet on page 22. 
The device UI login page displays.
4. Enter one of the following passwords:
•Enter your device admin password.
•If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Routing> IPv6 > Advanced > Prefix Configuration .
The IPv6 Interface Selection page displays.
7. From the Interface menu, select the VLAN to be configured. 
When the selection is changed, the page refreshes, causing all fields to be updated for 
the newly selected VLAN.
8. In the IPv6 Prefix field, specify the IPv6 prefix for an interface.
9. In the Prefix Length field, specify the IPv6 prefix length for an interface.
10. From the EUI64 menu, select Enable or Disable to indicate whether the specified 64-bit 
unicast prefix is enabled.
11. In the Valid Life Time field, specify the router advertisement per prefix time.
This is the time allowed to consider the prefix valid for the purpose of on-link 
determination. The valid life time is 0 to 4294967295. 
12. In the Preferred Life Time field, specify the router advertisement per prefix time. 
An autoconfigured address generated from this prefix is preferred. The preferred life time 
must be in the range 0 to 4294967295. 
13. From the Onlink Flag menu, select Enable or Disable to specify whether the selected 
prefix can be used for on-link determination.
14. From the Autonomous Flag menu, select Enable or Disable to specify whether the 
selected prefix can be used for autonomous address configuration. 
15. Click the Add button.
The IPv6 address is added to the interface.
The Current State field displays the state of the IPV6 address. The state is TENT if 
routing is disabled or DAD fails. The state is Active if the interface is active and DAD is successful.

Configure Routing View the IPv6 routing statistics
To view the IPv6 routing statistics:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.
2. Launch a web browser.
3. In the address field of your web browser, enter the IP address of the switch.
If you do not know the IP address of the switch, see Access the switch on-network and 
connected to the Internet on page 17 or Access the switch of f-network and not 
connected to the Internet on page 22. 
The device UI login page displays.
4. Enter one of the following passwords:
•Enter your device admin password.
•If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Routing> IPv6 > Advanced > Statistics .
The IPv6 Interface Selection page displays. The page also display the IPv6 Statistics 
section.
7. From the Interface menu, select the VLAN for which you want to display statistics.
8. To refresh the page with the latest information about the switch, click the Refresh button.
The following table describes the view-only IPv6 data that is displayed. 
Table 63. IPv6 Statistics information 
Field Description
Total Datagrams Received The total number of input datagrams received by the interface, including 
those received in error. 
Received Datagrams Locally Deliv -
eredThe total number of datagrams successfully delivered to IPv6 user-proto -
cols (including ICMP). This counter is incremented at the interface to which these datagrams were addressed, which might not be the input interface for some of the datagrams. 
Received Datagrams Discarded Due To Header Errors The number of input datagrams discarded due to errors in their IPv6 head -
ers, including version number mismatch, other format errors, hop count exceeded, errors discovered in processing their IPv6 options, and so on.

Configure Routing Received Datagrams Discarded 
Due To MTUThe number of input datagrams that could not be forwarded because their 
size exceeded the link MTU of outgoing interface. 
Received Datagrams Discarded Due To No Route The number of input datagrams discarded because no route could be 
found to transmit them to their destination.
Received Datagrams With Unknown Protocol The number of locally addressed datagrams received successfully but dis -
carded because of an unknown or unsupported protocol. This counter is incremented at the interface to which these datagrams were addressed, which might not be the input interface for some of the datagrams. 
Received Datagrams Discarded Due To Invalid Address The number of input datagrams discarded because the IPv6 address in 
their IPv6 header's destination field was not a valid address to be received at this entity. This count includes invalid addresses (for example, ::0) and unsupported addresses (such as addresses with unallocated prefixes). For entities that are not IPv6 routers and therefore do not forward data
-
grams, this counter includes datagrams discarded because the destina -
tion address was not a local address. 
Received Datagrams Discarded Dut 
To Truncated DataThe number of input datagrams discarded because datagram frame didn't 
carry enough data. 
Received Datagrams Discarded Other The number of input IPv6 datagrams for which no problems were encoun -
tered to prevent their continued processing, but that were discarded for reasons such as lack of buffer space. This counter does not include any datagrams discarded while awaiting reassembly. 
Received Datagrams Reassembly Required The number of IPv6 fragments received that needed to be reassembled at 
this interface. This counter is incremented at the interface to which these fragments were addressed, which might not be the input interface for some of the fragments. 
Datagrams Reassembled The number of IPv6 datagrams successfully reassembled. This counter is 
incremented at the interface to which these datagrams were addressed, which might not be necessarily the input interface for some of the frag
-
ments. 
Datagrams Failed To Reassemble The number of failures detected by the IPv6 reassembly algorithm (for 
whatever reason: timed out, errors, and so on). This is not necessarily a count of discarded IPv6 fragments since some algorithms (notably the algorithm in RFC 815) can lose track of the number of fragments by com
-
bining them as they are received. This counter is incremented at the inter -
face to which these fragments were addressed, which might not be the input interface for some of the fragments. 
Datagrams Forwarded The number of output datagrams that this entity received and forwarded to 
their final destinations. In entities that do not act as IPv6 routers, this coun -
ter includes only those packets that were source-routed through this entity, and the source-route processing was successful. For a successfully for
-
warded datagram the counter of the outgoing interface is incremented.
Datagrams Locally Transmitted The number of datagrams that this entity successfully transmitted from this 
output interface. 
Datagrams Transmit Failed The number of datagrams that this entity failed to transmit successfully.Table 63. IPv6 Statistics information (continued)
Field Description

Configure Routing The following table describes the view-only ICMPv6 data that is displayed. Datagrams Successfully Frag -
mentedThe number of IPv6 datagrams that were fragmented at this output inter -
face. 
Datagrams Failed To Fragment The number of output datagrams that could not be fragmented at this 
interface.
Datagrams Fragments Created The number of output datagram fragments that were generated as a result 
of fragmentation at this output interface. 
Multicast Datagrams Received The number of multicast packets received by the interface.
Multicast Datagrams Transmitted The number of multicast packets transmitted by the interface.
Table 64. ICMPv6 Statistics information 
Field Description
Total ICMPv6 Messages Received The total number of ICMP messages received by the interface, which 
includes all those counted by IPv6IfIcmpInErrors. This interface is the interface to which the ICMP messages were addressed, which might not be the input interface for the messages. 
ICMPv6 Messages With Errors Received The number of ICMP messages that the interface received but determined 
as having ICMP-specific errors (bad ICMP checksums, bad length, and so on).
ICMPv6 Destination Unreachable Messages Received The number of ICMP Destination Unreachable messages received by the 
interface.
ICMPv6 Messages Prohibited 
Administratively ReceivedThe number of ICMP destination unreachable/communication administra -
tively prohibited messages received by the interface.
ICMPv6 Time Exceeded Messages Received The number of ICMP Time Exceeded messages received by the interface. 
ICMPv6 Parameter Problem Mes -
sages ReceivedThe number of ICMP Parameter Problem messages received by the inter -
face.
ICMPv6 Packet Too Big Messages Received The number of ICMP Packet Too Big messages received by the interface. 
ICMPv6 Echo Request Messages Received The number of ICMP Echo (request) messages received by the interface.
ICMPv6 Echo Reply Messages Received The number of ICMP Echo Reply messages received by the interface.
ICMPv6 Router Solicit Messages Received The number of ICMP Router Solicit messages received by the interface.
ICMPv6 Router Advertisement Mes -
sages ReceivedThe number of ICMP Router Advertisement messages received by the 
interface. Table 63. IPv6 Statistics information (continued)
Field Description

Configure Routing ICMPv6 Neighbor Solicit Messages 
ReceivedThe number of ICMP Neighbor Solicit messages received by the interface. 
ICMPv6 Neighbor Advertisement Messages Received The number of ICMP Neighbor Advertisement messages received by the 
interface.
ICMPv6 Redirect Messages Received The number of ICMPv6 Redirect messaged received by the interface.
ICMPv6 Group Membership Query Messages Received The number of ICMPv6 Group Membership Query messages received by 
the interface. 
ICMPv6 Group Membership Response Messages Received The number of ICMPv6 Group Membership Response messages received 
by the interface. 
ICMPv6 Group Membership Reduc -
tion Messages Received The number of ICMPv6 Group Membership Reduction messages received 
by the interface.
Total ICMPv6 Messages Transmit -
ted The total number of ICMP messages that this interface attempted to send. This counter includes all those counted by icmpOutErrors. 
ICMPv6 Messages Not Transmitted Due To Error The number of ICMP messages that this interface did not send due to 
problems discovered within ICMP such as a lack of buffers. This value does not include errors discovered outside the ICMP layer such as the inability of IPv6 to route the resultant datagram. In some implementations there might be no types of error that contribute to this counter's value. 
ICMPv6 Destination Unreachable Messages Transmitted The number of ICMP Destination Unreachable messages sent by the 
interface. 
ICMPv6 Messages Prohibited 
Administratively TransmittedNumber of ICMP Destination Unreachable/Communication Administra -
tively Prohibited messages sent. 
ICMPv6 Time Exceeded Messages 
Transmitted The number of ICMP Time Exceeded messages sent by the interface.
ICMPv6 Parameter Problem Mes -
sages TransmittedThe number of ICMP Parameter Problem messages sent by the interface. 
ICMPv6 Packet Too Big Messages 
TransmittedThe number of ICMP Packet Too Big messages sent by the interface. 
ICMPv6 Echo Request Messages 
Transmitted The number of ICMP Echo (request) messages sent by the interface. 
ICMPv6 Echo Reply Messages 
TransmittedThe number of ICMP Echo Reply messages sent by the interface. 
ICMPv6 Router Solicit Messages 
TransmittedThe number of ICMP Neighbor Solicitation messages sent by the inter -
face. 
ICMPv6 Router Advertisement Mes -
sages TransmittedThe number of ICMP Router Advertisement messages sent by the inter -
face.
ICMPv6 Neighbor Solicit Messages 
TransmittedThe number of ICMP Neighbor Solicitation messages sent by the inter -
face.Table 64. ICMPv6 Statistics information (continued)
Field Description

Configure Routing View, search, or clear the IPv6 neighbor table
To view, search, or clear the IPv6 neighbor table: 
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.
2. Launch a web browser.
3. In the address field of your web browser, enter the IP address of the switch.
If you do not know the IP address of the switch, see Access the switch on-network and 
connected to the Internet on page 17 or Access the switch of f-network and not 
connected to the Internet on page 22. 
The device UI login page displays.
4. Enter one of the following passwords:
•Enter your device admin password.
•If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Routing> IPv6 > Advanced > Neighbor Table .
The IPv6 Neighbor Table page displays.ICMPv6 Neighbor Advertisement 
Messages TransmittedThe number of ICMP Neighbor Advertisement messages sent by the inter -
face.
ICMPv6 Redirect Messages Trans -
mitted The number of Redirect messages sent. 
ICMPv6 Group Membership Query Messages Transmitted The number of ICMPv6 Group Membership Query messages sent. 
ICMPv6 Group Membership Response Messages Transmitted The number of ICMPv6 Group Membership Response messages sent.
ICMPv6 Group Membership Reduc -
tion Messages TransmittedThe number of ICMPv6 Group Membership Reduction messages sent.
ICMPv6 Duplicate Address Detects The number of duplicate addresses detected by the interface.Table 64. ICMPv6 Statistics information (continued)
Field Description

Configure Routing . Use the Search menu and field to search for IPv6 routes by IPv6 address or interface 
number:
• Search by IPv6 address . Select IPv6 Address from the Search menu. Enter the 
128-byte hexadecimal IPv6 address in four-digit groups separated by colons, for example, 2001:231F:::1. Then c lick the Go button.
If the address exists, the entry is displayed. An exact match is required. 
• Search by Interface . Select Interface from the Search menu. Enter the interface 
using the respective naming convention (for example, g1 or l1). Then c lick the Go 
button.
If the address exists, the entry is displayed. 
8. To clear the IPv6 neighbors on a selected interface or on all interfaces, click the Clear 
button.
9. To refresh the page with the latest information about the switch, click the Refresh button.
The following table describes the view-only data that is displayed. 
Table 65. IPv6 Neighbor Table information 
Field Description
Interface The interface whose settings are displayed in the current table row. 
IPv6 Address The IPv6 address of the neighbor or interface. 
MAC Address The MAC address associated with an interface.
isRtr Indicates whether the neighbor is a router. If the neighbor is a router, the 
value is True. If the neighbor is not a router, the value is False.

Configure Routing Configure an IPv6 static route
For you to be able to configure these settings, you first must have configured a VLAN routing 
interface. For more information, see Create a routing interface with the VLAN Static Routing 
Wizar d on page 253 or Manage a VLAN r outing interface on page 254.
To configure an IPv6 static route:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.
2. Launch a web browser.
3. In the address field of your web browser, enter the IP address of the switch.
If you do not know the IP address of the switch, see Access the switch on-network and 
connected to the Internet on page 17 or Access the switch of f-network and not 
connected to the Internet on page 22. 
The device UI login page displays.Neighbor State The state of the neighbor cache entry. Following are the states for 
dynamic entries in the IPv6 neighbor discovery cache:
• Incmp . Address resolution is being performed on the entry. A neigh-
bor solicitation message was sent to the solicited-node multicast address of the target, but the corresponding neighbor advertisement message is not yet received.
• Reach . Positive confirmation was received within the last Reachable 
Time milliseconds that the forward path to the neighbor was function-
ing properly. While in REACH state, the device takes no special action as packets are sent.
• Stale . More than Reachable Time milliseconds elapsed since the last 
positive confirmation was received that the forward path was func-tioning properly. While in STALE state, the device takes no action until a packet is sent.
• Delay . More than Reachable Time milliseconds elapsed since the last 
positive confirmation was received that the forward path was func-tioning properly. A packet was sent within the last DELAY_FIRST_PROBE_TIME seconds. If no reachability confirma-tion is received within DELAY_FIRST_PROBE_TIME seconds of entering the DELAY state, send a neighbor solicitation message and change the state to PROBE.
• Probe . Seeks a reachability confirmation by resending neighbor solic-
itation messages every Retrans Timer milliseconds until a reachability confirmation is received.
Last Updated The time since the address was confirmed to be reachable. Table 65. IPv6 Neighbor Table information (continued)
Field Description

Configure Routing . Enter one of the following passwords:
•Enter your device admin password.
•If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Routing> IPv6 > Advanced > Static Route Configuration .
The Configuration Routes page displays.
7. In the IPv6 Prefix field, specify the IPv6 network prefix for the configured route.
8. In the Prefix Length field, specify the IPv6 prefix length for the configured route.
9. From the Next Hop IPv6 Address Type menu, select one of the following options:
• Global . Select this option if the IPv6 address is a global IPv6 address.
• Link-Local . Select this option if the next hop IPv6 address is a link-local IPv6 
address. You must specify a next hop IPv6 address in the Next Hop IPv6 Address 
field.
• Static-Reject . Select this option to create a static-reject route for a destination prefix. 
You do not need to specify a next hop IPv6 address.
10. If the selection from the Next Hop IPv6 Address Type menu is Global or Link-Local , enter 
the next hop IPv6 address in the Next Hop IPv6 Address field.
11. If the selection from the Next Hop IPv6 Address Type menu is Link-Local , from the 
Interface menu, select the interface that connects to the IPv6 next hop.
12. In the Preference field, specify the router preference.
13. Click the Add button. 
The route is added.
Note: For information about viewing routes in the IPv6 route table, see View 
the IPv6 r oute table on page 239.
Configure IPv6 route preferences
For you to be able to configure these settings, you first must have configured a VLAN routing 
interface. For more information, see Create a routing interface with the VLAN Static Routing 
Wizar d on page 253 or Manage a VLAN r outing interface on page 254.
You can configure the default preference for each protocol. These values are arbitrary values 
in the range of 1 to 255 and are independent of route metrics. Most routing protocols use a route metric to determine the shortest path known to the protocol, independent of any other protocol. The switch selects the route with the lowest preference value as the best route to a 

Configure Routing destination. When multiple routes to a destination exist, the preference values are used to 
determine the preferred route. If these preference values routes are equal, the route with the best route metric is chosen. To avoid problems with mismatched metrics, you must configure different preference values for each of the protocols.
To configure IPv6 route preferences:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.
2. Launch a web browser.
3. In the address field of your web browser, enter the IP address of the switch.
If you do not know the IP address of the switch, see Access the switch on-network and 
connected to the Internet on page 17 or Access the switch of f-network and not 
connected to the Internet on page 22. 
The device UI login page displays.
4. Enter one of the following passwords:
•Enter your device admin password.
•If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Routing> IPv6 > Advanced > Route Preference .
The IPv6 Route Preference page displays.
7. In the Static field, specify the static route preference value for the router. 
The range is 1 to 255. The default value is 1. 
8. Click the Apply button. 
Your settings are saved. The Local field displays the local preference.
Configure VLAN routing
You can configure the switch with some ports supporting VLANs and some ports supporting 
routing. You can also configure the switch to allow traffic on a VLAN to be treated as if the VLAN were a router port.
When a port is enabled for bridging (the default setting) rather than routing, all normal bridge processing is performed for an inbound packet, which is then associated with a VLAN. Its 

Configure Routing MAC destination address (MAC DA) and VLAN ID are used to search the MAC address 
table. If routing is enabled for the VLAN, and the MAC DA of an inbound unicast packet is that of the internal bridge-router interface, the packet is routed. An inbound multicast packet is forwarded to all ports in the VLAN. If a routed VLAN receives the multicast packet, the packet is also forwarded on the internal bridge-router interface.
Because you can configure a port to belong to more than one VLAN, VLAN routing might be enabled for all of the VLANs on the port, or for a subset. You can use VLAN routing to allow more than one physical port to reside on the same subnet. You can also use VLAN routing if a VLAN spans multiple physical networks, or if you require additional segmentation or security. A port can either be a VLAN port or a router port, but not both. However, a VLAN port can be part of a VLAN that is itself a router port.
Create a routing interface with the VLAN Static Routing 
Wizard
The VLAN Static Routing Wizard lets you create a VLAN routing interface, configure the IP 
address and subnet mask for the interface, and add ports, LAGs, or both to the VLAN. With this wizard, you can do the following:
•Create a VLAN. 
•Add ports to the newly created VLAN and remove selected ports from the default VLAN.
•Optionally, create a LAG, add ports to the LAG, then add the LAG to the newly created 
VLAN. 
•Enable tagging on selected ports if the port is in another VLAN. Disable tagging if a 
selected port does not exist in another VLAN.
•Enable routing on the VLAN using the IP address and subnet mask entered.
To use the VLAN Static Routing Wizard: 
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.
2. Launch a web browser.
3. In the address field of your web browser, enter the IP address of the switch.
If you do not know the IP address of the switch, see Access the switch on-network and 
connected to the Internet on page 17 or Access the switch of f-network and not 
connected to the Internet on page 22. 
The device UI login page displays.
4. Enter one of the following passwords:
•Enter your device admin password.
•If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.

Configure Routing For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Routing> VLAN > VLAN Routing Wizard .
The VLAN Static Routing Wizard page displays.
7. In the VLAN ID field, specify the VLAN ID that is associated with the VLAN. 
The range of the VLAN ID is 1 to 4093.
8. In the IP Address field, specify the IP address of the VLAN interface.
9. In the Network Mask field, specify the subnet mask of the VLAN interface.
10. In the Ports table, click each port once, twice, or three times to configure one of the following 
modes or reset the port to the default settings:
• T (Tagged) . Select the ports on which all frames transmitted for this VLAN are tagged. 
The ports that are selected are included in the VLAN.
• U (Untagged) . Select the ports on which all frames transmitted for this VLAN are 
untagged. The ports that are selected are included in the VLAN.
By default, the selection is blank, which means that the port is excluded from the VLAN but can be dynamically registered (autodetected) in the VLAN through GVRP.
11. In the LAG table, click each LAG once, twice, or three times to configure one of the following 
modes or reset the LAG to the default settings:
• T (Tagged) . Select the LAGs on which all frames transmitted for this VLAN are 
tagged. The LAGs that are selected are included in the VLAN.
• U (Untagged) . Select the LAGs on which all frames transmitted for this VLAN are 
untagged. The LAGs that are selected are included in the VLAN.
By default, the selection is blank, which means that the LAG is excluded from the VLAN but can be dynamically registered (autodetected) in the VLAN through GVRP.
12. Click the Apply button.
Your settings are saved.
Manage a VLAN routing interface
You can add and manage an existing VLAN (see Configur e VLAN settings on page 149) as 
a new VLAN routing interface. You can also manage an existing VLAN routing interface that 
you added with the wizard (see Create a r outing interface with the VLAN S tatic R outing 
Wizar d on page 253).
To add routing to a VLAN interface or change an existing VLAN routing interface:
1. Connect your computer to the same network as the switch.

Configure Routing You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.
2. Launch a web browser.
3. In the address field of your web browser, enter the IP address of the switch.
If you do not know the IP address of the switch, see Access the switch on-network and 
connected to the Internet on page 17 or Access the switch of f-network and not 
connected to the Internet on page 22. 
The device UI login page displays.
4. Enter one of the following passwords:
•Enter your device admin password.
•If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Routing> VLAN > VLAN Routing Configuration .
The VLAN Routing Configuration page displays.
7. From the VLAN menu, select the VLAN.
This menu displays the IDs of all VLANs that are configured on the switch.
8. In the IP Address field, enter the IP address to be configured for the VLAN routing interface.
9. In the Subnet Mask field, enter the subnet mask to be configured for the VLAN routing 
interface.
10. In the IP MTU field, specify the maximum size of IP packets that can be sent on an interface.
The range is from 68 bytes to the link MTU. When the IP MTU is not configured, the 
switch uses the link MTU as the IP MTU. The link MTU is the maximum frame size minus the length of the Layer 2 header.
11. From the ICMP Redirects menu, select Enable or Disable .
If you enable ICMP Redirects, the switch can forward ICMP Redirect messages.
12. Click the Add button.
The VLAN routing interface is added for the selected VLAN ID.
The following table describes the view-only information displayed on the page.
Table 66. VLAN Routing Configuration information 
Field Description
Port The interface that is assigned to the VLAN for routing.

Configure Routing Delete a VLAN routing interface
You can delete a VLAN routing interface that you no longer need.
To delete a VLAN routing interface:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.
2. Launch a web browser.
3. In the address field of your web browser, enter the IP address of the switch.
If you do not know the IP address of the switch, see Access the switch on-network and 
connected to the Internet on page 17 or Access the switch of f-network and not 
connected to the Internet on page 22. 
The device UI login page displays.
4. Enter one of the following passwords:
•Enter your device admin password.
•If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Routing> VLAN > VLAN Routing Configuration .
The VLAN Routing Configuration page displays.
7. Select the check box for the VLAN routing interface.
8. Click the Delete button.
The VLAN routing interface is removed. The VLAN itself is not removed.MAC Address The MAC address that is assigned to the VLAN routing interface.
Routing Mode Indicates whether routing is enabled for the VLAN routing interface.Table 66. VLAN Routing Configuration information (continued)
Field Description

Configure Routing Configure router discovery for a VLAN 
routing interface
By default, a VLAN routing interface does not send router advertisements.You can enable the 
router advertisements for a VLAN routing interface and configure the setting for the router advertisements.
To configure router discovery for a VLAN routing interface:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.
2. Launch a web browser.
3. In the address field of your web browser, enter the IP address of the switch.
If you do not know the IP address of the switch, see Access the switch on-network and 
connected to the Internet on page 17 or Access the switch of f-network and not 
connected to the Internet on page 22. 
The device UI login page displays.
4. Enter one of the following passwords:
•Enter your device admin password.
•If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Routing> Router Discovery > Router Discovery Configuration .
The Router Discovery Configuration page displays.
7. Select the check box for a VLAN routing interface.
If you did not yet configure a VLAN routing interface, none are displayed.
8. From the Advertise Mode menu, select Enable or Disable . 
If you select Enable, router advertisements are transmitted from the selected interface.
9. In the Advertise Address field, specify the IP address that must be advertised.
10. In the Maximum Advertise Interval field, enter the maximum time (in seconds) allowed 
between router advertisements sent from the interface.
The default value is 600.

Configure Routing . In the Minimum Advertise Interval field, enter the minimum time (in seconds) allowed 
between router advertisements sent from the interface. 
The value must be in the range of 3 to 1800. The default value is 450.
12. In the Advertise Lifetime field, enter the value (in seconds) to be used as the lifetime field 
in router advertisements sent from the interface. 
This is the maximum length of time that the advertised addresses are to be considered as 
valid router addresses by hosts. The default value is 1800.
13. In the Preference Level field, specify the preference level of the router as a default router 
relative to other routers on the same subnet. 
Higher numbered addresses are preferred. You must enter an integer. The default value 
is 0.
14. Click the Apply button. 
Your settings are saved.
Manage routes and view the routing table
The routing table collects routes from multiple sources: static routes and local routes. The 
routing table can learn multiple routes to the same destination from multiple sources. The routing table lists all routes. 
Manually add a route and view the routing table
To manually add a default route or static route and view the routing table:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.
2. Launch a web browser.
3. In the address field of your web browser, enter the IP address of the switch.
If you do not know the IP address of the switch, see Access the switch on-network and 
connected to the Internet on page 17 or Access the switch of f-network and not 
connected to the Internet on page 22. 
The device UI login page displays.
4. Enter one of the following passwords:
•Enter your device admin password.
•If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.

Configure Routing For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Routing> Routing Table > Route Configuration .
The Configure Routes page displays.
7. From the Route Type menu, select one of the following route types. 
• Static . Creates a static route. You must specify the network address, subnet mask, 
next hop address, and preference.
• Default Route . Creates a default route. You must specify the next hop address and 
preference.
8. Depending on the type of route that you are creating, specify the following information:
•In the Network Address field, specify the IP route prefix for the destination.
•In the Subnet Mask field, specify the portion of the IP interface address that identifies 
the attached network.
This is also referred to as the subnet/network mask.
•In the Next Hop IP Address field, specify the outgoing router IP address to use when 
forwarding traffic to the next router (if any) in the path toward the destination. 
The next router is always one of the adjacent neighbors or the IP address of the local 
interface for a directly attached network.
•In the Preference field, specify the preference, which is an integer value from 1 
to 255. 
You can specify the preference value (sometimes called administrative distance) of 
an individual static route. Among routes to the same destination, the route with the lowest preference value is the route entered into the forwarding database. By specifying the preference of a static route, you control whether a static route is more or less preferred than routes from dynamic routing protocols. The preference also controls whether a static route is more or less preferred than other static routes to the same destination.
•In the Description field, enter a description for the route. 
The description must consist of alphanumeric, hyphen, or underscore characters and 
can be up to 31 characters in length. 
9. Click the Add button.
The static route is added to the switch.
10. To refresh the page, click the Refresh button.

Configure Routing The following table describes the view-only data that is displayed.
Table 67. Learned Routes information 
Field Description
Network Address The IP route prefix for the destination.
Subnet Mask The portion of the IP interface address that identifies the attached network (also referred 
to as the subnet or network mask).
Protocol The protocol that created the specified route. The possibilities are one of the following: 
Route Type The route type can be Connected, Static, or Dynamic, depending on the protocol.
Next Hop Interface The outgoing router interface to use when forwarding traffic to the destination.
Next Hop Address The outgoing router IP address to use when forwarding traffic to the next router (if any) in 
the path toward the destination. 
The next router is always one of the adjacent neighbors 
or the IP address of the local interface for a directly attached network.
Preference The preference is an integer value from 0 to 255. The user can specify the preference 
value (sometimes called administrative distance) of an individual static route. 
Among 
routes to the same destination, the route with the lowest preference value is the route 
entered into the forwarding database. By specifying the preference of a static route, you control whether a static route is more or less preferred than routes from dynamic routing protocols. The preference also controls whether a static route is more or less preferred than other static routes to the same destination.
Metric The administrative cost of the path to the destination. If no value is entered, the default 
is 1. The range is 0–255.
Modify a route
You can modify an existing route.
To modify an existing route:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is of
f-network using an Ethernet cable.
2. Launch a web browser .
3. In the address field of your web browser , enter the IP address of the switch.
If you do not know the IP address of the switch, see Access the switch on-network and 
connected to the Internet on page 17 or Access the switch of f-network and not 
connected to the Internet on page 22. 
The device UI login page displays.• Local
• Static

Configure Routing . Enter one of the following passwords:
•Enter your device admin password.
•If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Routing> Routing Table > Route Configuration .
The Configure Routes page displays.
7. Select the check box for the route that you want to modify.
8. Modify the settings.
For more information, see Manually add a r oute and view the r outing table on 
page 258.
9. Click the Apply button.
Your settings are saved.
Delete a route
You can delete a route that you no longer need.
To delete a route:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.
2. Launch a web browser.
3. In the address field of your web browser, enter the IP address of the switch.
If you do not know the IP address of the switch, see Access the switch on-network and 
connected to the Internet on page 17 or Access the switch of f-network and not 
connected to the Internet on page 22. 
The device UI login page displays.
4. Enter one of the following passwords:
•Enter your device admin password.
•If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.

Configure Routing The System Information page displays.
6. Select Routing> Routing Table > Route Configuration .
The Configure Routes page displays.
7. Select the check box for the route that you want to delete.
8. Click the Delete button.
The route is deleted.
Configure Address Resolution Protocol
The Address Resolution Protocol (ARP) associates a Layer 2 MAC address with a Layer 3 
IPv4 address. ARP is a part of the Internet Protocol (IP) and is used to translate an IP address to a media (MAC) address, defined by a LAN such as an Ethernet LAN.
The switch supports both dynamic and manual ARP configurations. With a manual ARP 
configuration, you can statically add entries to the ARP table.
A device that sends an IP packet must learn the MAC address of the IP destination, or, if the 
destination is not on the same subnet, of the next hop router. The device broadcasts an ARP request packet, to which the intended recipient responds with a unicast ARP reply that contains its MAC address. The device then uses the MAC address in the destination address field of the Layer 2 header that is prepended to the IP packet and sent to the recipient. Each device in a network maintains its ARP cache locally. 
The switch learns ARP cache entries by examining the source information in the ARP packet 
payload fields, regardless of whether it is an ARP request or a response. In that way, when an ARP request is broadcast to all stations on a LAN segment or VLAN, each recipient can store the sender’s IP and MAC address in its ARP cache. Normally, only the requestor receives an ARP response (a unicast message) and stores the sender’s information in its 
ARP cache. The most recent information always replaces existing content in the ARP cache.
A device can be moved in a network, which means that the device’s IP address that was 
associated with one MAC address is now associated with another MAC address. A device can also disappear from the network altogether (for example, it was reconfigured, disconnected, or powered off). These situations cause stale information in the ARP cache. 
Therefore, entries are updated or periodically refreshed to determine if an address still exists. 
If an entry was identified as a sender of an ARP packet, the entry can be removed from the 
ARP cache. You can configure an age-out interval that determines how long an entry that is 
not updated remains in the ARP cache.

Configure Routing View the ARP cache
You can view ARP entries in the ARP cache. The ARP cache is a table that lists the remote 
connections that were recently detected by the switch.
To view entries in the ARP cache:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.
2. Launch a web browser.
3. In the address field of your web browser, enter the IP address of the switch.
If you do not know the IP address of the switch, see Access the switch on-network and 
connected to the Internet on page 17 or Access the switch of f-network and not 
connected to the Internet on page 22. 
The device UI login page displays.
4. Enter one of the following passwords:
•Enter your device admin password.
•If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Routing> ARP > Basic > ARP Cache .
The Management VLAN ARP Cache page displays.
7. Navigate through the table by doing the following:
•From the Rows per page menu, select how many table entries are displayed per 
page.
Possible values are 20, 50, 100, 200, and All. If you select All, the browser might be 
slow to display the information.
•Click the < button to display the previous page of the table data entries.
•Click the > button to display the next page of the table data entries.
8. To refresh the page, click the Refresh button.

Configure Routing The following table describes the view-only information displayed on the page.
Table 68. ARP cache information 
Field Description
Management VLAN ARP Cache
IP Address The IP address associated with the system’s MAC address. This must be the IP 
address of a device on a subnet attached to one of the switch’
s existing routing 
interfaces.
Port The associated interface ID of the connection.
MAC Address The unicast MAC address of the device. The address is six two-digit hexadecimal 
numbers separated by colons, for example, 00:06:29:32:81:40.
Routing VLANs ARP Cache
IP Address The IP address. It must be the IP address of a device on a subnet attached to one of 
the switch’
s existing routing interfaces.
Interface The routing interface associated with the ARP entry.
MAC Address The unicast MAC address of the device. The address is six two-digit hexadecimal 
numbers separated by colons, for example 00:06:29:32:81:40.
Type The type of ARP entry. Possible values are as follows:
Age The time since the entry was last refreshed in the ARP table (in seconds).
Manually add an entry to the ARP table
You can manually add an entry to the ARP table.
To manually add an entry to the ARP table:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is of
f-network using an Ethernet cable.
2. Launch a web browser .
3. In the address field of your web browser , enter the IP address of the switch.
If you do not know the IP address of the switch, see Access the switch on-network and 
connected to the Internet on page 17 or Access the switch of f-network and not 
connected to the Internet on page 22. 
The device UI login page displays.• Local. An ARP entry associated with one of the switch’s routing interface’s 
MAC addresses.
• Gateway . A dynamic ARP entry whose IP address is that of a router.
• Static. An ARP entry configured by the user.
• Dynamic. An ARP entry that was learned by the router.

Configure Routing . Enter one of the following passwords:
•Enter your device admin password.
•If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Routing> ARP > Advanced > ARP Create .
The Static ARP Configuration page displays.
7. In the IP Address field, specify an IP address.
This must be the IP address of a device on a subnet attached to one of the switch's 
existing routing interfaces.
8. In the MAC Address field, specify the unicast MAC address of the device.
Enter the address as six two-digit hexadecimal numbers separated by colons, for 
example, 00:06:29:32:81:40.
9. Click the Add button.
The static ARP entry is added to the switch.
The following table describes the view-only information displayed on the page. You can 
navigate through the table by doing the following:
•From the Rows per page menu, select how many table entries are displayed per 
page.
Possible values are 20, 50, 100, 200, and All. If you select All, the browser might be 
slow to display the information.
•Click the < button to display the previous page of the table data entries.
•Click the > button to display the next page of the table data entries.
Table 69. Routing VLANs ARP Cache information 
Field Description
IP Address The IP address. It must be the IP address of a device on a subnet attached to one of the 
switch’s existing routing interfaces.
Interface The routing interface associated with the ARP entry.
MAC Address The unicast MAC address of the device. The address is six two-digit hexadecimal 
numbers separated by colons, for example, 00:06:29:32:81:40.

Configure Routing Delete a static ARP entry
You can delete a static ARP entry that you no longer need.
To delete a static ARP entry:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.
2. Launch a web browser.
3. In the address field of your web browser, enter the IP address of the switch.
If you do not know the IP address of the switch, see Access the switch on-network and 
connected to the Internet on page 17 or Access the switch of f-network and not 
connected to the Internet on page 22. 
The device UI login page displays.
4. Enter one of the following passwords:
•Enter your device admin password.
•If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Routing> ARP > Advanced > ARP Create .
The Static ARP Configuration page displays.
7. Select the check box for the entry.
8. Click the Delete button.
Your settings are saved. The entry is removed.Type The type of ARP entry. Possible values are as follows:
• Local . An ARP entry associated with one of the switch’s routing interface’s MAC 
addresses.
• Gateway . A dynamic ARP entry whose IP address is that of a router.
• Static . An ARP entry configured by the user.
• Dynamic . An ARP entry that was learned by the router.
Age The time since the entry was last refreshed in the ARP table (in seconds).Table 69. Routing VLANs ARP Cache information (continued)
Field Description

Configure Routing View or globally configure the ARP table
You can change the global settings for the ARP table.
To view or configure the ARP table:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.
2. Launch a web browser.
3. In the address field of your web browser, enter the IP address of the switch.
If you do not know the IP address of the switch, see Access the switch on-network and 
connected to the Internet on page 17 or Access the switch of f-network and not 
connected to the Internet on page 22. 
The device UI login page displays.
4. Enter one of the following passwords:
•Enter your device admin password.
•If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Routing> ARP > Advanced > Global ARP Configuration .
The Global ARP Configuration page displays.
7. In the Age Time field, enter the time in seconds that a dynamic ARP entry remains in the 
ARP table before aging out.
The range is 15 to 21600 seconds. The default value is 1200 seconds.
8. In the Response Time field, enter the time in seconds that the device waits for an ARP 
response to an ARP request that it sends. The range for this field is 1 to 10 seconds. The default value is 1 second.
9. In the Retries field, enter the maximum number of times an ARP request is retried after an 
ARP response is not received. 
The number includes the initial ARP request. The range for this field is 0 to 10. The 
default value is 4.
10. In the Cache Size field, specify the maximum number of entries allowed in the ARP table.
This number includes all IPv4 ARP and IPv6 Neighbor static and dynamic entries. The 
range for this field is 79 to 479. The default value is 479.
11. Select the Dynamic Renew Enable or Disable radio button. 

Configure Routing When enabled, the ARP component automatically attempts to renew dynamic ARP 
entries when they age out. The default setting is Enable.
12. Click the Apply button. 
Your settings are saved.
Remove ARP entries from the ARP cache
You can remove entries from the ARP cache.
To remove entries from the ARP cache:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.
2. Launch a web browser.
3. In the address field of your web browser, enter the IP address of the switch.
If you do not know the IP address of the switch, see Access the switch on-network and 
connected to the Internet on page 17 or Access the switch of f-network and not 
connected to the Internet on page 22. 
The device UI login page displays.
4. Enter one of the following passwords:
•Enter your device admin password.
•If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Routing> ARP > Advanced > ARP Entry Management .
The ARP Entry Management page displays.
7. From the Remove From Table menu, select the type of ARP entry to be deleted:
• All Dynamic Entries
• All Dynamic and Gateway Entries
• Specific Dynamic/Gateway Entry . Lets you specify the IP address to be removed.
• Specific Static Entry . Lets you specify the IP address to be removed.
8. If you select Specific Dynamic/Gateway Entry or Specific Static Entry , in the Remove IP 
Address field, enter the IP address to be removed.
9. Click the Apply button. 
Your settings are saved.