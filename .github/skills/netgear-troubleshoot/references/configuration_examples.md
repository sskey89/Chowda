# A Configuration Examples

> Source: `Netgear-GS510TPP/GS510TPP_UserManual_EN.pdf` (pages 468-485)
> Model: GS510TPP (8-Port Gigabit PoE+ Smart Switch, 190W)

---

468A
AConfiguration Examples
This appendix contains the following sections:
•Virtual local ar ea network s (VLANs)
•Access contr ol lists (A CLs)
•Differentia ted Services (Dif fServ)
•802.1X access contr ol
•Multiple Spanning Tree P rotocol
•VLAN r outing interfaces

 Configuration Examples Virtual local area networks (VLANs) 
A local area network (LAN) can generally be defined as a broadcast domain. Hubs, bridges, 
or switches in the same physical segment or segments connect all end node devices. End nodes can communicate with each other without the need for a router. Routers connect LANs together, routing the traffic to the appropriate port.
A virtual LAN (VLAN) is a local area network with a definition that maps workstations on 
some basis other than geographic location (for example, by department, type of user, or primary application). To enable traffic to flow between VLANs, traffic must go through a router, just as if the VLANs were on two separate LANs.
A VLAN is a group of computers, servers, and other network resources that behave as if they 
were connected to a single network segment—even though they might not be. For example, all marketing personnel might be spread throughout a building. Yet if they are all assigned to a single VLAN, they can share resources and bandwidth as if they were connected to the same segment. The resources of other departments can be invisible to the marketing VLAN members, accessible to all, or accessible only to specified individuals, depending on how the IT manager set up the VLANs.
VLANs present a number of advantages:
•It is easy to do network segmentation. Users who communicate most frequently with each 
other can be grouped into common VLANs, regardless of physical location. Each group’s traffic is contained largely within the VLAN, reducing extraneous traffic and improving the efficiency of the whole network.
•They are easy to manage. The addition of nodes, as well as moves and other changes, 
can be dealt with quickly and conveniently from a management interface rather than from the wiring closet.
•They provide increased performance. VLANs free up bandwidth by limiting node-to-node 
and broadcast traffic throughout the network.
•They ensure enhanced network security. VLANs create virtual boundaries that can be 
crossed only through a router. So standard, router-based security measures can be used to restrict access to each VLAN.
Packets received by the switch are treated in the following way:
•When an untagged packet enters a port, it is automatically tagged with the port’s default 
VLAN ID tag number. Each port supports a default VLAN ID setting that is user configurable (the default setting is 1). The default VLAN ID setting for each port can be changed on the Port PVID Configuration page. See 
Configur e the PVID set tings on 
page 155.
•When a tagged packet enters a port, the tag for that packet is unaffected by the default 
VLAN ID setting. The packet proceeds to the VLAN specified by its VLAN ID tag number.
•If the port through which the packet entered is not a member of the VLAN as specified by 
the VLAN ID tag, the packet is dropped.

 Configuration Examples •If the port is a member of the VLAN specified by the packet’s VLAN ID, the packet can be 
sent to other ports with the same VLAN ID.
•Packets leaving the switch are either tagged or untagged, depending on the setting for 
that port’s VLAN membership properties. A U for a given port means that packets leaving the switch from that port are untagged. Inversely, a T for a given port means that packets leaving the switch from that port are tagged with the VLAN ID that is associated with the port.
The example given in this section comprises numerous steps to illustrate a wide range of 
configurations to help provide an understanding of tagged VLANs.
VLAN configuration examples
This example demonstrates several scenarios of VLAN use and describes how the switch 
handles tagged and untagged traffic.
In this example, you create two new VLANs, change the port membership for default VLAN 1, 
and assign port members to the two new VLANs:
1. On the Basic VLAN Configuration page (see Configur e VLANs on page 149), create the 
following VLANs:
•A VLAN with VLAN ID 10.
•A VLAN with VLAN ID 20.
2. On the VLAN Membership page (see Configur e VLAN membership on page 152) specify 
the VLAN membership as follows:
•For the default VLAN with VLAN ID 1, specify the following members: port 7 (U) and 
port 8 (U).
•For the VLAN with VLAN ID 10, specify the following members: port 1 (U), port 2 (U), 
and port 3 (T).
•For the VLAN with VLAN ID 20, specify the following members: port 4 (U), port 5 (T), 
and port 6 (U).
3. On the Port PVID Configuration page (see Configur e the PVID settings on page 155), 
specify the PVID for ports g1 and g4 so that packets entering these ports are tagged with the 
port VLAN ID:
•Port g1: PVID 10
•Port g4: PVID 20
4. With the VLAN configuration that you set up, the following situations produce results as 
described:
•If an untagged packet enters port 1, the switch tags it with VLAN ID 10. The packet 
can access port 2 and port 3. The outgoing packet is stripped of its tag to leave port 2 
as an untagged packet. For port 3, the outgoing packet leaves as a tagged packet with VLAN ID 10.
•If a tagged packet with VLAN ID 10 enters port 3, the packet can access port 1 and 
port 2. If the packet leaves port 1 or port 2, it is stripped of its tag to leave the switch as an untagged packet.

 Configuration Examples •If an untagged packet enters port 4, the switch tags it with VLAN ID 20. The packet 
can access port 5 and port 6. The outgoing packet is stripped of its tag to become an untagged packet as it leaves port 6. For port 5, the outgoing packet leaves as a tagged packet with VLAN ID 20.
Access control lists (ACLs)
ACLs ensure that only authorized users can access specific resources while blocking off any unwarranted attempts to reach network resources.
ACLs are used to provide traffic flow control, restrict contents of routing updates, decide 
which types of traffic are forwarded or blocked, and provide security for the network. ACLs are normally used in firewall routers that are positioned between the internal network and an external network, such as the Internet. They can also be used on a router positioned between two parts of the network to control the traffic entering or exiting a specific part of the internal network. The added packet processing required by the ACL feature does not affect switch performance. That is, ACL processing occurs at wire speed.
Access lists are sequential collections of permit and deny conditions. This collection of 
conditions, known as the filtering criteria, is applied to each packet that is processed by the switch or the router. The forwarding or dropping of a packet is based on whether or not the packet matches the specified criteria. 
Traffic filtering requires the following two basic steps:
1. Create an access list definition. 
The access list definition includes rules that specify whether traffic matching the criteria is 
forwarded normally or discarded. Additionally, you can assign traffic that matches the criteria to a particular queue or redirect the traffic to a particular port. A default deny all 
rule is the last rule of every list. 
2. Apply the access list to an interface in the inbound direction. 
The switch allow ACLs to be bound to physical ports and LAGs. The switch software supports 
MAC ACLs and IP ACLs. 
MAC ACL example configuration
The following example shows how to create a MAC-based ACL that permits Ethernet traffic 
from the Sales department on specified ports and denies all other traffic on those ports. 
1. On the MAC ACL page, create an ACL with the name Sales_ACL for the Sales 
department of your network (see Configur e a MAC ACL on page 373).
By default, this ACL is bound on the inbound direction, which means that the switch 
examines traffic as it enters the port.

 Configuration Examples . On the MAC Rules page, create a rule for the Sales_ACL with the following settings: 
• Sequence Number . 1
• Action . Permit
• Assign Queue ID . 0
• Match Every . False
• CoS . 0 
• Destination MAC . 01:02:1A:BC:DE:EF
• Destination MAC Mask . 00:00:00:00:FF:FF
• EtherType . User Value.
• Source MAC . 02:02:1A:BC:DE:EF
• Source MAC Mask . 00:00:00:00:FF:FF
• VLAN ID . 2
For more information about MAC ACL rules, see Configur e MA C ACL rules on 
page 376.
3. On the MAC Binding Configuration page, assign the Sales_ACL to the interface Gigabit 
ports 6, 7, and 8, and then click the Apply button. (See Configur e MAC ACL interface 
bindings on page 380.)
You can assign an optional sequence number to indicate the order of this access list 
relative to other access lists if any are already assigned to this interface and direction.
4. The MAC Binding Table displays the interface and MAC ACL binding information. (See View 
or delete MAC ACL bindings on page 381.)
The ACL named Sales_ACL looks for Ethernet frames with destination and source MAC 
addresses and MAC masks defined in the rule. Also, the frame must be tagged with VLAN ID 2, which is the Sales department VLAN. The CoS value of the frame must be 0, which is the default value for Ethernet frames. Frames that match this criteria are permitted on interfaces 6, 7, and 8 and are assigned to the hardware egress queue 0, which is the default queue. All other traffic is explicitly denied on these interfaces. To allow additional traffic to enter these ports, you must add a new Permit rule with the desired match criteria and bind the rule to interfaces 6, 7, and 8.

 Configuration Examples Basic IPv4 ACL example configuration
The following example shows how to create an IPv4-based ACL that prevents any IP traffic 
from the Finance department from being allowed on the ports that are associated with other departments. Traffic from the Finance department is identified by each packet’s network IP address.
1. On the IP ACL page, create a new IP ACL with an IP ACL ID of 1. (See Configur e a 
basic or extended IPv4 ACL on page 382.)
2. On the IP Rules page, create a rule for IP ACL 1 with the following settings:
• Sequence Number . 1
• Action . Deny
• Assign Queue ID . 0 (optional: 0 is the default value)
• Match Every . False
• Source IP Address . 192.168.187.0
• Source IP Mask . 255.255.0 
For additional information about IP ACL rules, see Configur e rules for a basic IPv4 ACL 
on page 386.
3. Click the Add button.
4. On the IP Rules page, create a second rule for IP ACL 1 with the following settings:
• Sequence Number . 2
• Action . Permit
• Match Every . True
5. Click the Add button.
6. On the IP Binding Configuration page, assign ACL ID 1 to the interface Gigabit ports 2, 3, 
and 4, and assign a sequence number of 1. (See Configur e IP ACL interface bindings on 
page 406.)
By default, this IP ACL is bound on the inbound direction, so it examines traffic as it 
enters the switch.
7. Click the Apply button.
8. Use the IP Binding Table page to view the interfaces and IP ACL binding information. (See 
View or delete an IP ACL binding on page 408)
The IP ACL in this example matches all packets with the source IP address and subnet mask 
of the Finance department’s network and deny it on the Ethernet interfaces 2, 3, and 4 of the switch. The second rule permits all non-Finance traffic on the ports. The second rule is required because an explicit deny all rule exists as the lowest priority rule.

 Configuration Examples Differentiated Services (DiffServ)
Standard IP-based networks are designed to provide best effort data delivery service. Best 
effort service implies that the network delivers the data in a timely fashion, although there is 
no guarantee that it does. During times of congestion, packets might be delayed, sent sporadically, or dropped. For typical Internet applications, such as email and file transfer, a slight degradation in service is acceptable and in many cases unnoticeable. However, any degradation of service can negatively affect applications with strict timing requirements, such as voice or multimedia.
Quality of Service (QoS) can provide consistent, predictable data delivery by distinguishing between packets with strict timing requirements from those that are more tolerant of delay. Packets with strict timing requirements are given special treatment in a QoS-capable network. With this in mind, all elements of the network must be QoS capable. If one node cannot meet the necessary timing requirements, this creates a deficiency in the network path and the performance of the entire packet flow is compromised.
Two basic types of QoS are supported: 
• Integrated Services . Network resources are apportioned based on request and are 
reserved (resource reservation) according to network management policy (RSVP, for example).
• Differentiated Services . Network resources are apportioned based on traffic 
classification and priority, giving preferential treatment to data with strict timing requirements.
The switch supports DiffServ. 
The DiffServ feature contains a number of conceptual QoS building blocks that you can use 
to construct a differentiated service network. Use these same blocks in different ways to build other types of QoS architectures.
You must configure three key QoS building blocks for DiffServ:
•Class
•Policy
•Service (the assignment of a policy to a directional interface)
Class
You can classify incoming packets at Layers 2, 3, and 4 by inspecting the following 
information for a packet:
•Source/destination MAC address
•EtherType
•Class of Service (802.1p priority) value (first/only VLAN tag)
•VLAN ID range (first/only VLAN tag)

 Configuration Examples •Secondary 802.1p priority value (second/inner VLAN tag)
•Secondary VLAN ID range (second/inner VLAN tag)
•IP Service Type octet (also known as: ToS bits, Precedence value, DSCP value)
•Layer 4 protocol (TCP, UDP and so on)
•Layer 4 source/destination ports
•Source/destination IP address
From a DiffServ point of view, two types of classes exist:
•DiffServ traffic classes
•DiffServ service levels/forwarding classes
DiffServ traffic classes
With DiffServ, you define which traffic classes to track on an ingress interface. You can define 
simple BA classifiers (DSCP) and a wide variety of multifield (MF) classifiers:
•Layer 2; Layers 3, 4 (IP only)
•Protocol-based
•Address-based
You can combine these classifiers with logical AND operations to build complex 
MF-classifiers. That is, within a single class, multiple match criteria are grouped together as an AND expression. Only classes of the same type can be nested; class nesting does not allow for the negation ( exclude option) of the referenced class.
To configure DiffServ, you must define service levels, namely the forwarding classes/PHBs 
identified by a given DSCP value, on the egress interface. You define these service levels by configuring BA classes for each.
Create policies
Use DiffServ policies to associate a collection of classes that you configure with one or more QoS policy statements. The result of this association is referred to as a policy. 
From a DiffServ perspective, two types of policies exist:
• Traffic Conditioning Policy . A policy applied to a DiffServ traffic class
• Service Provisioning Policy . A policy applied to a DiffServ service level
You must manually configure the various statements and rules used in the traffic conditioning 
and service provisioning policies to achieve the desired Traffic Conditioning Specification (TCS) and the Service Level Specification (SLS) operation, respectively. 

 Configuration Examples Traffic conditioning policy
Traffic conditioning pertains to actions performed on incoming traffic. Several distinct QoS 
actions are associated with traffic conditioning:
• Dropping . Drop a packet upon arrival. This is useful for emulating access control list 
operation using DiffServ, especially when DiffServ and ACL cannot coexist on the same interface.
• Marking IP DSCP or IP Precedence . Marking/re-marking the DiffServ code point in a 
packet with the DSCP value representing the service level associated with a particular DiffServ traffic class. Alternatively, the IP precedence value of the packet can be marked/re-marked.
• Marking CoS (802.1p) . Sets the 3-bit priority field in the first/only 802.1p header to a 
specified value when packets are transmitted for the traffic class. An 802.1p header is inserted if it does not already exist. This is useful for assigning a Layer 2 priority level based on a DiffServ forwarding class (such as the DSCP or IP precedence value) definition to convey some QoS characteristics to downstream switches that do not routinely look at the DSCP value in the IP header.
• Policing . A method of constraining incoming traffic associated with a particular class so 
that it conforms to the terms of the TCS. Packets that do not conform to the policy are always dropped (no other actions are available for such packets). The DiffServ feature supports the following types of traffic policing treatments (actions) for packets that confirm to the policy:
• drop . The packet is dropped.
• mark cos . The 802.1p user priority bits are (re)marked and forwarded.
• mark dscp . The packet DSCP is (re)marked and forwarded.
• mark prec . The packet IP Precedence is (re)marked and forwarded.
• send . The packet is forwarded without DiffServ modification.
• Counting . Updating octet and packet statistics to keep track of data handling along traffic 
paths within DiffServ. In this DiffServ feature, counters are not explicitly configured by the user, but are designed into the system based on the DiffServ policy being created. For more information, see 
Monitor the switch and the por ts on page 413.
• Assigning QoS Queue . Directs a traffic stream to the specified QoS queue. This allows a 
traffic classifier to specify which one of the supported hardware queues are used for handling packets belonging to the class.
• Redirecting . Forces a classified traffic stream to a specified egress port (physical or 
LAG). This can occur in addition to any marking or policing action. It can also be specified along with a QoS queue assignment.

 Configuration Examples DiffServ example configuration
To create a DiffServ class and policy and attach them to a switch interface, follow these 
steps:
1. On the QoS Class Configuration page, create a new class with the following settings:
• Class Name . Class1
• Class Type . All
For more information about this page, see Configur e a Dif fServ class on page 279.
2. Click the Class1 hyperlink to view the DiffServ Class Configuration page for this class.
3. Configure the following settings for Class1:
• Protocol Type . UDP
• Source IP Address . 192.12.1.0.
• Source Mask . 255.255.255.0.
• Source L4 Port . Other, and enter 4567 as the source port value.
• Destination IP Address . 192.12.2.0.
• Destination Mask . 255.255.255.0.
• Destination L4 Port . Other, and enter 4568 as the destination port value.
For more information about this page, see Configur e a Dif fServ class on page 279.
4. Click the Apply button.
5. On the Policy Configuration page, create a new policy with the following settings:
• Policy Selector . Policy1
• Member Class . Class1
For more information about this page, see Configur e a Dif fServ P olicy on page 289.
6. Click the Add button.
The policy is added.
7. Click the Policy1 hyperlink to view the Policy Class Configuration page for this policy.
8. Configure the Policy attributes as follows:
• Assign Queue . 3
• Policy Attribute . Simple Policy
• Color Mode . Color Blind
• Committed Rate . 1000000 Kbps
• Confirm Action . Send
• Violate Action . Drop
For more information about this page, see Configur e a Dif fServ P olicy on page 289.

 Configuration Examples . On the Service Configuration page, select the check box next to interfaces g7 and g8 to 
attach the policy to these interfaces, and then click the Apply button. (See Configur e the 
DiffServ service interface on page 295.)
All UDP packet flows destined to the 192.12.2.0 network with an IP source address from the 
192.12.1.0 network that include a Layer 4 Source port of 4567 and Destination port of 4568 from this switch on ports 7 and 8 are assigned to hardware queue 3.
On this network, traffic from streaming applications uses UDP port 4567 as the source and 4568 as the destination. This real-time traffic is time sensitive, so it is assigned to a high-priority hardware queue. By default, data traffic uses hardware queue 0, which is designated as a best-effort queue. 
Also the confirmed action on this flow is to send the packets with a committed rate of 
1000000 Kbps. Packets that violate the committed rate are dropped.
802.1X access control
Local area networks (LANs) are often deployed in environments that permit unauthorized devices to be physically attached to the LAN infrastructure, or permit unauthorized users to attempt to access the LAN through equipment already attached. In such environments you might want to restrict access to the services offered by the LAN to those users and devices that are permitted to use those services.
Port-based network access control makes use of the physical characteristics of LAN infrastructures to provide a means of authenticating and authorizing devices attached to a LAN port with point-to-point connection characteristics. If the authentication and authorization process fails, access control prevents access to that port. In this context, a port is a single point of attachment to the LAN, such as a port of a MAC bridge and an association between stations or access points in IEEE 802.11 wireless LANs.
The IEEE 802.11 standard describes an architectural framework within which authentication 
and consequent actions take place. It also establishes the requirements for a protocol between the authenticator (the system that passes an authentication request to the authentication server) and the supplicant (the system that requests authentication), as well as between the authenticator and the authentication server.
The switch supports a guest VLAN, which allows unauthenticated users limited access to the 
network resources.
Note: You can use QoS features to provide rate limiting on the guest VLAN 
to limit the network resources that the guest VLAN provides.
Another 802.1X feature is the ability to configure a port to enable or disable EAPoL packet 
forwarding support. You can disable or enable the forwarding of EAPoL when 802.1X is disabled on the device. 

 Configuration Examples The ports of an 802.1X authenticator switch provide the means by which it can offer services 
to other systems reachable through the LAN. Port-based network access control allows the 
operation of a switch’s ports to be controlled to ensure that access to its services is permitted only by systems that are authorized to do so.
Port access control provides a means of preventing unauthorized access by supplicants to the services of
fered by a system. Control over the access to a switch and the LAN to which it 
is connected can be desirable when you restrict access to publicly accessible bridge ports or to restrict access to departmental LANs.
Access control is achieved by enforcing authentication of supplicants that are attached to an 
authenticator's controlled ports. 
The result of the authentication process determines whether 
the supplicant is authorized to access services on that controlled port.
A port access entity (PAE) is able to adopt one of two distinct roles within an access control 
interaction:
1. Authenticator . A port that enforces authentication before allowing access to services 
available through that port.
2. Supplicant . A port that attempts to access services offered by the authenticator.
Additionally, there exists a third role:
3. Authentication server . Performs the authentication function necessary to check the 
credentials of the supplicant on behalf of the authenticator
.
All three roles are required for you to complete an authentication exchange.
The switch supports the authenticator role only, in which the PAE is responsible for 
communicating with the supplicant. 
The authenticator PAE is also responsible for submitting 
the information received from the supplicant to the authentication server for the credentials to be checked, which determines the authorization state of the port. The authenticator PAE controls the authorized/unauthorized state of the controlled port depending on the outcome of the RADIUS-based authentication process.
Figure 1. 802.1X authentication roles

 Configuration Examples .1X example configuration
This example shows how to configure the switch so that 802.1X-based authentication is 
required on the ports in a corporate conference room (1/0/5–1/0/8). These ports are available to visitors and must be authenticated before access is granted to the network. The authentication is handled by an external RADIUS server. When the visitor is successfully authenticated, traffic is automatically assigned to the guest VLAN. This example assumes that a VLAN was configured with a VLAN ID of 150 and VLAN name of Guest.
1. On the Port Authentication page, select ports 1/0/5 , 1/0/6 , 1/0/7 , and 1/0/8 .
2. From the Port Control menu, select Unauthorized .
The selection from the Port Control menu for all other ports on which authentication is 
not needed must be Authorized . When the selection from the Port Control menu is 
Authorized , the port is unconditionally put in a force-authorized state and does not 
require any authentication. When the selection from the Port Control menu is Auto , the 
authenticator PAE sets the controlled port mode.
3. In the Guest VLAN field for ports 1/0/5–1/0/8, enter 150 to assign these ports to the guest 
VLAN.
You can configure additional settings to control access to the network through the ports. 
See Configur e por t security set tings for one or mor e interfaces on page 351 for 
information about the settings.
4. Click the Apply button.
5. On the 802.1X Configuration page, set the port based authentication state and guest VLAN 
mode to Enable , and then the Apply button. (See Configur e the global port security 
mode on page 350.)
This example uses the default values for the port authentication settings, but you can 
configure several additional settings. For example, the EAPOL Flood Mode field allows 
you to enable the forwarding of EAPoL frames when 802.1X is disabled on the device. 
6. On the RADIUS Server Configuration page, configure a RADIUS server with the following 
settings:
• Server Address . 192.168.10.23
• Secret Configured . Yes
• Secret . secret123
• Active . Primary
For more information, see Manage the RADIUS set tings on page 304.
7. Click the Add button.
8. On the Authentication List page, configure the default list to use RADIUS as the first 
authentication method. (See Configur e authentica tion lists on page 317.)
This example enables 802.1X-based port security on the switch and prompts the hosts 
connected on ports g5-g8 for an 802.1X-based authentication. The switch passes the authentication information to the configured RADIUS server.

 Configuration Examples Multiple Spanning Tree Protocol
Spanning Tree Protocol (STP) runs on bridged networks to help eliminate loops. If a bridge 
loop occurs, the network can become flooded with traffic. IEEE 802.1s Multiple Spanning 
Tree Protocol (MSTP) supports multiple instances of spanning tree to efficiently channel 
VLAN traffic over different interfaces. Each instance of the spanning tree behaves in the manner specified in IEEE 802.1w, Rapid Spanning Tree, with slight modifications in the working but not the end effect (chief among the effects is the rapid transitioning of the port to the forwarding state). 
The difference between the RSTP and the traditional STP (IEEE 802.1D) is the ability to 
configure and recognize full-duplex connectivity and ports that are connected to end stations, resulting in rapid transitioning of the port to the Forwarding state and the suppression of 
Topology Change Notification. These features are represented by the parameters 
pointtopoint and edgeport. MSTP is compatible to both RSTP and STP. It behaves in a way that is appropriate for STP and RSTP bridges. 
An MSTP bridge can be configured to behave entirely as a RSTP bridge or an STP bridge. 
So, an IEEE 802.1s bridge inherently also supports IEEE 802.1w and IEEE 802.1D.
The MSTP algorithm and protocol provide simple and full connectivity for frames assigned to 
any given VLAN throughout a bridged LAN comprising arbitrarily interconnected networking devices, each operating MSTP, STP, or RSTP. MSTP allows frames assigned to different VLANs to follow separate paths, each based on an independent Multiple Spanning Tree Instance (MSTI), within Multiple Spanning Tree (MST) regions composed of LANs and or MSTP bridges. These regions and the other bridges and LANs are connected into a single Common Spanning Tree (CST). (IEEE DRAFT P802.1s/D13)
MSTP connects all bridges and LANs with a single Common and Internal Spanning Tree (CIST). The CIST supports the automatic determination of each MST region, choosing its maximum possible extent. The connectivity calculated for the CIST provides the CST for interconnecting these regions, and an Internal Spanning Tree (IST) within each region. MSTP ensures that frames with a given VLAN ID are assigned to one and only one of the MSTIs or the IST within the region, that the assignment is consistent among all the networking devices in the region, and that the stable connectivity of each MSTI and IST at the boundary of the region matches that of the CST. The stable active topology of the bridged LAN with respect to frames consistently classified as belonging to any given VLAN thus simply and fully connects all LANs and networking devices throughout the network, though frames belonging to different VLANs can take different paths within any region, per IEEE DRAFT P802.1s/D13.
All bridges, whether they use STP, RSTP, or MSTP, send information in configuration 
messages through Bridge Protocol Data Units (BPDUs) to assign port roles that determine each port’s participation in a fully and simply connected active topology based on one or more spanning trees. The information communicated is known as the spanning tree priority vector. The BPDU structure for each of these different protocols is different. An MSTP bridge transmits the appropriate BPDU depending on the received type of BPDU from a particular port.

 Configuration Examples An MST region comprises of one or more MSTP bridges with the same MST configuration 
identifier, using the same MSTIs, and without any bridges attached that cannot receive and transmit MSTP BPDUs. The MST configuration identifier includes the following components: 
1. Configuration identifier format selector
2. Configuration name
3. Configuration revision level
4. Configuration digest: 16-byte signature of type HMAC-MD5 created from the MST 
Configuration Table (a VLAN ID to MSTID mapping)
Because multiple instances of spanning tree exist, an MSTP state is maintained on a 
per-port, per-instance basis (or on a per-port, per-VLAN basis, as any VLAN can be in one and only one MSTI or CIST). For example, port A can be forwarding for instance 1 while discarding for instance 2. The port states changed since IEEE 802.1D specification.
To support multiple spanning trees, configure an MSTP bridge with an unambiguous 
assignment of VLAN IDs (VIDs) to spanning trees. For such a configuration, ensure the following:
1. The allocation of VIDs to FIDs is unambiguous.
2. Each FID that is supported by the bridge is allocated to exactly one spanning tree instance.
The combination of VID to FID and then FID to MSTI allocation defines a mapping of VIDs to 
spanning tree instances, represented by the MST Configuration Table.
With this allocation we ensure that every VLAN is assigned to one and only one MSTI. The CIST is also an instance of spanning tree with an MSTID of 0.
VIDs might be not be allocated to an instance, but every VLAN must be allocated to one of the other instances of spanning tree.
The portion of the active topology of the network that connects any two bridges in the same 
MST region traverses only MST bridges and LANs in that region, and never bridges of any kind outside the region. In other words, connectivity within the region is independent of external connectivity.
MSTP example configuration
This example shows how to create an MSTP instance from the switch. The example network 
includes three different switches that serve different locations in the network. In this example, ports 1/0/1–1/0/5 are connected to host stations, so those links are not subject to network loops. Ports 1/0/6–1/0/8 are connected across switches 1, 2, and 3.

 Configuration Examples Figure 2. MSTP example configuration
Perform the following procedures on each switch to configure MSTP:
1. On the VLAN Configuration page, create VLANs 300 and 500 (see Configur e VLAN 
settings on page 149).
2. On the VLAN Membership page, include ports 1/0/1–1/0/8 as tagged (T) or untagged (U) 
members of VLAN 300 and VLAN 500 (see Configur e VLAN settings on page 149).
3. On the STP Configuration page, enable the Spanning Tree State option (see Configur e the 
STP settings and view the STP status on page 175).
Use the default values for the rest of the STP configuration settings. By default, the STP 
operation mode is MSTP and the configuration name is the switch MAC address.
4. On the CST Configuration page, set the bridge priority value for each of the three switches 
to force Switch 1 to be the root bridge:
• Switch 1. 4096
• Switch 2. 12288
• Switch 3. 20480
Note: Bridge priority values are multiples of 4096.
If you do not specify a root bridge and all switches are assigned the same bridge priority 
value, the switch with the lowest MAC address is elected as the root bridge (see 
Configur e the CS T Set tings on page 177).
5. On the CST Port Configuration page, select ports 1/0/1–1/0/8 and select Enable from the 
STP Status menu (see Configur e the CST port settings on page 178). 
6. Click the Apply button.
7. Select ports 1/0/1–1/0/5 (edge ports), and select Enable from the Fast Link menu.

 Configuration Examples Since the edge ports are not at risk for network loops, ports with Fast Link enabled 
transition directly to the forwarding state.
8. Click the Apply button.
You can use the CST Port Status page to view spanning tree information about each port.
9. On the MST Configuration page, create a MST instances with the following settings:
• MST ID . 1
• Priority . Use the default (32768)
• VLAN ID . 300
For more information, see View the R apid S TP informa tion on page 182.
10. Click the Add button.
11. Create a second MST instance with the following settings
• MST ID . 2
• Priority . 49152
• VLAN ID . 500
12. Click the Add button.
In this example, assume that Switch 1 became the root bridge for the MST instance 1, and 
Switch 2 became the root bridge for MST instance 2. Switch 3 supports hosts in the sales department (ports 1/0/1, 1/0/2, and 1/0/3) and in the HR department (ports 1/0/4 and 1/0/5). Switches 1 and 2 also include hosts in the sales and HR departments. The hosts connected from Switch
 2 use VLAN 500, MST instance 2 to communicate with the hosts on Switch 3 
directly. Likewise, hosts of Switch 1 use VLAN 300, MST instance 1 to communicate with the hosts on Switch 3 directly.
The hosts use different instances of MSTP to effectively use the links across the switch. The 
same concept can be extended to other switches and more instances of MSTP.
VLAN routing interfaces
VLANs divide broadcast domains in a LAN environment. When hosts in one VLAN must communicate with hosts in another VLAN, the traffic must be routed between them. This is known as inter-VLAN routing. On the switch, it is accomplished by creating Layer 3 interfaces (switch virtual interfaces [SVI]).
When a port is enabled for bridging (the default) rather than routing, all normal bridge processing is performed for an inbound packet, which is then associated with a VLAN. Its MAC destination address (MAC DA) and VLAN ID are used to search the MAC address table. If routing is enabled for the VLAN, and the MAC DA of an inbound unicast packet is that of the internal bridge-router interface, the packet is routed. An inbound multicast packet is forwarded to all ports in the VLAN, plus the internal bridge-router interface, if it was received on a routed VLAN.

 Configuration Examples Since a port can be configured to belong to more than one VLAN, VLAN routing might be 
enabled for all of the VLANs on the port, or for a subset. VLAN routing can be used to allow more than one physical port to reside on the same subnet. It could also be used when a VLAN spans multiple physical networks, or when additional segmentation or security is required. A port can be either a VLAN port or a router port, but not both. However, a VLAN port can be part of a VLAN that is itself a router port.
Complete these steps to configure a switch to perform interVLAN routing:
1. Use the IP Configuration page to e nable routing on the switch.
For more information about this step, see Manage the global IPv4 r outing set tings on 
page 233.
2. Determine the IP addresses that you want to assign to the VLAN interface on the switch. 
For the switch to be able to route between the VLANs, the VLAN interfaces must be 
configured with an IP address. When the switch receives a packet destined for another subnet/VLAN, the switch looks at the routing table to determine where to forward the packet. The packet is then passed to the VLAN interface of the destination. It is then sent to the port where the end device is attached.
3. Use the VLAN Routing Wizard page to create a routing VLAN, configure the IP address and 
subnet mask, and add the member ports.
For more information about this step, see Create a routing interface with the VLAN Static 
Routing Wizar d on page 253.