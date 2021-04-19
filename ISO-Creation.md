_This page will explain the process needed to be able to create an ISO using Cubic_ <br>

## ISO Creation Tool: Cubic
It was decided that the tool to use was Cubic, while the backup tool would be ISO Master. The reason that Cubic was chosen over ISO Master was due it being more feature-rich and was easier to use. Packages were easier to install and the GUI was much cleaner than that of ISO Master. ISO Master is still a good application, hence why it was chosen as a backup.

## Installing Cubic: 
I had installed Cubic using the following guide: (https://www.linuxuprising.com/2018/07/how-to-customize-ubuntu-or-linux-mint.html)
1. Adding the Cubic repository - _sudo add-apt-repository ppa:cubic-wizard/release_
2. Update the system. - _sudo apt update_
3. Install Cubic - _sudo apt install cubic_
4. Launch Cubic via GUI (Lookup Cubic in search) / Launch Cubic via terminal (_sudo cubic_)

## Creating ISO
1. Opened up Linux ISO image
2. Set the name of our new ISO to "champos.iso"
3. Create a new object
4. Edit the ISO using the chroot environment terminal.
> This terminal is like any other terminal. 
> Allows us to use the internet connection from the local VM as a way to install packages and run commands.
5. When you are done editing the ISO, select the default kernel. 
6. Select which packages you wish to not have installed. 
7. Click Next
8. ISO generation should start.
9. After it finishes, copy the ISO from the VM to your host machine. 
