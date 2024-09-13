## Main Overview 


## Further Explanation on Specific Lab Details 


## Important Code 


## Troubleshooting / Problems that Occurred During Lab 
I ran into no real problems when completing this lab, it seemed pretty straightforward for the most part and no issues occurred while completing.

## External Sites Used 
[Bash History](https://www.infosecinstitute.com/resources/mitre-attck/mitre-attck-vulnerability-spotlight-bash-history/)

ifconfig - check if IP address is assigned (if you see an ipv4 address then it is if not then it is not 
nmtui - edit a connection 
ens192 is device name 
change ipv4 from automatic to manual 
Show configuration 
after addresses put the given ip address AND include the subnet mask in this lab we are doing a 255.255.255.0 address so our address would be 10.0.5.3/24
Enter gateway 
enter DNS
enter domain controller of jeffrey.local
make sure there is an x next to automatically connect before leaving addressing page 
Click ok -> back -> set system hostname 
enter hostname -> ok -> ok -> quit
clear
Do another ifconfig and if you have an ip address now then your good, if not type in systemctl restart network 
To get your new hostname to show up type exit and relog in 

To add a priveladged user type useradd (name)
make password 
usermod -aG wheel jeffrey 
exit and you can now login in as your newly added priveladged user 

To add dhcp01 as to the A and PTR records for ad01 go into DNS manager in your ad01 vm 
go into jeffrey.local 
right click and click on new host (A or AAAA) and then put in the ip address and hostname 