# 8 Monitor the Switch and the Traffic

> Source: `Netgear-GS510TPP/GS510TPP_UserManual_EN.pdf` (pages 412-438)
> Model: GS510TPP (8-Port Gigabit PoE+ Smart Switch, 190W)

---

4128
8Monitor the Switch and the Traffic
This chapter contains the following sections:
•Monitor the switch and the por ts
•Configur e and view the logs
•Configur e por t mirr oring

Monitor the Switch and the Traffic Monitor the switch and the ports
You can view and clear port and switch statistics and perform a cable test.
View or clear switch statistics
You can view detailed statistical information about the traffic that the switch processes.
To view or clear the switch statistics:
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
6. Select Monitoring > Ports > Switch Statistics .
The Statistics page displays.
7. To refresh the page, click the Refresh button.
8. Click the Clear button to clear all the statistics counters, resetting all switch summary and 
detailed statistics to default values. 
The discarded packets count cannot be cleared.
The following table describes the view-only switch statistics.

Monitor the Switch and the Traffic Table 91. Switch statistics 
Field Description
ifIndex The interface index of the interface table entry associated with the processor of 
this switch.
Octets Received The total number of octets of data received by the processor (excluding framing 
bits, but including FCS octets).
Packets Received Without Errors The total number of packets (including broadcast packets and multicast 
packets) received by the processor.
Unicast Packets Received The number of subnetwork-unicast packets delivered to a higher-layer protocol.
Multicast Packets Received The total number of packets received that were directed to a multicast address. This number does not include packets directed to the broadcast address.
Broadcast Packets Received The total number of packets received that were directed to the broadcast 
address. This does not include multicast packets.
Receive Packets Discarded The number of inbound packets that were chosen to be discarded, even though 
no errors were detected, in order to prevent their being delivered to a higher-layer protocol. A possible reason for discarding a packet could be to free up buffer space.
Octets Transmitted The total number of octets transmitted out of the interface, including framing 
characters.
Packets Transmitted Without Errors The total number of packets transmitted out of the interface.
Unicast Packets Transmitted The total number of packets that higher-level protocols requested be transmitted 
to a subnetwork-unicast address, including those that were discarded or not sent.
Multicast Packets 
TransmittedThe total number of packets that higher-level protocols requested be transmitted 
to a multicast address, including those that were discarded or not sent.
Broadcast Packets 
TransmittedThe total number of packets that higher-level protocols requested be transmitted 
to the broadcast address, including those that were discarded or not sent.
Transmit Packets Discarded The number of outbound packets that were chosen to be discarded, even 
though no errors were detected, in order to prevent their being delivered to a higher-layer protocol. A possible reason for discarding a packet could be to free up buffer space.
Most Address Entries Ever Used The highest number of Forwarding Database Address Table entries that were 
learned by this switch since the most recent reboot.
Address Entries in Use The number of learned and static entries in the Forwarding Database Address Table for this switch.
Maximum VLAN Entries The maximum number of VLANs allowed on this switch.
Most VLAN Entries Ever Used The largest number of VLANs that were active on this switch since the last 
reboot.

Monitor the Switch and the Traffic View port statistics
You can view a summary of per-port traffic statistics on the switch.
To view port statistics:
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
6. Select Monitoring > Ports > Port Statistics .
The Status page displays.
7. Select whether to display physical interfaces, link aggregation groups (LAGs), or both by 
clicking one of the following links above the table heading:
•1 (or the unit ID of the switch). Only physical interfaces are displayed. This is the 
default setting.
• LAG . Only link aggregation groups are displayed.
• All . Both physical interfaces and link aggregation groups are displayed.Static VLAN Entries The number of active VLAN entries on this switch that were created statically.
VLAN Deletes The number of VLANs on this switch that were created and then deleted since 
the last reboot.
Time Since Counters Last 
ClearedThe elapsed time, in days, hours, minutes, and seconds, since the statistics for 
this switch were last cleared.Table 91. Switch statistics (continued)
Field Description

Monitor the Switch and the Traffic . To locate an interface quickly, type the interface number using the respective naming 
convention (for example, g1 or l1) in the Go To Interface field above or below the table and 
click the Go button.
The entry corresponding to the specified interface is selected.
The following table describes the view-only per-port statistics.
Table 92. Port statistics 
Field Description
Interface This object indicates the interface of the interface table entry that is associated 
with this port on an adapter
.
Total Packets Received 
Without ErrorsThe total number of packets received that were without errors.
Packets Received With 
ErrorsThe number of inbound packets that contained errors preventing them from 
being deliverable to a higher-layer protocol.
Broadcast Packets Received The total number of good packets received that were directed to the broadcast 
address. 
This does not include multicast packets.
Packets Transmitted Without ErrorsThe number of frames that were transmitted by this port to its segment.
Transmit Packet Errors The number of outbound packets that could not be transmitted because of 
errors.
Collision Frames The best estimate of the total number of collisions on this Ethernet segment.
Link Down Events The total number of link down events on a physical port.
Time Since Counters Last 
ClearedThe elapsed time in days, hours, minutes, and seconds since the statistics for 
this port were last cleared.
Reset the counters for one or more interfaces
To reset the counters for one or more interfaces:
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

Monitor the Switch and the Traffic •If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Monitoring  Ports > Port Statistics .
The Port Statistics page displays.
7. Select whether to display physical interfaces, link aggregation groups (LAGs), or both by 
clicking one of the following links above the table heading:
•1 (or the unit ID of the switch). Only physical interfaces are displayed. This is the 
default setting.
• LAG . Only link aggregation groups are displayed.
• All . Both physical interfaces and link aggregation groups are displayed.
8. To locate an interface quickly, type the interface number using the respective naming 
convention (for example, g1 or l1) in the Go To Interface field above or below the table and 
click the Go button.
The entry corresponding to the specified interface is selected.
9. Click the Clear button.
The counters for the interface or interfaces are reset to 0.
Reset the counters for all interfaces on the switch
To reset the counters for all interfaces on the switch:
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

Monitor the Switch and the Traffic . Click the Login button.
The System Information page displays.
6. Select Monitoring  Ports > Port Statistics .
The Status page displays.
7. Select the check box in the heading of the table.
8. Click the Clear button.
All counters are reset to 0.
View and manage detailed port statistics
You can view a variety of per-port traffic statistics.
To view or clear detailed port statistics: 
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
6. Select Monitoring > Ports > Port Detailed Statistics .
The Port Detailed Statistics page displays.
7. From the Interface menu, select the interface for which you want to view the statistics.
8. From the MST ID menu, select the MST ID associated with the interface (if available).
9. To refresh the page, click the Refresh button.
10. To clear all the counters, click the Clear button. This resets all statistics for this port to the 
default values.

Monitor the Switch and the Traffic The following table describes the detailed port information displayed on the page. To view 
information about a different port, select the port number from the Interface menu.
Table 93. Detailed port statistics 
Field Description
ifIndex This object indicates the ifIndex of the interface table entry associated with this 
port on an adapter.
Port Type For normal ports this field displays Normal. Otherwise, the possible values are as follows:
• Mirrored . This port is a participating in port mirroring as a mirrored port. 
Look at the Port Mirroring pages for more information.
• Probe . This port is a participating in port mirroring as the probe port. Look 
at the Port Mirroring pages for more information.
• Trunk Member . The port is a member of a link aggregation trunk. Look at 
the Port Channel pages for more information.
Port Channel ID If the port is a member of a port channel, the port channel’s interface ID and name are shown. Otherwise, Disable is shown.
Port Role Each MST bridge port that is enabled is assigned a port role for each spanning tree. The port role is one of the following values: Root, Designated, Alternate, Backup, Master, or Disabled.
STP Mode The Spanning Tree Protocol administrative mode that is associated with the port 
or port channel. The possible values are as follows:
• Enable . Spanning tree is enabled for this port.
• Disable . Spanning tree is disabled for this port.
STP State The port's current Spanning Tree state. This state controls what action a port 
takes on receipt of a frame. If the bridge detects a malfunctioning port, it places that port into the broken state. The states are defined in IEEE 802.1D:
• Disabled
• Blocking
• Listening
• Learning
• Forwarding
• Broken
Admin Mode The port control administration state. The port must be enabled for it to be 
allowed into the network. The default is Enabled.
Flow Control Mode Indicates whether flow control is enabled or disabled for the port. This field is not valid for LAG interfaces. 
LACP Mode Indicates the Link Aggregation Control Protocol administrative state. The mode must be enabled for the port to participate in link aggregation.
Physical Mode Indicates the port speed and duplex mode. In autonegotiation mode the duplex mode and speed are set from the autonegotiation process.
Physical Status Indicates the port speed and duplex mode.
Link Status Indicates whether the link is up or down.

Monitor the Switch and the Traffic Link Trap Indicates whether or not the port sends a trap when link status changes.
Packets RX and TX 64 Octets The total number of packets (including bad packets) received or transmitted that 
were 64 octets in length (excluding framing bits but including FCS octets).
Packets RX and TX 65-127 Octets The total number of packets (including bad packets) received or transmitted that 
were between 65 and 127 octets in length inclusive (excluding framing bits but including FCS octets).
Packets RX and TX 128-255 Octets The total number of packets (including bad packets) received or transmitted that 
were between 128 and 255 octets in length inclusive (excluding framing bits but including FCS octets).
Packets RX and TX 256-511 Octets The total number of packets (including bad packets) received or transmitted that 
were between 256 and 511 octets in length inclusive (excluding framing bits but including FCS octets).
Packets RX and TX 512-1023 Octets The total number of packets (including bad packets) received or transmitted that 
were between 512 and 1023 octets in length inclusive (excluding framing bits but including FCS octets).
Packets RX and TX 1024-1518 Octets The total number of packets (including bad packets) received or transmitted that 
were between 1024 and 1518 octets in length inclusive (excluding framing bits but including FCS octets).
Packets RX and TX 1519-2047 Octets The total number of packets (including bad packets) received or transmitted that 
were between 1519 and 204 7octets in length inclusive (excluding framing bits but including FCS octets).
Packets RX and TX 2048-4095 Octets The total number of packets (including bad packets) received or transmitted that 
were between 2048 and 4095 octets in length inclusive (excluding framing bits but including FCS octets).
Packets RX and TX 4096-9216 Octets The total number of packets (including bad packets) received or transmitted that 
were between 4096 and 9216 octets in length inclusive (excluding framing bits but including FCS octets).
Octets Received The total number of octets of data (including those in bad packets) received on 
the network (excluding framing bits but including FCS octets). This object can be used as a reasonable estimate of Ethernet utilization. If greater precision is desired, the etherStatsPkts and etherStatsOctets objects must be sampled before and after a common interval.
Packets Received 64 Octets The total number of packets (including bad packets) received that were 64 
octets in length (excluding framing bits but including FCS octets).
Packets Received 65-127 Octets The total number of packets (including bad packets) received that were between 
65 and 127 octets in length inclusive (excluding framing bits but including FCS octets).
Packets Received 128-255 Octets The total number of packets (including bad packets) received that were between 
128 and 255 octets in length inclusive (excluding framing bits but including FCS octets).Table 93. Detailed port statistics (continued)
Field Description

Monitor the Switch and the Traffic Packets Received 256-511 
OctetsThe total number of packets (including bad packets) received that were between 
256 and 511 octets in length inclusive (excluding framing bits but including FCS octets).
Packets Received 512-1023 Octets The total number of packets (including bad packets) received that were between 
512 and 1023 octets in length inclusive (excluding framing bits but including FCS octets).
Packets Received 1024-1518 Octets The total number of packets (including bad packets) received that were between 
1024 and 1518 octets in length inclusive (excluding framing bits but including FCS octets).
Packets Received > 1518 Octets The total number of packets received that were longer than 1518 octets 
(excluding framing bits, but including FCS octets) and were otherwise well formed.
Total Packets Received 
Without ErrorsThe total number of packets received that were without errors.
Unicast Packets Received The number of subnetwork-unicast packets delivered to a higher-layer protocol.
Multicast Packets Received The total number of good packets received that were directed to a multicast 
address. This number does not include packets directed to the broadcast address.
Broadcast Packets Received The total number of good packets received that were directed to the broadcast 
address. This does not include multicast packets.
Receive Packets Discarded The number of inbound packets that were discarded even though no errors were 
detected to prevent their being delivered to a higher-layer protocol. A possible reason for discarding a packet could be to free up buffer space.
Total Packets Received with 
MAC ErrorsThe total number of inbound packets that contained errors preventing them from 
being deliverable to a higher-layer protocol.
Jabbers Received The total number of packets received that were longer than 1518 octets 
(excluding framing bits, but including FCS octets), and included either a bad frame check sequence (FCS) with an integral number of octets (FCS Error) or a bad FCS with a nonintegral number of octets (alignment error). This definition of jabber is different from the definition in IEEE-802.3 section 8.2.1.5 (10BASE5) and section 10.3.1.4 (10BASE2). These documents define jabber as the condition where any packet exceeds 20 ms. The allowed range to detect jabber is between 20 ms and 150 ms.
Fragments Received The total number of packets received that were less than 64 octets in length with 
ERROR CRC (excluding framing bits but including FCS octets).
Undersize Received The total number of packets received that were less than 64 octets in length with 
GOOD CRC (excluding framing bits but including FCS octets).
Alignment Errors The total number of packets received with a length (excluding framing bits, but 
including FCS octets) of between 64 and 1518 octets, inclusive, but included a bad frame check sequence (FCS) with a nonintegral number of octets.Table 93. Detailed port statistics (continued)
Field Description

Monitor the Switch and the Traffic Rx FCS Errors The total number of packets received with a length (excluding framing bits, but 
including FCS octets) of between 64 and 1518 octets, inclusive, but included a bad frame check sequence (FCS) with an integral number of octets.
Overruns The total number of frames discarded because this port was overloaded with 
incoming packets, and could not keep up with the inflow.
Total Received Packets Not 
ForwardedThe number of valid frames received that were discarded (that is, filtered) by the 
forwarding process.
802.3x Pause Frames Received The number of MAC control frames received on this interface with an opcode 
indicating the PAUSE operation. This counter does not increment when the interface is operating in half-duplex mode.
Unacceptable Frame Type The number of frames discarded from this port due to being an unacceptable 
frame type.
Total Packets Transmitted 
(Octets)The total number of octets of data (including those in bad packets) transmitted 
on the network (excluding framing bits but including FCS octets). This object can be used as a reasonable estimate of Ethernet utilization. If greater precision is desired, the etherStatsPkts and etherStatsOctets objects must be sampled before and after a common interval.
Packets Transmitted 64 Octets The total number of packets (including bad packets) received that were 64 
octets in length (excluding framing bits but including FCS octets).
Packets Transmitted 65-127 Octets The total number of packets (including bad packets) received that were between 
65 and 127 octets in length inclusive (excluding framing bits but including FCS octets).
Packets Transmitted 128-255 Octets The total number of packets (including bad packets) received that were between 
128 and 255 octets in length inclusive (excluding framing bits but including FCS octets).
Packets Transmitted 256-511 Octets The total number of packets (including bad packets) received that were between 
256 and 511 octets in length inclusive (excluding framing bits but including FCS octets).
Packets Transmitted 512-1023 Octets The total number of packets (including bad packets) received that were between 
512 and 1023 octets in length inclusive (excluding framing bits but including FCS octets).
Packets Transmitted 1024-1518 Octets The total number of packets (including bad packets) received that were between 
1024 and 1518 octets in length inclusive (excluding framing bits but including FCS octets).
Packets Transmitted > 1518 Octets The total number of packets transmitted that were longer than 1518 octets 
(excluding framing bits, but including FCS octets) and were otherwise well formed. This counter supports a maximum increment rate of 815 counts per sec at 10
 Mb/s.
Maximum Frame Size The maximum Ethernet frame size the interface supports or is configured to use, 
including Ethernet header, CRC, and payload. The possible range is 1522 to 10000. The default maximum frame size is 1522.Table 93. Detailed port statistics (continued)
Field Description

Monitor the Switch and the Traffic Total Packets Transmitted The number of frames that were transmitted by this port to its segment.
Unicast Packets Transmitted The total number of packets that higher-level protocols requested be transmitted 
to a subnetwork-unicast address, including those that were discarded or not sent.
Multicast Packets 
TransmittedThe total number of packets that higher-level protocols requested be transmitted 
to a multicast address, including those that were discarded or not sent.
Broadcast Packets 
TransmittedThe total number of packets that higher-level protocols requested be transmitted 
to the broadcast address, including those that were discarded or not sent.
Transmit Packets Discarded The number of outbound packets which were chosen to be discarded even 
though no errors were detected to prevent them from being delivered to a higher-layer protocol. A possible reason for discarding a packet could be to free up buffer space.
Total Transmit Errors The sum of single, multiple, and excessive collisions.
Tx FCS Errors The total number of transmitted packets with a length (excluding framing bits but 
including FCS octets) between 64 and 1518 octets, inclusive, and with a bad Frame Check Sequence (FCS) with an integral number of octets.
Total Transmit Packets 
DiscardedThe sum of single collision frames discarded, multiple collision frames 
discarded, and excessive frames discarded.
Single Collision Frames The number of successfully transmitted frames on a particular interface for 
which transmission is inhibited by exactly one collision.
Multiple Collision Frames The number of successfully transmitted frames on a particular interface for 
which transmission is inhibited by more than one collision.
Excessive Collision Frames The number of frames for which transmission on a particular interface fails due 
to excessive collisions.
Dropped Transmit Frames The number of transmit frames discarded at the selected port.
STP BPDUs Received The number of STP BPDUs received at the selected port.
STP BPDUs Transmitted The number of STP BPDUs transmitted from the selected port.
RSTP BPDUs Received The number of RSTP BPDUs received at the selected port.
RSTP BPDUs Transmitted The number of RSTP BPDUs transmitted from the selected port.
MSTP BPDUs Received The number of MSTP BPDUs received at the selected port.
MSTP BPDUs Transmitted The number of MSTP BPDUs transmitted from the selected port.
802.3x Pause Frames 
TransmittedThe number of MAC control frames transmitted on this interface with an opcode 
indicating the PAUSE operation. This counter does not increment when the interface is operating in half-duplex mode.
GVRP PDUs Received The number of GVRP PDUs received in the GARP layer.
GVRP PDUs Transmitted The number of GVRP PDUs transmitted from the GARP layer. Table 93. Detailed port statistics (continued)
Field Description

Monitor the Switch and the Traffic View or clear EAP and EAPoL statistics
You can view information about Extensible Authentication Protocol (EAP) and EAP over LAN 
(EAPoL) packets that are received on physical ports. 
To view or clear EAP and EAPoL statistics:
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
6. Select Monitoring > Ports > EAP Statistics .
The EAP Statistics page displays.
7. To locate an interface quickly, type the interface number using the respective naming 
convention (for example, g1 or l1) in the Go To Interface field above or below the table and 
click the Go button.GVRP Failed Registrations The number of times attempted GVRP registrations could not be completed.
EAPOL Frames Received The number of valid EAPoL frames of any type that were received by this 
authenticator.
EAPOL Frames Transmitted The number of EAPoL frames of any type that were transmitted by this 
authenticator.
Time Since Counters Last 
ClearedThe elapsed time in days, hours, minutes, and seconds since the statistics for 
this port were last cleared.Table 93. Detailed port statistics (continued)
Field Description

Monitor the Switch and the Traffic . To refresh the page, click the Refresh button.
9. T o clear the counters for a specific port, select the check box associated with the port and 
click the Clear button.
10. T o clear all the EAP counters for all ports on the switch, select the check box in the row 
heading and click the Clear button. 
Clicking the button resets all statistics for all ports to default values. 
The following table describes the view-only EAP statistics displayed on the page. 
Table 94. EAP statistics
Field Description
Port The port number.
EAPOL Frames Received The number of valid EAPoL frames of any type that were received by this 
authenticator
.
EAPOL Frames Transmitted The number of EAPoL frames of any type that were transmitted by this 
authenticator
.
EAPOL Start Frames 
ReceivedThe number of EAPoL start frames that were received by this authenticator.
EAPOL Logoff Frames ReceivedThe number of EAPoL logoff frames that were received by this authenticator.
EAPOL Last Frame Version The protocol version number carried in the most recently received EAPoL 
frame.
EAPOL Last Frame Source The source MAC address carried in the most recently received EAPoL frame.
EAPOL Invalid Frames ReceivedThe number of EAPoL frames that were received by this authenticator in which 
the frame type is not recognized.
EAPOL Length Error Frames ReceivedThe number of EAPoL frames that were received by this authenticator in which 
the frame type is not recognized.
EAP Response/ID Frames ReceivedThe number of EAP response/identity frames that were received by this 
authenticator
.
EAP Response Frames ReceivedThe number of valid EAP response frames (other than resp/ID frames) that 
were received by this authenticator
.
EAP Request/ID Frames 
T
ransmittedThe number of EAP request/identity frames that were transmitted by this 
authenticator
.
EAP Request Frames 
T
ransmittedThe number of EAP request frames (other than request/identity frames) that 
were transmitted by this authenticator
.

Monitor the Switch and the Traffic Perform a cable test
You can test and view information about the cables that are connected to switch ports.
To perform a cable test:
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
6. Select Monitoring > Ports > Cable Test .
The Cable Test page displays.
7. Select the check boxes that are associated with the physical ports for which you want to test 
the cables.
8. Click the Apply button.
A cable test is performed on all selected ports. The cable test might take up to two 
seconds to complete. If the port forms an active link with a device, the cable status is always Normal. The test returns a cable length estimate if this feature is supported by the PHY for the current link speed. Note that if the link is down and a cable is attached to a 10/100 Ethernet adapter then the cable status might be Open or Short because some Ethernet adapters leave unused wire pairs unterminated or grounded.

Monitor the Switch and the Traffic The following table describes the view-only information displayed on the page.
Table 95. Cable Test information 
Field Description
Cable Status Indicates the cable status:
Cable Length The estimated length of the cable in meters. The length is displayed as a range 
between the shortest estimated length and the longest estimated length. 
Unknown is displayed if the cable length could not be determined. 
The cable 
length is displayed only if the cable status is Normal.
Failure Location The estimated distance in meters from the end of the cable to the failure 
location. 
The failure location is displayed only if the cable status is Open or 
Short.
Configure and view the logs
The switch generates messages in response to events, faults, or errors occurring on the 
platform as well as changes in configuration or other occurrences. These messages are 
stored locally and can be forwarded to one or more centralized points of collection for monitoring purposes or long-term archival storage. Local and remote configuration of the logging capability includes filtering of messages logged or forwarded based on severity and generating component.
Manage and view the memory logs
The memory log stores messages in memory based upon the settings for message 
component and severity. You can set the administrative status and behavior of logs in the system buffer. These log messages are cleared when the switch reboots.
For the message log, only the latest 200 entries are displayed on the page.
To manage and view the memory log:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is of
f-network using an Ethernet cable.
2. Launch a web browser .• Normal . The cable is working correctly.
• Open . The cable is disconnected or a faulty connector exists.
• Short. An electrical short exists in the cable. 
• Cable Test Failed. The cable status could not be determined. The cable 
might in fact be working.
• Untested. The cable is not yet tested.• Invalid cable type . The cable type is unsupported.
• No cable . The cable is not present.

Monitor the Switch and the Traffic . In the address field of your web browser, enter the IP address of the switch.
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
6. Select Monitoring > Logs > Memory Log .
The Memory Log Configuration page displays.
7. Select one of the following Admin Status radio buttons:
• Enable . Enable system logging.
• Disable . Prevent the system from logging messages.
8. From the Behavior menu, specify the behavior of the log when it is full.
• Wrap . When the buffer is full, the oldest log messages are deleted as the system logs 
new messages.
• Stop on Ful l. When the buffer is full, the system stops logging new messages and 
preserves all existing log messages.
9. From the Severity Filter menu, select one of the following severity levels:
• Emergency . System is unusable. This is level 0.
• Alert . Action must be taken immediately. This is level 1.
• Critical . Critical conditions. This is level 2.
• Error . Error conditions. This is level 3.
• Warning . Warning conditions. This is level 4.
• Notice . Normal but significant conditions. This is level 5.
• Informational . Informational messages. This is level 6, the default setting.
• Debug . Debug-level messages. This is level 7.
Note: A log records messages equal to or above a configured severity 
threshold.
10. Click the Apply button. 
Your settings are saved.
The Memory Log table displays on the Memory Log page.

Monitor the Switch and the Traffic The Total number of Messages field displays the number of messages the system logged 
in memory. Only the 200 most recent entries are displayed on the page.
The rest of the page displays the Memory Log messages. The format of the log message 
is the same for messages that are displayed for the message log, persistent log, or console log. Messages logged to a collector or relay through syslog support the same format as well.
The following example shows the standard format for a log message:
*Dec 01 2024 00:00:18: AAA-5-CONNECT: New http connection for user admin, source 192.168.1.111 ACCEPTED
The message was generated by component AAA on December 1, 2024 at 00:00:18 a.m. 
with severity 5 (Notice). The message indicates that the administrator logged on to the HTTP management interface from a host with IP address 192.168.1.111.
11. To refresh the page, click the Refresh button.
12. To clear the messages from the buffered log in the memory, click the Clear button.
Manage and view the flash log
The flash log is a persistent log, that is, is a log that is stored in persistent storage. Persistent 
storage survives across platform reboots. The first log type is the system startup log. The system startup log stores the first 32 messages received after system reboot. The second log type is the system operation log. The system operation log stores messages received during system operation.
To manage and view the flash log:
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

Monitor the Switch and the Traffic The System Information page displays.
6. Select Monitoring > Logs > FLASH Log .
The FLASH Log Configuration page displays.
7. Select one of the following Admin Status radio buttons:
• Enable . A log that is enabled logs messages.
• Disable . A log that is disabled does not log messages.
8. From the Severity Filter menu, select the logging level for messages that must be sent to 
the logging host. 
Log messages with the selected severity level and all log messages of greater severity 
are sent to the host. For example, if you select Error , the logged messages include Error, 
Critical, Alert, and Emergency. The severity can be one of the following levels:
- Emergency . The highest warning level. If the device is down, or not functioning 
properly, an emergency log message is saved to the device. This is level 0.
- Alert . The second-highest warning level. An alert log message is saved if a 
serious device malfunction occurs, such as all device features being down. Action must be taken immediately. This is level 1, the default setting.
- Critical . The third-highest warning level. A critical log message is saved if a 
critical device malfunction occurs, for example, two device ports are not functioning, while the rest of the device ports remain functional. This is level 2.
- Error . A device error occurred, such as a port being offline. This is level 3, the 
default setting.
- Warning . The lowest level of a device warning. This is level 4.
- Notice . Normal but significant conditions. Provides the network administrators 
with device information. This is level 5.
- Informational . Provides device information. This is level 6.
- Debug . Provides detailed information about the device. This is level 7.
9. From the Logs to be Displayed menu, select one of the following options:
• Current Logs . The log messages for the current switch sessions are displayed. This 
is the default setting.
• Previous Logs . The previous log messages are displayed, that is, the log messages 
that are still in the flash memory from before the switch was rebooted.
10. Click the Apply button. 
Your settings are saved.
The Total Number of Messages field shows is the total number of persistent log 
messages that are stored on the switch. The maximum number of persistent log messages displayed on the switch is 64.
The following example shows the standard format for a persistent log message:
*Dec 01 2024 00:00:18: AAA-5-CONNECT: New http connection for user admin, source 192.168.1.111 ACCEPTED

Monitor the Switch and the Traffic The message was generated by component AAA on December 1, 2024 at 00:00:18 a.m. 
with severity 5 (Notice). The message indicates that the administrator logged on to the HTTP management interface from a host with IP address 192.168.1.111.
Manage the server log
You can let the switch send log messages to remote logging hosts. A remote log server is the 
same as a remote syslog host.
You must enable the server log on the switch and specify one or more remote syslog hosts.
Enable the server log and add a remote syslog host
To enable the server log and add a remote syslog host:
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
6. Select Monitoring > Logs > Server Log .
The Server Log Configuration page displays.
7. Select one of the following Admin Status radio buttons:
• Enable . Send log messages to all configured hosts (syslog collectors or relays) using 
the values configured for each host.
• Disable . Stop logging to all syslog hosts. Disable means no messages are sent to 
any collector or relay.
8. In the Local UDP Port field, specify the port number that the switch uses to send log 
messages to the syslog servers.

Monitor the Switch and the Traffic The range is from 1 to 65535. The default port is 514.
9. Click the Apply button. 
Your settings are saved.
10. In the Server Configuration section, specify the following settings:
• IP Address Type . Specify the IP address type of the host, which can be IPv4, IPv6, 
or DNS .
• Host Address . Specify the IP address or host name of the syslog host.
• Port . Specify the port on the host to which syslog messages must be sent. The 
default port number is 514.
• Severity Filter . Use the menu to select the severity of the logs that must be sent to 
the logging host. Logs with the selected severity level and all logs of greater severity are sent to the host. For example, if you select Error , the logged messages include 
Error, Critical, Alert, and Emergency.
The severity can be one of the following levels:
- Emergency . The highest warning level. If the device is down or not functioning 
properly, an emergency log is saved to the device. This is level 0.
- Alert . The second-highest warning level. An alert log is saved if a serious device 
malfunction occurs, such as all device features being down. This is level 1.
- Critical . The third-highest warning level. A critical log is saved if a critical device 
malfunction occurs, for example, two device ports are not functioning, while the rest of the device ports remain functional. This is level 2.
- Error . A device error occurred, such as a port being offline. This is level 3.
- Warning . The lowest level of a device warning. This is level 4.
- Notice . Normal but significant conditions. Provides the network administrators 
with device information. This is level 5.
- Informational (6). Provides device information. This is level 6.
- Debug (7). Provides detailed information about the log. This is level 7.
11. Click the Add button.
The remote syslog host is added.
The Status field in the Server Configuration table shows whether the remote logging host 
is currently active.
The following table describes the view-only fields in the Server Log Configuration section.
Table 96. Server Log Configuration information 
Field Description
Messages Received The number of messages received by the log process. This includes messages
that are dropped or ignored.
Messages Relayed The number of syslog messages relayed.

Monitor the Switch and the Traffic Modify the settings for a remote syslog host
To modify the settings for a remote syslog host:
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
6. Select Monitoring > Logs > Server Log .
The Server Log Configuration page displays.
7. In the Server Configuration section, select the check box that is associated with the host.
8. Change the information as needed.
9. Click the Apply button.
Your settings are saved.
Delete the settings for a remote syslog host
To delete the settings for a remote syslog host:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.
2. Launch a web browser.Messages Ignored The number of syslog messages ignored.Table 96. Server Log Configuration information (continued)
Field Description

Monitor the Switch and the Traffic . In the address field of your web browser, enter the IP address of the switch.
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
6. Select Monitoring > Logs > Server Log .
The Server Log Configuration page displays.
7. In the Server Configuration section, select the check box that is associated with the host.
8. Click the Delete button.
The host is removed.
View or clear the trap logs and the counters
You can view information about the SNMP traps generated on the switch.
You can also display information about the traps that were sent.
To view or clear the trap logs and the counters:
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

Monitor the Switch and the Traffic •If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Monitoring > Logs > T rap Logs .
The Trap Logs page displays.
7. T o refresh the page, click the Refresh button.
8. T o clear all counters, click the Clear button.
All statistics for the trap logs are reset to their default values.
The following table describes the view-only trap logs information that is displayed on the 
page. 
Table 97. Trap Logs information 
Field Description
Number of Traps Since Last 
ResetThe number of traps that occurred since the switch last rebooted.
Trap Log Capacity The maximum number of traps stored in the log. If the number of traps exceeds 
the capacity
, the entries overwrite the oldest entries.
Number of Traps since log last viewedThe number of traps that occurred since the traps were last displayed. 
Displaying the traps by any method (terminal interface display
, web display, 
upload file from switch, and so on) causes this counter to be cleared to 0.
Log The sequence number of this trap.
System Up Time The time when this trap occurred, expressed in days, hours, minutes, and 
seconds, since the last reboot of the switch.
Trap Information identifying the trap.

Monitor the Switch and the Traffic View or clear the event logs
You can display and clear the event logs, which contains error messages from the switch.
Note: If you reset the switch to factory default settings, the event log is not 
cleared.
To display or clear the event logs:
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
6. Select Monitoring > Logs > Event Logs .
The Event Logs page displays.
7. To refresh the page, click the Refresh button.
8. To clear all information, click the Clear button.
The following table describes the view-only event logs information displayed on the page.
Table 98. Event logs information 
Field Description
Entry The sequence number of the event.
Type The type of the event.
File Name The file in which the event originated.

Monitor the Switch and the Traffic Configure port mirroring
Port mirroring lets you select the network traffic of specific switch ports for analysis by a 
network analyzer. You can select many switch ports as source ports but a single switch port only as the destination port. You can configure how traffic is mirrored on a source port by selecting packets that are received, transmitted, or both.
A packet that is copied to the destination port is in the same format as the original packet on 
the wire. This means that if the mirror is copying a received packet, the copied packet is VLAN-tagged or untagged as it was received on the source port. If the mirror is copying a transmitted packet, the copied packet is VLAN-tagged or untagged as it is being transmitted on the source port.
To globally enable port mirroring, specify the destination port, and specify one or more source ports:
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
The System Information page displays.Line The line number of the event.
Task Id The task ID of the event.
Code The event code.
Time The time the event occurred.Table 98. Event logs information (continued)
Field Description

Monitor the Switch and the Traffic . Select Monitoring > Mirroring > Port Mirroring .
The Global Configuration page displays.
7. Select an Admin Mode radio button:
• True . Port mirroring is enabled.
• False . Port mirroring is disabled.
8. From the Destination Port menu, select the destination port to which port traffic must be 
copied. 
You can configure only one destination port on the switch. The port functions as a probe 
port and receives traffic from all configured source ports. If no port is configured, None is displayed. The default is None.
9. Click the Apply button.
Your settings are saved.
The following steps must be performed in the Source Interface Configuration section.
10. Use one of the following methods to narrow down the ports that are displayed:
•Select Unit ID to display the physical ports of the selected unit. 
•Select LAG to display a list of LAGs only.
•Select CPU to display a list of CPUs only.
•Select All to display a list of all physical ports, LAGs, CPUs, and VLANs.
11. Use one of the following methods to select one or more source ports:
•To select a single interface, select the check box associated with the port, or type the 
port number in the Go To Interface field and click the Go button. 
•To select multiple interfaces with the same settings, select the check box associated 
with each interface. 
Traffic from the selected ports is sent to the probe port.
12. From the Direction menu, specify the direction of the traffic that must be mirrored from the 
selected source ports:
• None . The value is not configured. This is the default setting.
• Tx and Rx . Monitors transmitted and received packets.
•R x . Monitors received (ingress) packets only.
•T x . Monitors transmitted (egress) packets only.
13. Click the Apply button.
Your settings are saved.
The Status field indicates the interface status.