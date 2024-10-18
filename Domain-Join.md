## Instructions on Domain Joining 
1. Make sure everything is updated with apt update and apt upgrade 
2. Run the command apt install realmd samba samba-common-bin sssd adcli
3. Run the command realm discover jeffrey.local to make sure you can see the domain 
4. If you can see the command you can run the command realm join jeffrey.local -U Administrator
5. Put in the Admin Password and once done run the command realm list to make sure everything worked correctly
6. If everything is good you should be fine to log off the machine 