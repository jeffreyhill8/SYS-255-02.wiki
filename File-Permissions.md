sudo touch ~/marketing/newproducts.txt
sudo chown :Marketing ~/marketing/newproducts.txt
# Set permissions: owner can read/write, group can read, others have no access
sudo chmod 640 /marketing/newproducts.txt
mkdir ~/management # Ensure the directory exists
touch ~/management/bobreview.txt
chown :Management ~/management/bobreview.txt

# File Permissions 

## Making Groups, Directories, and Adding Users 
**Groups** - sudo groupadd (Group Name) \
**Directories** - mkdir (Directory Name) \
**Users** - sudo useradd (Name of User) 

## Making Passwords for Users/adding Users to Group 
Making Passwords - sudo passwd (Name of User) \
Adding User to Group - sudo usermod -aG (Group Name) (Name of User) 

## 
