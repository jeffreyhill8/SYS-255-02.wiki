## Main Overview 
This lab took a deep dive into the creation of our ad01 machines where we had to get it connected to our firewalls network that we had previously setup. After connected to the network we then had to do a lot of DNS configuration inside of server manager creating a domain, making new accounts and making sure all of our configuration settings and DNS is all set up between systems and accounts. We then added our wks01 to our newly created domain, tested full connectivity and finished up the lab. 

## Code Used 
**nslookup** - The Nslookup command is used to find information about a domain name or IP address 

## Troubleshooting / Problems that Occurred during lab 
Overall I did not have an abundance of issues when relating to this lab. The only real issue I ran into while doing this lab ended up being towards the beginning of the lab. When I originally did the start of getting into my ad machine and set all the network settings I did everything correctly except I thought I was missing something so I ended up resetting my machine and doing it all over again. This time however I never ended up changing the network adapter from WAN to LAN so when I put in all the network addresses and everything it refused to actually connect me to the internet. I ended up spending like 20-30 minutes troubleshooting this issue until I eventually noticed the stupid mistake I had made. 

## Important Terms Needed for Later 
**Difference between local administrator and domain administrator** - Domain admins have power over everything within an AD domain, whereas Local Admins have power over everything within a singular installed OS and **NOT** within AD \
**Server Manager** - A windows server management console that helps IT professionals manage and provision windows-based servers, its an easy way to begin configuration changes. \
**Active Directory Users and Computers** - Displays lots of user/domain related information about your system

## External Sites Used 
[DNS Zones](https://en.wikipedia.org/wiki/DNS_zone)