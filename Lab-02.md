# Overview
In this lab we set up the active directory Vm. Through that we set up the emma domain and managed that and the DNS server through the server manager. 

# Pre-lab prereqs
![image](https://github.com/user-attachments/assets/65505bfa-9151-4087-bc1a-c873fda961a6)
/br One thing I learned that I want to keep in mind for future labs is that unless fw01 was turned on within vSphere I couldn't access google.com. So, the fw-01 vm has to be turned on in order to access the DNS server - for now, I'm not sure if this changes now that after this lab the DNS server is through 10.0.5.5 and not 10.0.5.2. 

# DNS Manager
![image](https://github.com/user-attachments/assets/65c10b53-44a3-4ee3-b819-96ffac7b205a)
To view the DNS Settings you go to Server manager, DNS in the sidebar, right click your DNS server, click DNS Manager, and then you can view and edit that server's properties.

# IPv4 Properties
![image](https://github.com/user-attachments/assets/04a1f5d4-5dca-40aa-9a8a-acf957033e48)
One of the ways to view or edit the ipv4 properties you go to control panel, network and sharing center, network connections, right click ethernet0, in the ethernet properties popup window navigate to ipv4 and double click to get to ipv4 properties. 

# Reverse Lookup Zone
![image](https://github.com/user-attachments/assets/4460e668-ae6d-4b29-baa9-5bf3ef790a95)
I learned that when you add a host, you automatically can resolve a host by its hostname. But you can't automatically do the reverse and resolve a hostname by a host IP, so you create a reverse lookup zone. To create this, you right-click the reverse lookup zones folder under the DNs server you're using. Then you click new zone, input the network ID you want to add, and then add the hostname, FQDN, and Ip address for the host.

# Checking that everything works
![image](https://github.com/user-attachments/assets/6221593a-384b-479d-ae2b-35b61ecf2bce)

![image](https://github.com/user-attachments/assets/00b90963-b2f1-4c2e-bc39-02d488361ead)

hell yeah
# Problems I had with the lab
![image](https://github.com/user-attachments/assets/402211eb-d62a-4eb4-897d-1a72160cf6ec)
![image](https://github.com/user-attachments/assets/9033a06f-3d9a-4dce-bd48-83347c221cf8)
A problem that I ran into is that it won't let me change my network to be discoverable. 

# Terms to remember
* DSRM: Directory Services Restore Mode
* Domain Admins have power over an Active Directory domain
* Local Admins have power over an installed OS and not in the AD. 

# Save for later
![image](https://github.com/user-attachments/assets/cc0a91cd-af78-4669-8fcb-ef65d6336abf)
![image](https://github.com/user-attachments/assets/f4b5f1c2-eccb-4a5a-bb20-bc9f8a33d2f8)
I saved both of these screenshots for future reference in case I did something wrong with configuration.
![image](https://github.com/user-attachments/assets/51a593ac-fb5f-4b1f-83a4-19e372a437f7)
My log-in
