_This page will explain all of the processes used to clean up/edit the user interface of ChampOS_

## Editing the Desktop Background
1. Decide on a background image.
2. Move/Copy the image to the Linux VM with Cubic installed. 
3. Edit the existing ChampOS iso and get to the chroot environment terminal.
4. Copy the image to "/usr/share/backgrounds/linuxmint"
5. Rename the new picture to "default_background.jpg"

## Adding Applications to the ISO
1. Get to the chroot terminal. 
2. Depending on the application there are different steps. 
> **Basic Install Application** <br>
> Follow the steps from the application install page on our GitHub. <br>
> 1. Most of the time a simple install command will work - _sudo apt-get install -y [applciation name]_ <br>
> 2. If you need to add a repository - _sudo add-apt-repository [repository name]_ <br>

> **Install Application that has a .deb file** <br>
> 1. Create a new folder within the chroot environment _sudo mkdir [folder name]_. I choose "/tmp/files"
> 2. Copy files over to the Linux VM
> 3. Copy files to the new directory by dragging the files over the Cubic terminal <br>
> 4. Follow steps like a regular install of a .deb file

## Adding the Desktop Icons for the Applications
1. Collect all of the Desktop Icons into one folder on the host Linux VM
2. Create the "/etc/skel" folder in the Cubic terminal.
3. Navigate to the new folder. 
4. Copy over the Dekstop Icons from the host Linux VM to the folder. 

## Adding Custom Files To The Desktop
1. Collect all of the file into one folder on the host Linux VM
2. Navigate to the "/etc/skel" folder in the Cubic terminal.
4. Copy over the files from the host Linux VM to the folder. 

## Notes: 
* The "/etc/skel" folder is not created by default. Anything in this folder will be added to the desktop of all new users.
* Some Desktop Icons needed to be given the execute permissions - _sudo chmod u+x [file]_

