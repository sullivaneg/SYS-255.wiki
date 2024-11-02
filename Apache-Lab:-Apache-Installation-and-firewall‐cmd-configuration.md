# Overview
In this part of the lab I installed Apache httpd to my web01-emma vm via PuTTY and configured the firewall to allow https and http connections. 
# Reflection
This part of the lab was fairly simple because we used a lot of these same commands when setting up dhcp. One difficulty I had was I literally tried everything to get my index.php page to work. I changed file permissions, created new files, rewrote the php script twice. I FORGOT TO RESTART THE HTTPD SERVICE! Never again.

***

# Apache Installation
* sudo dnf install httpd - I just started with this because it was how we downloaded dhcp. I remembered that we added d to the end of dhcp because it was a daemon so I added d to the end of http and it worked to install it. 
* systemctl enable httpd : I did this so it wouldn't disappear when the server was restarted
* systemctl restart httpd
* systemctl status httpd : I checked the status and it was running

# Firewall-cmd Configuration
* firewall-cmd --list-all: showed me all the current services I had allowed 

In the dhcp lab tech journal I had written down: Firewall-cmd --add-services=dhcp --permanent (adds the service http and makes it permanent so it won’t be gone when rebooted) so I tried that with http and https but it didn't work. So after some trouble shooting and research I tried: 
* firewall-cmd --get-active-zones to double check that I was in the default public zone
* firewall-cmd -permanent --zone=public --add-service=http
* firewall-cmd -permanent --zone=public --add-service=https
then ran firewall-cmd --list-all and double checked that http and https were there.

### sources used
* https://tecadmin.net/allow-http-service-firewalld/
