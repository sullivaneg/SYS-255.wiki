# Overview
In this part of the lab we joined web01-emma to the emma.local domain using PuTTY. 
# Reflection
I got so stuck. Literally this was the email I drafted to my professor. 
![image](https://github.com/user-attachments/assets/182f671a-1b59-4db1-85b6-d502ebc927b6)
I tried everything I could find. I even ran the command verbose and read each line and looked up some of the stuff and all that yielded was "try to redo your AD" and I was determined to NOT do that. I found one source that said it was a simple fix of just putting your domain in all caps so I did that. I.e emma.sullivan@EMMA.LOCAL emma.local and sure enough that worked.
https://serverfault.com/questions/1010378/error-kdc-reply-did-not-match-expectations

***

# Linux Domain Join
I used dnf to install the dependencies. I used timedatectl to check my time settings on web01-emma and used 
* systemctl start chronyd
* systemctl enable chronyd
* chronyc sources
as part of my troubleshooting process to sync the times.
Then I signed in with my emma.sullivan-adm during the join process and after putting the domain name in caps I got in. 

***

# Random lab stuff
### Remember how to add user linux
* adduser emma
* passwd emma
* usermod -aG wheel emma

