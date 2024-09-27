# Overview
In this lab I learned how to check which user permissions directories and files have. How to add groups, add people to groups, change permissions based on groups, and overall edit Linux file permissions. 

## Reflection
One thing I had a tough time with this lab was remembering which directory I was in. As a result I added things in wrong places and had to move directories. Another thing I was confused about was what the assignment was asking for. I wasn't sure if the directories were meant to be accessed by root or not. I ultimately just made the decisions that made the most sense for me and hope that that would be correct in the real world application.

***

# Lab specifics
## Linux File Permissions: what do those letters mean?!
![image](https://github.com/user-attachments/assets/dd768341-caca-4b13-bc6e-86ca4e2fd7b3)
[Source](https://miro.medium.com/v2/resize:fit:660/0*5FgkfJtRbgCQIJuk.png) I found this easy to understand source in the beginning of the lab to make sense of the permissions for me. 
## I did a whoopsie and my DHCP server was on administrator/EMMA, so we’re going to see if we can move it over to emma.sullivan-adm.
* PuTTY was already installed on emma.sullivan-adm
* And I could sign in as the emma user I was previously
* All of my configuration files are accessible from emma.sullivan-adm, so I’ll continue working here. If I have a problem I will try to fix that when it comes up.
* LOL duh, it’s because I’m accessing it remotely anyway.
## Add new users
* In emma@dhcp01-emma from wks01: 
> * Useradd bob
> * Passwd bob 
> * Useradd alice
> * Passwd alice
> * Useradd fred
> * Passwd fred
## Create a group
* Groupadd accounting
* Groupadd management
## Add people to groups
* Usermod -aG accounting fred
* Usermod -aG accounting bob
* Usermod -aG management alice
## Make those directories
* Mkdir /accounting
* Mkdir /management
## Switch user 
* Su - alice
## Change the group of the directory
* Chgrp accounting /accounting
* Chgrp management /management
## Change ownership of a file
* chown alice ~/management/bobreview.txt
* chown fred ~/marketing/newproducts.txt
## Change Permissions
* Chmod
> * Who?
> > * u: owner
> > * g: group
> > * o: others
> > * a: all
> * adding or taking away permissions?
> > * +: adding
> > * -: subtracting
> * permissions
> > * r: read
> > * w: write
> > * x: execute
* put it all together: chmod u+rw ~/marketing/newproducts.txt (this adds the read and write priviledges to the owner of the file)


***
# Solving the lab
1. Only the marketing group should have access to a file you create called /marketing/newproducts.txt
> * If only the marketing group is going to have access I need to remove access from the others. So I want to remove RWX from others
> > * Chmod g+x newproducts.txt
> > * Chmod o-r newproducts.txt
> > * Chmod u+x
2. Bob and Fred should be able to see newproducts.txt, but only Fred should be able to modify the file
> * I’m going to make Fred the owner of the file and give him write permissions
> > * Chown fred newproducts.txt
> > * Chmod u+rwx
3. Alice is the manager.  The new file, ~/management/bobreview.txt should only be accessible to Alice and the management group
> * Since Alice is the manager I'm going to make her the owner of the file. Then I'm going to give the owner and the management group rwx permissions and remove permissions from everyone else.
> > * chown alice ~/management/bobreview.txt
> > * Chmod o-rwx bobreview.txt
> > * Chmod g+rwx
