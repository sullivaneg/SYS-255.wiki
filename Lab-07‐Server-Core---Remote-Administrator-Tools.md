# Overview
In this lab we set up the FS01 server and connected it to the emma domain. Then we connected FS01 to ad02's Active Directory so that we could access it remotely. 
# Troubleshooting 
* I had trouble connecting the FS01 to the emma domain. Following the lab screenshots I should have been able to just say emma for domain but I had to specify emma.local to connect it. 

***
# Lab Specifics
## RSAT
* Server Manager Dashboard -> add roles and features
* Apply it to the ad02-emma.emma.local server
* Drop down RSAT
* Check file services tools
* Drop down file services tools and check file server resource manager tools

***
# Deliverable #5 Group Policy
Goal: Research and Create a Group Policy to Map the S:\ drive to the \\FS01\Sales share for all users in the the Sales-Users group, and then document this process in your tech-journal. 
Source I used: 
* https://woshub.com/map-network-drives-shared-folders-gpo/
* Perplexity.ai for clarifying questions
## Steps I took
* Go to group policy Management under tools in Active Directory
* Forest: emma.local -> Domains -> emma.local -> Group Policy Objects -> New Group policy object
* Right click on your new policy (mine is named “New Group Policy Object” because it wouldn't let me change the name) click edit
> * Go to user configuration, preferences, Window Settings, Drive Maps
> > * Right click, new, mapped drive
* Action: Update, Location: \FS01\Sales, Reconnect, Label as: Sales Sharing, Drive Letter: S:
* Go to common tab and turn on Run in logged on users’s security context and Item-level Targeting
> * Go to the targeting tab:
> > * New Item, Security Group: Group: Sales-Users
* Back in the group policy management right click users and link my GPO. 
* I also added the Sales-Users group to the security GPO settings, not sure if I had to do this but we did that for the last lab. 
* My computer finally let me rename my group policy lol. It’s named Sales-Sharing
* So I did all this but I didn’t map a drive to a specific folder. 
> * File explorer, My PC, Map network drive, S: to \\FS01\Sales
* I didn’t have access for some reason, I added myself to the Sales-Group for a second. I didn't have to do this I realized later, my trouble was with TYPOS!
* I made a mistake when I first set up the Drive Map and I did FS01\Sales instead of FS01-Emma\Sales and I also forgot to do two back slashes at the beginning


![image](https://github.com/user-attachments/assets/53b92608-bb83-457a-9e7b-214a5c81ce1f)
