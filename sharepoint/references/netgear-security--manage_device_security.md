# 6 Manage Device Security

> Source: `Netgear-GS510TPP/GS510TPP_UserManual_EN.pdf` (pages 300-366)
> Model: GS510TPP (8-Port Gigabit PoE+ Smart Switch, 190W)

---

3006
6Manage Device Security
This chapter contains the following sections:
•Change the device admin passwor d for the device UI
•Manage the RADIUS set tings
•Configur e the TACACS+ set tings
•Configur e authentica tion lists
•Configur e management access
•Control access with pr ofiles and rules
•Configur e por t authentica tion
•Set up tr affic contr ol

Manage Device Security Change the device admin password for the 
device UI
You can change the device admin password for device UI.
To change the device admin password for the device UI:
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
6. Select Security > Management Security > User Configuration > Change Password .
The Change Password page displays.
7. From the Encryption Type menu, select the encryption type for the password.
The default encryption type is SHA512. You can also select SHA256, which is a weaker 
protocol than SHA512.
8. In the Old Password field, specify the current password for the account created by the user. 
The entered password is displayed in dots. Passwords are up to 20 alphanumeric 
characters in length, and are case sensitive.
9. In the New Password field, specify the optional new or changed password for the account.
Use the following guidelines for a new password:
•The minimum length of the password must be eight characters.
•The password must include at least one uppercase letter, one lowercase letter, and 
one numeral.

Manage Device Security •Although it is not required, we recommend that you include a special character in the 
password.
If the new password does not conform to the requirements, the switch rejects the password.
The entered password is displayed in dots. Passwords are up to 20 alphanumeric 
characters in length, and are case sensitive.
10. In the Confirm Password field, enter the password again to confirm that you entered it 
correctly.
The entered password is displayed in dots.
11. Click the Apply button.
Your settings are saved.
The Lockout Status field indicates if the user account is locked (True or False).
Reset the device admin password for the 
device UI
You can reset the device admin password for device UI. The default password is password .
To reset the device admin password for the device UI:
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

Manage Device Security . Select Security > Management Security > User Configuration > Change Password .
The Change Password page displays.
7. Select the Reset Password check box.
8. Click the Apply button.
Your settings are saved.
The Lockout Status field indicates if the user account is locked (True or False).
Configure password lockout
You can configure the password lockout settings. By default, if you type the wrong password 
five times, you are locked out for five minutes, after which you can try again. The you can change these settings.
To configure the password lockout settings:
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
6. Select Security > Management Security > User Configuration > Password 
Configuration .
The Password Configuration page displays.
7. In the Lockout Attempts field, specify the number of times a user is allowed to fail a local 
authentication attempt before the user account is locked out. 
The default is 5, which means that a user account is locked after five failed attempts. You 
can select from 1 to 5 attempts. If you select 0, the lockout feature is disabled.

Manage Device Security . In the Lockout Attempts field, specify the period during which a user account is locked.
The default is 5, which means that a user account is locked for five minutes. You can 
select from 1 to 60 minutes.
9. Select the Unlock Timer Mode Disable or Enable radio button.
By default, the Enable radio button is selected, and a user account is locked after failed 
local authentication attempts. You can disable this capability.
10. Click the Apply button.
Your settings are saved.
Manage the RADIUS settings
RADIUS servers provide additional security for networks. The RADIUS server maintains a 
user database, which contains per-user authentication information. The switch passes information to the configured RADIUS server, which can authenticate a user name and password before authorizing use of the network. RADIUS servers provide a centralized authentication method for the following: 
•Web access
•Access control port (802.1X)
Configure the global RADIUS server settings
You can add information about one or more RADIUS servers on the network.
If you configure multiple RADIUS servers, consider the maximum delay time when you 
specify the maximum number of retransmissions (that is, the value that you enter in the Max 
Number of Retransmits field) and the time-out period (that is, the value that you enter in the 
Timeout Duration field) for RADIUS:
For one RADIUS server, a retransmission does not occur until the configured time-out 
period expires without a response from the RADIUS server. In addition. the maximum number of retransmissions for one RADIUS server must pass before the switch attempts the next RADIUS server.
Therefore, the maximum delay in receiving a RADIUS response on the switch equals the 
maximum number of retransmissions multiplied by the time-out period multiplied by the number of configured RADIUS servers. If the RADIUS request was generated by a user login attempt, all user interfaces are blocked until the switch receives a RADIUS response.
To configure the global RADIUS server settings:
1. Connect your computer to the same network as the switch.

Manage Device Security You can use a WiFi or wired connection to connect your computer to the network, or 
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
6. Select Security > Management Security > RADIUS > Global Configuration .
The RADIUS Configuration page displays.
The Current Server IP Address field is blank if no servers are configured (see Configur e 
a RADIUS authentica tion server on the switch on page 306). The switch supports up to 
three RADIUS servers. If more than one RADIUS server is configured, the current server 
is the server configured as the primary server. If no servers are configured as the primary server, the current server is the most recently added RADIUS server.
CAUTION:
The maximum delay in receiving a RADIUS response on the switch equals 
the maximum number of retransmissions multiplied by the time-out period multiplied by the number of configured RADIUS servers. If the RADIUS request is generated by a user login attempt, all user interfaces are blocked until the switch receives a RADIUS response.
7. In the Max Number of Retransmits field, specify the maximum number of times a request 
packet is retransmitted to the RADIUS server. 
The range is from 1 to 15. The default value is 4.
8. In the Timeout Duration field, specify the time-out value, in seconds, for request 
retransmissions. 
The range is from 1 to 30. The default value is 5. 
9. From the Accounting Mode menu, select to disable or enable RADIUS accounting on the 
server.

Manage Device Security The default is Disable.
10. Click the Apply button. 
Your settings are saved.
The following table describes the view-only fields displayed on the page.
Table 76. RADIUS Configuration information
Field Description
Current Server Address The address of the current server. This field is blank if no servers are configured.
Number of Configured 
Authentication ServersThe number of configured authentication RADIUS servers. The value can range 
from 0 to 3. 
Configure a RADIUS authentication server on the switch
You can configure various settings for a RADIUS authentication server.
Add a primary RADIUS authentication server to the switch
To add a primary RADIUS authentication server to the switch and view or reset the 
RADIUS authentication server statistics:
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
6. Select Security > Management Security > RADIUS > Server Configuration .
The Server Configuration page displays.

Manage Device Security . In the Server Address field, specify the IP address of the RADIUS server.
8. In the Authentication Port field, specify the UDP port number the server uses to verify the 
RADIUS server authentication. 
The valid range is from 1 to 65535. The default value is 1812. 
9. From the Secret Configured menu, select Yes. 
You must select Yes before you can configure the RADIUS secret. After you add the 
RADIUS server, this field indicates whether the shared secret for this server was configured.
10. In the Secret field, type the shared secret text string used for authenticating and encrypting 
all RADIUS communications between the switch and the RADIUS server. 
This secret must match the RADIUS encryption. 
11. From the Active menu, select Primary .
12. From the Message Authenticator menu, select Enable or Disable to specify whether the 
message authenticator attribute for the selected server is enabled. 
The message authenticator adds protection to RADIUS messages by using an MD5 hash 
to encrypt each message. The shared secret is used as the key, and if the message fails to be verified by the RADIUS server, it is discarded.
13. Click the Add button. 
The server is added to the switch.
14. To reset the authentication server and RADIUS statistics to their default values, click the 
Clear Counters button.
The following table describes the view-only statistics fields on the page.
Table 77. RADIUS authentication server statistics information 
Field Description
Server Address The address of the RADIUS server or the name of the RADIUS server for 
which the statistics are displayed.
Round Trip Time The time interval, in hundredths of a second, between the most recent 
access-reply/access-challenge and the access-request that matched it from this RADIUS authentication server.
Access Requests The number of RADIUS access-request packets sent to this server. This num -
ber does not include retransmissions.
Access Retransmissions The number of RADIUS access-request packets retransmitted to this server.
Access Accepts The number of RADIUS access-accept packets, including both valid and 
invalid packets, that were received from this server.
Access Rejects The number of RADIUS access-reject packets, including both valid and invalid 
packets, that were received from this server.
Access Challenges The number of RADIUS access-challenge packets, including both valid and 
invalid packets, that were received from this server.

Manage Device Security Modify the settings for a RADIUS authentication server on the switch
To modify the settings for a RADIUS authentication server on the switch:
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
6. Select Security > Management Security > RADIUS > Server Configuration .
The Server Configuration page displays.
7. Select the check box next to the server IP address.Malformed Access Responses The number of malformed RADIUS access-response packets received from 
this server. Malformed packets include packets with an invalid length. Bad authenticators or signature attributes or unknown types are not included in malformed access-responses.
Bad Authenticators The number of RADIUS access-response packets containing invalid authenti -
cators or signature attributes received from this server.
Pending Requests The number of RADIUS access-request packets destined for this server that 
did not yet time out or receive a response.
Timeouts The number of authentication time-outs to this server.
Unknown Types The number of RADIUS packets of unknown type that were received from this 
server on the authentication port.
Packets Dropped The number of RADIUS packets received from this server on the authentica -
tion port and dropped for some other reason.Table 77. RADIUS authentication server statistics information (continued)
Field Description

Manage Device Security . Modify the configuration for the selected server.
9. Click the Apply button.
Your settings are saved.
Remove a RADIUS authentication server from the switch
To a remove a RADIUS authentication server from the switch:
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
6. Select Security > Management Security > RADIUS > Server Configuration .
The Server Configuration page displays.
7. Select the check box next to the IP address of the server to remove.
8. Click the Delete button.
The RADIUS server is removed.
Configure a RADIUS accounting server
You can configure various settings for a RADIUS accounting server on the network.
Add a RADIUS accounting server to the switch
To add a RADIUS accounting server to the switch and view or clear the RADIUS 
accounting server statistics:
1. Connect your computer to the same network as the switch.

Manage Device Security You can use a WiFi or wired connection to connect your computer to the network, or 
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
6. Select Security > Management Security > RADIUS > Accounting Server Configuration .
The Accounting Server Configuration page displays.
7. In the Accounting Server Address field, specify the IP address of the RADIUS accounting 
server to add.
8. In the Port field, specify the UDP port number the server uses to verify the RADIUS 
accounting server authentication.
9. From the Secret Configured menu, select Yes to add a RADIUS secret in the next field. 
You must select Yes before you can configure the RADIUS secret. After you add the 
RADIUS accounting server, this field indicates whether the shared secret for this server was configured.
10. In the Secret field, type the shared secret to use with the specified accounting server. 
11. From the Accounting Mode menu, select Enable to enable the RADIUS accounting mode.
12. Click the Add button. 
The server is added to the switch.
13. To reset the accounting server and RADIUS statistics to their default values, click the Clear 
Counters button.

Manage Device Security The following table describes the view-only statistics fields on the page.
Table 78. RADIUS accounting server statistics information 
Field Description
Accounting Server Address The address of the RADIUS server or the name of the RADIUS server for 
which the statistics are displayed.
Round Trip Time The time interval, in hundredths of a second, between the most recent 
access-reply/access-challenge and the access-request that matched it from 
this RADIUS authentication server
.
Access Requests The number of RADIUS access-request packets sent to this server. This num -
ber does not include retransmissions.
Access Retransmissions The number of RADIUS access-request packets retransmitted to this server.
Access Responses The number of RADIUS access-response packets, including both valid and 
invalid packets, that were received from this server
.
Malformed Access Responses The number of malformed RADIUS access-response packets received from 
this server
. Malformed packets include packets with an invalid length. Bad 
authenticators or signature attributes or unknown types are not included in malformed access-responses.
Bad Authenticators The number of RADIUS access-response packets containing invalid authenti-
cators or signature attributes received from this server.
Pending Requests The number of RADIUS access-request packets destined for this server that 
did not yet time out or receive a response.
Timeouts The number of authentication time-outs to this server.
Unknown Types The number of RADIUS packets of unknown type that were received from this 
server on the authentication port.
Packets Dropped The number of RADIUS packets received from this server on the authentica-
tion port and dropped for some other reason.
Modify the settings for a RADIUS accounting server on the switch
To modify the settings for a RADIUS accounting server on the switch:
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

Manage Device Security . Enter one of the following passwords:
•Enter your device admin password.
•If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Security > Management Security > RADIUS > Accounting Server Configuration .
The Accounting Server Configuration page displays.
7. Select the check box next to the server IP address.
8. Modify the configuration for the selected accounting server.
9. Click the Apply button.
Your settings are saved.
Remove a RADIUS accounting server from the switch
To a remove a RADIUS accounting server from the switch:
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
6. Select Security > Management Security > RADIUS > Accounting Server Configuration .
The Accounting Server Configuration page displays.
7. Select the check box next to the IP address of the server to remove.

Manage Device Security . Click the Delete button.
The RADIUS accounting server is removed.
9. Click the Apply button. 
Your settings are saved.
Configure the TACACS+ settings
TACACS+ provides a centralized user management system, while still retaining consistency 
with RADIUS and other authentication processes. TACACS+ provides the following services:
• Authentication . Provides authentication during login and through user names and 
user-defined passwords. 
• Authorization . Performed at login. When the authentication session is completed, an 
authorization session starts using the authenticated user name. The TACACS+ server checks the user privileges.
The TACACS+ protocol ensures network security through encrypted protocol exchanges 
between the device and TACACS+ server.
Configure the global TACACS+ settings
You can configure the global TACACS+ settings for communication between the switch and a TACACS+ server.
To configure the global TACACS+ settings:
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

Manage Device Security . Click the Login button.
The System Information page displays.
6. Select Security > Management Security > TACACS+ > TACACS+ Configuration .
The TACACS+ Configuration page displays.
7. In the Key String field, specify the authentication and encryption key for TACACS+ 
communications between the switch and the TACACS+ server. 
The valid range is 0–128. The key must match the key configured on the TACACS+ 
server.
8. In the Connection Timeout field, specify the maximum number of seconds allowed to 
establish a TCP connection between the switch and the TACACS+ server.
The time-out period is from 1 to 30 seconds.
9. Click the Apply button. 
Your settings are saved.
Configure a TACACS+ server on the switch
You can configure up to five TACACS+ servers with which the switch can communicate.
To configure a TACACS+ server on the switch:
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
6. Select Security > Management Security> TACACS+ > TACACS+ Server Configuration .

Manage Device Security The TACACS+ Server Configuration page displays.
7. In the TACACS+ Server field, enter the TACACS+ server IP address.
8. In the Priority field, specify the priority for the TACACS+ server. 
The priority determines the order in which the TACACS+ servers are contacted when 
attempting to authenticate a user. A value of 0 is the highest priority. The valid range is 0–65535.
9. In the Port field, specify the authentication port value for TACAS+ server sessions. It must 
be within the range 0–65535. If you do not specify a value, the switch uses the standard 
TCP port 49 for sessions with the server.
10. In the Key String field, specify the authentication and encryption key for TACACS+ 
communications between the device and the TACACS+ server. 
The valid range is 0–128. The key must match the key used on the TACACS+ server.
11. In the Connection Timeout field, specify the time in seconds that passes before the 
connection between the device and the TACACS+ server times out. 
The range is 1–30. If you do not specify a value, the switch uses a default value of 5.
12. Click the Add button. 
The server is added to the switch.
Modify the settings for a TACACS+ server on the switch
To modify the settings for a TACACS+ server on the switch:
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

Manage Device Security . Select Security > Management Security> TACACS+ > TACACS+ Server Configuration .
The TACACS+ Server Configuration page displays.
7. Select the check box next to the server IP address.
8. Modify the configuration for the selected TACACS+ server.
9. Click the Apply button.
Your settings are saved.
Remove a TACACS+ server from the switch 
To remove a TACACS+ server from the switch:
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
6. Select Security > Management Security> TACACS+ > TACACS+ Server Configuration .
The TACACS+ Server Configuration page displays.
7. Select the check box next to the server IP address.
8. Click the Delete button. 
The TACACS+ server is removed.

Manage Device Security Configure authentication lists
A login list specifies one or more authentication methods to validate switch or port access for 
the admin user. You can configure a default login list. 
Note: The admin user is assigned to a preconfigured list that is named 
defaultList and that you cannot delete.
Configure an HTTP authentication list
You can configure the default HTTP login list.
To change the HTTP authentication method for the default list:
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
6. Select Security > Management Security > Authentication List > HTTP Authentication 
List.
The HTTP Authentication List page displays.
7. Select the check box next to the httpList name.
8. From the menu in the 1 column, select the authentication method that must be used first in 
the selected authentication login list. 

Manage Device Security If you select a method that does not time out as the first method, such as Local , no other 
method is tried, even if you specified more than one method. User authentication occurs in the order the methods are selected. Possible methods are as follows:
• Local . The user’s locally stored ID and password are used for authentication. Since 
the Local method does not time out, if you select this option as the first method, no other method is tried, even if you specified more than one method.
• RADIUS . The user’s ID and password are authenticated using the RADIUS server. If 
you select RADIUS or TACACS+ as the first method and an error occurs during the 
authentication, the switch uses Method 2 to authenticate the user.
• TACACS+ . The user’s ID and password are authenticated using the TACACS+ 
server. If you select RADIUS or TACACS+ as the first method and an error occurs 
during the authentication, the switch attempts user authentication Method 2.
• None . The authentication method is unspecified. This option is available only for 
Method 2 and Method 3.
9. From the menu in the 2 column, select the authentication method, if any, that must be used 
second in the selected authentication login list.
This is the method that is used if the first method times out. If you select a method that 
does not time out as the second method, the third method is not tried. 
10. From the menu in the 3 column, select the authentication method, if any, that must be used 
third in the selected authentication login list.
11. From the menu in the 4 column, select the method, if any, that must be used fourth in the 
selected authentication login list.
This is the method that is used if all previous methods time out.
12. Click the Apply button.
Your settings are saved.
Configure an HTTPS authentication list
You can configure the default login list for secure HTTP (HTTPS).
To configure an HTTPS authentication list:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.
2. Launch a web browser.
3. In the address field of your web browser, enter the IP address of the switch.
If you do not know the IP address of the switch, see Access the switch on-network and 
connected to the Internet on page 17 or Access the switch of f-network and not 
connected to the Internet on page 22. 
The device UI login page displays.

Manage Device Security . Enter one of the following passwords:
•Enter your device admin password.
•If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Security > Management Security > Authentication List > HTTPS Authentication 
List.
The HTTPS Authentication List page displays.
7. Select the check box next to the httpsList name.
8. From the menu in the 1 column, select the authentication method that must be used first in 
the selected authentication login list. 
If you select a method that does not time out as the first method, such as Local , no other 
method is tried, even if you specified more than one method. This setting does not display when you first create a new login list. User authentication occurs in the order the methods are selected. Possible methods are as follows:
• Local . The user’s locally stored ID and password are used for authentication. Since 
the Local method does not time out, if you select this option as the first method, no other method is tried, even if you specified more than one method.
• RADIUS . The user’s ID and password are authenticated using the RADIUS server. If 
you select RADIUS or TACACS+ as the first method and an error occurs during the 
authentication, the switch uses Method 2 to authenticate the user.
• TACACS+ . The user’s ID and password are authenticated using the TACACS+ 
server. If you select RADIUS or TACACS+ as the first method and an error occurs 
during the authentication, the switch attempts user authentication Method 2.
• None . The authentication method is unspecified. This option is only available for 
Method 2 and Method 3.
9. From the menu in the 2 column, select the authentication method, if any, that must be used 
second in the selected authentication login list. 
This is the method that is used if the first method times out. If you select a method that 
does not time out as the second method, the third method is not tried. 
10. From the menu in the 3 column, select the authentication method, if any, that must be used 
third in the selected authentication login list. 
11. From the menu in the 4 column, select the method, if any, that must be used fourth in the 
selected authentication login list.
This is the method that is used if all previous methods time out.
12. Click the Apply button. 
Your settings are saved.

Manage Device Security Configure the dot1x authentication list
The dot1x authentication list defines the IEEE 802.1X authentication method used for the 
default list. The default list is dot1xList.
To configure the dot1x authentication list:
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
6. Select Security > Management Security > Authentication List > Dot1x Authentication 
List.
The Dot1x Authentication List page displays.
7. Select the check box next to the dot1xList name.
8. From the menu in the 1 column, select the method that must be used first in the selected 
authentication login list. 
The options are as follows: 
• Local . The user’s ID and password are locally authenticated.
• RADIUS . The user’s ID and password are authenticated using a RADIUS server. 
• None . The user is not authenticated. 
9. Click the Apply button. 
Your settings are saved.

Manage Device Security Configure management access
You can configure the global settings for HTTP and secure HTTP (HTTPS) access to the 
switch’s device UI. You can also configure access control profiles and access rules.
Configure the HTTP settings
You can configure the HTTP access settings on the switch. If you access the switch 
device UI, HTTP is the default access method.
To configure the HTTP access settings:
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
6. Select Security > Access > HTTP > HTTP Configuration .
The HTTP Configuration page displays.
7. Select the Admin Mode Enable or Disable radio button. 
This enables or disables HTTP. The default value is Enable.
8. In the HTTP Session Soft Timeout field, specify the number of minutes an HTTP session 
can be idle before a time-out occurs.
The value must be in the range of 0–60 minutes. The default value is 5 minutes. The 
currently configured value is shown when the web page is displayed.

Manage Device Security After the session is inactive for the configured time, you are automatically logged out and 
must reenter the password to access the device UI. A value of zero means that the session does not time out.
9. In the HTTP Session Hard Timeout field, specify the hard time-out for HTTP sessions. 
This time-out is unaffected by the activity level of the session. The value must be in the 
range of 0–168 hours. value of zero means that the session does not time out. The default value is 24 hours.
10. In the Maximum Number of HTTP Sessions field, specify the maximum number of HTTP 
sessions that can exist at the same time.
The value must be in the range of 1 to 4. The default value is 4.
11. Click the Apply button. 
Your settings are saved.
Configure the HTTPS settings
Secure HTTP (HTTPS) enables the transmission of HTTP over an encrypted Secure Sockets 
Layer (SSL) or Transport Layer Security (TLS) connection. When you manage the switch over the device UI, HTTPS can help ensure that communication between the management system and the switch is protected from eavesdroppers and man-in-the-middle attacks. The hash algorithms that SSL uses are MD5 and SHA-1.
To configure HTTPS access settings:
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

Manage Device Security . Select Security > Access > HTTPS > HTTPS Configuration .
The HTTPS Configuration page displays.
7. Select the Admin Mode Enable or Disable radio button. 
This selection enables or disables HTTPS. The default value is Disable. 
Note: You can download SSL certificates only when HTTPS is disabled.
8. In the HTTPS Port field, type the HTTPS port number. 
The value must be in the range of 1025 to 65535. Port 443 is the default value. The 
configured value is displayed.
9. In the HTTPS Session Soft Timeout (Minutes) field, enter the inactivity time-out for HTTPS 
sessions. 
The value must be in the range of 1 to 60 minutes. The default value is 5 minutes. The 
configured value is displayed.
10. In the HTTPS Session Hard Timeout (Hours) field, set the hard time-out for HTTPS 
sessions. 
This time-out is unaffected by the activity level of the session. The value must be in the 
range of 1 to 168 hours. The default value is 24 hours.
11. In the Maximum Number of HTTPS Sessions field, enter the maximum allowable number 
of HTTPS sessions. 
The value must be in the range of 0 to 4. The default value is 4.
12. Click the Apply button.
Your settings are saved.
Browser security warning with HTTPS access
After you enable HTTPS access (see Configur e the HTTPS set tings on page 322) and you 
attempt to access the device UI, your browser might display a security warning because of 
the self-signed certificate on the switch. This is expected behavior. You can proceed, or add an exception for the security warning.
To proceed with a security warning or add an exception for a security warning:
• Google Chrome : Click the ADVANCED link. Then, click the Proceed to x.x.x.x (unsafe) 
link, in which x.x.x.x represents the IP address of the switch.
• Apple Safari : Click the Show Details button. Then, click the visit this website link. If a 
warning pop-up window displays, click the Visit Website button. If another pop-up 
window displays to let you confirm changes to your certificate trust settings, enter your Mac user name and password and click the Update Setting button.
• Mozilla Firefox : Click the ADVANCED button. Then, click the Add Exception button. In 
the pop-up window that displays, click the Confirm Security Exception button.
• Microsoft Edge : Select Details > Go on to the webpage .

Manage Device Security • Microsoft Internet Explorer : Click the Continue to this website (not recommended) 
link.
For information about installing a specific security certificate on the switch, see Manage 
certifica tes for HTTPS access on page 324 and Use an HTTP session to download and 
install an SSL security cer tifica te file on the switch on page 450.
Manage certificates for HTTPS access
You can manage certificates.
Generate an SSL certificate
Note: Before you can generate a certificate, you must disable HTTPS (see 
Configur e the HTTPS set tings on page 322) and log back in to the 
device UI over an HTTP session. After you generate the certificate, 
you can reenable HTTPS and log back in to the device UI over an 
HTTPS session.
To generate an SSL certificate:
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
6. Select Security > Access > HTTPS > Certificate Management .
The Certificate Management page displays.

Manage Device Security The Certificate Present field displays whether a certificate is present on the switch.
7. In the Certificate Management section, select the Generate Certificates radio button.
8. Click the Apply button. 
The switch generates an SSL certificate. 
The Certificate Generation Status field shows information about the progress.
Delete an SSL certificate
Note: Before you can delete a certificate, you must disable HTTPS (see 
Configur e the HTTPS set tings on page 322) and log back in to the 
device UI over an HTTP session. After you delete the certificate, you 
can reenable HTTPS and log back in to the device UI over an HTTPS 
session.
To delete an SSL certificate:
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
6. Select Security > Access > HTTPS > Certificate Management .
The Certificate Management page displays.
7. The Certificate Management page displays.
The Certificate Present field displays Yes.
8. In the Certificate Management section, select Delete Certificates radio button.

Manage Device Security . Click the Apply button.
The certificate is removed.
Transfer an existing certificate to the switch
You can transfer a certificate file to the switch. 
For the switch to accept HTTPS connections from a device, the switch requires a public key 
certificate. You can generate a certificate externally (for example, offline) and transfer it to the switch.
Before you transfer a file from a TFTP server to the switch, the following conditions must be true:
•The file to download from the TFTP server is on the server in the appropriate directory.
•The file is in the correct format.
•The switch contains a path to the TFTP server.
Note: Before you can transfer a certificate, you must disable HTTPS (see 
Configur e the HTTPS set tings on page 322) and log back in to the 
device UI over an HTTP session. After you transfer the certificate, you 
can reenable HTTPS and log back in to the device UI over an HTTPS 
session.
To transfer a certificate from a TFTP server to the switch:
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

Manage Device Security The System Information page displays.
6. Select Security > Access > HTTPS > Certificate Download .
The Certificate Download page displays.
7. From the File Type menu, select the type of SSL certificate to download, which can be one 
of the following:
• SSL Trusted Root Certificate PEM File . SSL Trusted Root Certificate file (PEM 
Encoded)
• SSL Server Certificate PEM File . SSL Server Certificate File (PEM Encoded)
• SSL DH 1024 Encryption Parameter PEM File . SSL Diffie-Hellman Weak Encryption 
Parameter file (PEM Encoded)
• SSL DH 2048 Encryption Parameter PEM File . SSL Diffie-Hellman Strong Encryption 
Parameter File (PEM Encoded)
8. From the Transfer Mode menu, specify the protocol that must be used to transfer the file to 
the server:
• SFTP : Secure File Transfer Protocol. This selection requires you to specify a user 
name and password.
• TFTP : Trivial File Transfer Protocol.
• SCP : Secure Copy Protocol. This selection requires you to specify a user name and 
password.
9. From the Server Address Type menu, select IPv4 or DNS to indicate the format of the 
Server Address field. 
The default is IPv4.
10. In the TFTP Server IP field, specify the address of the TFTP server. 
The address can be an IP address in standard x.x.x.x format or a host name. The host 
name must start with a letter of the alphabet. Make sure that the software image or other file to be downloaded is available on the TFTP server.
11. In the Remote File Path field, enter the path of the file to download. 
You can enter up to 96 characters. The default is blank. 
12. In the Remote File Name field, enter the name of the file on the TFTP server to download.
You can enter up to 32 characters. The default is blank.
13. If you select SFTP or SCP from Transfer Mode menu, specify the following settings:
• User Name : Specify the user name for remote login to the server.
• Password : Specify the password for remote login to the server.
14. Select the Start File Transfer check box.
15. Click the Apply button.
The file transfer starts. A status message displays during the transfer and upon 
successful completion of the transfer.

Manage Device Security Control access with profiles and rules
Access control allows you to configure an access control profile and set rules for access to 
the device UI, access by SNMP stations, and client access to a TFTP server. We refer to an access control profile as an access profile. You can add a single access profile, which you can configure, activate, or deactivate.
CAUTION:
If you configure a security access profile incorrectly and you activate the 
access profile, you might no longer be able to access the switch’s device UI. If that situation occurs, you must reset the switch to factory default settings (see 
Reset the switch to its factory default settings on page 441).
Add an access profile
You can set up a single security access profile with which you can associate an access rule 
configuration.
To add an access profile:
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
6. Select Security > Access > Access Control > Access Profile Configuration .
The Access Profile Configuration page displays.

Manage Device Security . In the Access Profile Name field, enter the name of the access profile to be added.
The maximum length is 32 characters.
You do not need to select any check boxes if you are adding access profile.
8. Click the Apply button.
Your settings are saved.
Add a rule to the access profile
After you add the access profile, you can add one or more security access rules to the 
access profile.
If you access the switch from a computer, make sure that you add a permit rule for the type of service that you use (for example, HTTPS), your computer’s IP address, and your computer’s subnet mask.
CAUTION:
You must add a permit rule for your device and access method, otherwise 
you are locked out from the switch after you activate the access profile. If that situation occurs, you must reset the switch to factory default settings (see 
Reset the switch to its factory default set tings on page 441).
To add a rule to the access profile:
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

Manage Device Security . Select Security > Access > Access Control > Access Rule Configuration .
The Access Rule Configuration page displays.
7. From the Rule Type menu, select Permit or Deny to permit or deny access when the 
selected rules are matched.
A Permit rule allows access by traffic that matches the rule criteria. A Deny rule blocks 
traffic that matches the rule criteria.
8. From the Service Type menu, select the access method to which the rule is applied.
The policy is restricted by the selected access method. You can select TFTP , HTTP, 
Secure HTTP (SSL) , or SNMP .
9. In the Source IP Address field, enter the source IP address of the client originating the 
management traffic.
10. In the Mask field, specify the subnet mask of the client that originates the management 
traffic.
11. In the Priority field, assign a priority to the rule. 
The rules are validated against the incoming management request in ascending order of 
their priorities. If a rule matches, the action is performed and subsequent rules below that are ignored. For example, if a source IP 10.10.10.10 is configured with priority 1 to permit, and source IP 10.10.10.10 is configured with priority 2 to deny, then access is permitted if the profile is active, and the second rule is ignored. 
12. Click the Add button. 
The access rule is added. 
Activate the access profile
After you add rules to the access profile, you can activate the access profile.
CAUTION:
If you configure a security access profile incorrectly and you activate the 
access profile, you might no longer be able to access the switch’s device UI. If that situation occurs, you must reset the switch to factory default settings (see 
Reset the switch to its factory default settings on page 441).
To activate the access profile:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.
2. Launch a web browser.
3. In the address field of your web browser, enter the IP address of the switch.

Manage Device Security If you do not know the IP address of the switch, see Access the switch on-network and 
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
6. Select Security > Access > Access Control > Access Profile Configuration .
The Access Profile Configuration page displays.
The Deactivate Profile check box is selected.
7. Select the Activate Profile check box.
8. Click the Apply button.
Your settings are saved and the access profile is now active.
Display the access profile summary and the number of 
filtered packets
After you added rules to the active profile, you can view the entries in the summary. If the 
access profile is active, you can also view the number of filtered packets.
To display the access profile summary and the number of filtered packets:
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

Manage Device Security •If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Security > Access > Access Control > Access Profile Configuration .
The Access Profile Configuration page displays.
The Packets Filtered field displays the number of packets filtered.
7. T o refresh the page, click the Refresh button.
The following table describes the view-only data that is displayed.
Table 79. Access profile configuration profile summary 
Field Description
Rule Type The action performed when the rules match.
Service Type The service type selected. The policy is restricted by the selected service type.
Source IP Address The source IP address of the client originating the management traffic.
Mask The subnet mask of the IP Address.
Priority The priority of the rule.
Deactivate an access profile
You can deactivate an access profile.
To deactivate an access profile:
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

Manage Device Security •If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Security > Access > Access Control > Access Profile Configuration .
The Access Profile Configuration page displays.
The Activate Profile check box is selected.
7. Select the Deactivate Profile check box.
8. Click the Apply button.
Your settings are saved and the access profile is now deactivated.
Remove an access profile
You can remove an access profile that you no longer need. Before you can remove the 
access profile, you must deactivate it (see Deactiva te an access pr ofile on page 332).
To remove an access profile:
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
6. Select Security > Access > Access Control > Access Profile Configuration .
The Access Profile Configuration page displays.

Manage Device Security The Deactivate Profile check box is selected.
7. Select the Remove Profile check box.
8. Click the Apply button.
The access profile is removed.
Configure port authentication
With port-based authentication, when 802.1X is enabled globally and on the port, successful 
authentication of any one supplicant attached to the port results in all users being able to use the port without restrictions. At any given time, only one supplicant is allowed to attempt authentication on a port in this mode. Ports in this mode are under bidirectional control. This is the default authentication mode.
An 802.1X network includes three components: 
• Authenticators . The port that is authenticated before system access is permitted.
• Supplicants . The host connected to the authenticated port requesting access to the 
system services.
• Authentication Server . The external server, for example, the RADIUS server that 
performs the authentication on behalf of the authenticator, and indicates whether the user is authorized to access system services. 
Configure global 802.1X settings
You can configure global port access control settings on the switch.
To globally enable the 802.1X features:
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

Manage Device Security •If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Security > Port Authentication > Basic > 802.1X Configuration .
The 802.1X Configuration page displays.
7. Select the Port Based Authentication State Enable radio button.
This enables the 802.1X administrative mode on the switch. The default value is Disable.
Note: If 802.1X is enabled, authentication is performed by a RADIUS server. 
This means that the primary authentication method must be RADIUS. To set the method, select Security > Management Security > 
Authentication List and select RADIUS as method 1 for defaultList. 
For more information, see 
Configur e authentica tion lists on page 317.
When port-based authentication is globally disabled, the switch does not check for 802.1X authentication before allowing traffic on any ports, even if the ports are configured to allow only authenticated users.
8. Select the VLAN Assignment Mode Enable radio button.
The default value is Disable.
When enabled, this feature allows a port to be placed into a particular VLAN based on the 
result of the authentication or type of 802.1X authentication a client uses when it accesses the device. The authentication server can provide information to the device about which VLAN to assign the supplicant.
9. Select the Dynamic VLAN Creation Mode Enable radio button.
The default value is Disable.
If RADIUS-assigned VLANs are enabled, the RADIUS server is expected to include the 
VLAN ID in the 802.1X tunnel attributes of its response message to the device. If dynamic VLAN creation is enabled on the device and the RADIUS-assigned VLAN does not exist, then the assigned VLAN is dynamically created. This implies that the client can connect from any port and can get assigned to the appropriate VLAN. This feature gives flexibility for clients to move around the network without much additional configuration required.
10. Select the EAPOL Flood Mode Enable radio button.
The default value is Disable. Extensible Authentication Protocol (EAP) over LAN (EAPoL) 
flood support is enabled on the switch.
11. Click the Apply button.
Your settings are saved.

Manage Device Security Manage port authentication on individual ports
You can enable and configure port access control on one or more physical ports.
Configure 802.1X settings for a port
To configure 802.1X settings for a port:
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
6. Select Security > Port Authentication > Advanced > Port Authentication .
The Port Authentication page displays.
7. Use the horizontal scroll bar at the bottom of the page to view all the fields.
8. Select one or more interfaces by taking one of the following actions:
•To configure a single interface, select the check box associated with the port, or type 
the port number in the Go To Interface field and click the Go button. 
•To configure multiple interfaces with the same settings, select the check box 
associated with each interface. 
•To configure all interfaces with the same settings, select the check box in the heading 
row.
9. Specify the following settings:
• Port Control . Defines the port authorization state. The control mode is set only if the 
link status of the port is link up. Select one of the following options:
- Auto . The switch automatically detects the mode of the interface.

Manage Device Security - Authorized . The switch places the interface into an authorized state without 
being authenticated. The interface sends and receives normal traffic without client port-based authentication.
- Unauthorized . The switch denies the selected interface system access by 
moving the interface into unauthorized state. The switch cannot provide authentication services to the client through the interface.
- MAC based . This mode allows multiple supplicants connected to the same port to 
each authenticate individually. Each host connected to the port must authenticate separately in order to gain access to the network. The hosts are distinguished by their MAC addresses.
• Guest VLAN ID . Specify the VLAN ID for the guest VLAN. The valid range is 0–4093. 
The default value is 0. Enter 0 to reset the guest VLAN ID on the interface. The guest 
VLAN allows the port to provide a distinguished service to unauthenticated users, after three authentication failures. This feature provides a mechanism to allow users access to hosts on the guest VLAN.
• Guest VLAN Period . Specify the number of seconds that the selected port remains in 
the quiet state following a failed authentication exchange. The guest VLAN time-out must be a value in the range of 1–300. The default value is 90.
• Unauthenticated VLAN ID . Specify the VLAN ID of the unauthenticated VLAN for the 
selected port. The valid range is 0–3965. The default value is 0. Hosts that fail the authentication might be denied access to the network or placed on a VLAN created for unauthenticated clients. This VLAN might be configured with limited network access.
• Periodic Reauthentication . Select Enable to allow periodic reauthentication of the 
supplicant for the specified port. The default is Disable.
• Reauthentication Period . Specify the time, in seconds, after which reauthentication 
of the supplicant occurs. The reauthentication period must be a value in the range of 1–65535. The default value is 3600. If this field is disabled, connected clients are not forced to reauthenticate periodically. 
• Reauthentication Period . Specify the time, in seconds, after which reauthentication 
of the supplicant occurs. The reauthentication period must be a value in the range of 1–65535. The default value is 3600. If this field is disabled, connected clients are not forced to reauthenticate periodically. 
• Quiet Period . Specify the number of seconds that the port remains in the quiet state 
following a failed authentication exchange. While in the quite state, the port does not attempt to acquire a supplicant.
The period can be from 0 to 65535 seconds. The default is 60 seconds.
• Resending EAP . Specify the EAP retransmit period for the selected port. The 
transmit period is the value, in seconds, after which an EAPoL EAP Request/Identify frame is resent to the supplicant.
The period can be from 0 to 65535 seconds. The default is 30 seconds.

Manage Device Security • Max EAP Requests . Specify the maximum number of EAP requests for the selected 
port. The value is the maximum number of times an EAPoL EAP Request/Identity message is retransmitted before the supplicant times out.
The range is from 1 to 20. The default is 2.
• Supplicant Timeout . Specify the supplicant time-out for the selected port. The 
supplicant time-out is the value, in seconds, after which the supplicant times out.
The period can be from 0 to 65535 seconds. The default is 30 seconds.
• Server Timeout . Specify the time that elapses before the switch resends a request to 
the authentication server. 
The period can be from 0 to 65535 seconds. The default is 30 seconds.
10. Click the Apply button. 
Your settings are saved.
The following table describes the view-only port authentication fields on the page. 
Table 80. Port authentication status information 
Field Description
Control Direction The control direction for the specified port, which is always Both. The control 
direction dictates the degree to which protocol exchanges take place between supplicant and authenticator.The unauthorized controlled port exerts control over communication in both directions (disabling both incoming and outgoing frames).
Protocol Version The protocol version associated with the selected port. The only possible value 
is 1, corresponding to the first version of the 802.1X specification.
PAE Capabilities The port access entity (PAE) functionality of the selected port. Possible values 
are Authenticator or Supplicant.
Authenticator PAE State The current state of the authenticator PAE state machine. Possible values are as 
follows:
Initialize
Disconnected
Connecting
Authenticating
Authenticated
Aborting
Held
ForceAuthorized
ForceUnauthorized

Manage Device Security Initialize 802.1X on a port
If you initialize a port, the port becomes unauthorized and then goes through the 
authentication procedure, causing traffic on the port to be blocked until the port is authorized successfully.
You can initialize a port only if the control mode setting is Auto. This is the default setting, in 
which port access is determined by the outcome of the authentication exchanges between the supplicant, authenticator, and the authentication server.
To initialize 802.1X on a port :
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
6. Select Security > Port Authentication > Advanced > Port Authentication .
The Port Authentication page displays.Backend State The current state of the backend authentication state machine. Possible values 
are as follows:
Request
Response
Success
Fail
Timeout
Initialize
IdleTable 80. Port authentication status information (continued)
Field Description

Manage Device Security . Select the check box that is associated with the port that you want to initialize.
8. Click the Initialize button.
802.1X on the selected interface is reset to the initialization state. Traffic sent to and from 
the port is blocked during the authentication process. This button is available only if the control mode is auto. When you click this button, the action is immediate. You do not need to click the Apply button for the action to occur.
Restart the 802.1X authentication process on a port
To restart the 802.1X authentication process on a port:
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
6. Select Security > Port Authentication > Advanced > Port Authentication .
The Port Authentication page displays.
7. Select the check box associated with the port to reauthenticate.
8. Click the Reauthenticate button.
The selected port is forced to restart the authentication process.If the button is not 
selectable, it is grayed out. When you click this button, the action is immediate. You do not need to click the Apply button for the action to occur.

Manage Device Security View the port summary
You can view summary information about the port-based authentication settings for each 
port.
To view the port summary: 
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
6. Select Security > Port Authentication > Advanced > Port Summary .
The Port Summary page displays.
7. To refresh the page, click the Refresh button.

Manage Device Security The following table describes the fields on the Port Summary page.
Table 81. Port summary 
Field Description
Port The port whose settings are displayed in the current table row.
Control Mode This field indicates the configured control mode for the port. Possible values are as 
follows:
Operating Control Mode The control mode under which the port is actually operating. Possible values are as 
follows:
Reauthentication Enabled This field shows whether reauthentication of the supplicant for the specified port is 
allowed. 
The possible values are True and False. If the value is True, 
reauthentication occurs. Otherwise, reauthentication is not allowed.
Port Status The authorization status of the specified port. The possible values are Authorized, 
Unauthorized, and N/A. If the port is in detached state, the value is N/A because the 
port cannot participate in port access control.
View the client summary
You can display information about supplicant devices that are connected to the local 
authenticator ports. If no active 802.1X sessions exist, the table is empty.
To view the client summary:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is of
f-network using an Ethernet cable.
2. Launch a web browser .
3. In the address field of your web browser , enter the IP address of the switch.• Force Unauthorized. The authenticator port access entity (PAE) 
unconditionally sets the controlled port to unauthorized.
• Force Authorized. The authenticator PAE unconditionally sets the controlled 
port to authorized.
• Auto. The authenticator PAE sets the controlled port mode to reflect the 
outcome of the authentication exchanges between the supplicant, 
authenticator, and the authentication server. 
• MAC Based. The authenticator PAE sets the controlled port mode to reflect the 
outcome of authentication exchanges between a supplicant, an authenticator, and an authentication server on a per supplicant basis. 
• ForceUnauthorized
• ForceAuthorized
• Auto
• MAC Based
• N/A: If the port is in detached state, it cannot participate in port access control. 

Manage Device Security If you do not know the IP address of the switch, see Access the switch on-network and 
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
6. Select Security > Port Authentication > Advanced > Client Summary .
The Client Summary page displays.
7. T o refresh the page, click the Refresh button.
The following table describes the view-only fields on the Client Summary page.
Table 82. Client Summary information 
Field Description
Port The port to be displayed.
User Name The user name representing the identity of the supplicant device.
Supplicant Mac Address The supplicant’s device MAC address.
Session Time The time since the supplicant logged in seconds.
Filter ID The policy filter ID assigned by the authenticator to the supplicant device.
VLAN ID The VLAN ID assigned by the authenticator to the supplicant device.
VLAN Assigned The reason for the VLAN ID assigned by the authenticator to the supplicant device.
Session Timeout The session time-out imposed by the RADIUS server on the supplicant device.
Termination Action The termination action imposed by the RADIUS server on the supplicant device.

Manage Device Security Set up traffic control
You can configure MAC filters, storm control, port security, protected port, and private VLAN 
settings.
Manage MAC filtering
You can create MAC filters that limit the traffic allowed into and out of specified ports on the 
switch.
Create a MAC filter
If a packet with a MAC address and VLAN ID that you specify for a filter is received on a port that is not part of the inbound filter, the packet is dropped.
A packet with a MAC address and VLAN ID that you specify for a filter can be transmitted 
only from a port that is part of the outbound filter. 
To create a MAC filter:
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
6. Select Security > Traffic Control > MAC Filter > MAC Filter Configuration .
The MAC Filter Configuration page displays.
7. From the MAC Filter menu, select Create Filter .
If you did not configure any filters, this is the only option available.

Manage Device Security . From the VLAN ID menu, select the VLAN that must be used with the MAC address.
9. In the MAC Address field, specify the MAC address of the filter in the format 
XX:XX:XX:XX:XX:XX.
You cannot define filters for the following MAC addresses:
•00:00:00:00:00:00
•01:80:C2:00:00:00 to 01:80:C2:00:00:0F
•01:80:C2:00:00:20 to 01:80:C2:00:00:21
•FF:FF:FF:FF:FF:FF 
10. In the Port and LAG tables in the Source Port Members section, select the ports and LAGs 
that must be included in the inbound filter. 
If a packet with the MAC address and VLAN ID that you specify is received on a port that 
is not part of the inbound filter, the packet is dropped.
11. In the Port and LAG tables in the Destination Port Members section, select the ports and 
LAGs that must be included in the outbound filter. 
A packet with the MAC address and VLAN ID that you specify can be transmitted only 
from a port that is part of the outbound filter. 
Note: Destination ports can be included only in a multicast filter. 
12. Click the Apply button. 
Your settings are saved.
Delete a MAC filter
To delete a MAC filter:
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

Manage Device Security The System Information page displays.
6. Select Security > Traffic Control > MAC Filter > MAC Filter Configuration .
The MAC Filter Configuration page displays.
7. From the MAC Filter menu, select the filter.
8. Click the Delete button.
The filter is removed.
View the MAC filter summary
You can view the MAC filters that are configured on the switch. 
To view the MAC filter summary: 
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
6. Select Security > Traffic Control > MAC Filter > MAC Filter Summary .
The MAC Filter Summary page displays.
7. To refresh the page, click the Refresh button.
The following table describes the view-only fields displayed on the page.
Table 83. MAC Filter Summary information 
Field Description
MAC Address The MAC address of the filter in the format XX:XX:XX:XX:XX:XX.
VLAN ID The VLAN ID used with the MAC address to fully identify packets you want filtered.

Manage Device Security Configure storm control settings
A broadcast storm is the result of an excessive number of broadcast messages 
simultaneously transmitted across a network by a single port. Forwarded message responses can overload network resources, cause the network to time out, or do both.
The switch measures the incoming packet rate per port for broadcast, multicast, unknown, 
and unicast packets and discards packets if the rate exceeds the defined value. You enable storm control per interface, by defining the packet type and the rate at which the packets are transmitted.
Configure global storm control settings
The global storm control settings apply to all ports. After you configure the global settings, 
you can specify storm control settings for one or more ports.
To configure global storm control settings:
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
6. Select Security > Traffic Control > Storm Control .
The Storm Control page displays.Source Port Members The ports to be used for filtering inbound packets.
Destination Port Members The ports to be used for filtering outbound packets. Table 83. MAC Filter Summary information (continued)
Field Description

Manage Device Security . In the Storm Control section, from the Ingress Control Mode menu, select one of the 
following modes for storm control:
• Disabled . Storm control is disabled. This is the default setting.
• Unknown Unicast . If the rate of incoming unknown Layer 2 unicast traffic (that is, 
traffic for which a destination lookup failure occurs) increases beyond the configured threshold on an interface, the traffic is dropped.
• Multicast . If the rate of incoming Layer 2 multicast traffic increases beyond the 
configured threshold on an interface, the traffic is dropped.
• Broadcast . If the rate of incoming Layer 2 broadcast traffic increases beyond the 
configured threshold on an interface, the traffic is dropped.
8. If the selection from the Ingress Control Mode menu is not Disabled , specify whether the 
ingress control mode is enabled by selecting Enable or Disable from the Status menu.
9. In the Threshold field, specify the maximum rate at which unknown packets are forwarded.
The range is a percent of the total threshold between 0 and 100%. The default is 5%.
10. From the Control Action mode menu, select one of the following options:
• None . No action is taken. This is the default setting.
• Trap . If the threshold of the configured broadcast storm is exceeded, a trap is sent.
• Shutdown . If the threshold of the configured broadcast storm is exceeded, the port is 
shut down.
11. Click the Apply button.
Your settings are saved.
Configure storm control settings for one or more ports
After you configure the global settings, you can specify storm control settings for one or more 
ports.
To configure storm control settings for one or more ports:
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

Manage Device Security •If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Security > Traffic Control > Storm Control .
The Storm Control page displays.
The default settings in the Port Settings section depends on the global storm control 
settings (see Configur e global storm contr ol set tings on page 347), which apply to all 
ports.
7. In the Port Settings section, select one or more interfaces by taking one of the following 
actions:
•To configure a single interface, select the check box associated with the port, or type 
the port number in the Go To Interface field and click the Go button. 
•To configure multiple interfaces with the same settings, select the check box 
associated with each interface. 
•To configure all interfaces with the same settings, select the check box in the heading 
row.
8. From the Status menu, specify whether the ingress control mode is enabled for the port by 
selecting Enable or Disable .
9. In the Threshold field, specify the maximum rate at which unknown packets are forwarded 
for the port.
The range is a percent of the total threshold between 0 and 100%. The default is 5%.
10. From the Control Action mode menu, select one of the following options for the port:
• None . No action is taken.
• Trap . If the threshold of the configured broadcast storm is exceeded, a trap is sent.
• Shutdown . If the threshold of the configured broadcast storm is exceeded, the port is 
shut down.
11. Click the Apply button. 
Your settings are saved.
Manage port security
Port security lets you lock one or more ports on the switch. When a port is locked, the port 
can only forward packets with a source MAC addresses that you specifically allowed. The port discards all other packets.

Manage Device Security Configure the global port security mode
To configure the global port security mode: 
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
6. Select Security > T raffic Control > Port Security > Port Security Configuration.
The Port Security Configuration page displays.
7. T o enable port security on the switch, select the Port Security Mode Enable radio button. 
The default is Disable.
8. Click the Apply button. 
Your settings are saved.
9. T o refresh the page, click the Refresh button.
The Port Security Violations table shows the view-only information about violations that 
occurred on ports that are enabled for port security
. 
The following table describes the fields in the Port Security Violations table.
Table 84. Port Security Violations information 
Field Description
Port The physical interface.
Last Violation MAC The source MAC address of the last packet that was discarded at a locked port.
VLAN ID The VLAN ID corresponding to the last MAC address violation.

Manage Device Security Configure port security settings for one or more interfaces
A MAC address can be defined as allowable by one of two methods: dynamically or statically. 
Both methods are used concurrently when a port is locked.
Dynamic locking implements a first arrival mechanism for port security. You specify how many addresses can be learned on the locked port. If the limit was not reached, then a packet with an unknown source MAC address is learned and forwarded normally. When the limit is reached, no more addresses are learned on the port. Any packets with source MAC addresses that were not already learned are discarded. You can effectively disable dynamic locking by setting the number of allowable dynamic entries to zero.
Static locking allows you to specify a list of MAC addresses that are allowed on a port. The behavior of packets is the same as for dynamic locking: only packets with an allowable source MAC address can be forwarded.
To configure port security settings for one or more interfaces:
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
6. Select Security > Traffic Control > Port Security > Interface Configuration .
The Interface Configuration page displays.
7. Select whether to display physical interfaces, LAGs, or both by clicking one of the following 
links above the table heading:
•1 (the unit ID of the switch). Only physical interfaces are displayed. This is the default 
setting.
• LAG . Only LAGs are displayed.
• All . Both physical interfaces and LAGs are displayed.

Manage Device Security . Select one or more interfaces by taking one of the following actions:
•To configure a single interface, select the check box associated with the port, or type 
the port number in the Go To Interface field and click the Go button. 
•To configure multiple interfaces with the same settings, select the check box 
associated with each interface. 
•To configure all interfaces with the same settings, select the check box in the heading 
row.
9. Specify the following settings:
• Port Security . Enable or disable the port security feature for the selected interfaces 
The default is Disable.
• Max Learned MAC Address : Specify the maximum number of dynamically learned 
MAC addresses. The default value is 4096. If you specify 0, the interface does not learn any MAC addresses.
• Max Static MAC Address : Specify the maximum number of statically locked MAC 
addresses. The default value is 48.
• Enable Violation Shutdown . Enable or disable shutdown of the selected interfaces if 
a packet with a disallowed MAC address is received. The default value is No, which means that the option is disabled.
• Enable Violation Traps . Enable or disable the sending of new violation traps if a 
packet with a disallowed MAC address is received. The default value is No, which means that the option is disabled.
10. Click the Apply button.
Your settings are saved.
View learned MAC addresses and convert them to static MAC addresses
After you enabled port security globally (see Configur e the global por t security mode on 
page 350) and enabled port security for specific interfaces (see Configur e por t security 
settings for one or mor e interfaces on page 351), you can convert a dynamically learned 
MAC address to a statically locked address. 
To view learned MAC addresses for an individual interface or LAG and convert these 
MAC addresses to static MAC addresses:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.
2. Launch a web browser.
3. In the address field of your web browser, enter the IP address of the switch.
If you do not know the IP address of the switch, see Access the switch on-network and 
connected to the Internet on page 17 or Access the switch of f-network and not 
connected to the Internet on page 22. 
The device UI login page displays.

Manage Device Security . Enter one of the following passwords:
•Enter your device admin password.
•If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Security > T raffic Control > Port Security > Port Security Configuration .
The Port Security Configuration page displays.
7. Make sure that port security is globally enabled.
For more information, see Configur e the global por t security mode on page 350.
8. Select Security > T raffic Control > Port Security > Interface Configuration.
The Interface Configuration page displays.
9. Make sure that port security is enabled for the individual interface for which you want to view 
the dynamically learned MAC addresses.
For more information, see Configur e por t security set tings for one or mor e interfaces 
on page 351.
10. Select Security > T raffic Control > Port Security > Security MAC Address.
The Port Security Configuration page displays.
11. In the Dynamic MAC Address Table section, from the Port List menu, select an individual 
interface.
The Dynamic MAC Address Table displays the MAC addresses and their associated 
VLANs that were learned on the selected interface.
Field Description
VLAN ID The VLAN ID corresponding to the MAC address.
MAC Address The MAC addresses learned on a specific port.
In the Port Security Configuration section, the Number of Dynamic MAC Addresses 
Learned field displays the number of dynamically learned MAC addresses on the port.
12. T o convert the dynamically learned MAC addresses to statically locked addresses, select the 
Convert Dynamic Address to Static check box.
13. Click the Apply button. 
The dynamic MAC address entries are converted to static MAC address entries in a 
numerically ascending order until the static limit is reached.
14. T o refresh the page, click the Refresh button.

Manage Device Security Configure protected ports
If a port is configured as protected, it does not forward traffic to any other protected ports on 
the switch, but it does forward traffic to unprotected ports. You can configure a port as protected or unprotected.
To configure protected ports:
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
6. Select Security > Traffic Control > Protected Port .
The Protected Ports Membership page displays.
7. In the Ports table, click each port that you want to configure as a protected port.
Protected ports are marked with a check mark. No traffic forwarding is possible between 
two protected ports.
8. Click the Apply button. 
Your settings are saved.
Manage private VLANs
A private VLAN separates a regular VLAN domain into two or more subdomains. Each 
subdomain is defined (represented) by a primary VLAN and a secondary VLAN:
• Primary VLAN : The primary VLAN ID is the same for all subdomains that belong to a 
private VLAN.

Manage Device Security • Secondary VLAN : The secondary VLAN ID differentiates subdomains from each other 
and provides Layer 2 isolation between ports of the same private VLAN.
A private VLAN contains switch ports that cannot communicate with each other, but can 
access another network. These ports are called private ports. Each private VLAN contains one or more private ports and a single uplink port or uplink aggregation group. Note that all traffic between private ports is blocked at all layers, not just Layer 2 traffic, but also traffic such as FTP, HTTP, and Telnet.
Within a private VLAN, three types of VLANs can exist:
• Primary VLAN : The VLAN forwards traffic from promiscuous ports to isolated ports, 
community ports, and other promiscuous ports in the same private VLAN. In a private VLAN, you can configure one primary VLAN only. All ports in a private VLAN share the same primary VLAN.
• Isolated VLAN : The VLAN is a secondary VLAN that carries traffic from isolated ports to 
promiscuous ports. In a private VLAN, you can configure one isolated VLAN only.
• Community VLAN : The VLAN is a secondary VLAN that forwards traffic between ports 
that belong to the same community and to the promiscuous ports. In a private VLAN, you can configure multiple community VLANs.
Within a private VLAN, the switch supports five types of port designations:
• Promiscuous port : The port is a member of a primary VLAN (within the private VLAN) 
and can communicate with all types of ports in the private VLAN, including other promiscuous ports, community ports, and isolated ports.
• Community port : The port is a host port that is a member of a community VLAN (a 
secondary VLAN within the private VLAN) and that can communicate with other community ports and promiscuous ports.
• Isolated port : The port is a host port that is a member of an isolated VLAN (a secondary 
VLAN within the private VLAN) and that can communicate with promiscuous ports only.
Overview of the tasks for private VLAN configuration
To set up a private VLAN that allows for communication between switches in a network, 
perform the tasks that are described in the following sections:
1. Assign a priva te VLAN type to a VLAN on page 356.
By default, a VLAN is a regular VLAN, so you must assign a private VLAN type to a VLAN.
2. Configur e a priva te VLAN associa tion with a primary and secondary VLAN on 
page 357.
A private VLAN must consist of a single primary VLAN and one or more secondary 
VLANs.
3. Configur e the priva te VLAN port mode on page 359.

Manage Device Security A port must be in the correct port mode to participate in a private VLAN. For example, to 
make a port a member of an isolated VLAN or community VLAN, you must configure port as a host port. However, a port that 
4. Private VLAN host interface: Assign the interface to primary and secondary VLANs on 
page 361.
For a port that you configured to function in host mode, configure a single primary VLAN and a single secondary VLAN.
5. Private VLAN promiscuous interface: Assign the interface to primary and secondary 
VLANs on page 363.
For a port that you configured to function in promiscuous mode, configure a single primary VLAN and one or more secondary VLANs.
Assign a private VLAN type to a VLAN
To each VLAN, you can assign a private VLAN type, which can be Primary, Isolated, or 
Community. By default, a VLAN is a regular VLAN and assigned the private VLAN type Unconfigured.
To assign a private VLAN type to a VLAN:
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
6. Select Security > Traffic Control > Private VLAN > Private VLAN Type Configuration .
The Private VLAN Type Configuration page displays.
7. Select the check box for the VLAN.

Manage Device Security . From the Private VLAN Type menu, select the type of private VLAN:
• Unconfigured : The VLAN is not a private VLAN but a regular VLAN. This the default 
setting.
• Primary : The VLAN is a primary VLAN that forwards traffic from promiscuous ports to 
isolated ports, community ports, and other promiscuous ports in the same private VLAN. In a private VLAN, you can configure one primary VLAN only. All ports in a private VLAN share the same primary VLAN.
• Isolated : The VLAN is a secondary VLAN that carries traffic from isolated ports to 
promiscuous ports. In a private VLAN, you can configure one isolated VLAN only.
• Community : The VLAN is a secondary VLAN that forwards traffic between ports that 
belong to the same community and to the promiscuous ports. In a private VLAN, you can configure multiple community VLANs.
9. Click the Apply button.
Your settings are saved.
Configure a private VLAN association with a primary and 
secondary VLAN
You can configure a private VLAN by associating a single primary VLAN with one or more 
secondary VLANs.
To configure a private VLAN association with a primary and secondary VLAN:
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

Manage Device Security . Select Security > Traffic Control > Private VLAN > Private VLAN Association 
Configuration .
The Private VLAN Association Configuration page displays.
7. If you are changing an existing private VLAN association, select the check box for the 
private VLAN association.
8. Form the Primary VLAN menu, select the primary VLAN ID for the private VLAN.
This selection specifies the primary VLAN within the private VLAN. You can associate 
secondary VLANs in the private VLAN with this primary VLAN.
For information about configuring a primary VLAN for the private VLAN, see Assign a 
priva te VLAN type to a VLAN on page 356.
9. In the Secondary VLANs field, specify one or more secondary VLANs for the private VLAN.
This selection specifies secondary VLANs (isolated VLANs, community VLANs, or a 
combination of both) within the private VLAN. 
The secondary VLANs are associated with 
the primary VLAN in the private VLAN.
You can specify a single VLAN ID, a range of VLAN IDs, or a combination of both in 
sequence separated by a comma (,):
•Y ou can specify individual VLAN ID, such as 10.
•Y ou can specify the VLAN range values separated by a hyphen, for example, 10-13.•Y
ou can specify the combination of both separated by commas, for example: 
12,15,40–43,1000–1005, 2000.
For information about configuring an isolated or community VLAN for the private VLAN, 
see Assign a priva te VLAN type to a VLAN on page 356.
10. Click the Apply button.
Your settings are saved.
The following table describes the view-only information displayed on the page.
Table 85. Private VLAN Association
Field Description
Isolated VLAN The single isolated VLAN associated with the selected primary VLAN. 
Community VLAN(s) The list of community VLANs associated with the selected primary VLAN. 
Remove an existing private VLAN association
You can remove a private VLAN association that you no longer need.
To remove a private VLAN association:
1. Connect your computer to the same network as the switch.

Manage Device Security You can use a WiFi or wired connection to connect your computer to the network, or 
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
6. Select Security > Traffic Control > Private VLAN > Private VLAN Association 
Configuration .
The Private VLAN Association Configuration page displays.
7. Select the check box for the private VLAN association.
8. Click the Delete button.
Your settings are saved. The private VLAN association is removed.
Configure the private VLAN port mode
A port must be in the correct port mode to participate in a private VLAN.
The private plan port mode determines if a port (or LAG) can function in Host mode for a 
primary or secondary VLAN (within a private VLAN) or in Promiscuous mode for a promiscuous VLAN (within a private VLAN).
You can also configure a port (or LAG) to function as a promiscuous trunk for an uplink to a 
router or as an isolated trunk for a downlink to multiple devices. These types of private VLAN trunk ports can carry multiple private VLANs as well as regular VLANs.
To configure the private VLAN port mode:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.
2. Launch a web browser.
3. In the address field of your web browser, enter the IP address of the switch.

Manage Device Security If you do not know the IP address of the switch, see Access the switch on-network and 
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
6. Select Security > Traffic Control > Private VLAN > Private VLAN Port Mode 
Configuration .
The Private VLAN Port Mode Configuration page displays.
7. From the Port VLAN Mode menu, select the private VLAN port mode:
• General : The port functions in general mode and not as a port in a private VLAN. This 
is the default setting.
• Host : The port functions in host mode in a private VLAN. In this mode, the port can be 
member of a community VLAN or isolated VLAN:
- Community VLAN : The port is a member of a secondary VLAN (within the private 
VLAN) and can communicate with other community ports and promiscuous ports.
- Isolated VLAN : The port is a member of a secondary VLAN (within the private 
VLAN) and can communicate only with promiscuous ports.
To configure a host port to be a member of specific VLANs, see Private VLAN host 
interface: Assign the interface to primary and secondary VLANs on page 361.
• Promiscuous : The port functions in promiscuous mode in a private VLAN. In this 
mode, the port can communicate with all types of ports in the private VLAN, including other promiscuous ports, community ports, and isolated ports.
To configure a promiscuous port to be a member of specific VLANs, see Private VLAN 
promiscuous interface: Assign the interface to primary and secondary VLANs on 
page 363.
8. Click the Apply button.
Your settings are saved.

Manage Device Security Private VLAN host interface: Assign the interface to 
primary and secondary VLANs
If you configure the private VLAN port mode of an interface as Host (see Configur e the 
priva te VLAN por t mode on page 359), you can assign the interface to a single primary 
VLAN and single secondary VLAN.
To assign a private VLAN host interface to a primary and secondary VLAN:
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
6. Select Security > Traffic Control > Private VLAN > Private VLAN Host Interface 
Configuration .
The Private VLAN Host Interface Configuration page displays.
7. Select whether to display physical interfaces, LAGs, or both by clicking one of the following 
links above the table heading:
•1 (the unit ID of the switch): Only physical interfaces are displayed. This is the default 
setting.
• LAG : Only LAGs are displayed.
• All : Both physical interfaces and LAGs are displayed.
8. Select one or more interfaces by taking one of the following actions:
•To configure a single interface, select the check box associated with the port, or type 
the port number in the Go To Interface field and click the Go button. 
•To configure multiple interfaces with the same settings, select the check box 
associated with each interface.

Manage Device Security The interface that you select must be configured in Host mode (see Configur e the 
priva te VLAN por t mode on page 359).
9. In the Host Primary VLAN field, specify a primary VLAN ID.
You can select a VLAN for which you configured the type as Primary (see Assign a 
priva te VLAN type to a VLAN on page 356).
10. In the Host Secondary VLAN field, specify a secondary VLAN ID.
You can select a VLAN for which you configured the type as Isolated or Community, both 
of which are secondary VLAN types within a private VLAN (see Assign a priva te VLAN 
type to a VLAN on page 356).
11. Click the Apply button.
Your settings are saved.
The Operational VLAN(s) fields shows the primary and secondary VLANs that operate on 
the host interface.
Private VLAN host interface: Remove the interface from 
primary and secondary VLANs
You can remove a private VLAN host interface from primary and secondary VLANs.
To remove a private VLAN host interface from primary and secondary VLANs:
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

Manage Device Security . Select Security > Traffic Control > Private VLAN > Private VLAN Host Interface 
Configuration .
The Private VLAN Host Interface Configuration page displays.
7. Select whether to display physical interfaces, LAGs, or both by clicking one of the following 
links above the table heading:
•1 (the unit ID of the switch): Only physical interfaces are displayed. This is the default 
setting.
• LAG : Only LAGs are displayed.
• All : Both physical interfaces and LAGs are displayed.
8. Select one or more interfaces by taking one of the following actions:
•To configure a single interface, select the check box associated with the port, or type 
the port number in the Go To Interface field and click the Go button. 
•To configure multiple interfaces with the same settings, select the check box 
associated with each interface.
The interface that you select must be configured in Host mode (see Configur e the 
priva te VLAN por t mode on page 359).
9. Click the Delete button.
Your settings are saved. The interface is removed from the primary and secondary 
VLANs.
Private VLAN promiscuous interface: Assign the interface 
to primary and secondary VLANs
If you configure the private VLAN port mode of an interface as Promiscuous (see Configur e 
the priva te VLAN port mode on page 359), you can assign the interface to a single primary 
VLAN and to one or more secondary VLANs.
To assign a private VLAN promiscuous interface to a primary VLAN and secondary 
VLANs:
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

Manage Device Security •Enter your device admin password.
•If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Security > Traffic Control > Private VLAN > Private VLAN Promiscuous 
Interface Configuration .
The Private VLAN Promiscuous Interface Configuration page displays.
7. Select whether to display physical interfaces, LAGs, or both by clicking one of the following 
links above the table heading:
•1 (the unit ID of the switch): Only physical interfaces are displayed. This is the default 
setting.
• LAG : Only LAGs are displayed.
• All : Both physical interfaces and LAGs are displayed.
8. Select one or more interfaces by taking one of the following actions:
•To configure a single interface, select the check box associated with the port, or type 
the port number in the Go To Interface field and click the Go button. 
•To configure multiple interfaces with the same settings, select the check box 
associated with each interface.
The interface that you select must be configured in Promiscuous mode (see Configur e 
the priva te VLAN por t mode on page 359).
9. In the Promiscuous Primary VLAN field, specify a primary VLAN ID.
You can select a VLAN for which you configured the type as Primary (see Assign a 
priva te VLAN type to a VLAN on page 356).
10. In the Promiscuous Secondary VLANs field, specify one or more secondary VLAN IDs.
You can specify VLANs for which you configured the type as Isolated or Community, both 
of which are secondary VLAN types within a private VLAN (see Assign a priva te VLAN 
type to a VLAN on page 356).
You can specify a single VLAN ID, a range of VLAN IDs, or a combination of both in 
sequence separated by a comma (,):
•You can specify individual VLAN ID, such as 10.
•You can specify the VLAN range values separated by a hyphen, for example, 10-13.
•You can specify the combination of both separated by commas, for example: 
12,15,40–43,1000–1005, 2000.

Manage Device Security Note: The VLAN IDs that you specify overwrites the secondary VLANs that 
you configured on the Private VLAN Association Configuration page (see 
Configur e a priva te VLAN associa tion with a primary and 
secondary VLAN on page 357).
11. Click the Apply button.
Your settings are saved.
The Operational VLAN(s) fields shows the primary and secondary VLANs that operate on 
the promiscuous interface.
Private VLAN promiscuous interface: Remove the interface 
from primary and secondary VLANs
You can remove a private VLAN promiscuous interface from primary and secondary VLANs.
To remove a private VLAN promiscuous interface from primary and secondary VLANs:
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
6. Select Security > Traffic Control > Private VLAN > Private VLAN Promiscuous 
Interface Configuration .
The Private VLAN Promiscuous Interface Configuration page displays.
7. Select whether to display physical interfaces, LAGs, or both by clicking one of the following 
links above the table heading:
•1 (the unit ID of the switch): Only physical interfaces are displayed. This is the default 
setting.

Manage Device Security • LAG : Only LAGs are displayed.
• All : Both physical interfaces and LAGs are displayed.
8. Select one or more interfaces by taking one of the following actions:
•To configure a single interface, select the check box associated with the port, or type 
the port number in the Go To Interface field and click the Go button. 
•To configure multiple interfaces with the same settings, select the check box 
associated with each interface.
The interface that you select must be configured in Promiscuous mode (see Configur e 
the priva te VLAN por t mode on page 359).
9. Click the Delete button.
Your settings are saved.
Your settings are saved. The interface is removed from the primary and secondary 
VLANs.