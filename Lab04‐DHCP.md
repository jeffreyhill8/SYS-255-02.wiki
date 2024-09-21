## Main Overview 

## Code Used 

## Troubleshooting / Problems that Occurred During Lab
The place where this lab showed the most problems to me was the installing DHCP services onto my virtual machine, I continuously tried the code given to me _sudo yum instasll dhcp_ but whenever I sent this it would always result in "No match for argument: dhcp" I continued with problems with this until I reread one of the first things in the lab stating that this lab was previously done in CentOS and even though Cent and Rocky are very similar there are some minor differences between the two. One of these differences just so happened to be the installation of dhcp servers. Once I finally got to the point of where I downloaded the dhcp service I then needed to configure these services, with this I also had a little trouble. After writing out all of the configuration for the dhcp whenever I would run _systemctl start dhcpd_ I would end up getting an error stating "Job for dhcpd.service failed because the control process exited with error code." I checked my typing thoroughly and everything seemed correct but I just deleted everything and rewrote it and it worked from there. This ended up wasting a little time but in all it got situated quite quickly. 

## Important Terms Needed for Later 

## External Sites Used 