# 5 Configure Quality of Service

> Source: `Netgear-GS510TPP/GS510TPP_UserManual_EN.pdf` (pages 269-299)
> Model: GS510TPP (8-Port Gigabit PoE+ Smart Switch, 190W)

---

2695
5Configure Quality of Service
This chapter contains the following sections:
•Quality of Service concepts
•Manage Class of Service
•Manage Dif ferentia ted Services

Configure Quality of Service Quality of Service concepts
In a switch, each physical port consists of one or more queues for transmitting packets on the 
attached network. Multiple queues per port are often provided to give preference to certain packets over others based on user-defined criteria. When a packet is queued for transmission in a port, the rate at which it is serviced depends on how the queue is configured and possibly the amount of traffic present in the other queues of the port. If a delay is necessary, packets are held in the queue until the scheduler authorizes the queue for transmission. As queues become full, packets can no longer be held for transmission and are dropped by the switch.
Quality of Service (QoS) is a means of providing consistent, predictable data delivery by distinguishing packets with strict timing requirements from those that are more tolerant of delay. Packets with strict timing requirements are given special treatment in a QoS-capable network. With this in mind, all elements of the network must be QoS capable. The presence of at least one node that is not QoS capable creates a deficiency in the network path, and the performance of the entire packet flow is compromised.
Manage Class of Service
The Class of Service (CoS) queueing feature lets you directly configure certain aspects of 
switch queueing. This provides the desired QoS behavior for different types of network traffic when the complexities of DiffServ are not required. The priority of a packet arriving at an interface can be used to steer the packet to the appropriate outbound CoS queue through a mapping table. CoS queue characteristics that affect queue mapping, such as minimum guaranteed bandwidth or transmission rate shaping, are user configurable at the queue (or port) level.
Eight queues per port are supported. 
CoS configuration concepts
You can set the Class of Service trust mode for an interface. Each port in the switch can be 
configured to trust one of the packet fields (802.1p or IP DSCP), or to not trust any packet’s priority designation (untrusted mode). If the port is set to a trusted mode, it uses a mapping table appropriate for the trusted field being used. This mapping table indicates the CoS queue to which the packet must be forwarded on the appropriate egress port. Of course, the trusted field must exist in the packet for the mapping table to be of any use. If this is not the case, default actions are performed. These actions involve directing the packet to a specific CoS level configured for the ingress port as a whole, based on the existing port default priority as mapped to a traffic class by the current 802.1p mapping table.
Alternatively, when a port is configured as untrusted, it does not trust any incoming packet 
priority designation and uses the port default priority value instead. All packets arriving at the 

Configure Quality of Service ingress of an untrusted port are directed to a specific CoS queue on the appropriate egress 
ports, in accordance with the configured default priority of the ingress port. This process is also used for cases where a trusted port mapping cannot be honored, such as when a non-IP packet arrives at a port configured to trust the IP DSCP value.
Configure the global CoS settings
A global configuration setting is automatically applied to all interfaces on the switch.
To configure CoS trust mode settings on all interfaces:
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
6. Select QoS> CoS > Basic > CoS Configuration .
The Cos Configuration page displays.
7. Either configure the same CoS trust mode settings for all CoS-configurable interfaces or 
configure CoS settings per interface.
By default, the Global radio button is selected.
•To configure the same CoS trust mode settings for all CoS configurable interfaces, do 
the following:
a. Select the Global radio button.
b. From the Global Trust Mode menu, select one of the following trust mode 
options for ingress traffic on the switch:
- Untrusted . Do not trust any CoS packet marking at ingress.

Configure Quality of Service - 802.1p . The eight priority tags that are specified in IEEE 802.1p are p0 to p7. 
The QoS setting lets you map each of the eight priority levels to one of seven 
internal hardware priority queues. The default mode is 802.1p.
- DSCP . The six most significant bits of the DiffServ field are called the 
Differentiated Services Code Point (DSCP) bits.
•To configure CoS settings per interface, do the following:
a. Select the Interface radio button.
b. From the Interface Trust Mode menu, select one of the following trust mode 
options:
- Untrusted . Do not trust any CoS packet marking at ingress.
- 802.1p . The eight priority tags that are specified in IEEE 802.1p are p0 to p7. 
The QoS setting lets you map each of the eight priority levels to one of seven 
internal hardware priority queues. The default mode is 802.1p.
- DSCP . The six most significant bits of the DiffServ field are called the 
Differentiated Services Code Point (DSCP) bits.
8. Click the Apply button.
Your settings are saved.
Configure the CoS settings for an interface
You can configure the trust mode for one or more interfaces and apply an interface shaping 
rate to all interfaces or to a specific interface.
To configure CoS settings for an interface:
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

Configure Quality of Service The System Information page displays.
6. Select QoS > CoS > Advanced > CoS Interface Configuration .
The CoS Interface Configuration page displays.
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
9. From the Interface Trust Mode menu, select one of the following trust mode options for 
ingress traffic on the selected interfaces: 
• Untrusted . Do not trust any CoS packet marking at ingress.
• 802.1p . The eight priority tags that are specified in IEEE 802.1p are p0 to p7. The 
QoS setting lets you map each of the eight priority levels to one of seven internal hardware priority queues. The default value is 802.1p.
• DSCP . The six most significant bits of the DiffServ field are called the Differentiated 
Services Code Point (DSCP) bits.
10. In the Interface Shaping Rate field, specify the maximum egress bandwidth allowed.
This setting is used to shape the outbound transmission rate in increments of 1 percent in 
a range of 0–100. This value is controlled independently of any per-queue maximum bandwidth configuration. It is effectively a second-level shaping mechanism. The default value is 0. The value 0 means that the maximum is unlimited. 
11. Click the Apply button. 
Your settings are saved.
Configure the CoS queue settings for an interface
You can define what a particular queue does by configuring switch egress queues. You can 
control how much bandwidth is used by the queue, the queue depth during times of congestion, and the scheduling of packet transmission from all queues on a port. Each port contains its own CoS queue-related configuration.
For information about configuring CoS queue settings globally, see Configur e the global 
CoS set tings on page 271. 

Configure Quality of Service To configure CoS queue settings for an interface:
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
6. Select QoS > CoS > Advanced > Interface Queue Configuration .
The Interface Queue Configuration page displays.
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
9. From the Queue ID menu, select the queue from 0 to 7 to be configured.
10. In the Minimum Bandwidth field, specify the minimum guaranteed bandwidth allotted to the 
queue on the interface.
Setting this value higher than its corresponding maximum bandwidth automatically 
increases the maximum to the same value. The default value is 0. The range is from 0 to 

Configure Quality of Service in increments of 1. The value 0 means that no guaranteed minimum bandwidth is 
applied. The sum of the individual minimum bandwidth values for all queues on the selected interface cannot exceed the maximum (100).
The setting applies only to the queue that you select from the Queue ID menu.
11. From the Scheduler Type menu, select one of the following options:
• Strict . The interface services traffic with the highest priority on a queue first.
• Weighted . The interface uses weighted round robin to associate a weight to each 
queue. This is the default setting.
The Queue Management Type field displays the queue depth management technique 
that is used for queues on the interface. By default, this method is Taildrop, irrespective of your selection from the Scheduler Type menu.
12. Click the Apply button. 
Your settings are saved.
Map 802.1p priorities to queue
You can view or change which internal traffic classes are mapped to the 802.1p priority class 
values in Ethernet frames that the device receives. The priority-to-traffic class mappings can be applied globally or per interface. The mapping allows the switch to group various traffic types (for example, data or voice) based on their latency requirements and give preference to time-sensitive traffic.
To map 802.1p priorities to queues:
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

Configure Quality of Service . Select QoS > CoS > Advanced > 802.1p to Queue Mapping .
The 802.1p to Queue Mapping page displays.
7. Either configure the same CoS trust mode settings for all CoS-configurable interfaces or 
configure CoS settings per interface by selecting an interface from the Interface menu.
By default, the Global radio button is selected, and your selection is applied to all 
interfaces.
8. In the 802.1p to Queue Mapping table, map each of the eight 802.1p priorities to a queue 
(internal traffic class).
The 802.1p Priority row contains traffic class selectors for each of the eight 802.1p 
priorities to be mapped. The priority goes from low (0) to high (7). For example, traffic with a priority of 0 is for most data traffic and is sent using best effort. Traffic with a higher priority, such as 7, might be time-sensitive traffic, such as voice or video. 
The values in the menu under each priority represent the traffic class. The traffic class is 
the hardware queue for a port. Higher traffic class values indicate a higher queue position. Before traffic in a lower queue is sent, it must wait for traffic in higher queues to be sent.
9. Click the Apply button. 
Your settings are saved.
Map DSCP values to queues
You can map an internal traffic class to a DSCP value.
To map DSCP values to queues:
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

Configure Quality of Service . Click the Login button.
The System Information page displays.
6. Select QoS > CoS > Advanced > DSCP to Queue Mapping .
The DSCP to Queue Mapping page displays.
7. For each DSCP value, select from the corresponding Queue menu which internal traffic 
class must be mapped to the DSCP value.
The traffic class is the hardware queue for a port. Higher traffic class values indicate a 
higher queue position. Before traffic in a lower queue is sent, it must wait for traffic in higher queues to be sent. 
The allowed Per Hop Behavior (PHBs) values, apart from other DSCP experimental 
values, are as follows:
• Class Selector (CS) PHB . These values are based on IP precedence. 
• Assured Forwarding (AF) PHB . These values define four main levels to sort and 
manipulate some flows within the network. 
• Expedited Forwarding (EF) PHB . These values are used to prioritize traffic for 
real-time applications. In many situations, if the network exceeded traffic and you need some bandwidth guaranteed for an application, the EF traffic must receive this rate independently of the intensity of any other traffic attempting to transit the node.
8. Click the Apply button.
Your settings are saved.
Manage Differentiated Services
Differentiated Services (DiffServ) support allows traffic to be classified into streams and given 
certain QoS treatment in accordance with defined per-hop behaviors. 
Standard IP-based networks provide best-effort data delivery service. Best-effort service implies that the network delivers the data in a timely fashion, although there is no guarantee. If congestion occurs, packets might be delayed, sent sporadically, or dropped. For typical Internet applications, such as email and file transfers, a slight degradation in service is acceptable and in many cases unnoticeable. However, any degradation of service can negatively affect applications with strict timing requirements, such as voice and multimedia.
Defining DiffServ
To use DiffServ for QoS, you must first define the following categories and their criteria:
1. Class . Create classes and define class criteria.
2. Policy . Create policies, associate classes with policies, and define policy statements.
3. Service . Add a policy to an inbound interface.

Configure Quality of Service Packets are classified and processed based on defined criteria. The classification criteria are 
defined by a class. The processing is defined by a policy’s attributes. Policy attributes can be defined on a per-class instance basis, and it is these attributes that are applied when a match occurs. A policy can contain multiples classes. When the policy is active, the actions taken depend on which class matches the packet.
Note the following about the DiffServ process:
•Packets are filtered and processed based on defined criteria. The filtering criteria is 
defined by a class. The processing is defined by a policy's attributes. Policy attributes can be defined on a per-class instance basis, and it is these attributes that are applied when a match occurs.
•The configuration process begins with defining one or more match criteria for a class. 
Then one or more classes are added to a policy. Policies are then added to interfaces.
Packet processing begins by testing the match criteria for a packet. The All class type option 
specifies that each match criteria within a class must evaluate to true for a packet to match that class. The Any class type option specifies that at least one match criteria must evaluate 
to true for a packet to match that class. Classes are tested in the order in which they were added to the policy. A policy is applied to a packet when a class match within that policy is found.
Configure the DiffServ mode and display the entries in the 
DiffServ private MIB tables
You can enable or disable DiffServ and display the current and maximum number of rows in 
each of the main DiffServ private MIB tables.
To configure the DiffServ mode and display the entries in the DiffServ private MIB tables: 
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

Configure Quality of Service For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select QoS > DiffServ > Advanced > DiffServ Configuration.
The DiffServ Configuration page displays.
7. Select the administrative mode for Dif fServ:
• Enable. Dif ferentiated services are active. This is the default setting.
• Disable. The DiffServ configuration is retained and can be changed but is not active. 
8. Click the Apply button.
Your settings are saved.
The following table describes the information displayed in the Status table on the DiffServ 
Configuration page.
Table 70. DiffServ Status information 
Field Description
Class table The number of configured DiffServ classes out of the total allowed on the switch.
Class Rule table The number of configured class rules out of the total allowed on the switch.
Policy table The number of configured policies out of the total allowed on the switch.
Policy Instance table The number of configured policy class instances out of the total allowed on the 
switch.
Policy Attributes table The number of configured policy attributes (attached to the policy class instances) 
out of the total allowed on the switch.
Service table The number of configured services (attached to the policies on specified interfaces) 
out of the total allowed on the switch.
Configure a DiffServ class
You can add a new DiffServ class name, or rename or delete an existing class. You can also 
define the criteria to associate with a DiffServ class. As packets are received, these DiffServ 
classes are used to prioritize packets. You can set up multiple match criteria in a class. The logic is a Boolean logical AND for this criteria. After creating a class, click the class link to the Class page.
Add and configure a DiffServ class
To create and configure a DiffServ class:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is of
f-network using an Ethernet cable.

Configure Quality of Service . Launch a web browser.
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
6. Select QoS > DiffServ > Advanced > Class Configuration .
The Class Configuration page displays.
7. In the Class Name field, enter a class name.
The Class Name field also lists all the existing DiffServ class names, from which you can 
select one for modification or deletion. The class name can be 1 to 31 alphanumeric characters in length.
8. From the Class Type menu, select the class type.
The switch supports only the class type value All, which means that all the various match 
criteria defined for the class are satisfied for a packet match. All signifies the logical AND 
statement of all the match criteria. You can select the class type only when you are creating a new class. After the class is created, the Class Type field becomes 
nonconfigurable.
9. Click the Add button.
The new class is added.
10. After creating the class, click the class name, which is a hyperlink.
The page on which you can define the class configuration displays.
11. Define the criteria that must be associated the DiffServ class:
• Match Every . Select this radio button to add a match condition that considers all 
packets to belong to the class. The only selection from the Match Every menu is Any.
• Reference Class . Select this radio button to reference another class for criteria. The 
match criteria defined in the reference class function as match criteria in addition to the match criteria that you define for the selected class. After you select the radio button, the classes that can be referenced are displayed. Select the class to reference. A class can reference at most one other class of the same type. 

Configure Quality of Service • Class of Service . Select this radio button to require the Class of Service (CoS) value 
in an Ethernet frame header to match the specified CoS value. This option lists all the values for the Class of Service match criterion in the range 0 to 7 from which one can be selected.
• VLAN . Select this radio button to require a packet’s VLAN ID to match a VLAN ID or a 
VLAN ID within a continuous range. If you configure a range, a match occurs if a packet’s VLAN ID is the same as any VLAN ID within the range. The VLAN value is in the range of 0–4093.
• Ethernet Type . Select this radio button to require the EtherType value in the Ethernet 
frame header to match the specified EtherType value. After you select the radio button, specify the EtherType keyword from the list of common protocols that are mapped to their Ethertype value.
• Source MAC . Select this radio button to require a packet’s source MAC address to 
match the specified MAC address. After you select this radio button, use the following fields to configure the source MAC address match criteria:
- Address . The source MAC address to match. The source MAC address is 
specified as six two-digit hexadecimal numbers separated by colons.
- Mask . The MAC mask, which specifies the bits in the source MAC address to 
compare against the Ethernet frame. Use Fs and zeros to configure the MAC mask. An F means that the bit is checked, and a zero in a bit position means that the data is not significant. For example, if the MAC address is aa:bb:cc:dd:ee:ff, and the mask is ff:ff:00:00:00:00, all MAC addresses with aa:bb:xx:xx:xx:xx result in a match (where x is any hexadecimal number). Note that this is not a wildcard mask, which ACLs use.
• Destination MAC . Select this radio button to require a packet’s destination MAC 
address to match the specified MAC address. After you select the radio button, use the following fields to configure the destination MAC address match criteria:
- Address . The destination MAC address to match. The destination MAC address 
is specified as six two-digit hexadecimal numbers separated by colons.
- Mask . The MAC mask, which specifies the bits in the destination MAC address to 
compare against an Ethernet frame. Use Fs and zeros to configure the MAC mask. An F means that the bit is checked, and a zero in a bit position means that the data is not significant. For example, if the MAC address is aa:bb:cc:dd:ee:ff, and the mask is ff:ff:00:00:00:00, all MAC addresses with aa:bb:xx:xx:xx:xx result in a match (where x is any hexadecimal number). Note that this is not a wildcard mask, which ACLs use.
• Protocol Type . Select this radio button to require a packet’s Layer 4 protocol to match 
the specified protocol, which you must select from the menu. The menu includes Other as a selection, which lets you enter a protocol number from 0 to 255.
• Source IP . Select this radio button to require a packet’s source IP address to match 
the specified IP address. After you select the radio button, use the following fields to configure the source IP address match criteria:
- Address . The source IP address format to match in dotted-decimal.

Configure Quality of Service - Mask. The bit mask in IP dotted-decimal format indicating which parts of the 
source IP address to use for matching against packet content.
• Source L4 Port . Select this radio button to require a packet’ s TCP/UDP source port to 
match the specified protocol, which you must select from the menu. The range is 0 to 
65535. The menu includes Other as an option for unnamed ports.
• Destination IP . Select this radio button to require a packet’ s destination IP address to 
match the specified IP address. After you select the radio button, use the following fields to configure the destination IP address match criteria:
- Address. 
 The destination IP address format to match in dotted-decimal.
- Mask. The bit mask in IP dotted-decimal format indicating which parts of the 
destination IP address to use for matching against packet content.
• Destination L4 Port. Select this radio button to require a packet’ s TCP/UDP 
destination port to match the specified protocol, which you must select from the menu. 
The range is 0 to 65535. The menu includes Other as an option for unnamed ports.
• IP DSCP . Select this radio button to require the packet’ s IP DiffServ Code Point 
(DSCP) value to match the specified IP DSCP keyword code, which you must select from the menu. The menu includes Other as a selection, which lets you enter an IP 
DSCP value from 0 to 63. The DSCP value is defined as the high-order 6 bits of the Service Type octet in the IP header.
• Precedence Value . Select this radio button to require the packet’
 s IP precedence 
value to match the specified number from 0 to 7, which you must select from the menu. The IP Precedence field in a packet is defined as the high-order 3 bits of the Service Type octet in the IP header.
• IP ToS. Select this radio button to require the packet’
 s Type of Service (ToS) bits in the 
IP header to match the specified value. The IP ToS field in a packet is defined as all 8 bits of the service type octet in the IP header. After you select the radio button, use the following fields to configure the ToS match criteria:
- Bits Value. Enter a two-digit hexadecimal number octet value in the range from 00 
to f
f to match the bits in a packet’s ToS field.
- Bit Mask. Specify the bit positions that are used for comparison against the IP ToS 
field in a packet.
12. Click the Apply button. 
Your settings are saved.
The following table describes the view-only information displayed in the Class Summary 
section at the bottom of the Dif
fServ Advanced Class Configuration page.
Table 71. DiffServ Class Configuration, Class Summary information
Field Description
Match Criteria The configured match criteria for the specified class.
Values The values of the configured match criteria.

Configure Quality of Service Rename an existing DiffServ class
To rename an existing DiffServ class:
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
6. Select QoS > DiffServ > Advanced > Class Configuration .
The Class Name page displays.
7. Select the check box next to the class name.
8. In the Class Name field, specify the new name.
9. Click the Apply button.
Your settings are saved.
Change the criteria for an existing DiffServ class
To change the criteria for an existing DiffServ class:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.
2. Launch a web browser.
3. In the address field of your web browser, enter the IP address of the switch.
If you do not know the IP address of the switch, see Access the switch on-network and 
connected to the Internet on page 17 or Access the switch of f-network and not 
connected to the Internet on page 22. 

Configure Quality of Service The device UI login page displays.
4. Enter one of the following passwords:
•Enter your device admin password.
•If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select QoS > DiffServ > Advanced > Class Configuration .
The Class Name page displays.
7. Click the class name, which is a hyperlink.
The page on which you can change the class configuration displays.
8. Change the class configuration as needed.
9. Click the Apply button.
Your settings are saved.
Delete a DiffServ class
To delete a DiffServ class:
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

Configure Quality of Service . Select QoS > DiffServ > Advanced > Class Configuration .
The Class Name page displays.
7. Select the check box next to the class name.
8. Click the Delete button.
The class is removed.
Configure DiffServ IPv6 class settings
The switch supports QoS ACL and DiffServ functionality for IPv6 by providing support for 
IPv6 packet classification. An IPv6 ACL serves the same purpose as an IPv4 ACL.
An Ethernet IPv6 packet is distinguished from an IPv4 packet by its unique Ethertype value, 
so all IPv6 classifiers include the Ethertype field, even though you cannot configure its value on the switch.
The destination and source IPv6 addresses use a prefix length value instead of an individual 
mask to qualify them as a subnet addresses or a host addresses. Packets that match an IPv6 classifier can be marked with the IP DSCP field in the traffic class octet.
You can also assign an IPv6 ACL with a DiffServ assignment to LAG interfaces.
Create and configure an IPv6 DiffServ class
To create and configure an IPv6 DiffServ class: 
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
6. Select QoS > DiffServ > Advanced > IPv6 Class Configuration .

Configure Quality of Service The IPv6 Class Configuration page displays.
7. Enter a class name in the Class Name field.
The Class Name field also lists all the existing IPv6 class names, from which one can be 
selected for modification or deletion.
8. From the Class Type menu, select the class type.
The switch supports only the class type value All, which means that all the various match 
criteria defined for the class are satisfied for a packet match. All signifies the logical AND 
statement of all the match criteria. You can select the class type only when you are creating a new class. After the class is created, the Class Type field becomes 
nonconfigurable.
9. Click the Add button.
The new class is added.
10. After creating the class, click the class name, which is a hyperlink.
The page on which you can define the class configuration displays.
11. Define the criteria that must be associated the IPv6 DiffServ class:
• Match Every . Select this radio button to add a match condition that considers all 
packets to belong to the class. The only selection from the Match Every menu is Any.
• Reference Class . Select this radio button to reference another class for criteria. The 
match criteria defined in the reference class function as match criteria in addition to the match criteria that you define for the selected class. After selecting this option, the classes that can be referenced are displayed. Select the class to reference. A class can reference at most one other class of the same type. 
• Protocol Type . Select this radio button to require a packet’s Layer 4 protocol to match 
the specified protocol, which you must select from the menu. The menu includes Other as a selection, which lets you enter a protocol number from 0 to 255.
• Source Prefix/Length . Select this radio button to require a packet’s source prefix and 
prefix length to match the specified source IPv6 prefix and prefix length. Prefix must always be specified with the prefix length. The prefix can be in the hexadecimal range from 0 to FFFF:FFFF:FFFF:FFFF:FFFF:FFFF:FFFF:FFFF and the prefix length can be in the range from 0 to 128.
• Source L4 Port . Select this radio button to require a packet’s TCP/UDP source port to 
match the specified protocol, which you must select from the menu. The range is 0 to 65535. The menu includes Other as an option for unnamed ports.
• Destination Prefix/Length . Select this radio button to require a packet’s destination 
prefix and prefix length to match the specified source IPv6 prefix and prefix length. Prefix must always be specified with the prefix length. The prefix can be in the hexadecimal range from 0 to FFFF:FFFF:FFFF:FFFF:FFFF:FFFF:FFFF:FFFF and the prefix length can be in the range from 0 to 128.
• Destination L4 Port . Select this radio button to require a packet’s TCP/UDP 
destination port to match the specified protocol, which you must select from the menu. 
The range is 0 to 65535. The menu includes Other as an option for unnamed ports.

Configure Quality of Service • Flow Label. Select this radio button to require a packet’s flow label to match the 
specified flow label. The flow label is a 20-bit number that is unique to an IPv6 packet 
and that is used by end stations to signify QoS handling in routers. The flow label can be specified in the range from 0 to 1048575.
• IP DSCP . Select this radio button to require the packet’
 s IP DiffServ Code Point 
(DSCP) value to match the specified IP DSCP keyword code, which you must select from the menu. The menu includes Other as a selection, which lets you enter an IP 
DSCP value from 0 to 63. The DSCP value is defined as the high-order 6 bits of the Service Type octet in the IP header.
12. Click the Apply button. 
Your settings are saved.
The following table describes the view-only information that is displayed in the Class 
Summary section.
Table 72. IPv6 DiffServ class configuration class summary
Field Description
Match Criteria The configured match criteria for the specified class.
Values The values of the configured match criteria.
Rename an existing IPv6 DiffServ class
To rename an existing IPv6 DiffServ class:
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
6. Select QoS > DiffServ > Advanced > IPv6 Class Configuration.

Configure Quality of Service The Class Name page displays.
7. Select the check box next to the class name.
8. In the Class Name field, specify the new name.
9. Click the Apply button.
Your settings are saved.
Change the criteria for an existing IPv6 DiffServ class
To change the criteria for an existing IPv6 DiffServ class:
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
6. Select QoS > DiffServ > Advanced > IPv6 Class Configuration .
The Class Name page displays.
7. Click the class name, which is a hyperlink.
The page on which you can change the class configuration displays.
8. Change the class configuration as needed.
9. Click the Apply button.
Your settings are saved.
Delete an IPv6 DiffServ class
To delete an IPv6 DiffServ class:
1. Connect your computer to the same network as the switch.

Configure Quality of Service You can use a WiFi or wired connection to connect your computer to the network, or 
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
6. Select QoS > DiffServ > Advanced > IPv6 Class Configuration .
The Class Name page displays.
7. Select the check box next to the class name.
8. Click the Delete button.
The class is removed.
Configure a DiffServ Policy
You can associate a collection of classes with one or more policies.
Create and configure a DiffServ policy
To create and configure a DiffServ policy:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.
2. Launch a web browser.
3. In the address field of your web browser, enter the IP address of the switch.
If you do not know the IP address of the switch, see Access the switch on-network and 
connected to the Internet on page 17 or Access the switch of f-network and not 
connected to the Internet on page 22. 
The device UI login page displays.

Configure Quality of Service . Enter one of the following passwords:
•Enter your device admin password.
•If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select QoS > DiffServ > Advanced > Policy Configuration .
The Policy Configuration page displays.
7. Enter a policy name in the Policy Name field.
You cannot specify the policy type. By default, the policy type is In, indicating that the 
policy applies to ingress packets.
8. From the Member Class menu, optionally select an existing class that you want to 
associate with the new policy.
9. Click the Add button.
The new policy is added.
10. After creating the policy, click the policy name, which is a hyperlink.
The page on which you can define the policy attributes displays.
11. From the Assign Queue menu, select the queue to which packets of this policy class must 
be assigned. 
This is an integer value in the range 0 to 7.
12. Configure the policy attributes:
• Drop . Select this radio button to require each inbound packet to be dropped.
• Mark VLAN CoS . Select this radio button to specify the VLAN priority, which you must 
select from the menu. The VLAN priority is expressed as an integer value in the range from 0 to 7.
• Mark IP Precedence . Select this radio button to require packets to be marked with an 
IP precedence value before being forwarded. You must select an IP precedence value from 0 to 7 from the menu.
• Mirror . Select this radio button to require packets to be mirrored to an interface or 
LAG, one of which you must select from the menu.
• Redirect . Select this radio button to require packets to be redirected to an interface or 
LAG, one of which you must select from the menu.
• Mark IP DSCP . Select this radio button to require packet to be marked with an IP 
DSCP keyword code, which you must select from the menu. The menu includes Other as a selection, which lets you enter an IP DSCP value from 0 to 63. The DSCP 
value is defined as the high-order 6 bits of the Service Type octet in the IP header.

Configure Quality of Service • Simple Policy . Select this radio button to define the traffic policing style for the class. 
A simple policy uses a single data rate and burst size, resulting in one of two 
outcomes: conform or violate. You must define the policy as described in the next step.
a. To specify the traffic policing style for the class, select the Simple Policy radio 
button.
By default, the Color Mode field is set to Color Blind. Color classes do not apply.
b. Specify the traffic rate and bust size for packets that conform to the simple policy. 
- Committed Rate . Specify the committed rate that is applied to conforming 
packets by entering a value in the range from 1 to 4294967295 kilobits-per-second (Kbps). The committed rate is used to limit the arrival rate of conforming traffic.
- Committed Burst Size . Specify the burst size that is applied to conforming 
packets by entering a value in the range from 1 to 128 KBytes (KB). The committed burst size is used to limit the amount of conforming traffic.
c. Select the conforming action that the switch takes when a packet conforms to 
the policing metrics:
- Send . Packets are forwarded unmodified. This is the default confirming action.
- Drop . Packets are dropped.
- Mark CoS . Packets are marked by DiffServ with the specified CoS value 
before being forwarded. This selection requires that the Mark CoS field is set. 
You must select a CoS value from 0 to 7 from the menu.
- Mark IP Precedence . These packets are marked by DiffServ with the specified 
IP Precedence value before being forwarded. This selection requires that the Mark IP Precedence field is set. You must select an IP precedence value from 0 to 7 from the menu.
- Mark IP DSCP . Packets are marked by DiffServ with the specified DSCP value 
before being forwarded. This selection requires that the DSCP field is set. You must select a DSCP code from the menu. The DSCP value is defined as the high-order six bits of the Service Type octet in the IP header.
d. Select the violating action that the switch takes when a packet does not conform 
to the policing metrics:
- Send . Packets are forwarded unmodified. This is the default violating action.
- Drop . Packets are dropped.
- Mark CoS . Packets are marked by DiffServ with the specified CoS value 
before being forwarded. This selection requires that the Mark CoS field is set. 
You must select a CoS value from 0 to 7 from the menu.
- Mark IP Precedence . These packets are marked by DiffServ with the specified 
IP Precedence value before being forwarded. This selection requires that the Mark IP Precedence field is set. You must select an IP precedence value from 0 to 7 from the menu.
- Mark IP DSCP . Packets are marked by DiffServ with the specified DSCP value 
before being forwarded. This selection requires that the DSCP field is set. You 

Configure Quality of Service must select a DSCP code from the menu. The DSCP value is defined as the 
high-order six bits of the Service Type octet in the IP header.
13. Click the Apply button. 
Your settings are saved.
The following table describes the view-only information displayed on the page.
Table 73. DiffServ policy configuration policy attribute 
Field Description
Policy Name The name of the DiffServ policy.
Policy Type The type of the policy, which is always inbound (In).
Member Class Name The name of the class instance within the policy.
Rename an existing DiffServ policy
To rename an existing DiffServ policy:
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
6. Select QoS > DiffServ > Advanced > Policy Configuration .
The Policy Configuration page displays.
7. Select the check box next to the policy name.
8. In the Policy Name field, specify the new name.
9. Click the Apply button.

Configure Quality of Service Your settings are saved.
Change the policy attributes for an existing DiffServ policy
To change the policy attributes for an existing DiffServ policy:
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
6. Select QoS > DiffServ > Advanced > Policy Configuration .
The Policy Configuration page displays.
7. Click the policy name, which is a hyperlink.
The page on which you can change the policy attributes displays.
8. Change the policy attributes as needed.
9. Click the Apply button.
Your settings are saved.
Change or remove a class from an existing DiffServ policy
To change or remove a class from an existing DiffServ policy:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.
2. Launch a web browser.
3. In the address field of your web browser, enter the IP address of the switch.

Configure Quality of Service If you do not know the IP address of the switch, see Access the switch on-network and 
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
6. Select QoS > DiffServ > Advanced > Policy Configuration .
The Policy Configuration page displays.
7. Select the check box next to the policy name.
8. Do one of the following:
•To change the class, select another class rom the Member Class menu.
•To remove the class, select None , from the Member Class menu.
9. Click the Apply button.
The class is removed from the policy.
Delete a DiffServ policy
To delete a DiffServ policy:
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

Configure Quality of Service For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select QoS > DiffServ > Advanced > Policy Configuration .
The Policy Configuration page displays.
7. Select the check box next to the policy name.
8. Click the Delete button.
The policy is removed.
Configure the DiffServ service interface
You can activate a policy on an interface. 
Attach a DiffServ policy to an interface
To attach a DiffServ policy to an interface: 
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
6. Select QoS > DiffServ > Advanced > Service Configuration .
The Service Interface Configuration page displays.
7. Select whether to display physical interfaces, LAGs, or both by clicking one of the following 
links above the table heading:

Configure Quality of Service •1 (the unit ID of the switch). Only physical interfaces are displayed. This is the default 
setting.
• LAG. Only LAGs are displayed.
• All. Both physical interfaces and LAGs are displayed.
8. Select one or more interfaces by taking one of the following actions:
•T o configure a single interface, select the check box associated with the port, or type 
the port number in the Go To Interface field and click the Go button. 
•T o configure multiple interfaces with the same settings, select the check box 
associated with each interface. 
•T o configure all interfaces with the same settings, select the check box in the heading 
row.
9. From the Policy Name menu, select a policy name.
10. Click the Apply button.
Your settings are saved.
The following table describes the view-only information displayed on the page.
Table 74. Service Interface Configuration information
Field Description
Direction Shows the traffic direction of this service interface (either In or Out).
Operational Status Shows the operational status of this service interface (either Up or Down).
Change the DiffServ policy for an interface
To change the DiffServ policy for an interface:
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

Configure Quality of Service . Click the Login button.
The System Information page displays.
6. Select QoS > DiffServ > Advanced > Service Configuration .
The Service Interface Configuration page displays.
7. Select whether to display physical interfaces, LAGs, or both by clicking one of the following 
links above the table heading:
•1 (the unit ID of the switch). Only physical interfaces are displayed. This is the default 
setting.
• LAG . Only LAGs are displayed.
• All . Both physical interfaces and LAGs are displayed.
8. Select the check box for the interface.
9. From the Policy In Name menu, select another policy name.
10. Click the Apply button.
Your settings are saved.
Remove a DiffServ policy from an interface
To remove a DiffServ policy from an interface:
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
6. Select QoS > DiffServ > Advanced > Service Configuration .
The Service Interface Configuration page displays.

Configure Quality of Service . Select whether to display physical interfaces, LAGs, or both by clicking one of the following 
links above the table heading:
•1 (the unit ID of the switch). Only physical interfaces are displayed. This is the default 
setting.
• LAG . Only LAGs are displayed.
• All . Both physical interfaces and LAGs are displayed.
8. Select the check boxes that are associated with the interfaces from which you want to 
remove the policy.
9. From the Policy In Name menu, select None .
10. Click the Apply button. 
Your settings are saved.
View DiffServ service statistic
You can display service-level statistical information about all interfaces to which DiffServ 
policies are attached. 
To view the DiffServ service statistics: 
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
6. Select QoS > DiffServ > Advanced > Service Statistics .
The Service Statistics page displays.
7. To refresh the page, click the Refresh button.

Configure Quality of Service The following table describes the information available on the Service Statistics page.
Table 75. DiffServ Service Statistics information 
Field Description
Interface All valid port numbers on the switch with a DiffServ policy that is attached in the inbound 
direction.
Direction The traffic direction of interface is inbound (In). This field shows only the direction for 
which a Dif
fServ policy is attached.
Policy Name The name of the policy that is currently attached to the specified interface and direction.
Operational Status The operational status of the policy that is attached to the specified interface and 
direction. 
The value is either Up or Down.
Member Classes All DiffServ classes that are defined as members of the selected policy name. Select a 
member class name to display its statistics. If no class is associated with the selected 
policy
, then the list is empty.