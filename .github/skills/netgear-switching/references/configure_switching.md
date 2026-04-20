# 3 Configure Switching

> Source: `Netgear-GS510TPP/GS510TPP_UserManual_EN.pdf` (pages 140-231)
> Model: GS510TPP (8-Port Gigabit PoE+ Smart Switch, 190W)

---

1403
3Configure Switching
This chapter contains the following sections:
•Configur e the por t set tings and maximum fr ame size
•Configur e link aggr egation gr oups
•Configur e VLANs
•Configur e Auto- VoIP
•Configur e Spanning Tree P rotocol
•Configur e multicast
•Manage IGMP snooping
•Manage MLD snooping
•Configur e multicast VLAN r egistr ation
•View, search, and manage the MA C addr ess table
•Configur e Layer 2 loop pr otection

Configure Switching Configure the port settings and maximum 
frame size
You can view, configure, and monitor the physical port information for the ports (that is, the 
physical interfaces) on the switch. 
To configure the port settings and maximum frame size:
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
6. Select Switching > Ports > Port Configuration .
The Port Configuration page displays.
7. Select whether to display physical interfaces, LAGs, or both by clicking one of the following 
links above the table heading:
•1 (the unit ID of the switch). Only physical interfaces are displayed. This is the default 
setting.
• LAG . Only LAGs are displayed.
• All . Both physical interfaces and LAGs are displayed.
8. Select one or more interfaces by taking one of the following actions:
•To configure a single interface, select the check box associated with the port, or type 
the port number in the Go To Interface field and click the Go button. 
•To configure multiple interfaces with the same settings, select the check box 
associated with each interface. 

Configure Switching •To configure all interfaces with the same settings, select the check box in the heading 
row.
9. In the Description field, enter the description string to be attached to a port. 
The string can be up to 64 characters in length.
10. From the Admin Mode menu, select Enable or Disable .
This sets the port control administrative mode. You must select Enable in order for the 
port to participate in the network. The default is Enable.
11. From the Autonegotiation menu, select Enable or Disable . 
This specifies the autonegotiation mode for this port. The default is Enable.
Note: After you change the autonegotiation mode, the switch might be 
inaccessible for a number of seconds while the new settings take effect.
12. In the Speed field, specify the speed value for the selected port. 
Possible field values are as follows:
• Auto . All supported speeds.
•1 0 . 10 Mbits/second
• 100 . 100 Mbits/second
• 1000 . 1000 Mbits/second
The delimiter characters for setting different speed values are a comma (,), a period (.) 
and a space ( ). The default is Auto.
Note: After you change the speed value, the switch might be inaccessible for 
a number of seconds while the new settings take effect.
13. From the Duplex Mode menu, select the duplex mode for the selected port.
Possible values are as follows:
• Auto . Indicates that speed is set by the auto-negotiation process.
• Full . Indicates that the interface supports transmission between the devices in both 
directions simultaneously. 
• Half . Indicates that the interface supports transmission between the devices in only 
one direction at a time.
The default is Auto.
Note: After you change the duplex mode, the switch might be inaccessible for 
a number of seconds while the new settings take effect.
14. Use the Link Trap menu to specify whether or not to send a trap when link status changes. 
The default is Enabled.
15. To set the frame size, in the Frame Size field, specify the maximum Ethernet frame size that 
the interface can support. The frame size includes the Ethernet header, CRC, and payload.
The range is from 1500 to 9198 bytes. The default maximum frame size is 1500 bytes. 

Configure Switching . From the Flow Control menu, select the configuration for IEEE 802.3 flow control:
• Disable. If the port buf fers become full, the switch does not send pause frames, and 
data loss could occur. This is the default setting. 
• Symmetric . If the port buf fers become full, the switch sends pause frames to stop 
traffic.
Flow control helps to prevent data loss when the port cannot keep up with the number 
of frames being switched. When you enable flow control, the switch can send a pause frame to stop traf
fic on the port if the amount of memory used by the packets on the 
port exceeds a preconfigured threshold and responds to pause requests from partner devices. The paused port does not forward packets for the time that is specified in the pause frame. When the pause frame time elapses, or the utilization returns to a specified low threshold, the switch enables the port to again transmit frames. The switch also honors incoming pause frames by temporarily halting transmission.
• Asymmetric. If the port buf
 fers become full, the switch does not send pause frames, 
and data loss could occur. However, the switch does honor incoming pause frames by temporarily halting transmission.
17. Click the Apply button.
Your settings are saved.
The following table describes the view-only data that is displayed.
Table 33. Port Configuration information 
Field Description
Port Type For normal ports this field is blank. Otherwise, the possible values are as follows:
Physical Status The port speed and duplex mode.
Link Status Indicates whether the link is up or down.
MAC Address The physical address (MAC address) of the port.
PortList Bit Offset The bit offset value that corresponds to the port when the MIB object type PortList is 
used to manage in SNMP
.
ifIndex The ifIndex of the interface table entry associated with this port.• Mirrored . The port is a mirrored port on which all the traffic is copied to the probe 
port.
• Probe. Use this port to monitor a mirrored port.
• Trunk Member . The port is a member of a link aggregation trunk. Look at the LAG 
pages for more information.

Configure Switching Configure link aggregation groups
Link aggregation groups (LAGs), which are also known as port channels, allow you to 
combine multiple full-duplex Ethernet links into a single logical link. Network devices treat the aggregation as if it were a single link, which increases fault tolerance and provides load sharing. You assign the LAG VLAN membership after you create a LAG. The LAG by default becomes a member of the default management VLAN (that is, VLAN 1).
A LAG interface can be either static or dynamic, but not both. All members of a LAG must 
participate in the same protocols. A static port channel interface does not require a partner system to be able to aggregate its member ports.
The switch supports static LAGs. When a port is added to a LAG as a static member, the port 
neither transmits nor receives LACPDUs.
The switch supports 16 LAGs.
Configure LAG settings
You can group one or more full-duplex Ethernet links to be aggregated together to form a link 
aggregation group, which is also known as a port channel. The switch treats the LAG as if it were a single link.
To configure LAG settings: 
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
6. Select Switching > LAG > Basic > LAG Configuration .

Configure Switching The LAG Configuration page displays.
7. In the LAG Name field, enter a name for the LAG.
You can enter any string of up to 15 alphanumeric characters. A valid name must be 
specified for you to create the LAG.
8. In the Description field, enter the description string to be attached to a LAG. 
The description can be up to 64 characters in length.
9. From the Admin Mode menu, select Enable or Disable . 
When the LAG is disabled, no traffic flows and all LACPDUs are dropped, but the links 
that form the LAG are not released. The default is Enable.
10. From the Hash Mode menu, select the load-balancing mode for a port channel (LAG):
• 1 Src MAC, VLAN, EType, incoming port . This hash mode uses the source MAC 
address, VLAN, Ethertype, and incoming port that are associated with the packet.
• 2 Dest MAC, VLAN, EType, incoming port . This hash mode uses the destination 
MAC address, VLAN, Ethertype, and incoming port that are associated with the packet.
• 3 Src/Dest MAC, VLAN, EType, incoming port . This hash mode uses the source 
and destination MAC addresses, VLAN, Ethertype, and incoming port that are associated with the packet. This is the default hash mode.
• 4 Src IP and Src TCP/UDP Port fields . This hash mode uses the source IP address 
and source TCP or UDP port values that are associated with the packet.
• 5 Dest IP and Dest TCP/UDP Port fields . This hash mode uses the destination IP 
address and destination TCP or UDP port values that are associated with the packet.
• 6 Src/Dest IP and TCP/UDP Port fields . This hash mode uses the source and 
destination IP addresses and source and destination TCP/UDP port values that are associated with the packet.
Note: The switch balances traffic on a port channel (LAG) by selecting one 
of the links in the channel over which packets must be transmitted. The switch selects the link by creating a binary pattern from selected fields in a packet and associating that pattern with a particular link.
11. From the STP Mode menu, select the Spanning Tree Protocol (STP) administrative mode 
associated with the LAG. The possible values are as follows:
• Disable . Spanning tree is disabled for this LAG.
• Enable . Spanning tree is enabled for this LAG. Enable is the default.
12. From the Link Trap menu, select Enable or Disable to specify whether to send a trap when 
the link status changes. 
The default is Enable, which causes the trap to be sent.
13. From the LAG Type menu, select Static or LACP :
• Static . Disables Link Aggregation Control Protocol (LACP) on the selected LAG. The 
LAG is configured manually. The default is Static.
• LACP . The LAG is configured automatically using LACP.

Configure Switching . Click the Apply button. 
Your settings are saved.
The following table describes the view-only information displayed on the page.
Table 34. LAG Configuration information 
Field Description
LAG ID Identification of the LAG.
Active Ports Indicates the ports that are actively participating in the port channel.
LAG State Indicates whether the link is up or down. 
Configure LAG membership
You can select two or more full-duplex Ethernet links to be aggregated together to form a link 
aggregation group (LAG), which is also known as a port channel. The switch can treat the 
port channel as a single link.
To configure LAG membership: 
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
6. Select Switching > LAG > Basic > LAG Membership.
The LAG Membership page displays.
7. From the LAG ID menu, select the LAG ID.

Configure Switching . In the LAG Name field, enter the name to be assigned to the LAG. 
You can enter any string of up to 15 alphanumeric characters. A valid name must be 
specified for you to create the LAG.
9. In the Ports table, click each port that you want to include as a member of the selected 
LAG.
A selected port is displayed by a check mark.
10. Click the Apply button.
Your settings are saved.
Set the LACP switch priority
You can configure the LACP priority value for the switch.
To configure LACP port priority settings:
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
6. Select Switching > LAG > Advanced > LACP Configuration .
The LACP Configuration page displays.
7. In the LACP System Priority field, specify the LACP priority value for the switch.
This value specifies the device’s link aggregation priority relative to the devices at the 
other ends of the links on which link aggregation is enabled. A higher value indicates a lower priority. The range is 1 to 65535. The default value is 32768.

Configure Switching . Click the Apply button.
Your settings are saved.
Set the LACP port priority settings
You can configure the LACP priority value and administrative LACP time-out value for a port.
To configure LACP port priority settings:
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
6. Select Switching > LAG > Advanced > LACP Port Configuration .
The LACP Port Priority page displays.
7. Select one or more interfaces by taking one of the following actions:
•To configure a single interface, select the check box associated with the interface, or 
type the interface number in the Go To Interface field and click the Go button. 
•To configure multiple interfaces with the same settings, select the check box 
associated with each interface. 
•To configure all interfaces with the same settings, select the check box in the heading 
row.
8. In the LACP Priority field, specify the LACP priority value for the selected interfaces.
This value specifies the device’s link aggregation priority relative to the devices at the 
other ends of the links on which link aggregation is enabled. A higher value indicates a lower priority. The range is 1 to 65535. The default value is 128.

Configure Switching . In the Timeout field, configure the administrative LACP time-out value:
• Long . Specifies a long time-out value.
• Short . Specifies a short time-out value.
10. Click the Apply button.
Your settings are saved.
Configure VLANs
Adding virtual LAN (VLAN) support to a Layer 2 switch offers some of the benefits of both 
bridging and routing. Like a bridge, a VLAN switch forwards traffic based on the Layer 2 header, which is fast, and like a router, it partitions the network into logical segments, which provides better administration, security, and management of multicast traffic.
By default, all ports on the switch are in the same broadcast domain. VLANs electronically separate ports on the same switch into separate broadcast domains so that broadcast packets are not sent to all the ports on a single switch. When you use a VLAN, users can be grouped by logical function instead of physical location.
Each VLAN in a network is assigned an associated VLAN ID, which appears in the IEEE 802.1Q tag in the Layer 2 header of packets transmitted on a VLAN. An end station can omit the tag, or the VLAN portion of the tag, in which case the first switch port to receive the packet can either reject it or insert a tag using its default VLAN ID. A given port can handle traffic for more than one VLAN, but it can support only one default VLAN ID.
You can define VLAN groups stored in the VLAN membership table. The switch supports up 
to 256 VLANs. VLAN 1 is created by default and is the default VLAN of which all ports are members.
The following VLANs are preconfigured on the switch and you cannot delete them:
• VLAN 1 . The default VLAN of which all ports are members.
• VLAN 4088 . The default Auto-VoIP VLAN. By default, this VLAN does not include any 
members but you can manually add members.
• VLAN 4089 . The Auto-Video VLAN. By default, this VLAN does not include any members 
but you can manually add members
Configure VLAN settings
Add a VLAN
To add a VLAN:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.

Configure Switching . Launch a web browser.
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
6. Select Switching > VLAN > Basic > VLAN Configuration .
The VLAN Configuration page displays.
7. In the VLAN ID field, specify the VLAN identifier for the new VLAN.
The range of the VLAN ID can be from 2 to 4093, excluding 4088 and 4089. (The default 
VLANs are 1, 4088, and 4089).
8. In the VLAN Name field, specify a name for the VLAN.
The VLAN name can be up to 32 alphanumeric characters long, including blanks. The 
default is blank. VLAN ID 1 always uses the name Default.
The VLAN Type field displays the type of the VLAN that you are configuring:
•The type for VLAN ID 1 is always Default.
•The type for VLAN ID 4088 is always Auto-VoIP.
•The type for VLAN ID 4089 is always Auto-Video.
When you create a VLAN on the VLAN Configuration page, by default, the type that is 
assigned is Static. A VLAN that is created through the GVRP registration process is assigned a type of Dynamic (GVRP). The type that is assigned to an Auto-Video VLAN is 
Auto-Video.
9. Click the Add button.
The VLAN is added to the switch.
10. Click the Apply button. 
Your settings are saved.

Configure Switching Delete a VLAN
To delete a VLAN from the switch:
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
6. Select Switching > VLAN > Basic > VLAN Configuration .
The VLAN Configuration page displays.
7. In the VLAN ID field, specify the VLAN identifier.
The range of the VLAN ID can be from 1 to 4093.
Note: You cannot delete VLANs 1, 4088, and 4089, all of which are 
predefined.
8. Click the Delete button.
The VLAN is removed.
Reset the VLAN configuration on the switch to the default settings
If you reset the VLAN configuration on the switch to the default settings, all VLANs that you 
added are deleted. (The predefined VLANS are not deleted).
The VLAN default values are as follows:
•All ports are assigned to the default VLAN of 1.
•All ports are configured with a PVID of 1.

Configure Switching •All ports are configured to an Acceptable Frame Types value of Admit All Frames.
•All ports are configured with ingress filtering disabled.
•All ports are configured to transmit only untagged frames.
•GVRP is disabled on all ports and all dynamic entries are cleared.
To reset the VLAN configuration on the switch to the default settings:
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
6. Select Switching > VLAN > Basic > VLAN Configuration .
The VLAN Configuration page displays.
7. Select the Reset Configuration check box.
8. Click the Apply button.
Your settings are saved.
Your settings are saved. Except for the predefined default VLANs, all VLANs are deleted.
Configure VLAN membership
To configure VLAN membership:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.
2. Launch a web browser.

Configure Switching . In the address field of your web browser, enter the IP address of the switch.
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
6. Select Switching > VLAN > Advanced > VLAN Membership .
The VLAN Membership page displays.
7. In the VLAN ID menu, select the VLAN ID.
8. In the Group Operation menu, select one of the following options, which applies to all ports 
in the VLAN:
• Untag All . For all ports that are members of the VLAN, tags are removed from all 
egress packets.
• Tag All . For all ports that are members of the VLAN, all egress packets are tagged.
• Remove All . All ports that were dynamically registered through GVRP are removed 
from the VLAN.
9. In the Ports table, click each port once, twice, or three times to configure one of the following 
modes or reset the port to the default settings:
• T (Tagged) . Select the ports on which all frames transmitted for this VLAN are tagged. 
The ports that are selected are included in the VLAN.
• U (Untagged) . Select the ports on which all frames transmitted for this VLAN are 
untagged. The ports that are selected are included in the VLAN.
By default, the selection is blank, which means that the port is excluded from the VLAN but can be dynamically registered (autodetected) in the VLAN through GVRP.
10. In the LAG table, click each LAG once, twice, or three times to configure one of the following 
modes or reset the LAG to the default settings:
• T (Tagged) . Select the LAGs on which all frames transmitted for this VLAN are 
tagged. The LAGs that are selected are included in the VLAN.
• U (Untagged) . Select the LAGs on which all frames transmitted for this VLAN are 
untagged. The LAGs that are selected are included in the VLAN.
By default, the selection is blank, which means that the LAG is excluded from the VLAN but can be dynamically registered (autodetected) in the VLAN through GVRP.

Configure Switching . Click the Apply button.
Your settings are saved.
The following table describes the view-only information displayed on the page.
Table 35. Advanced VLAN membership
Field Definition
VLAN Name The name for the VLAN that you selected. It can be up to 32 
alphanumeric characters long, including blanks. VLAN ID 1 always 
uses the name Default.
VLAN Type The VLAN type:
View the VLAN status
You can view the status of all currently configured VLANs. 
To view the VLAN status: 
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
6. Select Switching > VLAN > Advanced > VLAN Status.• Default (VLAN ID = 1). Always present.
• Auto-VoIP (VLAN ID = 4088). Always present.
• Auto-VIdeo (VLAN ID = 4089). Always present.• Static. A VLAN that you configured.• Dynamic. A VLAN created by GVRP registration that you did not 
convert to static, and that GVRP can therefore remove.

Configure Switching The VLAN Status page displays.
The following table describes the view-only information displayed on the page.
Table 36. VLAN status 
Field Definition
VLAN ID The VLAN identifier (VID) of the VLAN. The range of the VLAN ID is 1 
to 4093.
VLAN Name The name of the VLAN. VLAN ID 1 is always named Default.
VLAN Type The VLAN type:
Routing Interface The interface associated with the VLAN, in the case that VLAN routing 
is configured for this VLAN.
Member Ports The ports that are included in the VLAN.
Configure the PVID settings
You can assign a port VLAN ID (PVID) to an interface. The following requirements apply to a 
PVID:
•Y ou must define a PVID for all ports.
•If no other value is specified, the default VLAN PVID is used.
•T o change the port’s default PVID, you must first create a VLAN that includes the port as 
a member (see Configur e VLAN membership on page 152).
To configure the PVID settings:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is of
f-network using an Ethernet cable.
2. Launch a web browser .
3. In the address field of your web browser , enter the IP address of the switch.
If you do not know the IP address of the switch, see Access the switch on-network and 
connected to the Internet on page 17 or Access the switch of f-network and not 
connected to the Internet on page 22. 
The device UI login page displays.• Default (VLAN ID = 1). Always present.
• Auto-VoIP (VLAN ID = 4088). Always present.
• Auto-Video (VLAN ID = 4089). Always present.
• Static. A VLAN that you configured.• Dynamic . A VLAN created by GVRP registration that you did not 
convert to static, and that GVRP can therefore remove.

Configure Switching . Enter one of the following passwords:
•Enter your device admin password.
•If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Switching > VLAN > Advanced > Port PVID Configuration .
The PVID Configuration page displays.
7. Select whether to display physical interfaces, LAGs, or both by clicking one of the following 
links above the table heading:
•1 (the unit ID of the switch). Only physical interfaces are displayed. This is the default 
setting.
• LAG . Only LAGs are displayed.
• All . Both physical interfaces and LAGs are displayed.
8. Select one or more interfaces by taking one of the following actions:
•To configure a single interface, select the check box associated with the port, or type 
the port number in the Go To Interface field and click the Go button. 
•To configure multiple interfaces with the same settings, select the check box 
associated with each interface. 
•To configure all interfaces with the same settings, select the check box in the heading 
row.
9. In the PVID field, specify the VLAN ID to assign to untagged or priority-tagged frames 
received on this port. 
The default is 1.
10. In the VLAN Member field, specify the VLAN ID or list of VLANs of a member port. 
VLAN IDs range from 1 to 4093. The default is 1. Use a hyphen (-) to specify a range or a 
comma (,) to separate VLAN IDs in a list. Spaces and zeros are not permitted.
11. In the VLAN Tag field, specify the VLAN ID or list of VLANs of a tagged port.
VLAN IDs range from 1 to 4093. Use a hyphen (-) to specify a range or a comma (,) to 
separate VLAN IDs in a list. Spaces and zeros are not permitted. To reset the VLAN tag configuration to the defaults, use the None keyword. Port tagging for the VLAN can be set 
only if the port is a member of this VLAN.
12. From the Acceptable Frame menu, specify the types of frames that can be received on this 
port. 
The options are Admit All , VLAN only , Admitted Untagged Only :
• Admit All . Untagged frames or priority-tagged frames received on the port are 
accepted and assigned the value of the port VLAN ID for this port. VLAN-tagged 

Configure Switching frames are forwarded in accordance to the 802.1Q VLAN specification. This is the 
default setting.
• VLAN only . Untagged frames or priority-tagged frames received on the port are 
discarded. 
• Admitted Untagged Only . Untagged frames are accepted on the port. 
Priority-tagged frames received on the port are discarded.
13. From the Ingress Filtering menu, select one of the following options:
• Enable. The frame is discarded if this port is not a member of the VLAN with which 
this frame is associated. In a tagged frame, the VLAN is identified by the VLAN ID in the tag. In an untagged frame, the VLAN is the port VLAN ID specified for the port that received this frame. 
• Disable. 
 All frames are forwarded in accordance with the 802.1Q VLAN bridge 
specification. The default is Disable.
14. In the Port Priority field, specify the default 802.1p priority assigned to untagged packets 
arriving at the port. 
You can enter a number from 0 to 7.
15. Click the Apply button. 
Your settings are saved.
The following table describes the view-only fields.
Table 37. View-only fields on the PVID Configuration page 
Field Description
Current Ingress Filtering Indicates whether ingress filtering is enabled for the interface.
Untagged VLANs The number of untagged VLANs for the interface.
Tagged VLANs The number of tagged VLANs for the interface.
Forbidden VLANs The number of forbidden VLANs for the interface.
Dynamic VLANs The number of dynamically added VLANs for the interface.
Configure a MAC-based VLAN
The MAC-Based VLAN feature allows incoming untagged packets to be assigned to a VLAN 
and thus classify traffic based on the source MAC address of the packet.
You define a MAC-to-VLAN mapping by configuring an entry in the MAC-to-VLAN table. An 
entry is specified through a source MAC address and the desired VLAN ID. 
The 
MAC-to-VLAN configurations are shared across all ports of the device (that is, a system-wide table exists with MAC address–to–VLAN ID mappings).
When untagged or priority-tagged packets arrive at the switch and entries exist in the MAC-to-VLAN table, the source MAC address of the packet is looked up. If an entry is found, the corresponding VLAN ID is assigned to the packet. If the packet is already priority tagged 

Configure Switching it maintains this value. Otherwise, the priority is set to zero. The assigned VLAN ID is verified 
against the VLAN table. If the VLAN is valid, ingress processing on the packet continues. Otherwise, the packet is dropped. This implies that the user is allowed to configure a MAC address mapping to a VLAN that was not created on the system.
Add a MAC-based VLAN
To add a MAC-based VLAN:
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
6. Select Switching > VLAN > Advanced > MAC Based VLAN .
The MAC Based VLAN Configuration page displays.
7. In the MAC Address field, enter a valid MAC address that must be bound to a VLAN ID. 
8. In the VLAN ID field, specify a VLAN ID in the range of 1 to 4093.
9. Click the Add button.
The MAC address is added to the VLAN mapping.
Delete a MAC address from VLAN mapping
To delete a MAC address from VLAN mapping:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.
2. Launch a web browser.

Configure Switching . In the address field of your web browser, enter the IP address of the switch.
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
6. Select Switching > VLAN > Advanced > MAC Based VLAN . 
The MAC Based VLAN Configuration page displays.
7. In the table, select the check box for the MAC address.
8. Click the Delete button.
The MAC address is removed from the VLAN mapping.
Configure protocol-based VLAN groups
You can use a protocol-based VLAN to define filtering criteria for untagged packets. By 
default, if you do not configure any port-based (IEEE 802.1Q) or protocol-based VLANs, untagged packets are assigned to VLAN 1. You can override this behavior by defining either port-based VLANs or protocol-based VLANs, or both. Tagged packets are always handled according to the IEEE 802.1Q standard and are not included in protocol-based VLANs.
If you assign a port to a protocol-based VLAN for a specific protocol, untagged frames received on that port for that protocol are assigned the protocol-based VLAN ID. Untagged frames received on the port for other protocols are assigned the port VLAN ID, either the default PVID (1) or a PVID you specifically assigned to the port using the Port VLAN Configuration page.
You define a protocol-based VLAN by creating a group. Each group forms a one-to-one 
relationship with a VLAN ID, can include one to three protocol definitions, and can include multiple ports. When you create a group, you specify a name and a group ID is assigned automatically.

Configure Switching Add a protocol-based VLAN group
You can add a protocol-based VLAN group
To add a protocol-based VLAN group:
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
6. Select Switching > VLAN > Advanced > Protocol Based VLAN Group Configuration .
The Protocol Based VLAN Group Configuration page displays.
7. In the Group ID field, type an identifier for the new group.
You can enter a number from 1 to 128.
8. In the Group Name field, type a name for the new group. 
You can enter up to 16 characters.
9. In the Protocol field, enter one or more protocols that must be associated with the group.
You can enter keywords such as arp, ip, and ipx. Separate keywords with a comma. You 
can also enter hexadecimal or decimal values in the range of 0x0600 (1536) to 0xFFFF (65535).
10. In the VLAN ID field, enter the VLAN ID. 
The ID can be any number in the range of 1 to 4093. All the ports in the group assign this 
VLAN ID to untagged packets received for the protocols that you included in this group.
11. Click the Add button.
The protocol-based VLAN group is added to the switch.

Configure Switching The view-only Ports field displays all member ports that belong to the group.
Change a protocol-based VLAN group
You can change an existing protocol-based VLAN group.
To change a protocol-based VLAN group:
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
6. Select Switching > VLAN > Advanced > Protocol Based VLAN Group Configuration .
The Protocol Based VLAN Group Configuration page displays.
7. In the table, select the check box for the protocol-based VLAN group.
8. Change the settings.
9. Click the Apply button.
Your settings saved.
Remove a protocol-based VLAN group
You can remove a protocol-based VLAN group that you no longer need.
To remove a protocol-based VLAN group:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.
2. Launch a web browser.

Configure Switching . In the address field of your web browser, enter the IP address of the switch.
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
6. Select Switching > VLAN > Advanced > Protocol Based VLAN Group Configuration .
The Protocol Based VLAN Group Configuration page displays.
7. In the table, select the check box for the protocol-based VLAN group.
8. Click the Delete button.
Your settings saved. The group is removed.
Configure protocol-based VLAN group membership
To configure protocol-based VLAN group membership:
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

Configure Switching . Click the Login button.
The System Information page displays.
6. Select Switching > VLAN > Advanced > Protocol Based VLAN Group Membership .
The Protocol Based VLAN Group Membership page displays.
7. From the Group ID menu, select the protocol-based VLAN group ID.
The Group Name field shows the name that is associated with the group.
8. In the Ports table and LAG table, click each port and LAG that you want to include in the 
protocol-based VLAN group.
A protocol-based VLAN group can include both port and LAGs. A selected port or LAG is 
displayed by a check mark.
9. Click the Apply button
Your settings are saved.
10. To show the current numbers in the selected protocol-based VLAN group, click the Current 
Members button.
Configure a voice VLAN
You can configure the settings for a voice VLAN configuration. 
To configure a voice VLAN: 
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

Configure Switching . Select Switching > VLAN > Advanced > Voice VLAN Configuration .
The Voice VLAN Configuration page displays.
7. Select the Admin Mode Disable or Enable radio button.
This specifies the administrative mode for the voice VLAN for the switch. The default is 
Disable.
8. Select the interface by taking one of the following actions:
•To configure a single interface, select the check box associated with the port, or type 
the port number in the Go To Interface field and click the Go button. 
•To configure multiple interfaces with the same settings, select the check box 
associated with each interface. 
•To configure all interfaces with the same settings, select the check box in the heading 
row.
9. From the Interface Mode menu, select the voice VLAN mode for selected interfaces:
• Disable . This is the default value.
• None . Allow the IP phone to use its own configuration to send untagged voice traffic.
• VLAN ID . Configure the phone to send tagged voice traffic.
• Dot1p . Configure voice VLAN 802.1p priority tagging for voice traffic. When this is 
selected, enter the dot1p value in the Value field.
• Untagged . Configure the phone to send untagged voice traffic.
10. In the Value field, enter the VLAN ID or Dot1p value. 
This field is enabled only when VLAN ID or Dot1p is selected as the interface mode.
11. In the CoS Override Mode field, select Disable or Enable .
The default is Disable.
12. In the Authentication Mode field, select Enable or Disable .
The default is Enable. When the authentication mode is enabled, voice traffic is allowed 
on an unauthorized voice VLAN port. When the authentication mode is disabled, devices are authorized through dot1x. 
Note: Authentication through Dot1x is possible only if Dot1x is enabled.
13. In the DSCP Value field, configure the Voice VLAN DSCP value for the port. 
The valid range is 0 to 64. The default value is 0.
14. Click the Apply button.
Your settings are saved.
The Operational State field displays the operational status of the voice VLAN on the given 
interface.

Configure Switching Configure GARP switch settings
Generic Attribute Registration Protocol (GARP) allows network devices to share information 
such as VLAN IDs and multicast group membership across a bridged LAN. That is, GARP participants can register and deregister attribute values within the LAN. When a GARP participant declares or withdraws an attribute, the attribute value is recorded for that attribute and for the interface from which the declaration or withdrawal was made.
The following applies to GARP:
•Registration occurs only on ports that receive the GARP PDU containing a declaration or 
withdrawal. 
•Deregistration occurs only if all GARP participants connected to the same LAN segment 
as the port withdraw the declaration.
GARP is part of the IEEE 802.1p extension to its 802.1D (spanning tree) specification. It includes the following:
• GARP Information Declaration (GID) . The part of GARP that generates data.
• GARP Information Propagation (GIP) . The part of GARP that distributes data.
Note: It can take up to 10 seconds for the GARP configuration changes to 
take effect.
To configure GARP switch settings:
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

Configure Switching . Select Switching > VLAN > Advanced > GARP Switch Configuration .
The GARP Switch Configuration page displays.
7. Select the GVRP Mode Disable or Enabl e radio button.
This selects the GARP VLAN registration protocol administrative mode for the switch. 
The default is Disable.
8. Click the Apply button.
Your settings are saved.
Configure GARP ports
Note: It can take up to 10 seconds for the GARP configuration changes to 
take effect.
To configure GARP ports: 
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
6. Select Switching > VLAN > Advanced > GARP Port Configuration .
The GARP Port Configuration page displays.
7. Select whether to display physical interfaces, LAGs, or both by clicking one of the following 
links above the table heading:

Configure Switching •1 (the unit ID of the switch). Only physical interfaces are displayed. This is the default 
setting.
• LAG . Only LAGs are displayed.
• All . Both physical interfaces and LAGs are displayed.
8. Select one or more interfaces by taking one of the following actions:
•To configure a single interface, select the check box associated with the port, or type 
the port number in the Go To Interface field and click the Go button. 
•To configure multiple interfaces with the same settings, select the check box 
associated with each interface. 
•To configure all interfaces with the same settings, select the check box in the heading 
row.
9. From the GVRP Mode menu, select Enable or Disable .
This specifies the GARP VLAN registration protocol administrative mode for the port. If 
you select Disable , the protocol is not active and the join time, leave time, and leave all 
time options are without any effect. The default is Disable.
10. In the Join Timer field, specify the time in centiseconds between the transmission of GARP 
PDUs registering (or reregistering) membership for a VLAN or multicast group.
Enter a number between 10 and 100 (0.1 to 1.0 seconds). The default is 20 centiseconds 
(0.2 seconds). An instance of this timer exists for each GARP participant for each port.
11. In the Leave Timer field, specify the time in centiseconds to wait after receiving an 
unregister request for a VLAN or multicast group before deleting the associated entry.
This allows time for another station to assert registration for the same attribute to 
maintain uninterrupted service. Enter a number between 20 and 600 (0.2 to 6.0 seconds). 
The default is 60 centiseconds (0.6 seconds). An instance of this timer exists for each 
GARP participant for each port.
12. In the Leave All Timer field , specify how frequently (in centiseconds) LeaveAll PDUs are 
generated. 
A LeaveAll PDU indicates that all registrations are to be deregistered soon. To maintain 
registration, participants must rejoin. The leave all period timer is set to a random value in the range of LeaveAllTime to 1.5 * LeaveAllTime. The timer is specified in centiseconds. Enter a number between 200 and 6000 (2 to 60 seconds). The default is 1000 centiseconds (10 seconds). An instance of this timer exists for each GARP participant for each port.
13. Click the Apply button.
Your settings are saved.

Configure Switching Configure Auto-VoIP
Voice over Internet Protocol (VoIP) enables telephone calls over a data network. Because 
voice traffic is typically more time-sensitive than data traffic, the Auto-VoIP feature helps provide a classification mechanism for voice packets so that they can be prioritized above data packets in order to provide better Quality of Service (QoS). With the Auto-VoIP feature, voice prioritization is provided based on call-control protocols (SIP) or OUI bits.
Configure the Auto-VoIP protocol-based settings
To prioritize time-sensitive voice traffic over data traffic, protocol-based Auto-VoIP checks for 
packets carrying the Session Initiation Protocol (SIP) VoIP protocol.
VoIP frames that are received on ports that for which the Auto-VoIP feature is enabled are marked with the specified CoS traffic class value.
To configure the Auto-VoIP protocol-based settings:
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
6. Select Switching > Auto-VoIP > Protocol-based > Port Settings .
The Protocol Based Port Settings page displays.
7. In the Protocol Based Global Settings section, specify the following global settings:
a.From the Prioritization Type menu, select Traffic Class or Remark . 
This specifies the type of prioritization. 

Configure Switching b. From the Class Value menu, specify the CoS class value to be reassigned for packets 
that the voice VLAN receives.
8. In the Protocol Based Global Settings section, specify the Auto VoIP Mode settings:
a.Select whether to display physical interfaces, LAGs, or both by clicking one of the 
following links above the table heading:
•1 (the unit ID of the switch). Only physical interfaces are displayed. This is the 
default setting.
• LAG . Only LAGs are displayed.
• All . Both physical interfaces and LAGs are displayed.
b. Select one or more interfaces by taking one of the following actions:
•To configure a single interface, select the check box associated with the port, or 
type the port number in the Go To Interface field and click the Go button. 
•To configure multiple interfaces with the same settings, select the check box 
associated with each interface. 
•To configure all interfaces with the same settings, select the check box in the 
heading row.
c. From the Auto VoIP Mode menu, select to enable or disable the Auto VoIP mode 
for the interface or interfaces.
9. Click the Apply button.
Your settings are saved.
The Operational State field displays the operational status of the interface.
Configure the Auto-VoIP OUI-based properties
With Organizationally Unique Identifier (OUI)–based Auto-VoIP, voice prioritization is 
provided based on OUI bits.
To configure the Auto-VoIP OUI-based properties:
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

Configure Switching •If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Switching > Auto-VoIP > OUI-Based > Properties .
The OUI-Based Properties page displays.
7. In the Auto-VoIP VLAN ID field, enter the VoIP VLAN ID for the switch.
By default, an Auto-VoIP with VLAN ID 4088 exists.
8. From the OUI-Based priority menu, select the OUI-based priority of the switch.
The default value is 7.
9. Click the Apply button.
Your settings are saved.
Configure the OUI-based port settings
The port settings page allows you to configure the OUI port settings.
To configure the OUI-based port settings:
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

Configure Switching . Select Switching > Auto-VoIP > OUI-based > Port Settings .
The OUI Port Settings page displays.
7. Select whether to display physical interfaces, LAGs, or both by clicking one of the following 
links above the table heading:
•1 (the unit ID of the switch). Only physical interfaces are displayed. This is the default 
setting.
• LAG . Only LAGs are displayed.
• All . Both physical interfaces and LAGs are displayed.
8. Select one or more interfaces by taking one of the following actions:
•To configure a single interface, select the check box associated with the port, or type 
the port number in the Go To Interface field and click the Go button. 
•To configure multiple interfaces with the same settings, select the check box 
associated with each interface. 
•To configure all interfaces with the same settings, select the check box in the heading 
row.
9. From the Auto VoIP Mode menu, select Disable or Enable . 
Auto-VoIP is disabled by default.
The Operational Status field displays the current operational status of each interface.
10. Click the Apply button.
Your settings are saved.
Manage the OUI table
Device hardware manufacturers can include an OUI in a network adapter to help identify a 
hardware device. The OUI is a unique 24-bit number assigned by the IEEE registration authority. The switch comes preconfigured with OUIs that identify IP phone manufacturers.
You can select an existing OUI or add a new OUI and description to identify the IP phones on 
the network.
Configure the OUI table
To configure the OUI table:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.
2. Launch a web browser.
3. In the address field of your web browser, enter the IP address of the switch.

Configure Switching If you do not know the IP address of the switch, see Access the switch on-network and 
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
6. Select Switching > Auto-VoIP > OUI-based > OUI Table .
The OUI Table page displays.
7. In the Telephony OUI(s) field, specify the VoIP OUI prefix to be added in the format 
AA:BB:CC. 
You can configure up to 32 OUIs.
8. In the Description field, enter the description for the OUI.
The maximum length of description is 32 characters.
9. Click the Add button. 
The telephony OUI entry is added.
Delete one or more OUI prefixes from the OUI table
To delete one or more OUI prefixes from the OUI table:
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

Configure Switching •If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Switching > Auto-VoIP > OUI-based > OUI Table .
The OUI Table page displays.
7. Select the check box next to each OUI prefix to be removed.
8. Click the Delete button.
The telephony OUI entries are removed.
Display the Auto-VoIP status
You can display the Auto-VoIP status.
To view the Auto-VoIP status: 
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
6. Select Switching > Auto-VoIP > Auto-VoIP Status .
The Auto-VoIP Status page displays.
7. To refresh the page, click the Refresh button.

Configure Switching The following table describes the view-only Auto-VoIP status information.
Table 38. Auto-VoIP status 
Field Description
Auto-VoIP VLAN ID The Auto-VoIP VLAN ID.
Maximum Number of Voice 
Channels SupportedThe maximum number of voice channels supported.
Number of Voice Channels DetectedThe number of VoIP channels prioritized successfully.
Configure Spanning Tree Protocol
The Spanning Tree Protocol (STP) provides a tree topology for any arrangement of network 
devices. STP also provides one path between end stations on a network, eliminating loops. 
STP (also referred to as “classic” STP) provides a single path between end stations, avoiding 
and eliminating loops. For information about configuring the global STP settings for the 
switch, see Configur e the S TP set tings and view the S TP sta tus on page 175.
The switch support the following spanning tree versions:
• CST . Common STP . For information on configuring CST, see Configur e the CST Settings 
on page 177 and Configur e the CS T por t set tings on page 178.
• MSTP . Multiple Spanning Tree Protocol (MSTP, also referred to as MST) supports 
multiple instances of spanning tree to efficiently channel VLAN traffic over different interfaces. For information on configuring MSTP, see 
Manage the MS T set tings on 
page 183 and Configur e and view the por t set tings for an MS T instance on page 186.
• RSTP . Rapid STP . Each instance of the spanning tree behaves in the manner specified in 
IEEE 802.1w, Rapid Spanning Tree (RSTP), with slight modifications in the working but not the end effect (chief among the effects is the rapid transitioning of the port to the forwarding state). For information on viewing the RSTP state, see 
View the R apid S TP 
informa tion on page 182.
The difference between the RSTP and the traditional STP (IEEE 802.1D) is the ability to 
configure and recognize full-duplex connectivity and ports that are connected to end stations, resulting in rapid transitioning of the port to the forwarding state and the suppression of 
Topology Change Notification. These features are represented by the 
parameters pointtopoint and edgeport. MSTP is compatible with both RSTP and STP. It behaves in a way that is appropriate for STP and RSTP bridges. An MSTP bridge can be configured to behave entirely as an RSTP bridge or an STP bridge.

Configure Switching Note: For two bridges to be in the same region, the force version must be 
802.1s and their configuration names, digest keys, and revision levels must match. For additional information about regions and their effect 
on network topology, refer to the IEEE 802.1Q standard.
Configure the STP settings and view the STP status
You can configure the STP settings and view the STP status on the switch.
To configure the STP settings and view the STP status:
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
6. Select Switching > STP > Basic > STP Configuration .
The Global Settings page displays.
7. Configure the following options:
• Spanning Tree State . Enable or disable the spanning tree operation on the switch. 
• STP Operation Mode . Specify the STP version for the switch. The options are STP, 
RSTP , and MSTP .
• Configuration Name . Specify an identifier for the configuration currently being used. 
It can be up to 32 alphanumeric characters. The default is the switch base MAC address.
• Configuration Revision Level . Specify an number for the configuration currently 
being used. The value allowed is between 0 and 65535. The default value is 0.

Configure Switching • Forward BPDU while STP Disabled. Enable or disable the BPDU floods. This 
specifies whether spanning tree BPDUs are forwarded while spanning tree is disabled 
on the switch.
8. Click the Apply button. 
Your settings are saved.
The following table describes the view-only STP Status fields displayed on the page.
Table 39. STP configuration status 
Field Description
Configuration Digest Key Identifier used to identify the configuration currently being used.
STP Status
Bridge Identifier The bridge identifier for the CST. It is made up using the bridge priority and 
the base MAC address of the bridge.
Time Since Topology Change The time in day-hour-minute-second format since the topology of the CST 
last changed.
Topology Change Count The number of times that the topology changed for the CST.
Topology Change The value of the topology change setting for the switch indicating whether a 
topology change is in progress on any port assigned to the CST
. Possible 
values are True and False.
Designated Root The bridge identifier of the root bridge. It is made up from the bridge priority 
and the base MAC address of the bridge.
Root Path Cost Path cost to the designated root for the CST.
Root Port Port to access the designated root for the CST.
Max Age (secs) The maximum age timer controls the maximum length of time in seconds 
that passes before a bridge port saves its configuration BPDU information.
Forward Delay (secs) The derived value of the Root Port Bridge Forward Delay setting.
Hold Time (secs) Minimum time in seconds between the transmission of configuration 
BPDUs.
CST Regional Root Priority and base MAC address of the CST regional root.
CST Path Cost Path cost to the CST tree regional root.

Configure Switching Configure the CST Settings
You can configure a common spanning tree (CST) and internal spanning tree on the switch. 
To configure the CST settings:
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
6. Select Switching > STP > Advanced > CST Configuration .
The CST Configuration page displays.
7. Specify the CST options:
• Bridge Priority . When switches or bridges are running STP, each is assigned a 
priority. After exchanging BPDUs, the switch with the lowest priority value becomes the root bridge. Specify the bridge priority value for the Common and Internal Spanning Tree (CST). The valid range is 0–61440. The bridge priority is a multiple of 4096. If you specify a priority that is not a multiple of 4096, the priority is automatically set to the next lowest priority that is a multiple of 4096. For example, if you set the priority to any value between 0 and 4095, the switch automatically sets the value to 0. 
The default value is 32768.
• Bridge Max Age (secs) . The bridge maximum age time for the Common and Internal 
Spanning Tree (CST), which indicates the time in seconds a bridge must wait before implementing a topological change. The valid range is 6–40, and the value must be less than or equal to (2 * Bridge Forward Delay) – 1 and greater than or equal to 2 * (Bridge Hello Time +1). The default value is 20.
• Bridge Hello Time (secs) . The bridge hello time for the Common and Internal 
Spanning Tree (CST), which indicates the time in seconds a root bridge must wait 

Configure Switching between configuration messages. The value is fixed at 2 seconds. The value must be 
less than or equal to (Bridge Max Age / 2) – 1. The default hello time value is 2.
• Bridge Forward Delay (secs). The bridge forward delay time, which indicates the 
time in seconds a bridge must remains in a listening and learning state before forwarding packets. The value must be greater or equal to (Bridge Max Age / 2) + 1. 
The time range is from 4 seconds to 30 seconds. The default value is 15 seconds.
• Spanning Tree Maximum Hops . 
 The maximum number of bridge hops the 
information for a particular CST instance can travel before being discarded. The valid range is 6–40. The default is 20 hops.
8. Click the Apply button.
Your settings are saved.
The following table describes the view-only MSTP status information that is displayed.
Table 40. STP advanced CST configuration, MSTP status 
Field Description
MST ID Table consisting of the MST instances (including the CST) and the 
corresponding VLAN IDs associated with each of them.
VID ID Table consisting of the VLAN IDs and the corresponding FID 
associated with each of them.
FID ID Table consisting of the FIDs and the corresponding VLAN IDs 
associated with each of them.
Configure the CST port settings
You can configure a common spanning tree (CST) and internal spanning tree on a specific 
port on the switch. 
A port can become diagnostically disabled (D-Disable) when DOT1S experiences a severe 
error condition. 
The most common cause is when the DOT1S software experiences BPDU 
flooding. The flooding criteria are such that DOT1S receives more than 15 BPDUs in a 3-second interval. The other causes for DOT1S D-Disable are extremely rare.
To configure the CST port settings:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is of
f-network using an Ethernet cable.
2. Launch a web browser .
3. In the address field of your web browser , enter the IP address of the switch.
If you do not know the IP address of the switch, see Access the switch on-network and 
connected to the Internet on page 17 or Access the switch of f-network and not 
connected to the Internet on page 22. 

Configure Switching The device UI login page displays.
4. Enter one of the following passwords:
•Enter your device admin password.
•If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Switching > STP > Advanced > CST Port Configuration .
The Port Configuration page displays.
7. Select whether to display physical interfaces, LAGs, or both by clicking one of the following 
links above the table heading:
•1 (the unit ID of the switch). Only physical interfaces are displayed. This is the default 
setting.
• LAG . Only LAGs are displayed.
• All . Both physical interfaces and LAGs are displayed.
8. Select one or more interfaces by taking one of the following actions:
•To configure a single interface, select the check box associated with the port, or type 
the port number in the Go To Interface field and click the Go button. 
•To configure multiple interfaces with the same settings, select the check box 
associated with each interface. 
•To configure all interfaces with the same settings, select the check box in the heading 
row.
9. From the STP Status menu, select the option to enable or disable the spanning tree 
administrative mode associated with the port or port channel.
The possible values are Enable and Disable. The default value is Enable.
10. From the Fast Link menu, select whether the specified port is an edge port within the CST.
The possible values are Enable and Disable. The default value is Disable.
11. From the BPDU Forwarding menu, configure BPDU forwarding.
The possible values are Enable and Disable. The default value is Disable. When BPDU 
forwarding is enabled, the switch forwards the BPDU traffic arriving on this port when STP is disabled on this port.
12. From the Auto Edge menu, specify if the port is allowed to become an edge port if it does 
not detect BPDUs for some duration.
The possible values are Enable and Disable. The default value is Enable.
13. In the Path Cost field, set the path cost to a new value for the specified port in the common 
and internal spanning tree. 

Configure Switching Specify a value in the range of 0 to 200000000. The default is 0. When the path cost is set 
to 0, the value is updated with the external path cost from a received STP packet.
14. In the Priority field, specify the priority for a particular port within the CST . 
The port priority is set in multiples of 16. For example if you attempt to set the priority to 
any value between 0 and 15, it is set to 0. If you try to set it to any value between 16 and (2*16 – 1), it is set to 16, and so on. 
The range is 0 to 240. The default value is 128.
15. In the External Port Path Cost field, set the external path cost to a new value for the 
specified port in the spanning tree. 
The value range is 0 to 200000000. The default is 0.
16. Click the Apply button. 
Your settings are saved.
17. T o refresh the page, click the Refresh button.
The following table describes the view-only information displayed on the page.
Table 41. CST port configuration 
Field Description
Port State The forwarding state of this port. The default is Disabled.
Port Path Cost The automatically calculated path cost, which is based on the link speed of 
the port if the configured value in the Path Cost field zero.
Port ID The port identifier for the specified port within the CST. It is made up from 
the port priority and the interface number of the port.
Hello Timer The value of the setting for the CST. The default is 2 seconds.
View the CST port status
You can display the common spanning tree (CST) and internal spanning tree for a specific 
port on the switch.
To view the CST port status: 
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

Configure Switching . Enter one of the following passwords:
•Enter your device admin password.
•If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Switching > STP > Advanced > CST Port Status .
The CST Port Status field displays.
7. Select whether to display physical interfaces, LAGs, or both by clicking one of the following 
links above the table heading:
•1 (the unit ID of the switch). Only physical interfaces are displayed. This is the default 
setting.
• LAG . Only LAGs are displayed.
• All . Both physical interfaces and LAGs are displayed.
8. To refresh the page, click the Refresh button.
The following table describes the view-only CST status information displayed on the page.
Table 42. CST port status 
Field Description
Interface Identify the physical or port channel interfaces associated with VLANs 
associated with the CST.
Port Role Each MST bridge port that is enabled is assigned a port role for each spanning tree. The port role is one of the following values: Root Port, Designated Port, Alternate Port, Backup Port, Master Port, or Disabled Port.
Designated Root Root bridge for the CST. It is made up using the bridge priority and the base MAC address of the bridge.
Designated Cost Path cost offered to the LAN by the designated port.
Designated Bridge Bridge identifier of the bridge with the designated port. It is made up using the bridge priority and the base MAC address of the bridge.
Designated Port Port identifier on the designated bridge that offers the lowest cost to the LAN. It is made up from the port priority and the interface number of the port.
Topology Change Acknowledge Identifies whether the topology change acknowledgement flag is set for the next BPDU to be transmitted for this port. It is either True or False.
Edge port Indicates whether the port is enabled as an edge port. It is either Enabled or Disabled.
Point-to-point MAC Derived value of the point-to-point status.

Configure Switching View the Rapid STP information
You can view information about the Rapid Spanning Tree (RSTP) port status. 
To view information about RSTP:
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
6. Select Switching > STP > Advanced > RSTP .
The the Rapid STP page displays.
7. Select whether to display physical interfaces, LAGs, or both by clicking one of the following 
links above the table heading:
•1 (the unit ID of the switch). Only physical interfaces are displayed. This is the default 
setting.
• LAG . Only LAGs are displayed.
• All . Both physical interfaces and LAGs are displayed.CST Regional Root Bridge identifier of the CST regional root. It is made up using the bridge 
priority and the base MAC address of the bridge.
CST Path Cost Path cost to the CST regional root.
Port Forwarding State The forwarding state of this port.Table 42. CST port status (continued)
Field Description

Configure Switching . To refresh the page, click the Refresh button.
The following table describes the view-only Rapid STP status information displayed on the 
page.
Table 43. Rapid STP status information 
Field Description 
Interface The physical or port channel interfaces associated with VLANs associated with the CST.
Role Each MST bridge port that is enabled is assigned a port role for each spanning tree. The port 
role is one of the following: Root Port, Designated Port, 
Alternate Port, Backup Port, Master 
Port, or Disabled Port.
Mode Specifies the spanning tree operation mode. Different modes are STP, RSTP, and MSTP.
Fast Link Indicates whether the port is enabled as an edge port.
Status The forwarding state of this port.
Manage the MST settings
You can configure a multiple spanning tree (MST) on the switch. 
Configure an MST instance
To configure an MST instance:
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
6. Select Switching > STP > Advanced > MST Configuration .

Configure Switching The MST Configuration page displays.
7. Configure the MST values:
• MST ID. Specify the ID of the MST to create. The valid values for this are 1 to 4094. 
This is visible only when the select option of the MST ID select box is selected.
• Priority . The bridge priority value for the MST. When switches or bridges are running 
STP, each is assigned a priority. After exchanging BPDUs, the switch with the lowest 
priority value becomes the root bridge. The bridge priority is a multiple of 4096. If you specify a priority that is not a multiple of 4096, the priority is automatically set to the next lowest priority that is a multiple of 4096. For example, if you set the priority to any value between 0 and 4095, the switch automatically sets the value to 0. The default value is 32768. The valid range is 0–61440.
• VLAN ID . 
 The menu includes all VLANs that are configured on the switch. You can 
select VLANs that must be associated with the MST instance or clear VLANs that are already associated with the MST instance.
8. Click the Add button.
The MST is added.
For each configured instance, the view-only information described in the following table displays on the page.
Table 44. MST configuration 
Field Description
Bridge Identifier The bridge identifier for the selected MST instance. It is made up using the 
bridge priority and the base MAC address of the bridge.
Last TCN The time in day:hour:minute:second format since the topology of the 
selected MST instance last changed.
Topology Change Count Number of times that the topology changed for the selected MST instance.
Topology Change The value of the topology change setting for the switch indicating if a 
topology change is in progress on any port assigned to the selected MST 
instance. It is either 
True or False.
Designated Root The bridge identifier of the root bridge. It is made up from the bridge priority 
and the base MAC address of the bridge
Root Path Cost Path cost to the designated root for this MST instance.
Root Port Port to access the designated root for this MST instance.
Modify an MST instance
To modify an MST instance:
1. Connect your computer to the same network as the switch.

Configure Switching You can use a WiFi or wired connection to connect your computer to the network, or 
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
6. Select Switching > STP > Advanced > MST Configuration .
The MST Configuration page displays.
7. Select the check box next to the instance.
You can select multiple check boxes to apply the same setting to all selected ports.
8. Update the values.
9. Click the Apply button.
Your settings are saved.
Delete an MST instance
To delete an MST instance:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.
2. Launch a web browser.
3. In the address field of your web browser, enter the IP address of the switch.
If you do not know the IP address of the switch, see Access the switch on-network and 
connected to the Internet on page 17 or Access the switch of f-network and not 
connected to the Internet on page 22. 
The device UI login page displays.

Configure Switching . Enter one of the following passwords:
•Enter your device admin password.
•If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Switching > STP > Advanced > MST Configuration .
The MST Configuration page displays.
7. Select the check box for the instance.
8. Click the Delete button.
The MST instance is removed.
Configure and view the port settings for an MST instance
You can configure and display the Multiple Spanning Tree (MST) settings on a specific port 
on the switch.
A port can become diagnostically disabled (D-Disable) when DOT1S experiences a severe 
error condition. The most common cause is when the DOT1S software experiences BPDU flooding. The flooding criteria is such that DOT1S receives more than 15 BPDUs in a 3-second interval. The other causes for DOT1S D-Disable are extremely rare.
To configure and view the port settings for an MST instance:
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

Configure Switching . Click the Login button.
The System Information page displays.
6. Select Switching > STP > Advanced > MST Port Configuration .
The MST Port Configuration page displays.
Note: If no MST instances were configured on the switch, the page displays 
a “No MSTs Available” message.
7. From the Select MST menu, select an MST instance.
8. Select whether to display physical interfaces, LAGs, or both by clicking one of the following 
links above the table heading:
•1 (the unit ID of the switch). Only physical interfaces are displayed. This is the default 
setting.
• LAG . Only LAGs are displayed.
• All . Both physical interfaces and LAGs are displayed.
9. Select one or more interfaces by taking one of the following actions:
•To configure a single interface, select the check box associated with the port, or type 
the port number in the Go To Interface field and click the Go button. 
•To configure multiple interfaces with the same settings, select the check box 
associated with each interface. 
•To configure all interfaces with the same settings, select the check box in the heading 
row.
10. Configure the MST values for the selected interfaces:
• Port Priority . The priority for a particular port within the selected MST instance. The 
port priority is set in multiples of 16. If you specify a value that is not a multiple of 16, the priority is set to the priority is automatically set to the next lowest priority that is a multiple of 16. For example, if you set a value between 0 and 15, the priority is set to 0. If you specify a number between 16 and 31, the priority is set to 16. Specify a value in the range of 0–240.
• Port Path Cost . Set the path cost to a new value for the specified port in the selected 
MST instance. Specify a value in the range of 0–200000000.
11. Click the Apply button.
Your settings are saved.
12. To refresh the page, click the Refresh button.

Configure Switching The following table describes the view-only MST port configuration information displayed on 
the Spanning Tree CST Configuration page.
Table 45. MST port status information 
Field Description
Operational Port Path Cost The actual port path cost.
Auto-calculated Port Path 
CostIndicates whether the path cost is automatically calculated (Enabled) or not 
(Disabled). Path cost is calculated based on the link speed of the port if the configured value for Port Path Cost is zero.
Port ID The port identifier for the specified port within the selected MST instance. It is 
made up from the port priority and the interface number of the port.
Port Up Time Since Counters Last ClearedThe time since the counters were last cleared, displayed in days, hours, 
minutes, and seconds.
Port Mode The Spanning Tree Protocol administrative mode that is associated with the port 
or port channel. 
The possible values are Enable and Disable.
Port Forwarding State Indicates the current STP state of a port. If enabled, the port state determines what forwarding action is taken on traf
fic. Possible port states are as follows:
Port Role Each MST bridge port that is enabled is assigned a port role for each spanning tree. 
The port role is one of the following: Root Port, Designated Port, Alternate 
Port, Backup Port, Master Port, or Disabled Port.
Designated Root The root bridge for the selected MST instance. It is made up using the bridge 
priority and the base MAC address of the bridge.
Designated Cost The cost of the port participating in the STP topology. Ports with a lower cost are 
less likely to be blocked if STP detects loops.
Designated Bridge The bridge identifier of the bridge with the designated port. It is made up using 
the bridge priority and the base MAC address of the bridge.
Designated Port The port identifier on the designated bridge that offers the lowest cost to the 
LAN. It is made up from the port priority and the interface number of the port.• Manual Forwarding. STP is currently disabled on the port. The port 
forwards traffic while learning MAC addresses.
• Discarding . The port is currently blocked. The port cannot forward traffic 
nor can it learn MAC addresses.
• Learning. The port is currently in the learning mode. The port cannot 
forward traffic. However, it can learn new MAC addresses.
• Forwarding. The port is currently in the forwarding mode. The port can 
forward traffic and learn new MAC addresses

Configure Switching View the STP Statistics
You can view information about the number and type of bridge protocol data units (BPDUs) 
transmitted and received on each port.
To view the spanning tree statistics: 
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
6. Select Switching > STP > Advanced > STP Statistics .
The STP Statistics page displays.
7. Select whether to display physical interfaces, LAGs, or both by clicking one of the following 
links above the table heading:
•1 (the unit ID of the switch). Only physical interfaces are displayed. This is the default 
setting.
• LAG . Only LAGs are displayed.
• All . Both physical interfaces and LAGs are displayed.
8. To refresh the page, click the Refresh button.
The following table describes the information available about the STP Statistics page.
Table 46. STP Statistics 
Field Description
Interface Selects one of the physical or port channel interfaces of the switch.
STP BPDUs Received Number of STP BPDUs received at the selected port.

Configure Switching Configure multicast
Multicast IP traffic is traffic that is destined to a host group. Host groups for IPv4 multicast are 
identified by class D addresses, which range from 224.0.0.0 to 239.255.255.255. Host groups for IPv6 multicast are identified by the prefix ff00::/8. 
View, search, or clear the MFDB table
The Multicast Forwarding Database (MFDB) holds the port membership information for all 
active multicast address entries. The key for an entry consists of a VLAN ID and MAC address pair. Entries can contain data for more than one protocol.
To view, search, or clear the MFDB table:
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
5. Click the Login button.STP BPDUs Transmitted Number of STP BPDUs transmitted from the selected port.
RSTP BPDUs Received Number of RSTP BPDUs received at the selected port.
RSTP BPDUs Transmitted Number of RSTP BPDUs transmitted from the selected port.
MSTP BPDUs Received Number of MSTP BPDUs received at the selected port.
MSTP BPDUs Transmitted Number of MSTP BPDUs transmitted from the selected port.Table 46. STP Statistics (continued)
Field Description

Configure Switching The System Information page displays.
6. Selec t Switching > Multicast > MFDB > MFDB T able.
The MFDB Table page displays.
7. In the Search by MAC Address field, enter a MAC address. 
Enter six two-digit hexadecimal numbers separated by colons, for example 
00:01:23:43:45:67. 
8. Click the Login button.
If the address exists, the entry is displayed. An exact match is required.
Table 47. MFDB table information 
Field Description
MAC Address The multicast MAC address for which you requested data.
VLAN ID The VLAN ID to which the multicast MAC address is related.
Component The component that is responsible for this entry in the Multicast Forwarding Database. 
Possible values are IGMP snooping, GMRP
, Static Filtering and MLD snooping.
Type The type of the entry. Static entries are those that are configured by the end user. 
Dynamic entries are added to the table as a result of a learning process or protocol.
Description The text description of this multicast table entry. Possible values are Management 
Configured, Network Configured, and Network 
Assisted.
Forwarding Interfaces The resultant forwarding list is derived from combining all the forwarding interfaces and 
removing the interfaces that are listed as the static filtering interfaces.
View the MFDB statistics
To view the MFDB statistics: 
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

Configure Switching •If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Switching > Multicast > MFDB > MFDB Statistics .
The MFDB Statistics page displays.
7. T o refresh the page, click the Refresh button.
The following table describes the view-only MFDB statistics fields.
Table 48. MFDB Statistics information 
Field Description
Max MFDB Table Entries The maximum number of entries that the Multicast Forwarding Database 
table can hold.
Most MFDB Entries Since Last 
ResetThe largest number of entries that were present in the Multicast Forwarding 
Database table since last reset. 
This value is also known as the MFDB 
high-water mark.
Current Entries The current number of entries in the Multicast Forwarding Database table.
Configure the auto-video multicast settings
You can configure the auto-video settings.
To configure auto-video multicast settings:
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

Configure Switching For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Switching > Multicast > Auto-Video .
The Auto-Video Configuration page displays.
7. Select one of the following radio buttons:
•Select the Disable radio button to globally disable Auto-Video administrative mode 
for the switch.
•Select the Enable radio button to globally enable Auto-Video administrative mode for 
the switch.
The Auto-Video VLAN field shows the ID of the Auto-Video VLAN.
8. Click the Apply button.
Your settings are saved.
Manage IGMP snooping
Internet Group Management Protocol (IGMP) snooping is a feature that allows a switch to 
forward IPv4 multicast traffic intelligently. Multicast IPv4 traffic is traffic that is destined to a host group. Host groups are identified by class
 D IP addresses, which range from 224.0.0.0 
to 239.255.255.255. Based on the IGMP query and report messages, the switch forwards traffic only to the ports that request the multicast traffic. This prevents the switch from broadcasting the traffic to all ports and possibly affecting network performance.
A traditional Ethernet network can be separated into different network segments to prevent 
placing too many devices onto the same shared media. Bridges and switches connect these segments. When a packet with a broadcast or multicast destination address is received, the switch forwards a copy to each of the remaining network segments in accordance with the IEEE MAC Bridge standard. Eventually, the packet is made accessible to all nodes connected to the network.
This approach works well for broadcast packets that are intended to be detected or 
processed by all connected nodes. For multicast packets, this approach could lead to a less efficient use of the network bandwidth, particularly when the packets are intended for a small number of nodes only. Packets are flooded into network segments where no node is receptive to the packet. Although nodes rarely incur any processing overhead to filter packets addressed to unrequested group addresses, the nodes cannot transmit new packets onto the shared media while the multicast packets are being flooded. Such as waste of bandwidth is even worse when the LAN segment is not shared, for example in full-duplex links.
Allowing switches to snoop IGMP packets can solve this problem. While the IGMP packets 
are being forwarded throughout the network, the switch uses the information in the packets to determine which segments must receive packets that are directed to the group address.

Configure Switching Configure IGMP snooping
You can configure the settings for IGMP snooping, which is used to build forwarding lists for 
multicast traffic.
To configure IGMP snooping:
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
6. Select Switching > Multicast > IGMP Snooping > IGMP Snooping Configuration .
The IGMP Snooping Configuration page displays.
7. Select the IGMP Snooping Status Enable or Disable radio button.
This specifies the administrative mode for IGMP snooping for the switch. The default is 
Disable.
8. Select the Validate IGMP IP header Enable or Disable radio button.
When IGMP IP header validation is enabled, any IGMP IP header must include the 
Router Alert, ToS, and TTL information. Otherwise, the IGMP packet is discarded. The default value is Enable.
9. Click the Apply button.
Your settings are saved.
10. To refresh the page, click the Refresh button.

Configure Switching The following table displays the view-only information about the global IGMP snooping status 
and statistics on the page.
Table 49. IGMP Snooping Configuration information 
Field Description
Multicast Control Frame Count The number of multicast control frames that are processed by the CPU.
Interfaces Enabled for IGMP 
SnoopingThe interfaces that are enabled for IGMP snooping.
VLAN IDs Enabled For IGMP Snooping The IDs of the VLANs that are enabled for IGMP snooping.
VLAN IDs Enabled For IGMP Snooping QuerierThe IDs of the VLANs that are enabled for IGMP snooping querier.
Configure IGMP snooping for interfaces
To configure IGMP snooping for interfaces:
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
6. Select Switching > Multicast > IGMP Snooping > IGMP Snooping Interface 
Configuration .
The IGMP Snooping Interface Configuration page displays.

Configure Switching . Select whether to display physical interfaces, LAGs, or both by clicking one of the following 
links above the table heading:
•1 (the unit ID of the switch). Only physical interfaces are displayed. This is the default 
setting.
• LAG . Only LAGs are displayed.
• All . Both physical interfaces and LAGs are displayed.
8. Select one or more interfaces by taking one of the following actions:
•To configure a single interface, select the check box associated with the port, or type 
the port number in the Go To Interface field and click the Go button. 
•To configure multiple interfaces with the same settings, select the check box 
associated with each interface. 
•To configure all interfaces with the same settings, select the check box in the heading 
row.
9. From the Admin Mode menu, select Disable or Enable .
This specifies the interface mode for the selected interface for IGMP snooping for the 
switch. The default is Disable.
10. In the Host Timeout field, specify the time that the switch must wait for a report for a 
particular group on a particular interface before it deletes that interface from the group. 
Enter a value between 1 and 3600 seconds. The default is 260 seconds.
11. In the Max Response Time field, specify the time that the switch must wait after sending a 
query on an interface because it did not receive a report for a particular group on that interface. 
Enter a value greater or equal to 1 and less than the group membership interval in 
seconds. The default is 10 seconds. The configured value must be less than the group membership interval.
12. In the MRouter Timeout field, specify the time that the switch must wait to receive a query 
on an interface before removing it from the list of interfaces with multicast routers attached. 
Enter a value between 0 and 3600 seconds. The default is 0 seconds. A value of zero 
indicates an infinite time-out, that is, no expiration.
13. From the Fast Leave Mode menu, select whether fast leave mode is enabled.
The options are Enable and Disable . The default is Disable. 
14. Click the Apply button. 
Your settings are saved.

Configure Switching View, search, or clear the IGMP snooping table
You can view and clear all entries in the Multicast Forwarding Database that were created for 
IGMP snooping.
To view, search, or clear the IGMP snooping table:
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
6. Select Switching > Multicast > IGMP Snooping > IGMP Snooping Table .
The IGMP Snooping Table page displays.
7. In the Search By MAC Address field, specify the MAC address for which you want to view 
the MFDB table entry.
Enter six two-digit hexadecimal numbers separated by colons, for example 
00:01:23:43:45:67. 
8. Click the Login button.
If the address exists, the entry is displayed. An exact match is required.
The following table describes the information in the IGMP snooping table.
Table 50. IGMP Snooping Table information 
Field Description 
MAC Address The multicast MAC address for which the switch holds forwarding and/or filtering 
information. The format is six two-digit hexadecimal numbers that are separated by colons, for example, 01:00:5e:45:67:89.
VLAN ID The VLAN ID for which the switch holds forwarding and filtering information. 

Configure Switching Configure IGMP snooping for VLANs
To configure IGMP snooping for VLANs:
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
6. Select Switching > Multicast > IGMP Snooping > IGMP Snooping VLAN Configuration .
The IGMP Snooping VLAN Configuration page displays.
7. To enable IGMP snooping on a VLAN, in the VLAN ID field, enter the VLAN ID.
8. Configure the IGMP snooping settings for the VLAN:
• Admin Mode . Enable or disable IGMP snooping for the specified VLAN ID. The 
default is Disable.
• Fast Leave Mode . Enable or disable the IGMP snooping fast leave mode for the 
specified VLAN ID. The default is Disable.Type The type of the entry. Static entries are those that are configured by the end 
user. Dynamic entries are added to the table as a result of a learning process or protocol.
Description The text description of this multicast table entry. Possible values are 
Management Configured, Network Configured, and Network Assisted.
Interface The interfaces that are designated for forwarding (Fwd) and filtering (Flt) for the 
associated address.Table 50. IGMP Snooping Table information (continued)
Field Description 

Configure Switching • Host Timeout . Set the value for group membership interval of IGMP snooping for the 
specified VLAN ID. The valid range is Maximum Response Time + 1 to 3600 seconds. 
The default is 260 seconds.
• Maximum Response Time . Set the value for the maximum response time of IGMP 
snooping for the specified VLAN ID. The valid range is from 1 to 25 seconds. The default is 10 seconds. The configured value must be lower than the value that you specify in the Host Timeout field.
• MRouter Timeout . Set the value for multicast router expiry time of IGMP snooping for 
the specified VLAN ID. The valid range is 0 to 3600 seconds.
• Report Suppression Mode . Enable or disable IGMP snooping report suppression 
mode for the specified VLAN ID. IGMP snooping report suppression allows the suppression of the IGMP reports sent by the multicast hosts by building a Layer 3 membership table. The results is that only the most essential reports are sent to the IGMP routers so that the routers can continue to receive the multicast traffic.The default is Disable.
• Querier Mode . Enable or disable the IGMP querier mode for the specified VLAN ID. 
If proxy querier mode is disabled, an IGMP proxy query with source IP 0.0.0.0 is not sent in response to an IGMP leave packet. The default is Disable.
• Query Interval . Set the IGMP query interval for the specified VLAN ID. The valid 
range is 1 to 1800 seconds. The default is 60 seconds.
9. Click the Apply button. 
Your settings are saved.
Configure one or more IGMP multicast router interfaces
You can configure an interface as the designated interface to which a multicast router is 
attached. All IGMP packets snooped by the switch are forwarded to the multicast router reachable from this interface. Configuring a multicast router interface is usually not required because the switch automatically detects the multicast router and forwards IGMP packets accordingly. It is required only if you want to make sure that the multicast router always receives IGMP packets from the switch in a complex network. 
To configure one or more IGMP multicast router interfaces:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.
2. Launch a web browser.
3. In the address field of your web browser, enter the IP address of the switch.
If you do not know the IP address of the switch, see Access the switch on-network and 
connected to the Internet on page 17 or Access the switch of f-network and not 
connected to the Internet on page 22. 
The device UI login page displays.

Configure Switching . Enter one of the following passwords:
•Enter your device admin password.
•If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Switching > Multicast > IGMP Snooping > Multicast Router Configuration .
The Multicast Router Configuration page displays.
7. Select whether to display physical interfaces, LAGs, or both by clicking one of the following 
links above the table heading:
•1 (the unit ID of the switch). Only physical interfaces are displayed. This is the default 
setting.
• LAG . Only LAGs are displayed.
• All . Both physical interfaces and LAGs are displayed.
8. Select one or more interfaces by taking one of the following actions:
•To configure a single interface, select the check box associated with the port, or type 
the port number in the Go To Interface field and click the Go button. 
•To configure multiple interfaces with the same settings, select the check box 
associated with each interface. 
•To configure all interfaces with the same settings, select the check box in the heading 
row.
9. In the Multicast Router field, select Enable or Disable .
10. Click the Apply button.
Your settings are saved.
Configure an IGMP multicast router VLAN
You can configure an interface to forward only snooped IGMP packets from a specific VLAN 
to the multicast router attached to the interface. This configuration is usually not required because the switch automatically detects a multicast router and forwards the IGMP packets accordingly. It is required only if you want to make sure that the multicast router always receives IGMP packets from the switch in a complex network. 
To configure a m ulticast router VLAN: 
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.
2. Launch a web browser.

Configure Switching . In the address field of your web browser, enter the IP address of the switch.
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
6. Select Switching > Multicast > IGMP Snooping > Multicast Router VLAN 
Configuration .
The Multicast Router VLAN Configuration page displays.
7. From the Interface menu, select the interface.
8. In the VLAN ID field, enter the VLAN ID.
9. From the Multicast Router menu, select Enable or Disable .
10. Click the Apply button.
Your settings are saved.
IGMP snooping querier overview
IGMP snooping requires that one central switch or router periodically query all end-devices 
on the network to announce their multicast memberships. This central device is the IGMP querier. The IGMP query responses, known as IGMP reports, keep the switch updated with the current multicast group membership on a port-by-port basis. If the switch does not receive updated membership information in a timely fashion, it stops forwarding multicasts to the port where the end device is located.
You can configure and display information about IGMP snooping queriers on the network 
and, separately, on VLANs.

Configure Switching Configure an IGMP snooping querier
You can configure the settings for an IGMP snooping querier.
To configure the settings for an IGMP snooping querier:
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
6. Select Switching > Multicast > IGMP Snooping Querier > Querier Configuration .
The Querier Configuration page displays.
7. Configure the following settings:
• Querier Admin Mode . Enable or disable IGMP snooping for the switch. The default is 
Disable.
• Snooping Querier IP Address . Enter the snooping querier IP address to be used as 
the source address in periodic IGMP queries. This address is used when no address is configured on the VLAN on which a query is being sent.
• IGMP Version . Specify the IGMP protocol version used in periodic IGMP queries. 
The range is 1 to 2. The default value is 2.
• Query Interval (secs) . Specify the time interval in seconds between periodic queries 
sent by the snooping querier. The query interval must be a value in the range of 1 and 1800. The default value is 60.
• Querier Expiry Interval (secs) . Specify the time interval in seconds after which the 
last querier information is removed. The querier expiry Interval must be a value in the range of 60 and 300. The default value is 125.

Configure Switching . Click the Apply button. 
Your settings are saved.
Configure an IGMP snooping querier for VLANs
You can configure IGMP queriers for use with VLANs on the network.
To configure IGMP snooping for a VLAN:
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
6. Select Switching > Multicast > IGMP Snooping Querier > Querier VLAN Configuration .
The Querier VLAN Configuration page displays.
7. From the VLAN ID menu, select New Entry .
8. Configure the following settings:
• VLAN ID . The VLAN ID for which the IGMP snooping querier is to be enabled. 
• Querier Election Participate Mode . Enable or disable querier this mode:
- Disable . Upon seeing another querier of the same version in the VLAN, the 
snooping querier moves to the non-querier state.
- Enable . The snooping querier participates in querier election, in which the lowest 
IP address operates as the querier in that VLAN. The other querier moves to non-querier state.
• Snooping Querier VLAN Address . Specify the snooping querier IP address to be 
used as the source address in periodic IGMP queries sent on the specified VLAN.

Configure Switching . Click the Apply button.
Your settings are saved.
Remove the IGMP snooping querier settings from a VLAN
You can remove the IGMP snooping querier settings from a VLAN.
To remove the IGMP snooping querier settings from a VLAN:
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
6. Select Switching > Multicast > IGMP Snooping Querier > Querier VLAN Configuration .
The Querier VLAN Configuration page displays.
7. From the VLAN ID menu, select the VLAN ID
8. Click the Delete button.
Your settings saved. The IGMP snooping querier settings are removed from the VLAN. 
(The VLAN itself is not deleted.)
Display the status of the IGMP snooping querier for VLANs
To display the status of the IGMP snooping querier VLANs:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.

Configure Switching . Launch a web browser.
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
6. Select Switching > Multicast > IGMP Snooping Querier > Querier VLAN Status .
The Querier VLAN Status page displays.
7. To refresh the page, click the Refresh button.
The following table describes the view-only information displayed on the page.
Table 51. Querier VLAN Status information 
Field Description
VLAN ID The VLAN ID on which IGMP snooping querier is administratively enabled 
and the VLAN exists in the VLAN database.
Operational State The operational state of the IGMP snooping querier on a VLAN. It can be in 
any of the following states:
• Querier . The snooping switch is the querier in the VLAN. The snooping 
switch sends out periodic queries with a time interval equal to the configured querier query interval. If the snooping switch finds a better querier in the VLAN, it moves to non-querier mode.
• Non-Querier . The snooping switch is in non-querier mode in the VLAN. 
If the querier expiry interval timer expires, the snooping switch moves into querier mode.
• Disabled . The snooping querier is not operational on the VLAN. The 
snooping querier moves to disabled mode when IGMP snooping is not operational on the VLAN or when the querier address is not configured or the network management address is also not configured.
Operational Version The operational IGMP protocol version of the querier.
Last Querier Address The IP address of the last querier from which a query was snooped on the 
VLAN.

Configure Switching Manage MLD snooping
In IPv6 networks, Multicast Listener Discovery (MLD) snooping performs a similar function as 
IGMP does in IPv4 networks. With MLD snooping, IPv6 multicast data is selectively forwarded to ports that are configured to receive the data, instead of being flooded to all ports in a VLAN. The ports are determined by snooping IPv6 multicast control packets.
A multicast listener is a device that is configured to receive IPv6 multicast packets. MLD is 
used by IPv6 multicast routers to discover the presence of multicast listeners on its directly-attached links and to discover which multicast packets are of interest to neighboring devices.
The MLD protocol is derived from IGMP. MLD version 1 (MLDv1) is equivalent to IGMPv2, 
and MLD version 2 (MLDv2) is equivalent to IGMPv3. MLD is a subprotocol of Internet Control Message Protocol version 6 (ICMPv6), and MLD messages are a subset of ICMPv6 messages, identified in IPv6 packets by a preceding Next Header value of 58.
Enable MLD snooping
You can enable MLD snooping, which is used to build forwarding lists for multicast traffic.
To enable MLD snooping:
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
•Enter your device admin password.Last Querier Version The IGMP protocol version of the last querier from which a query was 
snooped on the VLAN.
Operational Max Response Time The maximum response time to be used in the queries that are sent by the 
snooping querier.Table 51. Querier VLAN Status information (continued)
Field Description

Configure Switching •If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Switching > Multicast > MLD Snooping > Configuration .
The MLD Snooping Configuration page displays.
7. Select the MLD Snooping Admin Mode Enable radio button.
By default, the Disable radio button is selected.
8. Click the Apply button.
Your settings are saved.
9. T o refresh the page, click the Refresh button.
The following table describes the view-only MLD Snooping Configuration fields.
Table 52. MLD Snooping Configuration information 
Field Definition
Multicast Control Frame Count The number of multicast control frames that were processed by the CPU.
Interfaces Enabled for MLD 
SnoopingThe interfaces on which MLD snooping is administratively enabled. MLD 
snooping must be enabled globally and on an interface for the interface to be able to snoop MLD packets to determine which segments must receive multicast packets directed to the group address.
VLAN IDs Enabled For MLD SnoopingThe VLANs on which MLD snooping is administratively enabled.
Configure MLD snooping for interfaces
To configure MLD snooping for interfaces:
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

Configure Switching . Enter one of the following passwords:
•Enter your device admin password.
•If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Switching > Multicast > MLD Snooping > Interface Configuration .
The MLD Snooping Interface Configuration page displays.
7. Select whether to display physical interfaces, LAGs, or both by clicking one of the following 
links above the table heading:
•1 (the unit ID of the switch). Only physical interfaces are displayed. This is the default 
setting.
• LAG . Only LAGs are displayed.
• All . Both physical interfaces and LAGs are displayed.
8. Select one or more interfaces by taking one of the following actions:
•To configure a single interface, select the check box associated with the port, or type 
the port number in the Go To Interface field and click the Go button. 
•To configure multiple interfaces with the same settings, select the check box 
associated with each interface. 
•To configure all interfaces with the same settings, select the check box in the heading 
row.
9. From the Admin Mode menu, select to enable or disable the interface mode for the 
selected interface for MLD snooping for the switch. 
The default is Disable.
10. In the Membership Interval field, specify the time that the switch must wait for a report for a 
particular group on a particular interface before it deletes that interface from the group. 
The valid range is from 2 to 3600 seconds. The configured value must be greater than the 
maximum response time. The default is 260 seconds.
11. In the Max Response Time in seconds field, specify the time that the switch must wait after 
sending a query on an interface because it did not receive a report for a particular group on that interface.
Enter a value greater than or equal to 1 and less than the group membership interval in 
seconds. The default is 10 seconds. The configured value must be less than the group membership interval.
12. In the Expiration Time field, specify the time that the switch must wait to receive a query on 
an interface before removing the interface from the list of interfaces with multicast routers attached.

Configure Switching Enter a value between 0 and 3600 seconds. The default is 0 seconds. A value of zero 
indicates an infinite time-out, that is, no expiration.
13. From the Fast Leave menu, select to enable or disable Fast Leave on the interface.
If Fast Leave is enabled, the interface can be immediately removed from the Layer 2 
forwarding table when the switch receives an MLD leave message for a multicast group without first sending MAC-based general queries. The default is Disable.
14. Click the Apply button.
Your settings are saved.
Configure the MLD VLAN settings
To configure the MLD VLAN settings:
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
6. Select Switching > Multicast > MLD Snooping > MLD VLAN Configuration .
The MLD VLAN Configuration page displays.
7. In the VLAN ID field, specify the VLAN IDs for which MLD snooping is enabled.
8. From the Fast Leave menu, select to enable or disable the MLD snooping Fast Leave 
mode for the specified VLAN ID.
9. In the Membership Interval field, set the value for the group membership interval of MLD 
snooping for the specified VLAN ID. 
The valid range is Maximum Response Time + 1 to 3600.

Configure Switching . In the Maximum Response Time field, set the value for the maximum response time of 
MLD snooping for the specified VLAN ID. 
The valid range is 1 to Group Membership Interval –1. This value must be less than the 
group membership interval value.
11. In the Multicast Router Expiry Time field, set the value for the multicast router expiration 
time of MLD snooping for the specified VLAN ID. 
The valid range is 0 to 3600.
12. Click the Add button.
MLD snooping is enabled on the specified VLAN.
Modify the MLD snooping settings for a VLAN
To the modify MLD snooping settings for a VLAN:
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
6. Select Switching > Multicast > MLD Snooping > MLD VLAN Configuration .
The MLD VLAN Configuration page displays.
7. Select the check box next to the VLAN ID.
8. Change the settings.
9. Click the Apply button.
Your settings are saved.

Configure Switching Remove MLD snooping from a VLAN
To remove MLD snooping from a VLAN:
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
6. Select Switching > Multicast > MLD Snooping > MLD VLAN Configuration .
The MLD VLAN Configuration page displays.
7. Select the check box next to the VLAN ID.
8. Click the Delete button.
MLD snooping is removed from the VLAN.
Configure one or more MLD multicast router interfaces
To configure one or more MLD multicast router interfaces: 
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.
2. Launch a web browser.
3. In the address field of your web browser, enter the IP address of the switch.
If you do not know the IP address of the switch, see Access the switch on-network and 
connected to the Internet on page 17 or Access the switch of f-network and not 
connected to the Internet on page 22. 

Configure Switching The device UI login page displays.
4. Enter one of the following passwords:
•Enter your device admin password.
•If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Switching > Multicast > MLD Snooping > Multicast Router Configuration .
The Multicast Router Configuration page displays.
7. Select whether to display physical interfaces, LAGs, or both by clicking one of the following 
links above the table heading:
•1 (the unit ID of the switch). Only physical interfaces are displayed. This is the default 
setting.
• LAG . Only LAGs are displayed.
• All . Both physical interfaces and LAGs are displayed.
8. Select one or more interfaces by taking one of the following actions:
•To configure a single interface, select the check box associated with the port, or type 
the port number in the Go To Interface field and click the Go button. 
•To configure multiple interfaces with the same settings, select the check box 
associated with each interface. 
•To configure all interfaces with the same settings, select the check box in the heading 
row.
9. From the Multicast Router menu, select to enable or disable the multicast router for the 
selected interfaces.
10. Click the Apply button.
Your settings are saved.
Configure an MLD multicast router VLAN
To configure an MLD multicast router VLAN:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.
2. Launch a web browser.
3. In the address field of your web browser, enter the IP address of the switch.

Configure Switching If you do not know the IP address of the switch, see Access the switch on-network and 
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
6. Select Switching > Multicast > MLD Snooping > Multicast Router VLAN Configuration .
The Multicast Router VLAN Configuration page displays.
7. From the Interface menu, select the interface for which you want the multicast router to be 
enabled.
8. In the VLAN ID field, specify the VLAN ID.
9. From the Multicast Router menu, select to enable or disable the multicast router for the 
VLAN ID.
10. Click the Apply button.
Your settings are saved.
Configure an MLD snooping querier
You can configure the settings for an MLD snooping querier.
To configure an MLD snooping querier:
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

Configure Switching •If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Switching > Multicast > MLD Snooping > Querier Configuration .
The MLD Snooping Querier Configuration page displays.
7. Select the Querier Admin Mode Enable or Disable radio button to specify if MLD snooping 
is enabled for the switch. 
The default is Disable.
8. In the Querier Address field, specify the snooping querier IP address that must be used 
as the source address in periodic MLD queries.
This address is used when no address is configured on the VLAN on which query is being 
sent. The supported IPv6 formats are x:x:x:x:x:x:x:x and x::x.
Note: The MLDP Version field always states MLD protocol version 1. This is 
the version that is used in periodic MLD queries.
9. In the Query Interval (secs) field, specify the period in seconds between periodic queries 
sent by the snooping querier. 
The range is from 1 to 1800 seconds. The default is 60 seconds.
10. In the Querier Expiry Interval (secs) field, specify the period in seconds after which the last 
querier information is removed. 
The range is from 60 to 300 seconds. The default is 60 seconds.
11. Click the Apply button.
Your settings are saved.
The page displays the VLAN IDs enabled for MLD snooping querier.
Configure an MLD snooping querier for a VLAN
You can configure an MLD querier for use with a VLAN on the network.
To configure an MLD snooping querier for a VLAN:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.
2. Launch a web browser.
3. In the address field of your web browser, enter the IP address of the switch.

Configure Switching If you do not know the IP address of the switch, see Access the switch on-network and 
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
6. Select Switching > Multicast > MLD Snooping > Querier VLAN Configuration .
The MLD Snooping Querier VLAN Configuration page displays.
7. In the VLAN ID field, either specify a new VLAN or change an existing VLAN:
• Specify a new VLAN . In the VLAN ID field, enter the ID for a new VLAN.
• Change an existing VLAN . Select the check box for an existing VLAN.
8. From the Querier Election Participate Mode menu, select to enable or disable the querier 
election participate mode:
• Disabled : If the switch detects another querier of the same version in the VLAN, the 
snooping querier moves to the non-querier state.
• Enabled : The snooping querier participates in querier election, in which the lowest 
numbered IPv6 address operates as the querier in that VLAN. The other querier moves to non-querier state.
9. In the Querier VLAN Address field, specify the IPv6 address to be used as the source 
address in periodic IGMP queries that are sent on the VLAN.
10. Either add the new VLAN or save the settings for the existing VLAN:
• Add the new VLAN : Click the Add button.
The VLAN is added.
• Save the settings for the existing VLAN : Click the Apply button.
Your settings are saved.

Configure Switching The following table describes the view-only fields on the page.
Table 53. Querier VLAN configuration information 
Field Description
Operational State The operational state of the MLD snooping querier on a VLAN:
Operational Version The operational MLD protocol version of the querier.
Last Querier Address The IP address of the last querier from which a query was snooped on the 
VLAN.
Last Querier Version The MLD protocol version of the last querier from which a query was 
snooped on the VLAN.
Operational Max Response Time The maximum response time to be used in the queries that are sent by the 
snooping querier
.
Remove the MLD snooping querier settings for a VLAN
You can remove the MLD snooping querier settings for a VLAN.
To remove the MLD snooping querier settings for a VLAN:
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
•Enter your device admin password.• Querier: The snooping switch is the querier in the VLAN. The snoop-
ing switch sends out periodic queries with a time interval equal to the 
configured querier query interval. If the snooping switch finds a better querier in the VLAN, it moves to non-querier mode.
• Non-Querier: The snooping switch is in non-querier mode in the 
VLAN. If the querier expiry interval timer expires, the snooping switch moves into querier mode.
• Disabled: The snooping querier is not operational on the VLAN. The 
snooping querier moves to disabled mode when MLD snooping is not operational on the VLAN or when the querier address is not configured or the network management address is also not configured.

Configure Switching •If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Switching > Multicast > MLD Snooping > Querier VLAN Configuration .
The MLD Snooping Querier VLAN Configuration page displays.
7. Select the check box for the VLAN for which you want to remove the IGMP snooping querier 
settings.
8. Click the Delete button.
Your settings are saved. (The VLAN itself is not deleted.)
Configure multicast VLAN registration
IGMP snooping helps to limit multicast traffic when member ports are in the same VLAN. 
However, when ports belong to different VLANs, a copy of the multicast stream is sent to each VLAN with member ports in the multicast group. Multicast VLAN registration (MVR) eliminates the need to duplicate the multicast traffic when multicast group member ports belong to different VLANs.
MVR uses a dedicated multicast VLAN to forward multicast traffic over the L2 network. Only one multicast source VLAN (MVLAN) can be configured per switch, and it is used only for certain multicast traffic, such as traffic from an IPTV application, to avoid duplication of multicast streams for clients in different VLANs. Clients can dynamically join or leave the multicast VLAN without interfering with their membership in other VLANs.
MVR, like IGMP snooping, allows a Layer 2 switch to listen to IGMP messages to learn about multicast group membership.
You can configure basic, advanced, group, interface, or group membership settings.
Configure the global MVR settings
To configure the global MVR settings: 
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.
2. Launch a web browser.
3. In the address field of your web browser, enter the IP address of the switch.

Configure Switching If you do not know the IP address of the switch, see Access the switch on-network and 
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
6. Select Switching > MVR > Basic > MVR Configuration .
The MVR Configuration page displays.
7. From the MVR Running menu, select Enable or Disable .
The default is Disable.
8. In the MVR Multicast VLAN field, specify the VLAN on which MVR multicast data is 
received. 
All source ports belong to this VLAN. The value can be set in a range from 1 to 4093. The 
default value is 1.
9. In the MVR Global Query Response Time field, set the maximum time that the switch must 
wait for an IGMP group membership report before removing the port from the multicast 
group membership.
This time applies only to receiver-port leave processing. When an IGMP query is sent 
from a receiver port, the switch waits for the default or configured MVR query time for an IGMP group membership report before removing the port from the multicast group membership. The value is equal to tenths of a second. The range is from 1 to 100 tenths. 
The default is 5 tenths or one-half.
10. From the MVR Mode menu, specify the MVR mode of operation.
Select compatible (the default mode) to block IGMP group membership reports on 
source ports. Select dynamic to allow IGMP group membership reports on source ports.
11. Click the Apply button.
Your settings are saved.
12. To refresh the page, click the Refresh button.

Configure Switching The following table describes the view-only information displayed on the page.
Table 54. MVR Configuration information 
Field Definition
MVR Max Multicast Groups The maximum number of multicast groups that MVR supports. 
MVR Current Multicast Groups The number of MVR groups allocated. 
Configure an MVR group
To configure an MVR group: 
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
6. Select Switching > MVR > Advanced > MVR Group Configuration .
The MVR Group Configuration page displays.
7. In the MVR Group IP field, specify the IP address for the new MVR group.
8. In the Count field, specify the number of contiguous MVR groups. 
This number helps you to create multiple MVR groups through a single click of the Add 
button. If the field is empty
, then clicking the button creates only one new group. The field 
is displayed as empty for each particular group. The range is from 1 to 256.
9. Click the Add button.
The MVR group is added. 

Configure Switching The following table describes the view-only information displayed on the page.
Table 55. MVR Group Configuration 
Field Definition
Status The status of the specific MVR group. 
Members The list of ports that participate in the specific MVR group. 
Remove an MVR group
You can remove an MVR group that you no longer need.
To remove an MVR group: 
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
6. Select Switching > MVR > Advanced > MVR Group Configuration .
The MVR Group Configuration page displays.
7. Select the check box for the MVR group.
8. Click the Delete button.
The MVR group is removed.

Configure Switching Configure MVR group membership
To configure MVR group membership:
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
6. Select Switching > MVR > Advanced > MVR Group Membership .
The MVR Group Membership page displays.
7. From the MVR Group IP menu, select the IP multicast address of the MVR group. 
8. In the Ports table, click each port that you want to make a member of the MVR group.
A selected port is shown by a check mark.
9. In the LAG table, click each LAG that you want to make a member of the MVR group.
A selected LAG is shown by a check mark.
10. Click the Apply button.
Your settings are saved. 

Configure Switching Configure the MVR interface settings
To configure the MVR interface setting:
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
6. Select Switching > MVR > Advanced > MVR Interface Configuration .
The MVR Interface Configuration page displays.
7. Select whether to display physical interfaces, LAGs, or both by clicking one of the following 
links above the table heading:
•1 (the unit ID of the switch). Only physical interfaces are displayed. This is the default 
setting.
• LAG . Only LAGs are displayed.
• All . Both physical interfaces and LAGs are displayed.
8. Select one or more interfaces by taking one of the following actions:
•To configure a single interface, select the check box associated with the port, or type 
the port number in the Go To Interface field and click the Go button. 
•To configure multiple interfaces with the same settings, select the check box 
associated with each interface. 
•To configure all interfaces with the same settings, select the check box in the heading 
row.
9. From the Admin Mode menu, specify whether MVR is enabled by selecting Enable or 
Disable .
The default is Disable. 

Configure Switching . From the Type menu, specify whether the port is an MVR receiver or an MVR source by 
selecting receiver or a source .
The default port type is none.
11. From the Immediate Leave menu, specify whether the Immediate Leave feature is enabled 
by selecting Enable or Disable .
The default is Disable.
12. Click the Apply button.
Your settings are saved.
13. To refresh the page, click the Refresh button.
The Status field shows the status for each interface.
View the MVR statistics
To view the MVR statistics:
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
6. Select Switching > MVR > Advanced > MVR Statistics .
The MVR Statistics page displays.
7. To refresh the page, click the Refresh button.

Configure Switching The following table describes the view-only information displayed on the page.
Table 56. MVR Statistics information 
Field Definition
IGMP Query Received The number of received IGMP queries.
IGMP Report V1 Received The number of received IGMP V1 reports. 
IGMP Report V2 Received The number of received IGMP V2 reports. 
IGMP Leave Received The number of received IGMP leaves. 
IGMP Query Transmitted The number of transmitted IGMP queries.
IGMP Report V1 Transmitted The number of transmitted IGMP V1 reports. 
IGMP Report V2 Transmitted The number of transmitted IGMP V2 reports. 
IGMP Leave Transmitted The number of transmitted IGMP leaves. 
IGMP Packet Receive Failures The number of IGMP packet receive failures. 
IGMP Packet Transmit Failures The number of IGMP packet transmit failures.
View, search, and manage the MAC 
address table
You can view or configure the MAC address table. This table contains information about 
unicast entries for which the switch holds forwarding or filtering information. This information 
lets the transparent bridging function determine how an incoming frame must be propagated. If you clear the MAC address entries in the MAC address table, only the dynamic entries are removed.
View, search, or clear the MAC address table
To view, search, or clear the MAC address table:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is of
f-network using an Ethernet cable.
2. Launch a web browser .
3. In the address field of your web browser , enter the IP address of the switch.
If you do not know the IP address of the switch, see Access the switch on-network and 
connected to the Internet on page 17 or Access the switch of f-network and not 
connected to the Internet on page 22. 

Configure Switching The device UI login page displays.
4. Enter one of the following passwords:
•Enter your device admin password.
•If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Switching > Address Table > Basic > Address Table .
The MAC Address Table page displays.
7. Use the Search menu and field to search for a MAC address, VLAN ID, or interface 
number:
• Search by MAC Address. From the Search menu, select MAC Address, and enter 
the 6-byte hexadecimal MAC address in two-digit groups separated by colons, for example, 01:23:45:67:89:AB. 
Then click the Go button. 
If the address exists, that entry is displayed as the first entry followed by the remaining (higher) MAC addresses. 
An exact match is required.
• Search VLAN ID . From the Search menu, select VLAN ID, and enter the VLAN ID, 
for example, 100. 
Then c lick the Go button.
• Search Interface . From the Search menu, select Interface , and enter the interface ID 
using the respective interface naming convention (for example, g1 or l1). 
Then click the 
Go button. 
The following table describes the view-only information displayed on the page.
Table 57. MAC Address Table information 
Field Description
Total MAC Addresses The number of total MAC addresses learned or configured.
VLAN ID The VLAN ID associated with the MAC address.
MAC Address The unicast MAC address for which the switch holds forwarding and/or filtering 
information. 
The format is a 6-byte MAC address that is separated by colons, for 
example 01:23:45:67:89:AB.
Interface The interface upon which this address was learned.
Status The status of this entry. The meanings of the values are as follows:
• Static. The value of the corresponding instance was added by the system or a user 
and cannot be relearned.
• Learned. The value of the corresponding instance was learned, and is being used.
• Management. The value of the corresponding instance is also the value of an 
existing instance of dot1dStaticAddress.

Configure Switching Set the dynamic address aging interval
You can set the address aging interval for the forwarding database. This is the time-out 
period in seconds for aging out dynamically learned forwarding information.
To set the dynamic address aging interval:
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
6. Select Switching > Address Table > Advanced > Dynamic Address .
The Dynamic Address page displays.
7. In the Address Aging Timeout (seconds) field, specify the time-out period in seconds for 
aging out dynamically learned forwarding information.
802.1D-1990 recommends a default of 300 seconds. The value can be any number 
between 10 and 1000000 seconds. The default is 300.
8. Click the Apply button.
Your settings are saved. 

Configure Switching Add a static MAC address to the MAC address table
Static MAC address entries are the ones that you manually add to the MAC address table for 
a specific interface and VLAN.
To add a static MAC address to the MAC address table:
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
6. Select Switching > Address Table > Advanced > Static MAC Address .
The Static MAC Address page displays.
7. From the Interface menu, select the interface or LAG.
8. In the Static MAC Address field, enter the MAC address.
9. From the VLAN ID menu, select the VLAN ID that must be associated with the MAC 
address.
10. Click the Add button.
The static MAC address is added to the switch.

Configure Switching Remove a static MAC address from the MAC address table
You can remove a static MAC address that you no longer need.
To remove a static MAC address from the MAC address table:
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
5. Select Switching > Address Table > Advanced > Static MAC Address .
The Static MAC Address page displays.
6. From the Interface menu, select the interface or LAG.
7. Select the check box for the MAC address.
8. Click the Delete button.
The static MAC address is removed from the MAC address table.
Configure Layer 2 loop protection
Loops inside a network are costly because they consume resources and reduce the 
performance of the network. Detecting loops manually can be cumbersome.
The switch can automatically identify loops in the network. You can enable loop protection 
per port or globally.
If loop protection is enabled, the switch sends predefined PDU packets to a Layer 2 broadcast destination address (FF:FF:FF:FF:FF:FF) on all ports for which the feature is enabled. You can selectively disable PDU packet transmission for loop protection on specific ports even while port loop protection is enabled. If the switch receives a packet with the previously mentioned broadcast destination address, the source MAC address in the packet 

Configure Switching is compared with the MAC address of the switch. If the MAC address does not match, the 
packet is forwarded to all ports that are members of the same VLAN, just like any other broadcast packet. The packet is not forwarded to the port from which it was received. 
If the source MAC address matches the MAC address of the switch, the switch can perform one of the following actions, depending on how you configure the action:
•The port is shut down.
•A log message is generated. (If a syslog server is configured, the log message can be 
sent to the syslog server.)
•The port is shut down and a log message is generated.
Loop protection is not intended for ports that serve as uplinks between spanning tree–aware 
switches. It is intended for unmanaged switches that drop spanning tree BPDUs. Loop protection detects physical and logical loops between Ethernet ports on a device. You must enable loop protection globally before you can enable and configure it at the interface level. Loop protection is supported on physical interfaces and static LAG interfaces, but not on dynamic LAG interfaces.
Configure global Layer 2 loop protection
To configure L2 loop protection globally:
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
6. Select Switching > L2 Loop Protection > L2 Loop Protection Configuration .
The Global L2 Loop Protection Configuration page displays.

Configure Switching . To enable or disable loop protection feature, select the Admin Mode Enable or Disable 
radio button.
By default, the Disable radio button is selected.
8. From the TLV Advertised Interval menu, select the time in seconds between transmission 
of loop packets.
The default transmit interval is 5 seconds.
9. From the Max PDU Receive menu, select the maximum number of packets to be received 
before an action is taken. 
The default is 1.
10. In the Recovery Timer field, enter the time in seconds after which a port is disabled when a 
loop is detected.
The range is from 0 to 604800 seconds. The default is 0 seconds, which means that the 
port is not reenabled until you manually reenable the port.
11. Click the Apply button.
Your settings are saved. 
View and configure Layer 2 loop protection on a port
To view and configure L2 loop protection on a port:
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
6. Select Switching > L2 Loop Protection > L2 Loop Protection Configuration .

Configure Switching The Global L2 Loop Protection Configuration page displays.
7. Scroll down to the L2 Loop Protection Interface Configuration section.
8. Select whether to display physical interfaces, LAGs, or both by clicking one of the following 
links above the table heading:
•1 (the unit ID of the switch). Only physical interfaces are displayed. This is the default 
setting.
• LAG. Only LAGs are displayed.
• All . Both physical interfaces and LAGs are displayed.
9. Select one or more interfaces by taking one of the following actions:
•T o configure a single interface, select the check box associated with the port, or type 
the port number in the Go To Interface field and click the Go button. 
•T o configure multiple interfaces with the same settings, select the check box 
associated with each interface. 
•T o configure all interfaces with the same settings, select the check box in the heading 
row.
10. From the Keep Alive menu, select Enable or Disable to specify whether keep-alives are 
enabled on an interface.
The default is Disable.
11. From the RX Action menu, select the action that occurs when the switch detects a loop on 
an interface:
• Log . The switch logs a message.
• Disable. The switch disables the interface. This is the default action.
• Both. The switch both logs a message and disables the interface.
12. Click the Apply button.
Your settings are saved. 
13. Click the Clear button to clear all the statistics in the table.
14. Click the Refresh button to refresh the page with the latest information about the switch.
The following table describes the view-only information displayed on the page.
Table 58. L2 Loop Protection Interface Information
Field Description
Loop Detected Shows whether a loop is detected on the interface. If the interface is dis-
abled and then reenabled, the status changes to No again.
Loop Count The number of packets that were received after the loop was detected.
Time Since Last Loop The time that elapsed since the loop was detected.
Port Status The status of the interface (Enabled, Disabled, or D-Disabled, which stands 
for diagnostically disabled).