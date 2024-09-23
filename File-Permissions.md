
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
