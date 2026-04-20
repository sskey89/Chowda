# 9 Maintain or Troubleshoot the switch

> Source: `Netgear-GS510TPP/GS510TPP_UserManual_EN.pdf` (pages 439-467)
> Model: GS510TPP (8-Port Gigabit PoE+ Smart Switch, 190W)

---

4399
9Maintain or Troubleshoot the 
switch
This chapter contains the following sections:
•Reboot the switch
•Reset the switch to its factory default set tings
•Expor t a file fr om the switch
•Download a file to the switch or upda te the sof twar e
•Manage sof twar e images
•Perform diagnostics and tr oubleshooting

Maintain or Troubleshoot the switch Reboot the switch
You can reboot the switch from the device UI.
Note: If you can physically access the switch, you can reboot the switch by 
pressing the single-function Reset button on the front panel for more 
than one second.
To reboot the switch:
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
6. Select Maintenance > Reset > Device Reboot .
The Device Reboot page displays.
7. Select the check box.
8. Click the Apply button. 
An Alert pop-up window displays.
9. Click the OK button.
The switch reboots.

Maintain or Troubleshoot the switch Reset the switch to its factory default 
settings
You can reset the system configuration to the factory default values. All changes that you 
made are lost. If the IP address changes, your web session might disconnect.
If you reset the switch to the default configuration, the IP address is reset to 192.168.0.239, and the DHCP client is enabled. If you lose network connectivity after you reset the switch to the factory defaults, see 
Access the switch on-network and connected to the Internet on 
page 17 or Access the switch of f-network and not connected to the Internet on page 22.
Note: If you can physically access the switch, you can reset the switch to 
factory default settings by pressing the Factory Defaults button on 
the front panel. You must press the button for more than 10 seconds.
To reset the switch to factory default settings:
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
6. Select Maintenance > Reset > Factory Default .
The Default Settings page displays.
7. Select the check box.
8. Click the Apply button. 

Maintain or Troubleshoot the switch An Alert pop-up window displays.
9. Click the OK button.
All configuration settings are reset to their factory default values. All changes that you 
made are lost, even if you saved the configuration.
Export a file from the switch
You can export configuration (ASCII or log ASCII) files from the switch to a file server by 
using TFTP, HTTP, or USB.
The following sections describe how you can export a file from the switch:
•Use TFTP to e xpor t a file fr om the switch to a TFTP server on page 442
•Use HTTP to e xpor t a file fr om the switch to a computer on page 444
Use TFTP to export a file from the switch to a TFTP server
You can upload (export) configuration (ASCII or log ASCII) files from the switch to a TFTP 
server on the network. 
To export a file from the switch to a TFTP server:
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
6. Select Maintenance > Export > TFTP File Export .

Maintain or Troubleshoot the switch The TFTP File Export page displays.
7. From the File Type menu, select the type of file:
• Text Configuration . A text-based configuration file enables you to edit a configured 
text file (startup-config ) offline as needed. The most common usage of 
text-based configuration is to upload a working configuration from a device, edit it offline to personalize it for another similar device (for example, change the device name or IP address), and download it to that device.
• Error Log . The log with the system errors.
• Trap Log . The trap log with the system trap records. 
• Buffered Log . The system buffered (in-memory) log. 
• Tech Support . The tech support file is a text-base file that contains a variety of 
hardware, software, and configuration information that can assist in device and network troubleshooting.
• Crash Logs . The switch crash logs, if any.
8. From the Transfer Mode menu, specify the protocol that must be used to transfer the file to 
the server:
• SFTP : Secure File Transfer Protocol. This selection requires you to specify a user 
name and password.
• TFTP : Trivial File Transfer Protocol.
• SCP : Secure Copy Protocol. This selection requires you to specify a user name and 
password.
• FTP . File Transfer Protocol. This selection requires you to specify a user name and 
password.
9. From the Server Address Type menu, select the format for the Server Address field:
• IPv4 . Indicates that the server address is an IP address in dotted-decimal format. 
This is the default setting.
• DNS . Indicates that the server address is a host name.
10. In the Server Address field, enter the IP address of the server in accordance with the 
format indicated by the server address type.
The default is the IPv4 address 0.0.0.0.
11. In the Transfer File Path field, specify the path on the TFTP server where you want to save 
the file.
You can enter up to 32 characters. Include the backslash at the end of the path. A path 
name with a space is not accepted. Leave this field blank to save the file to the root TFTP directory.
12. In the Transfer File Name field, specify a destination file name for the file to be uploaded.
You can enter up to 32 characters. The transfer fails if you do not specify a file name.
13. If you select SFTP , SCP, or FTP from Transfer Mode menu, specify the following settings:
• User Name : Specify the user name for remote login to the server.
• Password : Specify the password for remote login to the server.

Maintain or Troubleshoot the switch . Select the Start File Transfer check box. 
15. Click the Apply button. 
The file transfer begins.
The page displays information about the file transfer progress. The page refreshes 
automatically when the file transfer completes.
Use HTTP to export a file from the switch to a computer
You can upload (export) files of various types from the switch to a computer through an HTTP 
session by using your web browser.
To export a file from the switch to a computer by using HTTP:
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
6. Select Maintenance > Export > HTTP File Export .
The HTTP File Export page displays.
7. From the File Type menu, select the type of file:
• Text Configuration . A text-based configuration file enables you to edit a configured 
text file (startup-config ) offline as needed. The most common usage of 
text-based configuration is to upload a working configuration from a device, edit it offline to personalize it for another similar device (for example, change the device name or IP address), and download it to that device.

Maintain or Troubleshoot the switch • Tech Support . The tech support file is a text-base file that contains a variety of 
hardware, software, and configuration information that can assist in device and network troubleshooting.
• Crash Logs . The switch crash logs, if any.
8. Click the Apply button. 
The file transfer begins.
The page displays information about the file transfer progress. The page refreshes 
automatically when the file transfer completes.
Download a file to the switch or update the 
software
You can download system files from a remote system to the switch by using either TFTP or 
HTTP. In this context, downloading is also referred to as updating.
The following sections describe how you can download a file to the switch:
•Use TFTP to download a file to the switch or upda te the sof twar e image on page 445
•Use HTTP to download a file to the switch or upda te the sof twar e image on page 448
•Use an HTTP session to download and install an SSL security cer tifica te file on the 
switch on page 450
Note: Use one of these procedures to update the software (firmware) on the 
switch.
Use TFTP to download a file to the switch or update the 
software image
You can download a software (firmware) image, configuration files, and SSL files from a 
TFTP server to the switch.
Before you download a file to the switch, the following conditions must be true:
•The file to download from the TFTP server is on the server in the appropriate directory.
•The file is in the correct format.
•The switch contains a path to the TFTP server.
You can also download files by using HTTP (see Use HTTP to download a file to the switch 
or upda te the sof twar e image on page 448).

Maintain or Troubleshoot the switch To download a file to the switch from a TFTP server or update the software image from 
a TFTP server:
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
6. Select Maintenance > Update > TFTP Firmware/File Update .
The TFTP Firmware/File Update page displays.
7. From the File Type menu, select the type of file:
• Software . The system software image, which is saved in one of two flash sectors 
called images (image1 and image2). The active image stores the active copy, while the other image stores a second copy. The device boots and runs from the active image. If the active image is corrupted, the system automatically boots from the nonactive image. This is a safety feature for faults occurring during the boot upgrade process.
• Text Configuration . A text-based configuration file enables you to edit a configured 
text file (startup-config ) offline as needed. The most common usage of 
text-based configuration is to upload a working configuration from a device, edit it offline to personalize it for another similar device (for example, change the device name or IP address), and download it to that device.
• SSH-2 RSA Key PEM File . SSH-2 Rivest-Shamir-Adleman (RSA) Key File (PEM 
Encoded).
• SSH-2 DSA Key PEM File . SSH-2 Digital Signature Algorithm (DSA) Key File (PEM 
Encoded).
• SSL Trusted Root Certificate PEM File . SSL Trusted Root Certificate File (PEM 
Encoded).
• SSL Server Certificate PEM File . SSL Server Certificate File (PEM Encoded).

Maintain or Troubleshoot the switch • SSL DH Weak Encryption Parameter PEM File . SSL Diffie-Hellman Weak 
Encryption Parameter File (PEM Encoded).
• SSL DH Strong Encryption Parameter PEM File . SSL Diffie-Hellman Strong 
Encryption Parameter File (PEM Encoded).
8. If the selection from the File Type menu is Software , the Image Name menu is displayed 
and you must select the software image that must be downloaded to the switch:
• Image1 . Select Image1 to upload image 1. 
• Image2 . Select Image2 to upload image 2.
Note: We recommended that you do not overwrite the active image.
9. From the Transfer Mode menu, specify the protocol that must be used to transfer the file to 
the server:
• SFTP : Secure File Transfer Protocol. This selection requires you to specify a user 
name and password.
• TFTP : Trivial File Transfer Protocol.
• SCP : Secure Copy Protocol. This selection requires you to specify a user name and 
password.
• FTP . File Transfer Protocol. This selection requires you to specify a user name and 
password.
10. From the Server Address Type menu, select the format for the selected transfer mode:
• IPv4 . Indicates that the server address is an IP address in dotted-decimal format. 
This is the default setting.
• DNS . Indicates that the server address is a host name.
11. In the TFTP Server IP field, enter the IP address of the server indicated by the server 
address type.
The default is the IPv4 address 0.0.0.0.
12. In the Transfer File Path field, specify the path on the server where the file is located. 
Enter up to 160 characters. Include the backslash at the end of the path. A path name 
with a space is not accepted. Leave this field blank to save the file to the root directory.
13. In the Remote File Name field, specify the name of the file to download from the server. 
You can enter up to 32 characters. A file name with a space is not accepted.
14. If you select SFTP , SCP, or FTP from Transfer Mode menu, specify the following settings:
• User Name : Specify the user name for remote login to the server.
• Password : Specify the password for remote login to the server.
15. Select the Start File Transfer check box to initiate the file upload.
16. Click the Apply button.
The file transfer begins.
The page displays information about the progress of the file transfer. The page refreshes 
automatically when the file transfer completes.

Maintain or Troubleshoot the switch Note: After you download a text configuration file, the switch applies the 
configuration automatically.
17. After you download a software image file, if you want the switch to run the software image, 
do the following:
a.Select the new software image file (see Change the softwar e image that loads when 
the switch star ts or r eboots on page 453).
b. Reboot the switch (see Reboot the switch on page 440).
Use HTTP to download a file to the switch or update the 
software image
You can download a software (firmware) image, configuration files, and SSL files from a 
computer to the switch by using an HTTP session over a web browser.
To download a file to the switch using HTTP or update the software image using HTTP:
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
6. Select Maintenance > Update > HTTP Firmware/File Update .
The HTTP Firmware/File Update page displays.
7. From the File Type menu, select the type of file:
• Software . The system software image, which is saved in one of two flash sectors 
called images (image1 and image2). The active image stores the active copy, while the other image stores a second copy. The device boots and runs from the active image. If the active image is corrupted, the system automatically boots from the 

Maintain or Troubleshoot the switch nonactive image. This is a safety feature for faults occurring during the boot upgrade 
process.
• Text Configuration . A text-based configuration file enables you to edit a configured 
text file (startup-config ) offline as needed. The most common usage of 
text-based configuration is to upload a working configuration from a device, edit it offline to personalize it for another similar device (for example, change the device name or IP address), and download it to that device.
• SSH-2 RSA Key PEM File . SSH-2 Rivest-Shamir-Adleman (RSA) Key File (PEM 
Encoded).
• SSH-2 DSA Key PEM File . SSH-2 Digital Signature Algorithm (DSA) Key File (PEM 
Encoded).
• SSL Trusted Root Certificate PEM File . SSL Trusted Root Certificate File (PEM 
Encoded).
• SSL Server Certificate PEM File . SSL Server Certificate File (PEM Encoded).
• SSL DH Weak Encryption Parameter PEM File . SSL Diffie-Hellman Weak 
Encryption Parameter File (PEM Encoded).
• SSL DH Strong Encryption Parameter PEM File . SSL Diffie-Hellman Strong 
Encryption Parameter File (PEM Encoded).
8. If the selection from the File Type menu is Software , the Image Name menu is displayed 
and you must select the software image that must be downloaded to the switch:
• Image1 . Select Image1 to upload image 1.
• Image2 . Select Image2 to upload image 2.
Note: We recommended that you do not overwrite the active image.
9. Select the Select File Browse button and locate the file that you want to download.
The file name can contain up to 80 characters.
10. Click the Apply button. 
The file transfer begins.
The page displays information about the progress of the file transfer. After a file transfer is 
started, wait until the page refreshes. When the page refreshes, the option to select a file option is no longer available, indicating that the file transfer is complete.
Note: After you download a text configuration file, the switch applies the 
configuration automatically.
11. After you download a software image file, if you want the switch to run the software image, 
do the following:
a.Select the new software image file (see Change the softwar e image that loads when 
the switch star ts or r eboots on page 453).
b. Reboot the switch (see Reboot the switch on page 440).

Maintain or Troubleshoot the switch Use an HTTP session to download and install an SSL 
security certificate file on the switch
Note: You are not required to obtain an SSL certificate. The security warning 
that might display in your browser prompts you to confirm that the self-signed certificate of the switch is valid. Once you do so, the 
browser warning might no longer display when you log in.
If you obtain an SSL security certificate from a certificate authority, you can download and install the SSL security certificate through an HTTP session using your web browser.
For an SSL security certificate, you must download two Privacy Enhanced Mail (PEM) files to the switch:
• SSL Trusted Root Certificate PEM File . The SSL trusted root certificate PEM-encoded 
file, which must be in the format xxxxCERTxxxxx.pem .
• SSL Server Certificate PEM File . The SSL server certificate PEM-encoded file (the key 
file), which must be in the format xxxxKEYxxxxx.pem .
Before you can download and install an SSL security certificate, you must disable HTTPS on 
the switch. 
To disable HTTPS and use an HTTP session to download and install an SSL security certificate file on the switch:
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

Maintain or Troubleshoot the switch . Select Security > Access > HTTPS .
HTTPS Configuration page displays.
7. Select the Admin Mode Disable radio button.
8. Click the Apply button.
Your settings are saved. Because you changed the access mode from HTTPS to HTTP, 
you are logged out of the switch.
9. Wait one minute, refresh your browser, and log back in to the switch (see steps 3 through 5).
10. Select Maintenance > Update > HTTP Firmware/File Update .
The HTTP Firmware/File Update page displays.
11. From the File Type menu, SSL Trusted Root Certificate PEM File .
12. Select the Select File Browse button and locate the file that you want to download.
This the certificate file, which must be in the format xxxxCERTxxxxx.pem .
13. Click the Apply button. 
The file transfer begins.
The page displays information about the progress of the file transfer. The page refreshes 
automatically when the file transfer completes (or if it fails).
14. From the File Type menu, select SSL Server Certificate PEM File .
This is the key file, which must be in the format xxxxKEYxxxxx.pem .
15. Select the Select File Browse button and locate the file that you want to download.
The file name can contain up to 80 characters.
16. Click the Apply button. 
The file transfer begins.
The page displays information about the progress of the file transfer. The page refreshes 
automatically when the file transfer completes.
Manage software images
The switch maintains two versions of the switch software in permanent storage. One image is 
the active image, and the second image is the backup image. The active image is loaded when the switch starts or reboots. This feature reduces switch down time when you are updating the switch software.

Maintain or Troubleshoot the switch Note: A switch that runs an older (legacy) software version might not load a 
configuration file that is created by a newer software version. In such 
a situation, the switch displays a warning.
The following sections describe how you can manage the software images:
•Copy a sof twar e image on page 452
•Configur e dual image set tings on page 453
•View the dual image sta tus on page 455
Copy a software image
You can copy an image from one location (primary or backup) to another. 
To copy a software image:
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
6. Select Maintenance > File Management > Copy .
The Copy page displays.
7. Select the Source Image image1 or image2 radio button to specify the image to be copied.
8. Select the Destination Image image1 or image2 radio button to specify the destination 
image.

Maintain or Troubleshoot the switch . Click the Apply button.
Your settings are saved.
Configure dual image settings
The Dual Image feature allows the switch to retain two images in permanent storage. You 
can select which image must be loaded when the reboots, specify an image description, or delete an image. This feature reduces switch down time when you are upgrading or downgrading the software image.
Change the software image that loads when the switch starts or reboots
To change the image that loads during the boot process:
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
6. Select Maintenance > File Management > Dual Image Configuration .
The Dual Image Configuration page displays.
7. From the Image Name menu, select the image that is not the image displayed in the 
Current-active field.
The Current-active field displays the name of the active image.
8. To specify a name for the selected image, enter one in the Image Description field.
9. Select the Activate Image check box.
10. Click the Apply button.
Your settings are saved. 

Maintain or Troubleshoot the switch . After activating the image, reboot the switch (see Reboot the switch on page 440).
If you do not reboot the switch, it continues running the image shown in the Current-active 
field until the next time that the switch reboots.
Delete a software Image
To delete a software image:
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
6. Select Maintenance > File Management > Dual Image Configuration .
The Dual Image Configuration page displays.
7. From the Image Name menu, select the image that is not the image displayed in the 
Current-active field.
The Current-active field displays the name of the active image. You cannot delete the 
active image.
8. Select the Delete Image check box.
9. Click the Apply button.
The image is removed.

Maintain or Troubleshoot the switch View the dual image status
You can view information about the active and backup images on the system.
To view dual image status information:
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
6. Select Maintenance > File Management > Dual Image > Dual Image Status .
The Dual Image Status page displays.
The following table describes the information available on the page.
Table 99. Dual Image Status information 
Field Description
Image1 Ver The version of the image1 firmware file.
Image2 Ver The version of the image2 firmware file.
Current-active The currently active firmware image on this switch.
Next-active The firmware image to be used on the next restart of this switch.
Image1 Description The optional description associated with the image1 firmware file.
Image2 Description The optional description associated with the image2 firmware file.

Maintain or Troubleshoot the switch Perform diagnostics and troubleshooting
You can send a ping or a traceroute, and you can enable and configure remote diagnostics.
Ping an IPv4 address
You can configure the switch to send a ping request to a specified IPv4 address. You can use 
this option to check whether the switch can communicate with a particular IPv4 device. When you send a ping, the switch sends a specified number of ping requests and the results are displayed. 
If a reply to the ping is received, the following message displays:
PING a.b.c.d (a.b.c.d): size data bytes
size bytes from a.b.c.d: seq=0 ttl=xyz--- a.b.c.d ping statistics ---count packets transmitted, count packets received, x% packet loss
If a reply to the ping is not received, the following message displays:
PING a.b.c.d (a.b.c.d): size data bytes--- a.b.c.d statistics ---count packets transmitted, 0 packets received, 100% packet loss
To ping an IPv4 address:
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

Maintain or Troubleshoot the switch . Select Maintenance > Troubleshooting > Ping IPv4 .
The Ping Details page displays.
7. In the IP Address/Host Name field, enter the IP address or host name of the device that 
must be pinged.
8. In the Count field, enter the number of echo requests that must be sent.
The default value is 3. The range is 1 to 15. 
9. In the Interval (secs) field, enter the time between ping packets in seconds. 
The default value is 3 seconds. The range is 1 to 60. 
10. In the Size field, enter the size of the ping packet. The default value is 0 bytes. The range is 
0 to 13000.
11. From the Source menu, select the IP address or interface that must be used to send echo 
request packets:
• None . The source address of the ping packet is the address of the default egress 
interface.
• IP Address . The source IPv4 address that must be used when echo request packets 
are sent. With this selection, the IP Address field displays and you must enter the IP 
address that must be used as the source.
• Interface . The interface that must be used when echo request packets are sent. With 
this selection, the Interface menu displays and you must select the network interface 
or a VLAN as the source.
12. Click the Apply button.
The specified address is pinged. The results are displayed below the configurable data in 
the Results field.
Ping an IPv6 address
You can configure the switch to send a ping request to a specified IPv6 address. You can use 
this option to check whether the switch can communicate with a particular IPv6 device. When you send a ping, the switch sends a specified number of ping requests and the results are displayed. 
If a reply to the ping is received, the following message displays:
PING a:b::c:d (a:b::c:d): size data bytes
size bytes from a:b::c:d: seq=0 ttl=xyz--- a:b::c:d ping statistics ---count packets transmitted, count packets received, x% packet loss
If a reply to the ping is not received, the following message displays:
PING a:b::c:d (a:b::c:d): size data bytes--- a:b::c:d ping statistics ---count packets transmitted, 0 packets received, 100% packet loss

Maintain or Troubleshoot the switch To ping an IPv6 address:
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
6. Select Maintenance > Troubleshooting > Ping IPv6 .
The Ping IPv6 page displays.
7. From the Ping menu, select the type of ping:
• Global . Pings a global IPv6 address.
• Link Local . Pings a link-local IPv6 address over a specified interface. With this 
selection, the Interface menu displays, and you must select the interface.
8. In the IPv6 Address/Hostname field, enter the IPv6 address or host name of the station 
that must be pinged. 
The format is xxxx:xxxx:xxxx:xxxx:xxxx:xxxx:xxxx:xxxx. The maximum number of 
characters is 255.
9. In the Count field, enter the number of echo requests that must be sent. 
The range is 1 to 15. The default value is 3.
10. In the Interval (secs) field, enter the time between ping packets in seconds.
The range is 1 to 60. The default value is 3.
11. In the Datagram Size field, enter the datagram size.
The valid range is 0 to 13000. The default value is 0 bytes.

Maintain or Troubleshoot the switch . From the Source menu, select the IP address or interface that must be used to send echo 
request packets:
• None . The source address of the ping packet is the address of the default egress 
interface.
• IPv6 Address . The source IPv6 address that must be used when echo request 
packets are sent. With this selection, the IPv6 Address field displays and you must 
enter the IPv6 address that must be used as the source.
• Interface . The interface that must be used when echo request packets are sent. With 
this selection, the Interface menu displays and you must select the network interface 
or a VLAN as the source.
13. Click the Apply button.
The specified address is pinged. The results are displayed below the configurable data in 
the Results field.
Send an IPv4 traceroute
You can configure the switch to send a traceroute request to a specified IPv4 address or host 
name. You can use this to discover the paths that packets take to a remote destination. When you send a traceroute, the switch displays the results below the configurable data.
If a reply to the traceroute is received, the following message displays:
traceroute to a.b.c.d (a.b.c.d), maxTTL hops max, size byte packets
initTTL a.b.c.d (a.b.c.d) 0.000 ms * 0.000 msinitTTL+1 a.b.c.d (a.b.c.d) 0.000 ms * 0.000 msinitTTL+2 a.b.c.d (a.b.c.d) 0.000 ms * 0.000 ms
To send an IPv4 traceroute:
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

Maintain or Troubleshoot the switch For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Maintenance > Troubleshooting > Traceroute IPv4 .
The Traceroute page displays.
7. In the IP Address/Hostname field, enter the IP address or host name of the device for 
which the path must be discovered.
8. In the Probes Per Hop field, enter the number of probes per hop. 
The default value is 3. The range is 1 to 10.
9. In the Max TTL field, enter the maximum time-to-live (TTL) period for the destination.
The default value is 30. The range is 1 to 255.
10. In the Init TTL field, enter the initial TTL period to be used.
The default value is 1. The range is 1 to 255.
11. In the MaxFail field, enter the maximum number of failures allowed in the session.
The default value is 5. The range is 1 to 255.
12. In the Interval (secs) field, enter the time between probes in seconds. 
The default value is 3. The range is 1 to 60.
13. In the Port field, enter the UDP destination port for the probe packets.
The default value is 33434. The range is 1–65535.
14. In the Size field, enter the size of the probe packets.
The default value is 0. The range is 0 to 39936.
15. From the Source menu, select the IP address or interface that must be used to send echo 
request packets:
• None . The source address for the traceroute is the address of the default egress 
interface.
• IP Address . The source IP address that must be used for the traceroute. With this 
selection, the IP Address field displays and you must enter the IP address that must 
be used as the source.
• Interface . The interface that must be used for the traceroute. With this selection, the 
Interface menu displays and you must select the network interface or a VLAN as the 
source.
16. Click the Apply button.
A traceroute request is sent to the specified IP address or host name. The results are 
displayed below the configurable data in the Results field.

Maintain or Troubleshoot the switch Send an IPv6 traceroute
You can configure the switch to send a traceroute request to a specified IPv6 address or host 
name. You can use this to discover the paths that packets take to a remote destination. When you send a traceroute, the switch displays the results below the configurable data.
If a reply to the traceroute is received, the following message displays:
traceroute to a:b::c:d (a:b::c:d), maxTTL hops max, size byte packets
initTTL a:b::c:d (a:b::c:d) 0.000 ms * 0.000 msinitTTL+1 a:b::c:d (a:b::c:d) 0.000 ms * 0.000 msinitTTL+2 a:b::c:d (a:b::c:d) 0.000 ms * 0.000 ms
To send an IPv6 traceroute:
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
6. Select Maintenance > Troubleshooting > Traceroute IPv6 .
The Traceroute IPv6 Page displays.
7. In the IPv6 Address/Host Name field, enter the IPv6 address or host name of the device for 
which the path must be discovered.
8. In the Probes Per Hop field, enter the number of probes per hop. 
The default value is 3. The range is 1 to 10.
9. In the Max TTL field, enter the maximum time-to-live (TTL) period for the destination.
The default value is 30. The range is 1 to 255.
10. In the Init TTL field, enter the initial TTL period to be used.

Maintain or Troubleshoot the switch The default value is 1. The range is 1 to 255.
11. In the MaxFail field, enter the maximum number of failures allowed in the session.
The default value is 5. The range is 1 to 255.
12. In the Interval (secs) field, enter the time between probes in seconds. 
The default value is 3. The range is 1 to 60.
13. In the Port field, enter the UDP destination port for the probe packets.
The default value is 33434. The range is 1–65535.
14. In the Size field, enter the size of the probe packets.
The default value is 0. The range is 0 to 39936.
15. From the Source menu, select the IP address or interface that must be used to send echo 
request packets:
• None . The source address for the traceroute is the address of the default egress 
interface.
• IP Address . The source IP address that must be used for the traceroute. With this 
selection, the IPv6 Address field displays and you must enter the IPv6 address that 
must be used as the source.
• Interface . The interface that must be used for the traceroute. With this selection, the 
Interface menu displays and you must select the network interface or a VLAN as the 
source.
16. Click the Apply button.
A traceroute request is sent to the specified IP address or host name. The results are 
displayed below the configurable data in the Results field.
Enable remote diagnostics
For enhanced security the remote diagnostic option is disabled by default. You can enable option to access the switch remotely. When remote access is enabled, you or technical support can perform remote diagnostics services.
To enable remote diagnostics:
1. Connect your computer to the same network as the switch.
You can use a WiFi or wired connection to connect your computer to the network, or 
connect directly to a switch that is off-network using an Ethernet cable.
2. Launch a web browser.
3. In the address field of your web browser, enter the IP address of the switch.
If you do not know the IP address of the switch, see Access the switch on-network and 
connected to the Internet on page 17 or Access the switch of f-network and not 
connected to the Internet on page 22. 

Maintain or Troubleshoot the switch The device UI login page displays.
4. Enter one of the following passwords:
•Enter your device admin password.
•If you previously managed the switch through the Insight app or Cloud portal, enter 
the Insight network password for the last Insight network location.
For information about the credentials, see Credentials for the device UI on page 23.
5. Click the Login button.
The System Information page displays.
6. Select Maintenance > Troubleshooting > Remote Diagnostics .
The Remote Diagnostics page displays.
7. Select the Enable radio button.
8. Click the Apply button.
Your settings are saved. 
Configure remote SSH diagnostics
You can view and modify the Secure Shell (SSH) server settings on the device. SSH is a 
network protocol that enables access to the CLI management interface by using an SSH client on a remote administrative system. SSH encrypts communication between an administrative system and the switch. You can download or generate SSH host keys for secure CLI-based management.
Configure SSH settings for remote SSH diagnostics
You can configure the SSH setting specifically for remote SSH diagnostics.
To configure SSH settings: 
1. Launch a web browser.
2. In the address field of your web browser, enter the IP address of the switch.
The login window opens.
3. Enter the user name and password. 
The default admin user name is admin and the default admin password is blank, that is, 
do not enter a password.
4. Click the Login button. 
The System Information page displays.
5. Select Security > Access > SSH > SSH Configuration .
The SSH Configuration page displays.
6. Select the SSH Admin Mode Disable or Enable radio button.

Maintain or Troubleshoot the switch This sets the SSH server administrative mode. When this mode is enabled, the switch 
can be accessed by using an SSH client on a remote system. The default is Disable.
7. In the SSH Session T imeout field, specify the SSH session inactivity time-out value for 
incoming SSH sessions to the switch.
A connected user who does not actively uses SSH for the specified period is 
automatically disconnected from the switch. 
The range for is from 1 to 5 minutes. The 
default is 5 minutes.
8. In the Maximum Number of SSH Sessions field, specify the maximum number of inbound 
SSH sessions that can be connected to the switch simultaneously
. 
The range is from is 0 to 5. The default is 2.
9. From the Authentication List menu, select an authentication list.
This list is used to authenticate users who try to log in to the switch CLI.
10. From the Enable Authentication List menu, select an authentication list. 
This list is used to authenticate users who try to get enable level privilege in the CLI.
11. In the SSH Port field, specify the port that must be used for SSH connectivity .
The port range is from 1 to 65535. The default is port 22.
12. Click the Apply button.
Your settings are saved.
The following table describes the view-only fields that display on the page.
Table 100. SSH Configuration 
Field Description
SSH Version The SSH server on the device can accept connections from an SSH client 
using protocol level 2 for SSH (SSH-2).
Current Number of SSH Sessions The number of active SSH sessions between remote SSH clients and the SSH 
server on the switch.
Keys Present Displays Yes or No to indicate if any of the following keys are present on the 
switch:
• SSH-2 Rivest-Shamir-Adelman (RSA) key file (PEM encoded) 
• SSH-2 Digital Signature 
Algorithm (DSA) key file (PEM encoded) 

Maintain or Troubleshoot the switch Manage host keys for remote SSH diagnostics
You can generate or delete RSA and DSA keys.
Note: To generate SSH key files, SSH must be administratively disabled and 
no active SSH sessions can be present.
To generate or delete RSA or DSA host keys: 
1. Launch a web browser .
2. In the address field of your web browser , enter the IP address of the switch.
The login window opens.
3. Enter the user name and password. 
The default admin user name is admin and the default admin password is blank, that is, 
do not enter a password.
4. Click the Login button. 
The System Information page displays.
5. Select Security > Access > SSH > Host Keys Management .
The Host Keys Management page displays.
6. T o generate RSA or DSA keys, do the following:
a.Select the Generate RSA Keys or Generate DSA Keys radio button.
By default, the None radio button is selected.
b. Click the Apply button.
The host key file is generated.
7. T o delete RSA or DSA keys, do the following:
a.Select the Delete RSA Keys or Delete DSA Keys radio button.
b. Click the Apply button.
The host key file is deleted.
The following table describes the view-only fields that display on the page.
Table 101. RSA Key Management
Field Description
Keys Present Displays which of the following keys or both (if any) are present on the 
device:
Key Generation In Progress Displays which key is being generated (if any), RSA, DSA, or None.• SSH-2 Rivest-Shamir-Adelman (RSA) key file (PEM Encoded) 
• SSH-2 Digital Signature 
Algorithm (DSA) key file (PEM Encoded) 

Maintain or Troubleshoot the switch Download host keys for remote SSH diagnostics
You can download an SSH-2 RSA or SSH-2 DSA key file from a remote system to the device. 
Note: To download SSH key files, SSH must be administratively disabled 
and no active SSH sessions can be present.
To download host keys: 
1. Launch a web browser.
2. In the address field of your web browser, enter the IP address of the switch.
The login window opens.
3. Enter the user name and password. 
The default admin user name is admin and the default admin password is blank, that is, 
do not enter a password.
4. Click the Login button. 
The System Information page displays.
5. Select Security > Access > SSH > Host Keys Download .
The Host Keys Download page displays.
6. From the File Type menu, select the type of file to transfer:
• SSH-2 RSA Key PEM File . SSH-2 Rivest-Shamir-Adelman (RSA) key file (PEM 
Encoded)
• SSH-2 DSA Key PEM File . SSH-2 Digital Signature Algorithm (DSA) key file (PEM 
Encoded)
7. From the Transfer Mode menu, select the protocol that must be used to transfer the file:
• TFTP : Trivial File Transfer Protocol.
• SFTP : Secure File Transfer Protocol. This selection requires you to specify a user 
name and password.
• SCP : Secure Copy Protocol. This selection requires you to specify a user name and 
password.
8. In the Server Address Type field, specify either IPv4, IPv6, or DNS.
This specifies the format for the Server Address field. The default is IPv4.
9. In the Server Address field, enter the IPv4 address, IPv6 address, or DNS host name of the 
server.
The default is the IPv4 address 0.0.0.0.
10. In the Remote File Path field, enter the path of the file to be downloaded.
You can enter up to 96 characters.

Maintain or Troubleshoot the switch . In the Remote File Name field, enter the name of the file to be downloaded.
You can enter up to 32 characters.
12. If you select SFTP or SCP from Transfer Mode menu, specify the following settings:
• User Name : Specify the user name for remote login to the server.
• Password : Specify the password for remote login to the server.
13. Click the Apply button.
The host key file starts downloading. 
You cannot log in to the switch
After you enter the wrong password three times, your switch blocks further attempts to log in. 
By default, the block lasts longer each time until you get the password right:
•After 3 times: 5 minutes
•After 6 times: 10 minutes
•After 9 times: 20 minutes
•After 12 times: 40 minutes
•After 15 times: 60 minutes
•After 18 times: 60 minutes
You can configure these settings (see Configur e passwor d lock out on page 303).