## Main Overview 
In this lab we were able to accomplish a lot, we started off with the configuration of a new machine being our FS01 machines. We took everything we used in the past labs to do this and set everything up correctly. From there we made the FS01 machine into a server using our AD02 machine, made a new OU structure with a new group and a couple of new users. And used RSAT to add to FS01, we did a lot with server management in FS01 until lastly making a new GPO mapping the S drive to \\FS01\sales and allowing it to be seen by those in the sales-users group. 

## Troubleshooting / Problems That Occurred 
For this particular lab I ended up running into three main issues as I went through it which costed me some time - 
1. Adding my FS01 machine into my jeffrey.local domain 
* Whenever I would enter the information needed to enter the domain in sconfig no matter if the information was correct or wrong I would get the error "The specified domain either does not exist or could not be contacted" 
* After a Little while looking at this I realized I never changed the network adapter to be LAN rather then LAN and that is what my problems were coming from 
2. When adding FS01-jeffrey as a server in server manager is would state its online but unreachable so I could not get a connection within my AD02 machine 
* For this problem I don't exactly know why it was not working to begin with, everything was setup correctly and there seemed to be no errors in configuration 
* The only notable thing I did to fix this was I disabled and reenabled remote management on my FS01 machine and when I went back into AD02 it just worked 
3. While making the group policy mapping S drive with FS01\sales it wasn't showing up 
* This was a rather easy fix, all I did was accidentally made the GPO in the wrong OU 

## How to Create Group Policy to Map the S:\ drive to the \\FS01\Sales share for users in Sales-Users Group 
1. Go into Group Policy Management 
2. Go to the OU you wanna create the GPO in, for this lab it would be our newly created SYS255 OU, right click the OU and select "Create a GPO in this domain, and Link it here" 
3. Name the GPO whatever you would like 
4. Right click on the newly created GPO 
5. go to User Configuration -> Preferences -> Windows Settings -> Drive Maps 
6. Right click on right panel and click New -> Mapped Drive 
7. Change action to Create, Drive Letter: to S:, and Change Location to \\FS01\Sales
8. Click Common tab and check the box for item-level targeting 
9. Click Targeting button and select New item -> security groups and specify the group name to Sales-Users to make sure only those in the sales-users group will have this GPO activated for them 
10. Apply the GPO and close everything 
11. Go into your account the GPO should be activated for and type gpupdate /force into command prompt and everything should be good and set. 
