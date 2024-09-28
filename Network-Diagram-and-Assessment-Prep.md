# [Network Diagram ](https://drive.google.com/file/d/1vNh86uQT0g647FzY72Lgz654iLlQsMWr/view?usp=sharing)

## First do all of the Cabling and set Network Configuration for FW01
Make two network adapters for FW01 machine with network adapter 1 be the WAN and network adapter 2 be the LAN \
For all of your other machines change the network adapter to LAN rather than WAN 

Look at the Mac addresses you have assigned for you network adapters and go into assign interfaces \
Make sure em0 is linked to WAN Mac address and em1 is linked to LAN Mac address 

## Initial Device Configuration

### For FW01 Machine
Go into set interface IP address \
Select WAN first \
Put in given IP address, Subnet mask, and upstream Gateway 

Go into set interface IP address again \
Select LAN now \
Put in your LAN network address and Subnet address (For LAN you don't need an Upstream gateway) 

FW01 Should be nicely configured 

### For WKS01 Machine

Set hostname and Computer name for PC \
**Changing Computer Name - ** \
File Explorer/Right Click on this PC/Click Properties/Change Settings/Click Change next to rename computer/Change to wks01-jeffrey 

**Add a new administrator account -** \
Go into lusrmgr.msc \
Add user wks01-jeffrey-loc (This is a local admin account) \
Add user to administrators Group 

Restart your computer and log into this account and you should now be in the right account with the correct hostname \
Set IP address of WKS01 Machine to the given addresses 

Go Into PfSense \
Go into a web browser and type in you LAN Address \
Put in PfSense Credentials and skip through wizard options \
In System Wizard General Information For hostname put fw1-jeffrey, for domain put jeffrey.local, for primary DNS put 8.8.8.8 and for secondary DNS put 1.1.1.1 \
In System Wizard Configure WAN Interface Uncheck block private networks from entering via WAN \
**you should now have internet**

### For AD01 Machine 
Make computer name ad01-jeffrey same way that you did it with wks01 and change the Ip addresses to designated ip address with the default gateway and DNS addresses be the same as your LAN address 

### For DHCP Machine 
**Add a Privileged User** \
Type _useradd (name of user) -> make password for user -> type usermod -aG wheel (name of user)

**Adding network configuration and hostname** \
Type _nmtui_ -> Click on ens192 -> Change IPv4 from automatic to manual -> enter show configuration -> Enter IP address, gateway, DNS, and ad DHCP to domain \
Click on set system hostname -> enter preferred hostname before quitting our of nmtui 

