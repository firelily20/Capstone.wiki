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
> Most of the time a simple install command will work - _sudo apt-get install -y [applciation name]_ <br>
> if you need to add a repository - _sudo add-apt-repository [repository name]_ <br>
