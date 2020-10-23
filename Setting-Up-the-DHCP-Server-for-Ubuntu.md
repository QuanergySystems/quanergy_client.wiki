# Setting Up the DHCP Server for Ubuntu

**NOTE:** If you reconnect the sensor to a router or change to a different network, a new IP address may be dynamically assigned to the sensor that overwrites the current IP address.

Set up a DHCP server that can assign IP addresses on the network port of a PC or MacBook host computer, as follows:

 1.	Download an installation script, as follows:

  **NOTE:** Your specific system may not follow these steps exactly, so follow the general method appropriate for your platform to find, download, extract, and open the zipped attachment.

  * Open https://quanergy.desk.com in a web browser such as Firefox:

  * In the *Customer Documentation and User Guides* list that appears, select the *DHCP Server Install Script for Linux* item.

  * The new page that opens contains instructions and `quanergy_net_install.zip` file.

  * Click the `quanergy_net_install.zip` attachment. In the dialog box that opens, select *Save File*, and click the *OK* button (Figure 20).

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig20-DHCP-script-download.png)
<br>**Figure 20. DHCP Server Installation Script: Download**

 2.	In the pop-up window that appears (Figure 20), double-click the *quanergy_net_install.zip* item. The *Downloads* folder opens with the zip file in it (Figure 21).

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig21-DHCP-script-zip.png)
<br>**Figure 21. DHCP Server Installation Script: Folder with Zip File**

 3.	Double-click the zip file (Figure 21). In the extraction window that appears, click the *Extract* button (Figure 22).

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig22-DHCP-script-extraction.png)
<br>**Figure 22. DHCP Server Installation Script: Extraction Window**

 4.	In the window that appears (Figure 23), navigate to your preferred location for saving the extracted file. (It’s fine to leave it in the *Downloads* folder.)

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig23-DHCP-script-location.png)
<br>**Figure 23. DHCP Server Installation Script: Assigned Location for Extracted File**  

 5.	Click the *Extract* button (Figure 23). The file downloads to the location you previously specified on the local drive (Figure 24).

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig24-DHCP-script-extracted-files.png)
<br>**Figure 24. DHCP Server Installation Script: Extracted File in Downloads Folder**

 6.	Open a terminal window (Ctrl+Alt+T), then take the following actions in it to set up the DHCP server:

  * Execute this command to update all required packages:

    **$** `sudo apt-get update`

  * When prompted for a password, enter your password.

  * Navigate to the directory where the installation script was extracted into (Figure 25, for example).

  * Execute this command to configure the network to be able to run the SDK (Figure 25):

    **$** `sudo bash quanergy_net_install`

  * When prompted for *Configure dhcp server? [y/n]*, type y, and press the *Enter* key. (If your DHCP server is already set up, this prompt won’t occur.)

  * When prompted for *Ethernet interface*, decide which Ethernet interface to set up the DHCP server on, which will be the port that is connected to the sensor. (You can use the `ifconfig` command (Figure 26) to list the available interfaces and notice which ones are defined for Ethernet.) From the prompts, type the number corresponding to the desired interface (`0` or `1` in the Figure 25 example, but your situation may be different), and press the *Enter* key.

  * When prompted for *IP address* (of the Ethernet port), type `10.0.0.1` (which matches the 10.0.0 subnet, and whose host address is 1) (Figure 25), and press the *Enter* key.

![ ](https://github.com/QuanergySystems/quanergy_client/wiki/images/fig25-DHCP-server-ethernet-IP-address.png)
<br>**Figure 25. DHCP Server Installation: Ethernet and IP Address Assignment**  

 7.	Reboot the virtual machine to apply the changes, making the Ethernet port a DHCP server that can assign IP addresses of 2-255 on the 10.0.0 subnet.

 **CAUTION:** If you connect the sensor to a router or change to a different network, a new IP address may be dynamically assigned to the sensor that overwrites the current IP address.

 8.	Label the hardware for this port “DHCP” to prevent accidental connection to a LAN/internet cable.