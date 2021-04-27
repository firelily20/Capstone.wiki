_This page will explain steps taken to rectify some feedback that the professors had given._

## Finished Issues
### Change Background
Various professors had mentioned that the background was a bit too colorful. There were parts and bits of the background that would clash with the desktop icons. To change this, Lily had created a few ChampOS images to be used as the background.

1. Copy new background image to Cubic chroot environment.
2. Rename and replace "default_background.jpg" with the new background image.

### Snapshot Error with Shutter
There was a professor that was found to have an error with Shutter. When they attempted to take a screenshot, an error message would pop up. After a few failed attempts of replicating the error, I was finally able to do it. The source of this error was due to a command I had run when creating the ISO. After googling the error, it was found that Shutter had to be installed after the installation of the OS for it to be fully functional. Our solution was to install Flameshot instead.
1. [Guide to installign Flameshot](https://github.com/firelily20/Capstone/wiki/Flameshot)

### RDP Issue
There was a mention of a professor being unable to RDP into a machine. They had mentioned that they were able to connect to the VPN, but weren't able to RDP into any of the workstations. I had found this really concerning and deep-dived into it. I sadly wasn't able to replicate this problem. I had no issues with connecting to any of the workstations on the cyber.local network. 

## Unfinished/In Progress Issues

* Updated the sources.list
* Enabling/Editing Firewall
* VPN GUI??

