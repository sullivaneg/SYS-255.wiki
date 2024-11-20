# Overview
In this lab we configured a Windows Server that we previously configured as a File Server to also be a DHCP server for our domain.

# Troubleshooting
### My problem: I had a windows server as my file server right now and I changed it's IP address to 10.0.5.33 from 10.0.5.8. The DNS records in my Active directory updated but under the "All Servers" tabs it still says IP address is 10.0.5.8 and it's preventing me from installing the DHCP role.
### Solution:
* go to active directory users and computers
* click on FS01 
* Click ok to force it to refresh

***
# Lab Specifics
## Changing IP Address
* Sconfig
* Network Settings
* Change IP addr to 10.0.5.33
## Adding a Role
* In AD right click FS01 Server and add role or feature. 
* Add DHCP
* Install
## Configuring the DHCP server
* Authorize as a domain admin account (I used my named domain admin account)
* Manage as: input admin credentials
* Powershell on AD:
> * Open as administrator
> * Add-WindowsFeature RSAT-DHCP
![image](https://github.com/user-attachments/assets/e737b3b6-43cd-4b67-8e20-2fcd9d9f1586)
> * Import-Module DHCPSERVER
> * Add-DhcpServerv4Scope -ComputerName "FS01-Emma" -Name "Main Network" -StartRange 10.0.5.150 -EndRange 10.0.5.200 -SubnetMask 255.255.255.0
> * Set-DhcpServerv4OptionValue -ComputerName "FS01-Emma" -ScopeId 10.0.5.0 -Router 10.0.5.2
> * Set-DhcpServerv4OptionValue -ComputerName "FS01-Emma" -ScopeId 10.0.5.0 -DnsServer 10.0.5.6
> * Set-DhcpServerv4Scope -ComputerName "FS01-Emma" -ScopeId 10.0.5.0 -State Active
# Configuring WKS01
* Network and sharing center
* Ehternet
* Properties
* Ipv4
* obtain ip automatically
* powershell ipconfig /renew and ipconfig /release



