# Overview
In this lab we configured our dhcp server and added it to our DNS server. We also learned how to remotely access our dhcp server from our workstation and different linux commands we could run under that ssh. 

***

# Troubleshooting
![image](https://github.com/user-attachments/assets/a2a44449-8532-4518-a46e-b2e1234d7de7)
In the first part of the lab I kept getting the error: "failed to restart network.service unit network.service not found" after trying to do "[root@dhcp01-emma ~]# systemctl restart network". I did control-alt-delete and re-signed-into the server and tried to run the command again and it still didn’t work so I did some research and tried “systemctl restart NetworkManager” and that went through without an error. Then my ifconfig showed updated information so I assume that the command worked. 

# New commands (I ran into throughout this lab)
Some of these were review from previously working with Kali in SEC-110 but I wanted to keep a cohesive list for studying purposes so they were listed here
* Useradd emma (adds the user emma)
* Passwd (changes password for that user)
* Usermod -aG wheel emma (adds the user emma to the group wheel)
* In SSH [emma@dhcp01-emma ~]$
> *  Pwd (shows the present working directory)
> *  Cd /home (change directory to home)
> * Cd .. (moves you up to the parent directory)
> * Ls -l (lists the long list)
> * Man hier (show the manual page indicating what each directory in the file hierarchy is used for)
> * Cd ~ (shortcut to get to the home directory)
> * Mkdir (makes a folder/directory)
> * Sudo yum install tree (installs tree)
> * Groups (shows the users and what groups they belong to)
> * Sudo -i (makes you the root user for a period of time until you exit out of it)
> * Ls -la (shows you the hidden files in a directory)

# New commands from research 
* mv (renames or moves a file; renames by moving the files contents into a different file, technically renaming the file (if I remember correctly.)
* rm (removes/deletes a file or directory)
* grep (it looks for a string in a given output) (i.e if you wanted to see if you could find a potential one of those typo password leaks you could grep for "sudp" in the history file. 
* cmp (check if files are identical)
* ps (displays your active processes)

![image](https://github.com/user-attachments/assets/7aeae223-d3a2-4317-b653-0b78b4464954)
![image](https://github.com/user-attachments/assets/518dc2b9-03f0-4b73-9b00-96017f1af701)
![image](https://github.com/user-attachments/assets/940fb67c-9cf5-4e18-87cb-8fa35eff016e)
![image](https://github.com/user-attachments/assets/c62774cf-7f75-4efa-9f1f-338d35dcfc16)

# Configuration of the dhcp server
![image](https://github.com/user-attachments/assets/97242264-e91c-4532-bdff-1ebd45c17dd6)
I'm saving this image in case I need to troubleshoot later.
