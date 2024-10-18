## Main Overview - 
In this lab we started off by configuring an all new web01 machine which is a new Linux based machine that we will be running our web server off of. We had to configure the machine like we have been doing with all other machines setting hostnames, network configurations, adding users, etc. Then we downloaded Apache and started to do stuff with the web server. The last step of the lab other then messing with the web server code was to join the domain on the Linux based system. 

## Problems that Occurred - 
There ended up being two main problems that I came across throughout the duration of the lab 
1. There was no VM 
* I ended up starting the lab the day in which is was assigned to us and when I went through the lab documentation it talked about us configuring a new web server and such yet when I went onto Vcenter there ended up being no new machine in our list of VMs, the machine ended up showing up a day late so it was physically impossible when I first started 
2. Whenever I put the realm join --user=jeffrey.hill-adm@jeffrey.local jeffrey.local command instead of it working I would always get the error message KDC reply did not match expectations 
* I kept on looking for a solution for this because everywhere I went kept on going on about this error meaning differences in timezones and solutions related to stuff like that but the way I ended up fixing this issue was actually just using a new strand of commands. 
* Instead of using the command _Install realmd samba samba-common oddjob oddjob-mkhomedir sssd_ and _realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local_ I ended up using the commands _dnf install realmd sssd sssd-tools samba samba-common-tools adcli_ and _realm join yourname.local -U Administrator_
* It took me a while to figure this out but it ended up fixing the issues in the end 

## How to Download and Run Apache -
1. While in sudo su or sudo -i run the command yum install httpd 
2. Run the command firewall-cmd --permanent --add-service=http and firewall-cmd --permanent --add-service=https
3. Run the command firewall-cmd --reload
4. To verify your firewall settings you can run firewall-cmd --list-all
5. To enable httpd run systemctl enable httpd and systemctl start httpd
6. To assure they are running run the command systemctl status httpd 
7. Now you should be able to Access you web server 
8. To remove the welcome.conf file you can run the command rm /etc/httpd/conf.d/welcome.conf
9. If you wanted to create your own index.html welcome message you can go into the right directory using cd /var/www/html/ and then run the command nano index.html
10. Once you are nano'd into index.html you can make whatever welcome message you would like
11. To verify the changes you have made you can run the command systemctl restart httpd
###How to install PHP - 
12. Run the command yum install php php-mysqlnd -y 
13 go into the html directory with cd /var/www/html/ and then nano into index.php
14. While nano'd in you can make whatever code you want outputted 
15. When done writing code just run the command systemctl restart httpd and you should now be able to access you php index 

## How to Domain Join -
1. Make sure everything is updated with apt update and apt upgrade 
2. Run the command apt install realmd samba samba-common-bin sssd adcli
3. Run the command realm discover jeffrey.local to make sure you can see the domain 
4. If you can see the command you can run the command realm join jeffrey.local -U Administrator
5. Put in the Admin Password and once done run the command realm list to make sure everything worked correctly
6. If everything is good you should be fine to log off the machine 
