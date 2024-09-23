
sudo chmod 640 /marketing/newproducts.txt

# File Permissions 

## Making Groups, Directories, and Adding Users 
**Groups** - sudo groupadd (Group Name) \
**Directories** - mkdir (Directory Name) \
**Users** - sudo useradd (Name of User) 

## Making Passwords for Users/adding Users to Group 
**Making Passwords** - sudo passwd (Name of User) \
**Adding User to Group** - sudo usermod -aG (Group Name) (Name of User) 

## Making and Changing Ownership of a File 
**Create a File** - sudo touch (File name and which directory you are putting it in) \
**Setting a group ownership** - sudo chown :(Group) (File you are setting the group ownership on) \
**Changing User Owner** - sudo chown (Name of User) ((File you are setting changing the ownership of) 

## How to Adjust the rwx Directory 
If you have a specific file you are trying to adjust permissions on you would use \
sudo chmod (1-7, 1-7, 1-7) (file/Directory you are adjusting) \
r = 4 \
w = 2 \
x = 1 \
So if we look at this Linux File Permissions Lab they wanted Fred to have complete authority over /marketing/newproducts.txt, the rest of the marketing group to see but not edit the document, and everyone else has no access. \
For this we would do sudo chmod 740 /marketing/newproducts.txt \
The seven makes it so that Fred can read, write, and modify the file, the 4 means the marketing group can only read, and the 0 means everyone else can't do anything. 