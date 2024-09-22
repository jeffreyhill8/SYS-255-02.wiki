## Main Overview 
Throughout this lab we had to do DHCP configurations inside of our dhcp01 machines. To do this we had to SSH into the dhcp01 machine using our ad01 machine, we did this through either PowerShell or putty. Once we were into the machine we installed DHCP services, configured these services to the proper IP addresses and subnet masks, as well as tested functionality. We configured the firewall to allow DHCP requests onto the networks machine and got the wks01 machine to connect to the network via DHCP and we even were able to find the DHCP log files stating the connection was a success. The last thing the lab had us go over included doing a wireshark capture where we released as well as renewed the ip configuration on our wks01 machines and were able to study the packets released through this process. 

## Code Used 
sudo = raises our privileges \
cat = writes specified file to the screen \
| = Called '=pipe', & sends the output of the previous command to the next command \
grep = A command-line utility for searching plaintext datasets for lines that match a regular expression. 

## Troubleshooting / Problems that Occurred During Lab
The place where this lab showed the most problems to me was the installing DHCP services onto my virtual machine, I continuously tried the code given to me _sudo yum install dhcp_ but whenever I sent this it would always result in "No match for argument: dhcp" I continued with problems with this until I reread one of the first things in the lab stating that this lab was previously done in CentOS and even though Cent and Rocky are very similar there are some minor differences between the two. One of these differences just so happened to be the installation of dhcp servers. Once I finally got to the point of where I downloaded the dhcp service I then needed to configure these services, with this I also had a little trouble. After writing out all of the configuration for the dhcp whenever I would run _systemctl start dhcpd_ I would end up getting an error stating "Job for dhcpd.service failed because the control process exited with error code." I checked my typing thoroughly and everything seemed correct but I just deleted everything and rewrote it and it worked from there. This ended up wasting a little time but in all it got situated quite quickly. The last and probably biggest problem I ran into when doing this lab was during the process of trying to find the DHCP logs after connecting my wks01 system to DHCP. Whenever I would run _sudo cat /var/log/messages | grep wks01-jeffrey_ I would always end up getting an error message saying that there is no files or directory under that description. I looked through all the different directories on the machine and none of them ended up having the DHCP logs. I continued trying different things with my system until I finally got it to work by install _sudo yum install rsyslog_ then releasing and renewing my DHCP on my wks01. Once I did this there was now a /var/log/messages file where when I grepped into it gave the right output. This lab did give me quite a few issues but I do feel like these issues helped me learn a lot more about Linux and how to really traverse through it as well as really learn many of the different incredibly useful commands that I will need to know later. 

## Other Items Related to DHCP 
###DHCP Acknowledgment (ACK) Messages - 
After the client sends a DHCP Request, the server replies with a DHCP Acknowledgment message. This packet confirms that the client can use the IP address offered. \
In wireshark it uses message type ACK, uses lease time to show how lo9ng the IP address is valid, and it identifies the server IP address and confirms where the lease is from. \
### DHCP NAK (Negative Acknowledgment) Messages - 
If a client requests an IP address that is no longer valid or not recognized, the server can respond with a DHCP NAK. This tells the client to restart the DHCP process. \
In wireshark it uses a message type NAK, and identifies the IP address of the client making the request \
### DHCP Inform Messages -
Clients may send a DHCP inform message to obtain additional configuration parameters without requesting an IP address. This is often used for clients already configured with a static IP. \
In wireshark it uses a message type inform and requests configuration parameters that the client wants

## External Sites Used 
[VI](https://www.computerhope.com/unix/uvi.htm) \
[DHCP](https://en.wikipedia.org/wiki/Dynamic_Host_Configuration_Protocol) \
[Rocky Linux 8.6](https://docs.rockylinux.org/guides/8_6_installation/) 