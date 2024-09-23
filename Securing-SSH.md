## How to Disable SSH root user access to dhcp01 
In order to disable SSH root user access in dhcp01 you can follow these steps - 
1. Enter the Machine 
2. Run the command _sudo nano /etc/ssh/sshd_config_
3. Find the line in the configuration that says PermitRootLogin yes 
4. Change PermitRootLogin yes to PermitRootLogin no 
5. Save nano 
6. Run sudo systemctl restart sshd 

