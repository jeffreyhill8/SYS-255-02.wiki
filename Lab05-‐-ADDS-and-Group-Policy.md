First do all of the Cabling and set Network Configuration for FW01
Make two network adapters for FW01 machine with network adapter 1 be the WAN and network adapter 2 be the LAN 
For all of your other machines change the network adapter to LAN rather than WAN 

Look at the Mac addresses you have assigned for you network adapters and go into assign interfaces 
Make sure em0 is linked to WAN Mac address and em1 is linked to LAN Mac address 

Initial Device Configuration

For FW01 Machine
Go into set interface IP address 
Select WAN first 
Put in given IP address, Subnet mask, and upstream Gateway 

Go into set interface IP address again 
Select LAN now 
Put in your LAN network address and Subnet address (For LAN you don't need an Upstream gateway) 

FW01 Should be nicely configured 

For WKS01 Machine

Set hostname and Computer name for PC 
Changing Computer Name - 
File Explorer/Right Click on this PC/Click Properties/Change Settings/Click Change next to rename computer/Change to wks01-jeffrey
