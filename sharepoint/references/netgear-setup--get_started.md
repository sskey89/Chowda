# 1 Get Started

> Source: `Netgear-GS510TPP/GS510TPP_UserManual_EN.pdf` (pages 12-35)
> Model: GS510TPP (8-Port Gigabit PoE+ Smart Switch, 190W)

---

121
1Get Started
This user manual describes how you can configure and operate the NETGEAR 8-Port Gigabit 
Ethernet High-Power PoE+ Smart Switch with 2 Dedicated SFP Ports (190W), model GS510TPP, by using the device user interface (UI).
The manual describes the software configuration procedures and explains the options that are 
available within those procedures.
This chapter contains the following sections:
•Available publica tions
•Switch management options and default management mode
•Manage the switch by using the device UI
•Access the switch on-network and connected to the Internet
•Access the switch of f-network and not connected to the Internet
•Credentials for the device UI
•Register the switch
•Change the language of the device UI
•Change the management mode of the switch
•Use the Device View of the device UI
•Configur e interface set tings
•Access the NET GEAR suppor t website
•Access the user manual online
Note: In this manual, we refer to all switch models as the switch . Unless 
noted otherwise, all information applies to both switch models.
Note: For more information about the topics covered in this manual, visit the 
support website at netge ar.com/suppor t.

Get Started Note: Firmware updates with new features and bug fixes are made available 
from time to time at netge ar.com/suppor t/download/ . Some 
products can regularly check the site and download new firmware, or you can check for and download new firmware manually. If the features or behavior of your product does not match what is described 
in this guide, you might need to update your firmware.
Available publications
The following guides are available at netge ar.com/suppor t/download/ :
•Installation Guide
•Hardware Installation Guide
For information about the NETGEAR Insight Cloud Portal and Insight app, visit 
netge ar.com/insight and netge ar.com/suppor t/product/Insight.aspx . For knowledge base 
articles about NETGEAR Insight, visit netge ar.com/suppor t.

Get Started Switch management options and default 
management mode
If you prefer, you can use the switch as a plug-and-play device, so you do not need to set up 
a custom configuration. Just connect power, connect to your network and to your other devices, and you’re done.
The switch provides administrative management options that let you configure, monitor, and 
control the network. The device UI is enabled by default, allowing you to configure the switch and the network from a web browser. If you are an Insight Premium or Pro subscriber, you can choose to manage the switch by using the NETGEAR Insight Cloud Portal that is available from a web browser on your Windows-based computer, Mac, or tablet or from the NETGEAR Insight app on a smartphone or tablet.
The switch provides the following management options that let you discover the switch on the 
network and configure, monitor, and control the switch:
• Device UI : By default, the management mode of the switch is set to Directly Connect to 
Web Browser Interface, which lets you access the device UI. In this mode, you can change all settings of the switch.
Note: If you plan to use NETGEAR Insight to manage the switch, we 
recommend that you do not use the device UI to change settings that are Insight manageable . These settings would not be synchronized 
with Insight or to the network location to which you assigned the switch. We recommend that use the Insight Cloud Portal or Insight app to change Insight manageable settings.
• NETGEAR Insight Cloud Portal and Insight app : If you set the management mode of 
the switch to NETGEAR Insight Mobile App and Insight Cloud Portal , you can use the 
following applications to manage the switch remotely:
-Insight Cloud Portal : As an Insight Premium or Insight Pro user, you can use the 
Insight Cloud Portal to set up the switch in the network; perform remote setup; configure, manage, and monitor the switch; analyze the switch and network usage; and, if necessary, troubleshoot the switch and the network.
-NETGEAR Insight app : With the Insight app, you can discover the switch on the 
network and add it to a network location. You can then set up the switch in the network, and manage and monitor the switch remotely from your tablet or smartphone. You can choose from four methods to add the switch to the Insight app: 
You can scan your network for the switch, scan the QR code of the switch, scan the 
barcode of the switch, or add the serial number of the switch.
For more information about NETGEAR Insight, visit netge ar.com/insight . The Insight 
Cloud Portal and Insight app have embedded help and are documented in multiple knowledge base articles that you can access by visiting 
netge ar.com/suppor t.
To use the NETGEAR Insight Cloud Portal or NETGEAR Insight app management method, 
you must change the method to NETGEAR Insight Mobile App and Insight Cloud Portal . After 

Get Started you do so, you can also change the method back to Directly Connect to Web Browser 
Interface and use the device UI. For more information, see Change the management mode 
of the switch on page 26.
Manage the switch by using the device UI
This manual describes how to use the device UI to manage and monitor the switch.
For information about how you can manage and monitor the switch with the Insight Cloud 
Portal and Insight app, visit netge ar.com/business/services/insight . The Insight Cloud Portal 
and Insight app have embedded help and are documented in multiple knowledge base articles that you can access by visiting 
netge ar.com/suppor t/product/insight .
Navigation tabs, configuration menus, and page menu
The navigation tabs along the top of the device UI give you quick access to the various switch 
functions. The tabs are always available and remain constant, regardless of which feature you configure.
When you select a tab, the features for that tab appear as menus directly under the tabs. The configuration menus in the blue bar change according to the navigation tab that is selected. 
The configuration pages for each feature are available as submenu links in the page menu 
on the left side of the page. Some items in the menu expand to reveal multiple submenu links.
Configuration and Status Options
The area directly under the configuration menus and to the right of the links displays the 
configuration information or status for the page you select. On pages that contain configuration options, you might be able to enter information into fields, select options from menus, select check boxes, and select radio buttons.
Each page contains access to the HTML-based help that explains the fields and configuration options for the page. 

Get Started Buttons in the device UI
Each page also contains command buttons. The following table shows the command buttons 
that are used throughout the pages in the device UI:
Table 1. Command buttons in the device UI 
Button Function
Add Clicking the Add button adds the new item configured in the heading row of a table. 
Apply Clicking the Apply button saves your settings. Configuration changes take ef fect immediately.
Cancel Clicking the Cancel button cancels the configuration on the page and resets the data on the 
page to the previous values of the switch.
Delete Clicking the Delete button removes the selected item. 
Refresh Clicking the Refresh button refreshes the page with the latest information from the device.
Logout Clicking the Logout button ends the session. 
User-defined fields
User-defined fields can contain 1 to 159 characters, unless otherwise noted on the configuration web page. All characters can be used except for the ones stated in the following table (unless specifically noted in a procedure for a feature). 
Table 2. Invalid characters for user-defined fields 
Invalid characters for user-defined fields
\ | / < > * ?
Context-sensitive help
When you log in to the switch, every page contains a link to the online help () that contains 
information to assist in configuring and managing the switch. The online help pages are context sensitive. For example, if the IP Configuration page is open, the help topic for that page displays if you click the link to the online help.
About on-network and off-network access
You can access the switch either on-network or off-network:
• On-network and connected to the Internet. When you use the device UI, for easiest 
access, we recommend that you cable the switch to a network that is connected to the Internet and that includes a router or DHCP server that assigns IP addresses, power on 

Get Started the switch, and then use a computer that is connected to the same network as the switch 
to connect to the device UI. We refer to this setup as on-network.
For more information, see Access the switch on-network and connected to the Internet 
on page 17).
• Off-network and not connected to the Internet . You can also configure the switch 
connected directly only to the computer that you are using to configure it. That is, the switch is not connected to the network and the Internet. We refer to this setup as off-network or offline. If your network does not include a DHCP server (or a router that functions as a DHCP server), you must access the switch off-network.
For more information, see Access the switch of f-network and not connected to the 
Internet on page 22.
Note: We recommend that you register the switch to activate your warranty. 
For more information, see Register the switch on page 24.
Access the switch on-network and 
connected to the Internet
The DHCP client on the switch is enabled by default, allowing a DHCP server or router on the 
network to assign an IP address to the switch.
•If the switch is on-network, connected to a DHCP server, and connected to the Internet, 
you can use a Windows-based computer to access the device UI. We also recommend that you register the switch with NETGEAR to activate your warranty. For more information about accessing the device UI, see 
Use a Windows-based computer to 
access the switch on-network and connected to the Internet on page 18.
If you use a Mac, or if you do not know the IP address of the switch, use one of the following 
tools to discover the IP address of the switch on the network:
• NETGEAR Insight mobile app : You can install the NETGEAR Insight mobile app on an 
iOS or Android mobile device and discover the IP address of the switch. See Use the 
NET GEAR Insight app to discover the IP addr ess of the switch on page 19.
• NETGEAR Discovery Tool (NDT) : If you use a Mac, Linux-based computer, or 
Windows-based computer, you can use the NDT to discover the switch on your network. See 
Use the NET GEAR Discovery Tool to discover the switch when it is connected to 
the Internet on page 20.
• Other tools : You can also get the IP address of the switch from the DHCP server in the 
network or use an IP scanner utility. See Use other options to discover the switch IP 
addr ess on page 21.

Get Started When you know the IP address, you can configure the switch in the following ways:
• Device UI : For configuration of all switch features, access the switch over the device UI. 
See Access the switch on-network when you know the switch IP addr ess on page 21.
• NETGEAR Insight app and Insight Cloud Portal : You can change the management 
mode of the switch so that you can use the NETGEAR Insight Cloud Portal and Insight app to manage the switch remotely. For more information, see 
Change the management 
mode of the switch on page 26.
Use a Windows-based computer to access the switch 
on-network and connected to the Internet
For the following procedure, the network must provide Internet access.
To use a Windows-based computer to determine the switch IP address and access the 
switch on-network and connected to the Internet:
1. Cable the switch to a network with a router or DHCP server that manages IP addresses.
2. Power on the switch.
The DHCP server assigns the switch an IP address.
3. Connect your computer to the same network as the switch.
You can use a WiFi or wired network connection.
4. Open Windows Explorer.
5. Click the Network link.
6. If prompted, enable the Network Discovery feature.
7. Under Network Infrastructure, locate the switch model number.
The model number is GS510TPP.
8. Double-click GSmodel-XXXXXX , in which GSmodel is the model number of your switch and 
XXXXXX represents the last six digits of the switch MAC address.
The device UI login page displays.
9. Enter one of the following passwords:
• Device admin password : Enter the device admin password. The default device admin 
password is password . The first time that you enter the default device admin 
password, the Change Default Password page displays, requiring you to customize the device admin password for greater security.
• Insight network password : If you previously logged in to the device UI, you changed 
the management mode to NETGEAR Insight, and you added the switch to an Insight 
network location, enter the Insight network password to access the device UI. (In such 
a situation, the Insight network password replaces the switch device admin password.)
For information about the credentials, see Credentials for the device UI on page 23.

Get Started . Click the Login button.
The System Information page displays. You can now configure the switch.
Use the NETGEAR Insight app to discover the IP 
address of the switch
If the switch is connected to a WiFi router or access point, and the switch is connected to the 
Internet, the NETGEAR Insight mobile app lets you discover the switch in your network.
If you do not use the NETGEAR Insight app to claim the switch by adding it to an Insight network location, the switch is not registered and your warranty is not activated.
Using the NETGEAR Insight app to discover the IP address of the switch in your network is not the same as managing the switch with the Insight app or the Insight Cloud Portal.
Note: The default management mode of the switch is the device UI. If you want 
to use the Insight Cloud Portal or the Insight app to manage the switch, you first must change the management mode (see 
Change the 
management mode to NET GEAR Insight Mobile App and Insight 
Cloud P ortal on page 27). After you do so, you can manage the switch 
with Insight and add the switch to an Insight network location.
To use the NETGEAR Insight app to discover the IP address of the switch in your network when the switch is connected to the Internet:
1. On your iOS or Android mobile device, go to the app store, search for NETGEAR 
Insight, download the latest version of the app, and install the app.
2. Connect your mobile device to the WiFi network of the WiFi router or access point to which 
the switch is connected.
3. Open the NETGEAR Insight app.
4. If you did not set up a NETGEAR account, tap Create NETGEAR Account and follow the 
onscreen instructions.
5. Enter the email address and password for your account and tap LOG IN .
After you log in to your account, the IP address of the switch displays in the device list.
6. Write down the IP address for future use.
You can use this IP address to access the switch directly from a web browser. For 
information about how to do this, see Access the switch on-network when you know the 
switch IP addr ess on page 21.

Get Started Use the NETGEAR Discovery Tool to discover the 
switch when it is connected to the Internet
For easiest access, we recommend that you cable the switch to a network with a router or 
DHCP server that assigns IP addresses, power on the switch, and then use a computer that is connected to the same network as the switch.
The NETGEAR Discovery Tool lets you discover the switch in your network and access the 
device UI of the switch from a Mac, Linux-based computer, or Windows-based computer.
To install the NETGEAR Discovery Tool and discover the IP address of the switch in your network when the switch is connected to the Internet:
1. Download the Switch Discovery Tool by visiting 
netge ar.com/suppor t/product/netge ar-discovery-tool/ .
Depending on the computer that you are using, download either the Mac version, the version for a Linux-based computer, or the version for a Windows-based computer.
2. Temporarily disable the firewall, Internet security, antivirus programs, or all of these on the 
computer that you use to configure the switch.
3. Unzip the NDT files, and click or double-click the .exe file to install the program on your 
computer.
You might see the tool icon appear on your Mac dock, Linux desktop, or Windows 
desktop.
4. Reenable the security services on your computer.
5. Power on the switch.
The DHCP server assigns the switch an IP address.
6. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection. The computer and the switch must be on the 
same Layer 2 network.
7. Open the Switch Discovery Tool.
To open the program, double-click the NETGEAR Discovery Too l icon on your desktop.
The initial page displays a menu and a button.
8. From the Choose a connection menu, menu, select the network for this switch.
9. Click the Start Searching button. 
The NDT displays the IP addresses of the switches that it discovers.
10. To access the switch from the NDT, do the following:
a.Click the ADMIN PAGE button next to your switch.
The device UI login page displays.

Get Started . Enter one of the following passwords:
• Device admin password : Enter the device admin password. The default device 
admin password is password . The first time that you enter the default device admin 
password, the Change Default Password page displays, requiring you to customize the device admin password for greater security.
• Insight network password : If you previously logged in to the device UI, you changed 
the management mode to NETGEAR Insight, and you added the switch to an Insight 
network location, enter the Insight network password to access the device UI. (In such 
a situation, the Insight network password replaces the switch device admin password.)
For information about the credentials, see Credentials for the device UI on page 23.
12. Click the Login button.
The System Information page displays. You can now configure the switch.
Use other options to discover the switch IP address
If the switch is on-network, you can use one of the following options to determine the switch 
IP address: 
• Access the DHCP server . You can access the DHCP server (or router that functions as 
a DHCP server) in your network and view the IP address that is assigned to the switch. For more information, see the documentation for your DHCP server (or router).
• IP scanner utility . IP scanner utilities are available free of charge on the Internet. An IP 
scanner utility lets you discover the IP address that is assigned to the switch.
For information about how to access the device UI of the switch, see Access the switch 
on-network when you know the switch IP addr ess on page 21.
Access the switch on-network when you know the switch IP 
address
If the switch is on-network and you know the switch IP address, you can access the device 
UI.
For the following procedure, the network must provide Internet access.
To access the switch on-network when you know the switch IP address:
1. Launch a web browser.
2. In the address field of your web browser, enter the IP address of the switch.
The device UI login page displays.
3. Enter one of the following passwords:
• Device admin password : Enter the device admin password. The default device 
admin password is password . The first time that you enter the default device admin 

Get Started password, the Change Default Password page displays, requiring you to customize 
the device admin password for greater security.
• Insight network password : If you previously logged in to the device UI, you changed 
the management mode to NETGEAR Insight, and you added the switch to an Insight 
network location, enter the Insight network password to access the device UI. (In such 
a situation, the Insight network password replaces the switch device admin password.)
For information about the credentials, see Credentials for the device UI on page 23.
4. Click the Login button.
The System Information page displays. You can now configure the switch.
Access the switch off-network and not 
connected to the Internet
The default IP address of the switch is 192.168.0.239. The IP address of the computer that 
you use to access the switch off-network must be in the same subnet as the default IP address of the switch.
To access the switch off-network and not connected to the Internet:
1. Change the IP settings of your computer to be in the same subnet as the IP settings of 
the switch.
If the DHCP client of the switch is enabled and you remove the switch from the network 
with the DHCP server, the IP address reverts to the default IP address of 192.168.0.239 with a subnet of 255.255.255.0. If you already disabled the DHCP client and assigned a static IP address to the switch, change the IP settings of your computer to be in the same 
subnet as the static IP address.
For more information about changing the IP settings on your computer, see one of the 
following knowledge base articles at the NETGEAR website:
• Windows-based computer . See the following article: 
https://kb .netge ar.com/27476/How-to-set-a-sta tic-IP -addr ess-in- Windows
•Mac. See the following article: 
https://kb .netge ar.com/000037250/Set ting-a-sta tic-IP -addr ess-on-your -network -a
dapter -in-Mac-OS-for -direct-access-to-an-access-point
(The Mac article is written for an access point but is also valid for a switch.)
2. Connect your computer to the switch using an Ethernet cable.
3. Power on the switch by connecting its power cord.
4. Launch a web browser.
5. Open a web browser, and enter http://192.168.0.239 .

Get Started This is the default IP address of the switch. If you already disabled the DHCP client and 
assigned a static IP address to the switch, enter the static IP address of the switch.
The device UI login page displays.
6. Enter one of the following passwords:
• Device admin password : Enter the device admin password. The default device 
admin password is password . The first time that you enter the default device admin 
password, the Change Default Password page displays, requiring you to customize the device admin password for greater security.
• Insight network password : If you previously logged in to the device UI, you changed 
the management mode to NETGEAR Insight, and you added the switch to an Insight 
network location, enter the Insight network password to access the device UI. (In such 
a situation, the Insight network password replaces the switch device admin password.)
For information about the credentials, see Credentials for the device UI on page 23.
7. Click the Login button.
The System Information page displays. You can now configure the switch.
8. After you complete the configuration of the switch, reconfigure the computer that you used 
for this process to its original TCP/IP settings.
You can now connect your switch to your network using an Ethernet cable.
Credentials for the device UI
The information in this section applies to accessing the switch device UI in either 
management mode. That is, it does not apply to accessing the NETGEAR Cloud Portal and 
Insight app.
To access the device UI, and depending on your situation, use one of the following 
credentials:
• Device admin password :
You can access the device UI with your device admin password.
The first time that you access the device UI, enter the default device admin password 
(password ), after which you are required to customize the password for greater security. 
Subsequent times that you log in to the device UI, use your customized device admin password.
• NETGEAR Insight network location password :
NETGEAR Insight can affect how you access the switch device UI. After you add the 
switch to an Insight network location and change the management mode of the switch so that you can use the NETGEAR Insight Cloud Portal and Insight app to manage the switch remotely (see 
Change the management mode of the switch on page 26), the 

Get Started Insight network location password replaces the switch device admin password. To access 
the device UI, you must enter the Insight network location password.
Even if you temporarily change the management mode of the switch back to Direct 
Connect W
eb Browser Interface, for example to change settings that are not 
Insight-manageable or for debugging purposes, you must enter the Insight network 
location password.
For information about how the Insight network password functions, visit 
netge ar.com/suppor t/product/Insight.aspx . For knowledge base articles about 
NETGEAR Insight, visit netge ar.com/suppor t.
The following table lists the essential credential options for access to the device UI.
Table 3. Credentials for access to the device UI 
Management mode in the 
device UIAdded to an 
Insight networkCredentials Device UI menu
Default mode: 
Direct Connect Web Browser Interface (Local LAN Only)No Device admin password
Full device UI menu
Yes
1
1. This situation occurs if you temporarily change the management mode of the switch from NETGEAR Insight Mobile App and 
Insight Cloud Portal back to Direct Connect Web Browser Interface.Insight network password
NETGEAR Insight Mobile App and Insight Cloud Portal (Cloud/Remote)No Device admin password Limited device UI menu. 
Not managed through NETGEAR Insight.
Yes Insight network password Limited device UI menu. Managed through NETGEAR Insight.
Register the switch
Register your switch online to activate your warranty.
To register the switch:
1. From a computer or mobile device that is connected to the Internet, visit 
my.netge ar.com .
2. Log in to your NETGEAR account.
Note: If you do not have a free NETGEAR account, you can create one.
The Your Registered Products page displays.
3. Click the REGISTER NEW PRODUCT button.
4. In the SERIAL NUMBER field, type the serial number of your switch.
The serial number is 13 digits long. It is printed on the switch label.

Get Started . From the PURCHASE DATE menus, select the date that you purchased the switch.
6. Click the REGISTER button.
Your switch is registered to your NETGEAR account.
A confirmation email is sent to your NETGEAR account email address.
Change the language of the device UI
By default, the language is set to Auto. You can set the language to a specific one.
To change the language of the device UI:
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
6. At the top of the page, to the left of Welcome , select a language from the language menu.
A confirmation pop-up window displays.
7. Click the OK button.
You are logged out. The language of the device UI is set to the language that you 
selected.
To continue configuring the switch, log in again.

Get Started Change the management mode of the 
switch
By default, the management mode on the switch is Directly Connect to Web Browser 
Interface (which is the same as the device UI). You can also change the management mode 
to NETGEAR Insight Mobile App and Insight Cloud Portal .
About changing the management mode
The following applies to changing the management mode:
• Changing to the NETGEAR Insight Mobile App and Insight Cloud Portal mode .
-The first time that you enable this mode, the switch is reset to its factory default 
settings so that you can create the switch configuration and network topology using the Insight Cloud Portal or the Insight app.
-If you previously added the switch to a network location on the Insight Cloud Portal or 
the Insight app, all Insight-manageable device settings are returned to the last configuration saved on the cloud server, including the switch device admin password (that is, the password is reset to the Insight network location password).
-If you use the Insight Cloud Portal or the Insight app, you can temporarily change the 
management mode of the switch back to Directly Connect to Web Browser Interface . 
You can then access the device UI for settings that are not Insight-manageable, for 
complex tasks such as integrating with an existing network of devices that are not managed through Insight, and for debugging purposes. When you are done, you can change the management mode back to NETGEAR Insight Mobile App and Insight 
Cloud Portal .
• Permanently changing back to Directly Connect to Web Browser Interface mode .
If you want to permanently change the management mode back to Directly Connect to 
Web Browser Interface , we recommend that after you change the management mode, 
you back up your configuration. Then, reset the switch to factory defaults. Finally, restore your configuration and reboot the switch. For more information, see 
Permanently change 
the management mode back to Dir ectly C onnect to Web-br owser Interface on 
page 28.
After you change the management mode, the follow occurs:
-The NETGEAR Insight Mobile App and Insight Cloud Portal management mode is 
disabled and the current Insight-manageable device settings are saved to the cloud server.
-Any changes that you make using the Directly Connect to Web Browser Interface 
management mode are no longer saved to the cloud server.
-All configuration menus and options are available in the device UI.

Get Started Change the management mode to NETGEAR Insight 
Mobile App and Insight Cloud Portal
To change the management mode of the switch to NETGEAR Insight Mobile App and 
Insight Cloud Portal:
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
6. Select the NETGEAR Insight Mobile App and Insight Cloud Portal radio button.
An Alert pop-up window displays.
7. Read the text, and click the OK button.
The pop-up window closes.
8. Click the Apply button.
Another pop-up window displays.
9. Click the OK button.
The pop-up window closes, the System Information page closes, and your settings are 
saved.
The following occurs:
•The first time that you enable this mode, the switch is reset to its factory default 
settings.
•The switch connects to the cloud server.
•If you previously added the switch to a network on the Insight Cloud Portal or Insight 
app, all Insight-manageable device settings are returned to the last configuration 

Get Started saved on the cloud server, including the device admin password (that is, the 
password is reset to the Insight network password).
•The Device UI login page might display again. (You can close the page.)
You can now manage the switch using the Insight Cloud Portal or Insight app.
For more information about NETGEAR Insight, visit netge ar.com/insight and 
netge ar.com/suppor t/product/Insight.aspx . For knowledge base articles about NETGEAR 
Insight, visit netge ar.com/suppor t.
Permanently change the management mode back to 
Directly Connect to Web-browser Interface
Note: If you use the Insight Cloud Portal or the Insight app, you can 
temporarily change the management mode of the switch back to Directly Connect to Web Browser Interface . You can then access the 
device UI for settings that are not Insight-manageable, for complex tasks such as integrating with an existing network of devices that are not managed through Insight, and for debugging purposes. When you are done, you can change the management mode back to NETGEAR 
Insight Mobile App and Insight Cloud Portal .
After you permanently change the management mode of the switch back to Directly Connect 
to Web Browser Interface , we recommend that you back up the configuration, reset the 
switch to factory default settings, restore the configuration that you just backed up, and then reboot the switch.
To permanently change the management mode of the switch back to Directly Connect to Web Browser Interface:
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

Get Started •If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select the Directly Connect to Web Browser Interface radio button.
An Alert pop-up window displays.
7. Read the text, and click the OK button.
The pop-up window closes.
8. Click the Apply button.
Another pop-up window displays.
9. Click the OK button.
The pop-up window closes, the System Information page closes, and your settings are 
saved. Any current Insight-manageable device settings are saved to the cloud server.
The device UI login page displays.
10. Log in again.
The System Information page displays.
Note: The following step uses an HTTP session to back up the configuration. 
For information about using a TFTP session, see Use TFTP to e xpor t a 
file fr om the switch to a TFTP server on page 442.
11. Back up the configuration:
a.Select Maintenance > Export > HTTP File Export .
The HTTP File Export page displays.
b. From the File Type menu, select Text Configuration .
c. Click the Apply button.
A pop-up window displays.
d. Navigate to a location on your computer and save the file.
The file transfer begins. The page displays information about the file transfer 
progress.
12. Reset the switch to factory default settings:
a.Select Maintenance > Reset > Factory Default .
The Default Settings page displays.
b. Select the check box.
c. Click the Apply button. 

Get Started An Alert pop-up window displays.
d. Click the OK button.
All configuration settings are reset to their factory default values. The DHCP client on 
the switch is enabled. Your device admin password is reset to the default password (password ). This process takes about 135
 seconds.
The device UI login page displays. 
In the unlikely situation that the Device UI page does not display and you cannot log 
in, see Access the switch on-network and connected to the Internet on page 17 or 
Access the switch of f-network and not connected to the Internet on page 22.
e. Enter the device admin password.
The default device admin password is password . The first time that you enter the 
default device admin password, the Change Default Password page displays, requiring you to customize the device admin password.
The System Information page displays.
Note: The following step uses an HTTP session to restore the configuration. For 
information about using a TFTP session, see Use TFTP to download a file 
to the switch or upda te the sof twar e image on page 445.
13. Restore the configuration that you saved in Step 11:
a.Select Maintenance > Update > HTTP Firmware/File Update .
The HTTP Firmware/File Update page displays.
b. From the File Type menu, select Text Configuration .
c. Click the Browse button and locate and select configuration file that you saved in 
Step 11.
d. Click the Apply button. 
The file transfer begins. The page displays information about the progress of the file 
transfer. The switch applies the configuration automatically.
14. Reboot the switch:
a.Select Maintenance > Reset > Device Reboot .
The Device Reboot page displays.
b. Select the check box.
c. Click the Apply button.
An Alert pop-up window displays.
d. Click the OK button to confirm.
The switch reboots.
The device UI login page displays.
15. Log in again.

Get Started The System Information page displays. You can now configure the switch using all 
options in the device UI.
Use the Device View of the device UI
The Device View displays the ports on the switch. This graphic tool provides an alternate way 
to navigate to configuration and monitoring options. The graphic tool also provides information about device ports, configuration and status, tables, and feature components.
To use the Device View:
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
6. Select System > Device View .
The Device View page displays.
The system LEDs display on the left side on the Device View page:
• Power LED . A bicolor LED that serves as an indicator of power and diagnostic status. 
If the LED is solid green, the power is supplied to the switch and operating normally.
• Fan LED . Indicates the following status:
- Off . The fan is operating normally.
- Solid yellow . The fan is faulty.
• PoE Max . Indicates the following status:
- Off . Sufficient (more than 7W of) PoE power is available on the switch.

Get Started - Solid yellow . Less than 7W of PoE power is available on the switch.
In this situation, the physical PoE Max LED on the switch lights solid amber rather 
than yellow.
The physical PoE Max LED on the switch can also blink amber, indicating that at 
least once during the previous two minutes, less than 7W of PoE power was available.
Depending upon the status of the port, the port color on the Device View page is either 
green, yellow, or black:
• Green port color : The port is linking up.
• Yellow port color : A PoE fault occurred on the port.
In this situation, the physical lower port LED on the switch lights solid amber rather 
than yellow.
• Black port color : No link is present. 
Each port also provides one LED on the Device View page to indicate the link status of 
the port:
• Green LED : The port is linking at a speed of 1 Gbps.
• Yellow LED : The port is linking at a speed of 10 Mbps or 100 Mbps.
7. To display a port menu that shows configuration and statistics options, click a port.
You can select a menu option to access the page that contains the configuration or 
monitoring options.
8. To display the main menu, right-click the switch graphic but do not right-click a specific port.
The menu contains the same options as the navigation tabs at the top of the page. You 
can select a menu option to access the page that contains the configuration or monitoring options.
Configure interface settings
The switch supports physical and logical interfaces. Interfaces are identified by their type and 
the interface number. The physical ports are Gigabit interfaces and are numbered on the front panel. You configure the logical interfaces by using the software. 

Get Started The following table describes the naming convention for all interfaces available on the switch.
Table 4. Naming conventions for interfaces 
Interface Description Example
Physical The physical ports are Gigabit Ethernet 
interfaces and are numbered sequentially 
starting from 1. g1, g2, g12
Link aggregation group (LAG) LAG interfaces are logical interfaces that are used only for bridging functions. l1, l2, l3
CPU management interface This is the internal switch interface that 
determines the switch base MAC address. 
This 
interface is not configurable and is always listed in the MAC Address Table.c1
Routing VLAN interfaces This is an interface used for routing functionality. VLAN 1, VLAN 2, VLAN 3
For some features that allow you to configure interface settings, you can apply the same 
settings simultaneously to any of the following:
•A single port
•Multiple ports
•All ports
•A single LAG
•Multiple LAGs
•All LAGs
•Multiple ports and LAGs
•All ports and LAGs
Many of the pages that allow you to configure or view interface settings include links to 
display all ports, all LAGs, or all ports and LAGs on the page.
Access the NETGEAR support website
From the device UI, you can access the NETGEAR support website at 
netge ar.com/suppor t.
To access the support website from the device UI:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is of
f-network using an Ethernet cable.
2. Launch a web browser .
3. In the address field of your web browser , enter the IP address of the switch.

Get Started If you do not know the IP address of the switch, see Access the switch on-network and 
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
6. Select Help > Support .
The Support page displays.
7. To access the NETGEAR support site for the switch, click the Apply button.
Access the user manual online
The user manual (the guide you are now reading) is available at the NETGEAR download 
center at netge ar.com/suppor t/download/ .
To access the user manual online from the device UI:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.
2. In the address field of your web browser, enter the IP address of the switch.
If you do not know the IP address of the switch, see Access the switch on-network and 
connected to the Internet on page 17 or Access the switch of f-network and not 
connected to the Internet on page 22. 
The device UI login page displays.
3. Enter one of the following passwords:
•Enter your device admin password.
•If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
4. Click the Login button.
The System Information page displays.

Get Started . Select Help > Online Help > User Manual .
The User Guide page displays.
6. To access the NETGEAR download center, click the Apply button .
Enter the model number of the switch.