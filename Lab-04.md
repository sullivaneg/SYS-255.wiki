# Overview
## Lab Summary
In this lab we installed and configured a linux dhcp service. In my lab I used PuTTY. Then we set wks01 to have a dynamic ip address, and learned how to edit the configuration file for dhcp. 
## In this lab I learned/reflection
I followed the overall content of the lab okay, while following along with the lab. The thing I struggle with the most and the part that concerns me about the assessment is remembering all of the specific commands to do what I wanted. Something else I did during this lab which was an OOPSIE is signed into my ad01-Emma as the Emma Administrator and not emma.sullivan-adm. This is an oopsie because everyone in the administrator group has the same permissions but only the domain admin can access the domain admin account so if that gets blown up no one can access what was on it. Whereas if I setup my dhcp server under emma.sullivan-adm and lets say joe.schmo-adm is also in the domain admin group, if my account gets blown-up, joe schmo can access the dhcp server. I also talked with Prof Eastman after class which is how I discovered that I had done this lab as the wrong user. This conversation helped me make sense of the account hierarchies and access to where and by who for each of the accounts. For the future, I honestly might make my password for each of the accounts slightly different by adding like -adm to the end of the -adm password, and -DA to the end of the domain admin, and nothing to the end of the regular accounts, so that I can't accidentally access the wrong account.

***
# Lab Specifics
## How to turn off IE ESC
1. Go to server manager
2. Go to your local server
3. Make sure that IE ESC is turned off for the admins and on for the users
## How to start Internet explorer in ad01-emma
1. Navigate to file manager
2. My PC 
3. C:/Program files/internet explorer/iexplorer.exe - double click iexplorer.exe
## Oh no! sudo yum install dhcp doesnt work
Since we're running Rocky instead of CentOS some of the commands are different. The command that I substituted here was "sudo dnf install dhcp-server -y"
## New Commands!
* Firewall-cmd --list-all (Lists all the 
* Firewall-cmd --reload (reloads the firewall)
* Firewall-cmd --add-services=dhcp --permanent (adds the service dhcp and makes it permanent so it won’t be gone when rebooted)
* In vi: esc, :wq (to go to command mode, write and quit)
##How I got my /var/log/messages
* Sudo -i
* Yum install rsyslog (install rsyslog)
* Vi /etc/rsyslog.conf
* Add a line
* Vi /etc/dhcp/dhcpd.conf
* Add another line
* Systemctl enable rsyslog
* Systemctl restart rsyslog
* Systemctl restart dhcpd
* I went back to my ad01-emma 
> * Ipconfig /release
> * Ipconfig /renew
* Cat /var/log/dhcpd.log | grep “wks01-Emma”
## Deliverable 5
### Something I tried
* Open server manager, click manage, add roles and features, add DHCP server to roles, install
* DHCP should be in tools now, click on that
* Go to ad01-emma.emma/IPv4
* Add a new scope
> * I made mine 10.0.5.100-10.0.5.200
> * I configured it with 10.0.5.5 as the DNS server, 10.0.5.2 as the router, ad01-emma 10.0.5.3 as the server, 
* Go to that scope, right click, properties
* To set the default: in the general section set the lease duration limited to 1 hour
* To set the maximum go to powershell, 
> * Set-DhcpServerv4Scope -ScopeId 10.0.5.0 -MaxLeaseTime 14400
* Couldn’t get it to work
### Instead I used Putty:
* Sudo Vi /etc/dhcp/dhcpd.conf
* Added the two configurations
> * default-lease-time 600;
> * max-lease-time 7200;

***





![image](https://github.com/user-attachments/assets/f815da2e-116b-408d-9ab7-aac6f95c8d99)
