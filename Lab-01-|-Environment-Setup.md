## Main Overview 
Lab 01 has us configuring a PfSense firewall as well as set up our wks01 Windows 10 virtual machine. It has us configuring WAN and LAN networks, inputting ip addresses, subnet masks, and upstream gateways and also check connectivity to the internet for all machines used. 

## Code Used 
**whoami** - Displays current username and computer being used \
**hostname** - Displays hostname of computer \
**ping** - Command used to test if a specific targeted device is reachable and how long it takes to reach it \
**ipconfig /all** - Displays detailed information on the network adapters within your computer \
**-n 1** - Can be used after the ping command to shorten the amount of requests needed to however many you'd like, allows for less time to be wasted and less nonsense on the screen. 

## Notes Past Lab Instruction 
To modify VM settings on Vsphere click on Actions and then Edit Settings, this allows you to wire your network adapters to your liking and make sure everything is configured correctly.

## Importing Terms Needed for Later 
**What makes a upstream gateway different then a normal default gateway?**

## External Sites used 
[OPNsense] (https://docs.opnsense.org/manual/gateways.html)
What makes an upstream gateway an upstream gateway is the fact that it is marked favorable during the selection of default gateways. During selection of a default gateways the algorithm will always sort upstream gateways higher and will use it next. 
