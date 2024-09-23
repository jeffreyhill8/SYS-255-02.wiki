sudo useradd Fred 
groupadd marketing 
usermod -aG Marketing Bob 
sudo touch ~/marketing/newproducts.txt
sudo chown :Marketing ~/marketing/newproducts.txt
# Set permissions: owner can read/write, group can read, others have no access
sudo chmod 640 /marketing/newproducts.txt
mkdir ~/management # Ensure the directory exists
touch ~/management/bobreview.txt
chown :Management ~/management/bobreview.txt

## Making Groups, Directories, and Adding Users 
Groups - groupadd (Group Name) 
Directories - mkdir (Directory Name) 
Users - useradd (Name of User) 

