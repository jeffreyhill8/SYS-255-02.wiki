## Main Overview - 
This help desk ticket is all about your previously created Linux based DHCP server has gone down and it was critical that a new one was created on your new windows server to replace it. We had to create proper roles and features for the both the AD and FS machines using your domain controller. Once you have FS01 as a DHCP server you had to configure the DHCP scope that the DHCP Server would be using. 

## Problems That Occurred -
There were no real big problems that occurred in this lab, everything went off without a hitch for the most part.

## Steps On Creating a DHCP server in windows rather than linux - 
1. Go into server manager and into add roles and features 
2. Click next until you are at server selection and choose the server that you want to become your DHCP server 
3. For server Roles select DHCP Server
4. For features you want to select Remote Server Administration Tools -> Role Administration Tools -> [Tools] DHCP Server Tools and click add features 
5. Click next until you get to confirmation and you can click install 
### You now have the DHCP Role installed onto your Server!!!
6. You should now see a yellow notification in the top left of your server manager dashboard, click it and press complete DHCP configuration 
7. Click next until you are on the authorization page and click commit, once in summary click close
8. Now you can open DHCP management console to configure your scopes (You may need to install remote administration tools -> DHCP on your AD machine to see the DHCP management on you AD02 machine) 
### Now you are onto creating your scope 
9. Once in the DHCP management console enter your FS01 machine as the server you are configuring 
10. Right click IPv4 and select New Scope... 
11. Give it a name, select next, and then input the ip range you would like to use, in the case for this network we used 10.0.5.150 - 10.0.5.175 with a /24 subnet address 
12. Click Next, if you have addresses you want to exclude add them here if not click next again, set lease duration and press Next 
13. Make sure yes is selected and press next again, input Default gateway and press next twice and then make sure it say yes to activating the scope now and press next until finally pressing Finish 
14. All you have to do now is change the computers you want to have DHCP addresses away from static and everything should function how they are supposed to. 