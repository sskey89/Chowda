# 7 Manage Access Control Lists

> Source: `Netgear-GS510TPP/GS510TPP_UserManual_EN.pdf` (pages 367-411)
> Model: GS510TPP (8-Port Gigabit PoE+ Smart Switch, 190W)

---

3677
7Manage Access Control Lists
This chapter contains the following sections:
•Use the ACL Wizar d to cr eate an uncomplica ted ACL
•Configur e a MA C ACL
•Configur e MA C ACL rules
•Configur e MA C ACL interface bindings
•Configur e a basic or e xtended IPv4 ACL
•Configur e rules for a basic IPv4 ACL
•Configur e rules for an e xtended IPv4 ACL
•Configur e an IPv6 ACL
•Configur e rules for an IPv6 ACL
•Configur e IP ACL interface bindings
•Configur e VLAN ACL bindings

Manage Access Control Lists About access control lists
Access control lists (ACLs) ensure that only authorized users can access specific resources 
while blocking off any unwarranted attempts to reach network resources. ACLs are used to provide traffic flow control, restrict contents of routing updates, decide which types of traffic are forwarded or blocked, and above all provide security for the network. The switch’s software supports IPv4, IPv6, and MAC ACLs.
To configure an ACL:
1. Create an IPv4-based or IPv6-based or MAC-based ACL ID. 
2. Create a rule and assign it to a unique ACL ID. 
3. Define the rules, which can identify protocols, source, and destination IP and MAC 
addresses, and other packet-matching criteria. 
4. Use the ID number to assign the ACL to a port or to a LAG.
To view ACL configuration examples, see Access contr ol lists (A CLs) on page 471.
Use the ACL Wizard to create an 
uncomplicated ACL
The ACL Wizard helps you create an uncomplicated ACL and apply it to the selected ports 
easily and quickly. First, select an ACL type to use when you create an ACL. Then add an 
ACL rule to this ACL and apply this ACL on the selected ports.
Note: The steps in the following procedure describe how you can create an 
ACL based on the destination MAC address. If you select a different 
type of ACL (or example, an ACL based on a source IPv4), the page 
displays different information.
Use the ACL Wizard to create an ACL
To use the ACL Wizard to create an ACL:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.
2. Launch a web browser.
3. In the address field of your web browser, enter the IP address of the switch.

Manage Access Control Lists If you do not know the IP address of the switch, see Access the switch on-network and 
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
6. Select Security > ACL > ACL Wizard .
The ACL Wizard page displays.
7. From the ACL Type menu, select the type of ACL.
You can select from the following ACL types: 
• ACL Based on Destination MAC . Creates an ACL based on the destination MAC 
address, destination MAC mask, and VLAN. 
• ACL Based on Source MAC . Creates an ACL based on the source MAC address, 
source MAC mask, and VLAN. 
• ACL Based on Destination IPv4 . Creates an ACL based on the destination IPv4 
address and IPv4 address mask. 
• ACL Based on Source IPv4 . Creates an ACL based on the source IPv4 address and 
IPv4 address mask. 
• ACL Based on Destination IPv6 . Creates an ACL based on the destination IPv6 
prefix and IPv6 prefix length. 
• ACL Based on Source IPv6. Creates an ACL based on the source IPv6 prefix and 
IPv6 prefix length. 
• ACL Based on Destination IPv4 L4 Port . Creates an ACL based on the destination 
IPv4 Layer 4 port number. 
• ACL Based on Source IPv4 L4 Port . Creates an ACL based on the source IPv4 
Layer 4 port number. 
• ACL Based on Destination IPv6 L4 Port . Creates an ACL based on the destination 
IPv6 Layer 4 port number. 
• ACL Based on Source IPv6 L4 Port . Creates an ACL based on the source IPv6 
Layer 4 port number. 
Note: For L4 port options, two rules are created (one for TCP and one for UDP).
You configure the following steps in the ACL Based on Destination MAC section.

Manage Access Control Lists . In the Sequence Number field, enter a whole number in the range of 1 to 2147483647 that 
is used to identify the rule. 
9. From the Action menu, select Permit or Deny to specify the action that must be taken if a 
packet matches the rule’s criteria. 
10. From the Match Every menu, select one of the following options:
• False . Specifies that packets do not need to match the selected ACL and rule. With 
this selection, you can add additional criteria.
For example, if you are setting up an ACL based on the destination MAC address, you can specify the destination MAC address, destination MAC mask, and VLAN ID.
• True . Specifies that all packets must match the selected ACL and rule and are either 
permitted or denied. In this case, since all packets must match the rule, the option of configuring other match criteria is not available.
11. Specify the additional match criteria for the selected ACL type.
The rest of the rule match criteria fields available for configuration depend on the selected 
ACL type. For information about the possible match criteria fields, see the following table.
ACL Based On Fields
Destination MAC • Destination MAC . Specify the destination MAC address to compare against 
an Ethernet frame. The valid format is xx:xx:xx:xx:xx:xx. The BPDU keyword might be specified using a destination MAC address of 01:80:C2:xx:xx:xx. 
• Destination MAC Mask . Specify the destination MAC address mask, which 
represents the bits in the destination MAC address to compare against an Ethernet frame. The valid format is xx:xx:xx:xx:xx:xx. The BPDU keyword might be specified using a destination MAC mask of 00:00:00:ff:ff:ff.
• VLAN . Specify the VLAN ID to match within the Ethernet frame.
Source MAC • Source MAC . Specify the source MAC address to compare against an 
Ethernet frame. The valid format is xx:xx:xx:xx:xx:xx.
• Source MAC Mask . Specify the source MAC address mask, which 
represents the bits in the source MAC address to compare against an Ethernet frame. The valid format is (xx:xx:xx:xx:xx:xx). 
• VLAN . Specify the VLAN ID to match within the Ethernet frame.
Destination IPv4 • Destination IP Address . Specify the destination IP address. 
• Destination IP Mask . Specify the destination IP address mask.
Source IPv4 • Source IP Address . Specify the source IP address. 
• Source IP Mask . Specify the source IP address mask. 
Destination IPv6 • Destination Prefix . Specify the destination prefix. 
• Destination Prefix Length . Specify the destination prefix length.
Source IPv6 • Source Prefix . Specify the source destination prefix. 
• Source Prefix Length . Specify the source prefix length.
Destination IPv4 L4 Port • Destination L4 port (protocol) . Specify the destination IPv4 L4 port 
protocol. 
• Destination L4 port (value) . Specify the destination IPv4 L4 port value.

Manage Access Control Lists . For this example procedure (in which an ACL based on the destination MAC address is 
created), configure the following settings:
a.In the Destination MAC field, specify the destination MAC address that must be 
compared against the information in an Ethernet frame. 
The valid format is xx:xx:xx:xx:xx:xx. The BPDU keyword can be specified using a 
destination MAC address of 01:80:C2:xx:xx:xx. 
b. In the Destination MAC Mask field, specify the destination MAC address mask that 
must be compared against the information in an Ethernet frame. 
The valid format is xx:xx:xx:xx:xx:xx. The BPDU keyword can be specified using a 
destination MAC mask of 00:00:00:ff:ff:ff. 
c. In the VLAN ID field, specify which VLAN must be compared against the information 
in an Ethernet frame. 
Valid range of values is 1 to 4093. Either a VLAN range or VLAN can be configured.
The fixed selection from the Direction menu is Inbound , which means that MAC ACL 
rules are applied to traffic entering the interface.
13. In the Ports and LAG tables in the Binding Configuration section, select the ports and LAGs 
to which the ACL must be applied.
14. Click the Add button.
The rule is added to the ACL and is based on the destination MAC.
Modify an ACL rule that you created with the ACL Wizard
To modify an ACL rule that you created with the ACL Wizard:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.
2. Launch a web browser.
3. In the address field of your web browser, enter the IP address of the switch.Source IPv4 L4 Port • Source L4 port (protocol) . Specify the source IPv4 L4 port protocol. 
• Source L4 port (value) . Specify the source IPv4 L4 port value.
Destination IPv6 L4 Port • Destination L4 port (protocol) . Specify the destination IPv6 L4 port 
protocol. 
• Destination L4 port (value) . Specify the destination IPv6 L4 port value.
Source IPv6 L4 Port • Source L4 port (protocol) . Specify the source IPv6 L4 port protocol. 
• Source L4 port (value) . Specify the source IPv6 L4 port value. ACL Based On Fields

Manage Access Control Lists If you do not know the IP address of the switch, see Access the switch on-network and 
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
6. Select Security > ACL > ACL Wizard .
The ACL Wizard page displays.
7. Select check box that is associated with the rule.
8. Update the match criteria as needed.
9. Click the Apply button.
Your settings are saved.
Delete an ACL rule that you created with the ACL Wizard
To delete an ACL rule that you created with the ACL Wizard:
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

Manage Access Control Lists The System Information page displays.
6. Select Security > ACL > ACL Wizard .
The ACL Wizard page displays.
7. Select check box that is associated with the rule.
8. Click the Delete button.
The rule is removed.
Configure a MAC ACL
A MAC ACL consists of a set of rules that are matched sequentially against a packet. When a 
packet meets the match criteria of a rule, the specified rule action (Permit or Deny) is taken, and the additional rules are not checked for a match. Rules for the MAC ACL are created using the MAC ACL Rule Configuration page.
Multiple steps are involved in defining a MAC ACL and applying it to the switch:
1. Create the ACL ID (see Add a MAC ACL on page 373).
2. Create a MAC rule (see Configur e MAC ACL rules on page 376). 
3. Associate the MAC ACL with one or more interfaces (see Configur e MAC ACL interface 
bindings on page 380).
You can view or delete MAC ACL configurations in the MAC Binding table (see View or 
delete MA C ACL bindings on page 381.
Add a MAC ACL
To add a MAC ACL:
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

Manage Access Control Lists •If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Security > ACL > Basic > MAC ACL .
The MAC ACL page displays.
The MAC ACL Table displays the number of ACLs currently configured in the switch and 
the maximum number of ACLs that can be configured. The current size is equal to the number of configured IPv4 and IPv6 ACLs plus the number of configured MAC ACLs.
7. In the Name field, specify a name for the MAC ACL.
The name string can include alphabetic, numeric, hyphen, underscore, or space 
characters only. The name must start with an alphabetic character.
8. Click the Add button. 
The MAC ACL is added.
Each configured ACL displays the following information:
• Rules . The number of rules currently configured for the MAC ACL.
• Direction . The direction of packet traffic affected by the MAC ACL, which can be 
Inbound or blank. 
Change the name of a MAC ACL
To change the name of a MAC ACL:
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

Manage Access Control Lists For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Security > ACL > Basic > MAC ACL .
The MAC ACL page displays.
7. Select check box that is associated with the rule.
8. In the Name field, specify the new name. 
9. Click the Apply button.
Your settings are saved.
Delete a MAC ACL
To delete a MAC ACL:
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
6. Select Security > ACL > Basic > MAC ACL .
The MAC ACL page displays.
7. Select check box that is associated with the rule.
8. Click the Delete button.
The rule is removed.

Manage Access Control Lists Configure MAC ACL rules
You can define rules for MAC-based ACLs. The access list definition includes rules that 
specify whether traffic matching the criteria is forwarded normally or discarded. A default deny all rule is the last rule of every list.
Add a rule to a MAC ACL
To add a rule to a MAC ACL:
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
6. Select Security > ACL > Basic > MAC Rules .
The MAC Rules page displays.
7. From the ACL Name menu, select the MAC ACL.
8. In the Sequence Number field, enter a number in the range of 1 to 2147483647 to identify 
the rule.
9. From the Action menu, select the action that must be taken if a packet matches the rule’s 
criteria:
• Permit . Forwards packets that meet the ACL criteria.
• Deny . Drops packets that meet the ACL criteria.
10. In the Assign Queue field, specify the hardware egress queue identifier that must be used 
to handle all packets matching this ACL rule. 

Manage Access Control Lists The valid range of queue IDs is 0 to 7. 
11. From the Mirror Interface menu, select the specific egress interface to which the matching 
traffic stream must be copied, in addition to being forwarded normally by the switch.
This field cannot be set if a redirect interface is already configured for the ACL rule. This 
field is visible for a Permit action. 
12. From the Redirect Interface menu, select the egress interface to which the matching traffic 
stream must be redirected, bypassing any forwarding decision normally performed by the switch.
This field cannot be set if a mirror interface is already configured for the ACL rule. 
13. From the Match Every menu, select whether each Layer 2 MAC packet must be matched 
against the rule:
• True . Each packet must match the selected ACL rule.
• False . Not all packets need to match the selected ACL rule.
14. In the CoS field, specify the 802.1p user priority that must be compared against the 
information in an Ethernet frame.
The valid range of values is 0 to 7.
15. In the Destination MAC field, specify the destination MAC address that must be compared 
against the information in an Ethernet frame. 
The valid format is xx:xx:xx:xx:xx:xx. The BPDU keyword can be specified using a 
destination MAC address of 01:80:C2:xx:xx:xx. 
16. In the Destination MAC Mask field, specify the destination MAC address mask that must 
be compared against the information in an Ethernet frame.
The valid format is xx:xx:xx:xx:xx:xx. The BPDU keyword can be specified using a 
destination MAC mask of 00:00:00:ff:ff:ff. 
17. From the EtherType Key menu, select the EtherType value that must be compared against 
the information in an Ethernet frame.
The valid values are as follows:
• Appletalk 
• ARP
• IBM SNA 
• IPv4 
• IPv6 
• IPX 
• MPLS multicast 
• MPLS unicast 
• NetBios 
• Novell 
• PPPoE 

Manage Access Control Lists • RARP 
• User Value 
18. In the EtherType User Value field, specify the customized EtherType value that must be 
used when you select User Value from the EtherType Key menu.
This value must be compared against the information in an Ethernet frame. The valid range 
of values is 0x0600 to 0xFFFF.
19. In the Source MAC field, specify the source MAC address that must be compared against 
the information in an Ethernet frame. 
The valid format is xx:xx:xx:xx:xx:xx.
20. In the Source MAC Mask field, specify the source MAC address mask that must be 
compared against the information in an Ethernet frame. 
The valid format is xx:xx:xx:xx:xx:xx. 
21. In the VLAN field, specify the VLAN ID that must be compared against the information in an 
Ethernet frame.
The valid range of values is 1 to 4095. Either VLAN range or VLAN can be configured. 
22. From the Logging menu, select whether to enable or disable logging. 
When set to Enable , logging is enabled for this ACL rule (subject to resource availability 
on the switch). If the access list trap flag is also enabled, periodic traps are generated, indicating the number of times the rule was evoked during the report interval. A fixed five-minute report interval is used for the switch. A trap is not issued if the ACL rule hit count is zero for the interval. This field is only supported for a deny action. 
23. Click the Add button.
The rule is added.
Change the match criteria for a MAC rule
To change the match criteria for a MAC rule:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.
2. Launch a web browser.
3. In the address field of your web browser, enter the IP address of the switch.
If you do not know the IP address of the switch, see Access the switch on-network and 
connected to the Internet on page 17 or Access the switch of f-network and not 
connected to the Internet on page 22. 
The device UI login page displays.

Manage Access Control Lists . Enter one of the following passwords:
•Enter your device admin password.
•If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Security > ACL > Basic > MAC Rules .
The MAC Rules page displays.
7. Select the check box that is associated with the rule.
8. Modify the fields as needed.
9. Click the Apply button.
Your settings are saved.
Delete a rule for a MAC ACL
To delete a rule for a MAC:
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
6. Select Security > ACL > Basic > MAC Rules .
The MAC Rules page displays.

Manage Access Control Lists . Select the check box that is associated with the rule.
8. Click the Delete button. 
The rule is removed.
Configure MAC ACL interface bindings
When an ACL is bound to an interface, all the rules that are defined are applied to the 
selected interface. You can assign MAC ACL lists to ACL priorities and interfaces. 
Bind a MAC ACL to one or more interfaces
To bind a MAC ACL to one or more interfaces:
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
6. Select Security > ACL > Basic > MAC Binding Configuration .
The MAC Binding Configuration page displays.
7. From the ACL ID menu, select an ACL.
The fixed selection from the Direction menu is Inbound , which means that MAC ACL 
rules are applied to traffic entering the interface.
8. In the Sequence Number field, optionally specify a number to indicate the order of the 
access list relative to other access lists already assigned to the interface and direction. 

Manage Access Control Lists A low number indicates high precedence order. If a sequence number is already in use 
for the interface and direction, the specified access list replaces the currently attached 
access list using that sequence number. If you do not specify the sequence number, a sequence number that is one number greater than the highest sequence number currently in use for this interface and direction is used. The valid range is 1–4294967295.
9. T
o add the selected ACL to a port or LAG, in the Ports table or LAG table, click the port or 
LAG so that a check mark displays.
You can add the ACL to several ports and LAGs.
The Ports and LAG tables display the available and valid interfaces for ACL binding. All 
nonrouting physical interfaces, VLAN interfaces, and interfaces participating in LAGs are 
listed.
10. Click the Apply button.
Your settings are saved.
The following table describes the view-only information displayed in the Interface Binding 
Status table.
Table 86. Interface Binding Status table 
Field Description
Interface The interface of the ACL assigned.
Direction The selected packet filtering direction for the ACL.
ACL Type The type of ACL assigned to the selected interface and direction.
ACL ID The ACL number (for an IP ACL) or ACL name (for a MAC ACL) identifying 
the 
ACL assigned to the selected interface and direction.
Sequence Number The sequence number signifying the order of the specified ACL relative to 
other 
ACLs assigned to the selected interface and direction.
View or delete MAC ACL bindings
You can view or delete MAC ACL bindings from the MAC ACL binding table.
To view or delete MAC ACL bindings: 
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is of
f-network using an Ethernet cable.
2. Launch a web browser .
3. In the address field of your web browser , enter the IP address of the switch.
If you do not know the IP address of the switch, see Access the switch on-network and 
connected to the Internet on page 17 or Access the switch of f-network and not 
connected to the Internet on page 22. 

Manage Access Control Lists The device UI login page displays.
4. Enter one of the following passwords:
•Enter your device admin password.
•If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Security > ACL > Basic > Binding Table .
The MAC Binding Table page displays.
7. T o delete a MAC ACL-to-interface binding, do the following:
a.Select the check box next to the interface.
b. Click the Delete button.
The binding is removed.
The following table describes the view-only information that is displayed in the MAC binding 
table.
Table 87. MAC Binding Table 
Field Description
Interface The interface of the ACL assigned.
Direction The selected packet filtering direction for the ACL.
ACL Type The type of ACL assigned to the selected interface and direction.
ACL ID The ACL name identifying the ACL assigned to the selected interface and 
direction.
Sequence Number The sequence number signifying the order of the specified ACL relative to 
other 
ACLs assigned to the selected interface and direction.
Configure a basic or extended IPv4 ACL
An IPv4 ACL consists of a set of rules that are matched sequentially against a packet. When 
a packet meets the match criteria of a rule, the specified rule action (Permit or Deny) is taken, and the additional rules are not checked for a match. You must specify the interfaces to which an IPv4 ACL applies, as well as whether it applies to inbound or outbound traffic.

Manage Access Control Lists Multiple steps are involved in defining an IPv4 ACL and applying it to the switch:
1. Add an IPv4 ACL ID (see Add an IP ACL on page 383). 
The differences between a basic IPv4 ACL and an extended IPv4 ACL are as follows:
• Numbered ACL from 1 to 99 . Creates a basic IPv4 ACL, which allows you to permit 
or deny traffic from a source IP address.
• Numbered ACL from 100 to 199 . Creates an extended IPv4 ACL, which allows you 
to permit or deny specific types of Layer 3 or Layer 4 traffic from a source IP address to a destination IP address. This type of ACL provides more granularity and filtering capabilities than the basic IP ACL.
• Named IP ACL . Create an extended IPv4 ACL with a name string that is up to 31 
alphanumeric characters in length. The name must start with an alphabetic character.
2. Create an IPv4 rule (see Configur e rules for a basic IPv4 ACL on page 386 or 
Configur e rules for an extended IPv4 ACL on page 389). 
3. Associate the IPv4 ACL with one or more interfaces (see Configur e IP ACL interface 
bindings on page 406).
You can view or delete IPv4 ACL configurations in the IP ACL Binding table (see View or 
delete an IP ACL binding on page 408.
Add an IP ACL
To add an IP ACL:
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
6. Select Security > ACL > Advanced > IP ACL .

Manage Access Control Lists The IP ACL Configuration page displays.
The IP ACL page shows the current size of the ACL table compared to the maximum size 
of the ACL table. The current size is equal to the number of configured IPv4 and IPv6 
ACLs plus the number of configured MAC ACLs. The maximum size is 100. 
The Current Number of ACL field displays the current number of all ACLs configured on 
the switch. 
The Maximum ACL field displays the maximum number of IP ACLs that can be 
configured on the switch.
7. In the IP ACL ID field, specify the ACL ID or IP ACL name, which depends on the IP ACL 
type. The IP ACL ID is an integer in the following range:
• 1–99 . Creates a basic IP ACL, which allows you to permit or deny traffic from a source 
IP address.
• 100–199 . Creates an extended IP ACL, which allows you to permit or deny specific 
types of Layer 3 or Layer 4 traffic from a source IP address to a destination IP address. This type of ACL provides more granularity and filtering capabilities than the standard IP ACL.
• IP ACL Name . Create an IPv4 ACL name string that is up to 31 alphanumeric 
characters in length. The name must start with an alphabetic character.
Each configured ACL displays the following information:
• Rules . The number of rules currently configured for the IP ACL.
• Type . Identifies the ACL as a basic IP ACL (with ID from 1 to 99), extended IP ACL 
(with ID from 100 to 199), or a named IP ACL. 
8. Click the Add button. 
The IP ACL is added to the switch configuration.
Change the number or name of an IPv4 ACL
To change the number or name of an IPv4 ACL:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.
2. Launch a web browser.
3. In the address field of your web browser, enter the IP address of the switch.
If you do not know the IP address of the switch, see Access the switch on-network and 
connected to the Internet on page 17 or Access the switch of f-network and not 
connected to the Internet on page 22. 
The device UI login page displays.

Manage Access Control Lists . Enter one of the following passwords:
•Enter your device admin password.
•If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Security > ACL > Advanced > IP ACL .
The IP ACL Configuration page displays.
7. Select the check box that is associated with the IP ACL.
8. In the IP ACL field, specify the new number or name. 
9. Click the Apply button.
Your settings are saved.
Delete an IP ACL
To delete an IP ACL:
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
6. Select Security > ACL > Advanced > IP ACL .
The IP ACL Configuration page displays.

Manage Access Control Lists . Select the check box that is associated with the IP ACL.
8. Click the Delete button.
The IP ACL is removed.
Configure rules for a basic IPv4 ACL
You can define rules for IP-based standard ACLs (basic ACLs). The access list definition 
includes rules that specify whether traffic matching the criteria is forwarded normally or discarded.
Note: An implicit deny all rule is included at the end of an ACL list. This 
means that if an ACL is applied to a packet, and if none of the explicit rules match, then the final implicit deny all rule applies and the packet 
is dropped.
Add a rule for a basic IPv4 ACL
To add a rule for a basic IPv4 ACL:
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
6. Select Security > ACL > Advanced > IP Rules .

Manage Access Control Lists The IP Rules page displays and shows the Basic ACL Rule Table section.
If no rules exist, the Basic ACL Rule Table shows the message No rules have been 
configured for this ACL . If one or more rules exist for the ACL, the rules display in the 
Basic ACL Rule Table.
7. From the ACL ID menu, select the IP ACL for which you want to add a rule.
For basic IP ACLs, this must be an ID in the range from 1 to 99.
8. Click the Add button.
The Standard ACL Rule Configuration(1-99) page displays.
9. Specify the following match criteria for the rule:
• Sequence Number . Enter an ACL sequence number in the range of 1 to 
2147483647 that is used to identify the rule. An IP ACL can contain up to 50 rules. 
• Action . Select the ACL forwarding action, which is one of the following: 
- Permit . Forward packets that meet the ACL criteria.
- Deny . Drop packets that meet the ACL criteria.
• Egress Queue . If the selection form the Action menu is Permit , you can specify the 
hardware egress queue identifier that is used to handle all packets matching this IP 
ACL rule. The range of queue IDs is 0 to 7.
• Logging . If the selection form the Action menu is Deny , you can enable logging for 
the ACL by selecting the Enable radio button. (Logging is subject to resource 
availability on the switch.)
If the access list trap flag is also enabled, periodic traps are generated, indicating the number of times this rule was evoked during the report interval. A fixed five-minute report interval is used for the switch. A trap is not issued if the ACL rule hit count is zero for the current interval.
• Match Every . Select whether all packets must match the selected IP ACL rule:
- Enable . All packets must match the selected IP ACL rule and are either permitted 
or denied.
- Disable . Not all packets need to match the selected IP ACL rule. 
• Interface Mirror . From the Mirror menu, select the specific egress interface to which 
the matching traffic stream must be copied, in addition to being forwarded normally by the switch.
This field cannot be set if a redirect interface is already configured for the IP ACL rule. This field is visible for a Permit action.
• Interface Redirect . From the Redirect menu, select the egress interface to which the 
matching traffic stream must be redirected, bypassing any forwarding decision normally performed by the switch.
This field cannot be set if a mirror interface is already configured for the IP ACL rule. 
• Src IP Address . Enter an IP address using dotted-decimal notation to be compared 
to a packet’s source IP address as a match criterion for the selected IP ACL rule. 

Manage Access Control Lists • Src IP Mask . Specify the IP mask in dotted-decimal notation to be used with the 
source IP address value. 
10. Click the Apply button.
Your settings are saved.
Modify the match criteria for a basic IPv4 ACL rule
To modify the match criteria for a basic IPv4 ACL rule:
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
6. Select Security > ACL > Advanced > IP Rules .
The IP Rules page displays and shows the Basic ACL Rule Table section.
7. From the ACL ID menu, select the ACL that includes the rule that you want to modify.
8. In the Basic ACL Rule Table, click the rule.
The rule is a hyperlink. The Standard ACL Rule Configuration(1-99) page displays.
9. Modify the basic IP ACL rule criteria.
10. Click the Apply button.
Your settings are saved.

Manage Access Control Lists Delete a basic IPv4 ACL rule
To delete a basic IPv4 ACL rule:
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
6. Select Security > ACL > Advanced > IP Rules .
The IP Rules page displays and shows the Basic ACL Rule Table section.
7. From the ACL ID menu, select the ACL that includes the rule that you want to modify.
8. In the Basic ACL Rule Table, select the check box that is associated with the rule.
9. Click the Delete button.
The rule is removed.
Configure rules for an extended IPv4 ACL
You can define rules for extended IP-based ACLs. The access list definition includes rules 
that specify whether traffic matching the criteria is forwarded normally or discarded.
Note: An implicit deny all rule is included at the end of an ACL list. This 
means that if an ACL is applied to a packet and if none of the explicit rules match, then the final implicit deny all rule applies and the packet 
is dropped.

Manage Access Control Lists Add a rule for an extended IPv4 ACL
To add a rule for an extended IPv4 ACL:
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
6. Select Security > ACL > Advanced > IP Extended Rules .
The IP Rules page displays and shows the Extended ACL Rule Table section.
If no rules exists, the Extended ACL Rule Table shows the message No rules have been 
configured for this ACL . If one or more rules exist for the ACL, the rules display in the 
Extended ACL Rule Table.
7. From the ACL ID/Name menu, select the IP ACL for which you want to add a rule.
For extended IP ACLs, this must be an ID in the range from 101 to 199 or a name.
8. Click the Add button.
The Extended ACL Rule Configuration(100-199) page displays.
9. Configure the following match criteria for the rule:
• Sequence Number . Enter a whole number in the range of 1 to 2147483647 that is 
used to identify the rule. An extended IP ACL can contain up to 50 rules.
• Action . Select the ACL forwarding action, which is one of the following: 
- Permit . Forward packets that meet the ACL criteria.
- Deny . Drop packets that meet the ACL criteria.

Manage Access Control Lists • Egress Queue . If the selection from the Action menu is Permit , select the hardware 
egress queue identifier that is used to handle all packets matching this IP ACL rule. 
The range of queue IDs is 0 to 7.
• Logging . If the selection from the Action menu is Deny , you can enable logging for 
the ACL by selecting the Enable radio button. (Logging is subject to resource 
availability in the device.)
If the access list trap flag is also enabled, periodic traps are generated, indicating the number of times this rule was evoked during the report interval. A fixed five-minute report interval is used for the switch. A trap is not issued if the ACL rule hit count is zero for the current interval.
• Interface . For a Permit action, use either a mirror interface or a redirect interface:
-Select the Mirror radio button and use the menu to specify the egress interface to 
which the matching traffic stream is copied, in addition to being forwarded normally by the device.
-Select the Redirect radio button and use the menu to specify the egress interface 
to which the matching traffic stream is forced, bypassing any forwarding decision normally performed by the device. 
• Match Every . From the Match Every menu, select whether all packets must match 
the selected IP ACL rule:
- False . Not all packets need to match the selected IP ACL rule. You can configure 
other match criteria on the page.
- True . All packets must match the selected IP ACL rule and are either permitted or 
denied. In this case, you cannot configure other match criteria on the page.
• Protocol Type . From the menu, select a protocol that a packet’s IP protocol must be 
matched against: IP, ICMP , IGMP , TCP, UDP, EIGRP , GRE , IPINIP , OSPF , PIM, or 
Other . If you select Other , specify enter a protocol number from 0 to 255.
Note: The selection form the Protocol Type menu determines the 
configuration options that are available on the page.
• Src . In the Src field, enter a source IP address, using dotted-decimal notation, to be 
compared to a packet’s source IP address as a match criterion for the selected IP 
ACL rule: 
-If you select the IP Address radio button, enter an IP address or an IP address 
range. You can enter a relevant wildcard mask to apply this criteria. If this field is left empty, it means any.
-If you select the Host radio button, the wildcard mask is configured as 0.0.0.0. If 
this field is left empty, it means any.
The wildcard mask determines which bits are used and which bits are ignored. A 
wildcard mask of 0.0.0.0 indicates that none of the bits are important. A wildcard of 
255.255.255.255 indicates that all of the bits are important.
• Src L4 . The options are available only when the protocol is set to TCP or UDP. Use the 
source L4 port option to specify relevant matching conditions for L4 port numbers in the extended ACL rule.

Manage Access Control Lists The default matching condition for L4 port numbers is Equal . That is, the IP ACL rule 
matches only if the Layer 4 source port number is equal to the specified port number or port protocol. You can also set Not Equal , Less Than , and Greater Than , and add 
values to compare against.
You can select either the Port radio button or the Range radio button:
-If you select the Port radio button, you can either enter the port number yourself 
or select one of the following protocols from the menu:
•The source IP TCP port protocols are Domain , Echo , FTP, FTP data , 
www-http , SMTP , Telnet , POP2 , POP3 , and BGP.
•The source IP UDP port protocols are Domain , Echo , SNMP , NTP, RIP, Time , 
Who , and TFTP .
Each of these values translates into its equivalent port number, which is used as 
both the start and end of the port range. 
Select Other from the menu to enter a port number. If you select Other from the 
menu but leave the field blank, it means any.
-If you select the Range radio button, the IP ACL rule matches only if the Layer 4 
source port number is within the specified port range. The starting port, ending port, and all ports in between are a part of the Layer 4 port range.
The Start Port and End Port fields identify the first and last ports that are part of 
the port range. The values can range from 0 to 65535.
You can either enter the port range yourself or select one of the following 
protocols from the menu:
•The destination IP TCP port protocols are Domain , Echo , FTP, FTP data , 
www-http , SMTP , Telnet , POP2 , POP3 , and BGP.
•The destination IP UDP port protocols are Domain , Echo , SNMP , NTP, RIP, 
Time , Who , and TFTP .
Each of these values translates into its equivalent port number, which is used as 
both the start and end of the port range. 
Select Other from the menu to enter a port number. If you select Other from the 
menu but leave the field blank, it means any.
The wildcard mask determines which bits are used and which bits are ignored. A 
wildcard mask of 0.0.0.0 indicates that none of the bits are important. A wildcard 
of 255.255.255.255 indicates that all of the bits are important.
• Dst . In the Dst field, enter a destination IP address, using dotted-decimal notation, to 
be compared to a packet’s destination IP address as a match criterion for the selected IP ACL rule: 
-If you select the IP Address radio button, enter an IP address with a relevant 
wildcard mask to apply this criteria. If this field is left empty, it means any.
-If you select the Host radio button, the wildcard mask is configured as 0.0.0.0. If 
this field is left empty, it means any.

Manage Access Control Lists The wildcard mask determines which bits are used and which bits are ignored. A 
wildcard mask of 0.0.0.0 indicates that none of the bits are important. A wildcard of 
255.255.255.255 indicates that all of the bits are important.
• Dst L4 . The options are available only when the protocol is set to TCP or UDP. Use the 
destination L4 port option to specify relevant matching conditions for L4 port numbers in the extended ACL rule.
The default matching condition for L4 port numbers is Equal . That is, the IP ACL rule 
matches only if the Layer 4 destination port number is equal to the specified port number or port protocol. You can also set Not Equal , Less Than , and Greater Than , 
and add values to compare against.
You can select either the Port radio button or the Range radio button:
-If you select the Port radio button, you can either enter the port number yourself 
or select one of the following protocols from the menu.
•The destination IP TCP port protocols are Domain , Echo , FTP, FTP data , 
www-http , SMTP , Telnet , POP2 , POP3 , and BGP.
•The destination IP UDP port protocols are Domain , Echo , SNMP , NTP, RIP, 
Time , Who , and TFTP .
Each of these values translates into its equivalent port number, which is used as 
both the start and end of the port range. 
Select Other from the menu to enter a port number. If you select Other from the 
menu but leave the field blank, it means any.
-If you select the Range radio button, the IP ACL rule matches only if the Layer 4 
destination port number is within the specified port range. The starting port, ending port, and all ports in between are a part of the Layer 4 port range.
The Start Port and End Port fields identify the first and last ports that are part of 
the port range. They values can range from 0 to 65535.
You can either select the enter the port range yourself or select one of the 
following protocols from the menu:
•The destination IP TCP port range names are Domain , Echo , FTP, FTP data , 
www-http , SMTP , Telnet , POP2 , POP3 , and BGP.
•The destination IP UDP port range names are Domain , Echo , SNMP , NTP, 
RIP, Time , Who , and TFTP .
Each of these values translates into its equivalent port number, which is used as 
both the start and end of the port range. 
Select Other from the menu to enter a port number. If you select Other from the 
menu but leave the field blank, it means any.
The wildcard mask determines which bits are used and which bits are ignored. A 
wildcard mask of 0.0.0.0 indicates that none of the bits are important. A wildcard 
of 255.255.255.255 indicates that all of the bits are important.

Manage Access Control Lists • IGMP Type . If you specify the IGMP type, the IP ACL rule matches the specified 
IGMP message type. Possible values are in the range 0 to 255. If this field is left empty, it means any.
• ICMP . Select either the Type or Message radio button:
-If you select the Type radio button, note the following:
•The Type and Code fields are enabled only if the protocol is ICMP. Use these 
fields to specify a match condition for ICMP packets:
•The IP ACL rule matches the specified ICMP message type. Possible type 
numbers are in the range from 0 to 255. 
•If you specify information in the Message field, the IP ACL rule matches the 
specified ICMP message code. Possible values for the code can be in the range from 0 to 255. 
•If these fields are left empty, it means any.
-If you select the Message radio button, select the type of the ICMP message to 
match with the selected IP ACL rule. Specifying a type of message implies that both the ICMP type and ICMP code are specified. The ICMP message is decoded into the corresponding ICMP type and ICMP code within the ICMP type. 
The IPv4 ICMP message types are echo , echo-reply , host-redirect , 
mobile-redirect , net-redirect , net-unreachable , redirect , packet-too-big , 
port-unreachable , source-quench , router-solicitation , router-advertisement , 
ttl-exceeded , time-exceeded , and unreachable .
• Fragments . Either select the Enable radio button to allow initial fragments (that is, 
the fragment bit is asserted) or leave the default Disable radio button selected to prevent initial fragments from being used.
This option is not valid for rules that match L4 information such as a TCP port number, 
because that information is carried in the initial packet.
• Service Type . Select a service type match condition for the extended IP ACL rule. 
The possible options are IP DSCP , IP Precedence , and IP TOS , which are alternative 
methods to specify a match criterion for the same service type field in the IP header. Each method uses a different user notation. After you make a selection, you can specify the appropriate values:
- IP DSCP . This is an optional configuration. Specify the IP DiffServ Code Point 
(DSCP) field. The DSCP is defined as the high-order 6 bits of the service type octet in the IP header. Enter an integer from 0 to 63. To select the IP DSCP, select one of the DSCP keywords from the menu. To specify a numeric value, select Other and a field displays in which you can enter numeric value of the DSCP. 
- IP Precedence . This is an optional configuration. The IP precedence field in a 
packet is defined as the high-order 3 bits of the service type octet in the IP header. Enter an integer from 0 to 7. 
- IP TOS . This is an optional configuration. The IP ToS field in a packet is defined as 
all 8 bits of the service type octet in the IP header. The ToS bits value is a hexadecimal number that is composed of numbers 00 to 09 and AA to FF. The 

Manage Access Control Lists ToS mask value is a hexadecimal number that is composed of numbers 00 to FF. 
The ToS mask denotes the bit positions in the ToS bits value that are used for 
comparison against the IP ToS field in a packet. 
For example, to check for an IP ToS value for which bit 7 is set and is the most significant value, for which bit 5 is set, and for which bit 1 is cleared, use a ToS bits value of 0xA0 and a ToS mask of 0xFF.
10. Click the Apply button.
Your settings are saved.
Modify the match criteria for an extended IPv4 ACL rule
To modify the match criteria for an extended IPv4 ACL rule:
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
6. Select Security > ACL > Advanced > IP Extended Rules .
The IP Rules page displays and shows the Extended ACL Rule Table section.
7. From the ACL ID menu, select the ACL that includes the rule that you want to modify.
8. In the Extended ACL Rule Table, click the rule.
The rule is a hyperlink. The Extended ACL Rule Configuration(100-199) page displays.
9. Modify the extended IP ACL rule criteria.
10. Click the Apply button.
Your settings are saved.

Manage Access Control Lists Delete an extended IPv4 ACL rule
To delete an extended IPv4 ACL rule:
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
6. Select Security > ACL > Advanced > IP Extended Rules .
The IP Rules page displays and shows the Extended ACL Rule Table section.
7. From the ACL ID menu, select the ACL that includes the rule that you want to delete.
8. In the Extended ACL Rule Table, select the check box that is associated with the rule.
9. Click the Delete button.
The rule is removed.
Configure an IPv6 ACL
An IPv6 ACL consists of a set of rules that are matched sequentially against a packet. When 
a packet meets the match criteria of a rule, the specified rule action (Permit or Deny) is taken, and the additional rules are not checked for a match. You must specify the interfaces to which an IPv6 ACL applies, as well as whether it applies to inbound or outbound traffic.

Manage Access Control Lists Multiple steps are involved in defining an IPv6 ACL and applying it to the switch:
1. Add an IPv6 ACL ID (see Add an IPv6 ACL on page 397). 
An IPv6 ACL must start with a name string that is up to 31 alphanumeric characters in 
length. The name must start with an alphabetic character.
2. Create an IPv6 rule (see Configur e rules for an IPv6 ACL on page 400). 
3. Associate the IPv6 ACL with one or more interfaces (see Configur e IP ACL interface 
bindings on page 406).
You can view or delete IPv6 ACL configurations in the IP ACL Binding table (see View or 
delete an IP ACL binding on page 408.
Add an IPv6 ACL
To add an IPv6 ACL:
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
6. Select Security > ACL > Advanced > IPv6 ACL .
The IPv6 Configuration page displays.
7. In the IPv6 ACL field, specify a name to identify the IPv6 ACL. 
This is the IPv6 ACL name string, which includes up to 31 alphanumeric characters only. 
The name must start with an alphabetic character.
8. Click the Add button. 
The IPv6 ACL is added.

Manage Access Control Lists The following table describes the view-only information displayed on the page.
Table 88. IPv6 Configuration and IPv6 ACL Table information 
Field Description
Current Number of ACL The current number of the IP ACLs configured on the switch.
Maximum ACL The maximum number of IP ACLs that can be configured on the switch.
Rules The number of the rules associated with the IP ACL.
Type The type is IPv6 ACL.
Change the name of an IPv6 ACL
To change the name of an IPv6 ACL:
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
6. Select Security > ACL > Advanced > IPv6 ACL .
The IPv6 Configuration page displays.
7. Select the check box that is associated with the IPv6 ACL.
8. In the IPv6 ACL field, specify the new name. 
9. Click the Apply button.
Your settings are saved.

Manage Access Control Lists Delete an IPv6 ACL
To delete an IPv6 ACL:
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
6. Select Security > ACL > Advanced > IPv6 ACL .
The IPv6 Configuration page displays.
7. Select the check box that is associated with the IPv6 ACL.
8. Click the Delete button.
The IPv6 ACL is removed.

Manage Access Control Lists Configure rules for an IPv6 ACL
You can define rules for IPv6 ACLs. The access list definition includes rules that specify 
whether traffic matching the criteria is forwarded normally or discarded.
Add a rule for an IPv6 ACL
Add a rule for an ACL IPv6:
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
6. Select Security > ACL > Advanced > IPv6 Rules .
The IP Rules page displays and shows the IPv6 ACL Rule Table section.
If no rules exists, the IPv6 ACL Rule Table shows the message No rules have been 
configured for this ACL . If one or more rules exist for the ACL, the rules display in the 
IPv6 ACL Rule Table.
7. From the ACL Name menu, select the IPv6 ACL for which you want to add a rule.
An IPv6 ACL can contain up to 50 rules.
8. Click the Add button.
The IPv6 ACL Rule Configuration page displays.

Manage Access Control Lists . Configure the following match criteria for the rule:
• Sequence Number . Enter a whole number in the range of 1 to 2147483647 that is used 
to identify the rule.
• Action . Select the ACL forwarding action by selecting one of the following radio 
buttons: 
- Permit . Forward packets that meet the ACL criteria.
- Deny . Drop packets that meet the ACL criteria.
• Egress Queue . If you select the Permit radio button, select the hardware egress 
queue identifier that is used to handle all packets matching this IPv6 ACL rule. The range of queue IDs is 0 to 7.
• Logging . If you select the Deny radio button, you can enable logging for the ACL by 
selecting the Enable radio button. (Logging is subject to resource availability in the 
device.)
If the access list trap flag is also enabled, periodic traps are generated, indicating the number of times this rule was evoked during the report interval. A fixed five-minute report interval is used for the switch. A trap is not issued if the ACL rule hit count is zero for the current interval.
• Interface . For a Permit action, use either a mirror interface or a redirect interface:
-Select the Mirror radio button and use the menu to specify the egress interface to 
which the matching traffic stream is copied, in addition to being forwarded normally by the device.
-Select the Redirect radio button and use the menu to specify the egress interface 
to which the matching traffic stream is forced, bypassing any forwarding decision normally performed by the device. 
• Match Every . Select whether all packet must match the selected IPv6 ACL rule:
- Disable . Not all packets need to match the selected IPv6 ACL rule. You can 
configure other match criteria on the page.
- Enable . All packets must match the selected IPv6 ACL rule and are either 
permitted or denied. In this case, you cannot configure other match criteria on the page.
• Protocol Type . Specify the IPv6 protocol type in one of the following ways:
-From the Protocol Type menu, select IPv6, ICMPv6 , TCP, or UDP.
-From the Protocol Type menu, select Other , and in the associated field, specify 
an integer ranging from 0 to 255. This number represents the IPv6 protocol.
Note: The selection form the Protocol Type menu determines the 
configuration options that are available on the page.
• Src . In the Src field, enter a source IPv6 address or source IPv6 address range to be 
compared to a packet’s source IPv6 address as a match criterion for the selected IPv6 ACL rule:
-If you select the IPv6 Address radio button, enter an IPv6 address or IPv6 range 
to apply this criteria. If this field is left empty, it means any.

Manage Access Control Lists -If you select the Host radio button, enter a host source IPv6 address to match the 
specified IPv6 address. If this field is left empty, it means any.
The source IPv6 address argument must be in the form documented in RFC 2373 
where the address is specified in hexadecimal numbers using 16-bit values between colons. 
• Src L4 . The options are available only when the protocol is set to TCP or UDP. Use the 
source L4 port option to specify relevant matching conditions for L4 port numbers in the IPv6 ACL rule.
The default matching condition for L4 port numbers is Equal . That is, the IPv6 ACL 
rule matches only if the Layer 4 source port number is equal to the specified port number or port protocol. You can also set Not Equal , Less Than , and Greater Than , 
and add values to compare against.
You can select either the Port radio button or the Range radio button:
-If you select the Port radio button, you can either enter the port number yourself 
or select one of the following protocols from the menu:
•The source IP TCP port protocols are Domain , Echo , FTP, FTP data , 
www-http , SMTP , Telnet , POP2 , POP3 , and BGP.
•The source IP UDP port protocols are Domain , Echo , SNMP , NTP, RIP, Time , 
Who , and TFTP .
Each of these values translates into its equivalent port number, which is used as 
both the start and end of the port range. 
Select Other from the menu to enter a port number. If you select Other from the 
menu but leave the field blank, it means any.
-If you select the Range radio button, the IPv6 ACL rule matches only if the 
Layer 4 source port number is within the specified port range. The starting port, 
ending port, and all ports in between are a part of the Layer 4 port range.
The Start Port and End Port fields identify the first and last ports that are part of 
the port range. They values can range from 0 to 65535.
You can either enter the port range yourself or select one of the following 
protocols from the menu:
•The source IP TCP port protocols are Domain , Echo , FTP, FTP data , 
www-http , SMTP , Telnet , POP2 , POP3 , and BGP.
•The source IP UDP port protocols are Domain , Echo , SNMP , NTP, RIP, Time , 
Who , and TFTP .
Each of these values translates into its equivalent port number, which is used as 
both the start and end of the port range. 
Select Other from the menu to enter port numbers. If you select Other from the 
menu but leave the fields blank, it means any.

Manage Access Control Lists • Dst . In the Dst field, enter a destination IPv6 address to be compared to a packet’s 
destination IPv6 address as a match criterion for the selected IPv6 ACL rule: 
-If you select the IPv6 Address radio button, enter an IPv6 address to apply this 
criteria. If this field is left empty, it means any.
-If you select the Host radio button, enter a host source IPv6 address to match the 
specified IPv6 address. If this field is left empty, it means any.
The source IPv6 address argument must be in the form documented in RFC 2373 
where the address is specified in hexadecimal numbers using 16-bit values between colons. 
• Dst L4 . The options are available only when the protocol is set to TCP or UDP. Use the 
destination L4 port option to specify relevant matching conditions for L4 port numbers in the IPv6 ACL rule.
The default matching condition for L4 port numbers is Equal . That is, the IPv6 ACL 
rule matches only if the Layer 4 source port number is equal to the specified port number or port protocol. You can also set Not Equal , Less Than , and Greater Than , 
and add values to compare against.
You can select either the Port radio button or the Range radio button:
-If you select the Port radio button, you can either enter the port number yourself 
or select one of the following protocols from the menu:
•The destination IP TCP port protocols are Domain , Echo , FTP, FTP data , 
www-http , SMTP , Telnet , POP2 , POP3 , and BGP.
•The destination IP UDP port protocols are Domain , Echo , SNMP , NTP, RIP, 
Time , Who , and TFTP .
Each of these values translates into its equivalent port number, which is used as 
both the start and end of the port range. 
Select Other from the menu to enter a port number. If you select Other from the 
menu but leave the field blank, it means any.
-If you select the Range radio button, the IPv6 ACL rule matches only if the 
Layer 4 destination port number is within the specified port range. The starting 
port, ending port, and all ports in between are a part of the Layer 4 port range.
The Start Port and End Port fields identify the first and last ports that are part of 
the port range. They values can range from 0 to 65535.
You can either enter the port range yourself or select one of the following 
protocols from the menu:
•The destination IP TCP port protocols are Domain , Echo , FTP, FTP data , 
www-http , SMTP , Telnet , POP2 , POP3 , and BGP.
•The destination IP UDP port protocols are Domain , Echo , SNMP , NTP, RIP, 
Time , Who , and TFTP .
Each of these values translates into its equivalent port number, which is used as 
both the start and end of the port range. 

Manage Access Control Lists Select Other from the menu to enter port numbers. If you select Other from the 
menu but leave the fields blank, it means any.
• ICMPv6 . Select either the Type or Message radio button:
-If you select the Type radio button, note the following:
•The Type and Message fields are enabled only if the protocol is ICMPv6. Use 
these fields to specify a match condition for ICMPv6 packets.
•The IPv6 ACL rule matches the specified ICMPv6 message type. Possible 
type numbers are in the range from 0 to 255. 
•If you specify information in the Message field, the IPv6 ACL rule matches the 
specified ICMPv6 message code. Possible values for code can be in the range from 0 to 255. 
•If these fields are left empty, it means any.
-If you select the Message radio button, select the type of the ICMPv6 message to 
match with the selected IPv6 ACL rule. Specifying a type of message implies that both the ICMPv6 type and ICMPv6 code are specified. The ICMPv6 message is decoded into the corresponding ICMPv6 type and ICMPv6 code within the ICMP type. 
The ICMPv6 message types are destination-unreachable , echo-reply , 
echo-request , header , hop-limit , mld-query , mld-reduction , mld-report , 
nd-na , nd-ns , next-header , no-admin , no-route , packet-too-big , 
port-unreachable , router-solicitation , router-advertisement , 
router-renumbering , time-exceeded , and unreachable .
• Fragments . Either select the Enable radio button to allow initial fragments (that is, 
the fragment bit is asserted) or leave the default Disable radio button selected to prevent initial fragments from being used.
This option is not valid for rules that match L4 information such as TCP port number, 
because that information is carried in the initial packet.
• Routing . Either select the Enable radio button to match packets that include a routing 
extension header or leave the default Disable radio button selected to ignore the routing extension headers in packets.
• IPv6 DSCP Service . Specify the IP DiffServ Code Point (DSCP) field. This is an 
optional configuration. 
The DSCP is defined as the high-order 6 bits of the service type octet in the IPv6 
header. Enter an integer from 0 to 63. To select the IPv6 DSCP, select one of the DSCP keywords. To specify a numeric value, select Other and enter the numeric 
value of the DSCP. 
10. Click the Apply button.
Your settings are saved.

Manage Access Control Lists Modify the match criteria for an IPv6 ACL rule
To modify the match criteria for an IPv6 ACL rule:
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
6. Select Security > ACL > Advanced > IPv6 Rules .
The IPv6 Rules page displays.
7. From the ACL Name menu, select the ACL that includes the rule that you want to modify.
8. In the IPv6 ACL Rule Table, click the rule.
The rule is a hyperlink. The IPv6 ACL Rule Configuration page displays.
9. Modify the IPv6 ACL rule criteria.
10. Click the Apply button.
Your settings are saved.
Delete an IPv6 ACL rule
To delete an IPv6 ACL rule:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.
2. Launch a web browser.
3. In the address field of your web browser, enter the IP address of the switch.

Manage Access Control Lists If you do not know the IP address of the switch, see Access the switch on-network and 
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
6. Select Security > ACL > Advanced > IPv6 Rules .
The IPv6 Rules page displays.
7. From the ACL Name menu, select the ACL that includes the rule that you want to delete.
8. In the IPv6 ACL Rule Table, select the check box that is associated with the rule.
9. Click the Delete button.
The rule is removed.
Configure IP ACL interface bindings
When you bind a basic IPv4, extended IPv4, or IPv6 ACL to an interface, all the rules that you 
defined for the IP ACL are applied to the selected interface.
If resources on the switch are insufficient, an attempt to bind an ACL to an interface fails.
Bind an IP ACL to one or more interfaces
To bind an IP ACL to one or more interfaces:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.
2. Launch a web browser.
3. In the address field of your web browser, enter the IP address of the switch.
If you do not know the IP address of the switch, see Access the switch on-network and 
connected to the Internet on page 17 or Access the switch of f-network and not 
connected to the Internet on page 22. 

Manage Access Control Lists The device UI login page displays.
4. Enter one of the following passwords:
•Enter your device admin password.
•If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Security > ACL > Advanced > IP Binding Configuration .
The IP Binding Configuration page displays.
7. From the ACL ID menu, select an existing IP ACL for you which you want to add an IP ACL 
interface binding.
The fixed selection from the Direction menu is Inbound , which means that MAC ACL 
rules are applied to traffic entering the interface.
8. In the Sequence Number field, optionally specify a number to indicate the order of the 
access list relative to other access lists already assigned to this interface and direction. 
A low number indicates high precedence order. If a sequence number is already in use 
for this interface and direction, the specified access list replaces the currently attached access list using that sequence number. If you do not specify the sequence number (meaning that the value is 0), a sequence number that is one number greater than the highest sequence number currently in use for this interface and direction is used. The valid range is 1–4294967295.
9. To add the selected ACL to a port or LAG, in the Ports table or LAG table, click the port or 
LAG so that a check mark displays.
You can add the ACL to several ports and LAGs.
The Ports and LAG tables display the available and valid interfaces for ACL binding. All 
nonrouting physical interfaces, VLAN interfaces, and interfaces participating in LAGs are listed.
10. Click the Apply button.
Your settings are saved.
The following table describes the view-only information displayed on the page.
Table 89. IP Binding Status table 
Field Description
Interface The selected interface.
Direction The selected packet filtering direction for the ACL.
ACL Type The type of ACL assigned to the selected interface and direction.

Manage Access Control Lists View or delete an IP ACL binding
You can view or delete IP ACL bindings from the IP ACL Binding table.
To view or delete an IP ACL binding: 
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
6. Select Security > ACL > Advanced > Binding Table .
The IP ACL Binding Table page displays.
7. To delete an IP ACL-to-interface binding, do the following:
a.Select the check box next to the interface.
b. Click the Delete button.
The binding is removed.ACL ID/Name The ACL number (for an IP ACL) or ACL name (for a named IP ACL or IPv6 
ACL) identifying the ACL assigned to the selected interface and direction.
Sequence Number The sequence number signifying the order of specified ACL relative to other 
ACLs assigned to the selected interface and direction.Table 89. IP Binding Status table (continued)
Field Description

Manage Access Control Lists The following table describes the information displayed in the IP ACL Binding Table.
Table 90. IP ACL Binding Table 
Field Description
Interface The interface.
Direction The selected packet filtering direction for the ACL.
ACL Type The type of ACL assigned to the selected interface and direction.
ACL ID/Name The ACL number (for an IP ACL) or ACL name (for a named IP ACL or IPv6 
ACL) identifying the 
ACL assigned to the selected interface and direction.
Sequence Number The sequence number signifying the order of the specified ACL relative to 
other 
ACLs assigned to the selected interface and direction.
Configure VLAN ACL bindings
You can associate a MAC ACL, any type of IPv4 ACL, or an IPv6 ACL with a VLAN. When 
you do so, the ACL is applied to all interfaces that are members of the VLAN.
Add a VLAN ACL binding
To add a VLAN ACL binding:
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

Manage Access Control Lists . Select Security > ACL > Advanced > VLAN Binding Table .
The VLAN Binding Configuration page displays.
7. In the VLAN ID field, enter the VLAN ID to which the binding must apply.
Note: The direction for packet filtering is always inbound.
8. In the Sequence Number field, enter an optional sequence number.
You can specify an optional sequence number to indicate the order of this access list 
relative to other access lists that are already assigned to the VLAN ID and selected direction. A lower number indicates a higher precedence order. If a sequence number is already in use for the VLAN ID and selected direction, the specified access list replaces the currently attached ACL using that sequence number. If you do not specify a sequence number (the value is 0), a sequence number that is one greater than the highest sequence number currently in use for the VLAN ID and selected direction is used. The valid range is 1 to 4294967295.
9. From the ACL Type menu, select the type of ACL. 
Valid ACL types include IP ACL, MAC ACL, and IPv6 ACL.
10. From the ACL ID list, select the ID or name of the ACL that must be bound to the specified 
VLAN.
11. Click the Add button.
The VLAN ACL binding is added.
Remove a VLAN ACL binding
To remove a VLAN ACL binding:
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

Manage Access Control Lists . Click the Login button.
The System Information page displays.
6. Select Security > ACL> Advanced > VLAN Binding Table .
The VLAN Binding Configuration page displays.
7. Select the check box for the VLAN binding that you want to remove.
8. Click the Delete button.
The VLAN ACL binding is removed.