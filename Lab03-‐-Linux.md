## Main Overview 
Lab03 - Linux goes into the configuration of you dhcp01 VM which is running RockyOS. Throughout this lab you start with configuring the network address as well as hostname of your Linux system followed by making a privileged user account with the correct permissions. From there you add the DNS configurations so that all of your VMs are able to properly ping each other and the lab later has you remote into your new dhcp01 VM from within your ad01 VM. While inside it talks about many different commands you have in your disposal and goes a bit more deeply into bash.history until you finally get to the completion of the lab. 

## Further Explanation on Specific Lab Details 
### Adding Network Configuration and Hostname 
1. ifconfig (check if you have an IP address assigned to you) 
2. nmtui (Brings you to a page to edit connections) 
3. Click on _ens192_ 
4. Change IPv4 from automatic to manual 
5. Enter show configuration 
6. While in show configuration you can enter your IP address, gateway, DNS, as well as add the VM onto your domain (When putting in your IP address make sure to add the subnet mask afterwards, since we are using a 255.255.255.0 address put in /24 after your IP address) 
7. Make sure there is an X next to automatically connect before leaving addressing page 
8. Click ok -> back -> set system hostname 
9. Once in set system hostname you can enter your preferred hostname before quitting out of nmtui
10. To get everything to show up you might need to type exit and relog into your account 

### Adding a Privileged User 
1. Type _useradd (name of user)_ 
2. Make Password for user 
3. Type _usermod -aG wheel (name of user)_ {This adds greater privileges to the account) 
4. Type _exit_ and you can now login as your newly added privileged user

### DNS Configuration 
1. Go into DNS manager in your ad01 VM 
2. go into the jeffrey.local section of DNS manager 
3. Right click and click on new host (A or AAAA) 
4. Put in the ip address and hostname of your dhcp01 VM 

## Important Code 
**pwd** - Show the present working directory \
**cd /home** - Navigate up to the /home directory and list the contents \
**ls** - List contents of directory \
**ls -l** - Long listing files and directories \
** cd ~ ** - shortcut to go home \
**SSH** - Remote into another system \
**cat /dev/null > ~/.bash_histoy** - Clears bash.history \
**Bash_history** - Shows past used commands 

## Troubleshooting / Problems that Occurred During Lab 
I ran into no real problems when completing this lab, it seemed pretty straightforward for the most part and no issues occurred while completing.

## External Sites Used 
[Bash History](https://www.infosecinstitute.com/resources/mitre-attck/mitre-attck-vulnerability-spotlight-bash-history/)