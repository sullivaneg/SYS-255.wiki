# Overview
In this lab we will be configuring a virtual firewall using pfsense. The pfsense firewall will provide routing services between my LAN and my WAN in the vSphere environment. We will also be setting up a Windows 10 Machine called fw01-emma for this firewall. 

# Setting up fw01-emma
## Cabling
Since our firewall will be routing between the LAN and the WAN networks, we need it to be cabled to both.   
1. Network Adapter 1: SYS255-WAN
2. Add another network adapter
3. Network Adapter 2: Emma-Sullivan-LAN
4. Snapshot and power on VM
## Configuration


Open File Explorer
Right-click on “This PC”
Click “Properties”
Click on “Change Settings”
Click “Change” next to “To rename this computer…”
Then type: wks01-yourfirstname
Check “firstname” to your real first name.
