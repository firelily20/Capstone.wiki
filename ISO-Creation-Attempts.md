_This page will explain the attempts made to create an ISO in Sprint 2._

## Why Do We Need To Create an ISO
As requested by our clients, they were looking for a way for students to stand up a machine, either by using VMWare or Live Boot USB, to do school work on. The original intent was to create a master VM, but it was decided that that might be too large and it would be better to create an ISO. An ISO would allow students to put create a virtual machine, or live boot USB, and or install it on a computer if they desired. 

## What Application To Use: 
_Using Lily's research, we were given a few options to try. The research can be found [here](https://github.com/firelily20/Capstone/wiki/Converting-the-OS-to-an-ISO-(and-onto-a-USB))_

### Clonezilla
Installed Clonezilla on to a Linux VM. 
1. Download Clonezilla to the VM using the following link. (https://clonezilla.org/downloads.php)
2. Add Tuxboot repository - _sudo apt-add-repository ppa:thomas.tsai/ubuntu-tuxboot_
3. Update system - _sudo apt-get update_
4. Installing Tuxboot - _sudo apt-get install tuxboot_
5. Attempted to run Clonezilla. 
Notes:
* Clonezilla did not start initially. 
* After re-running the install steps, Zlonezilal worked. 
* Ended up not being the tool we wanted. 
* Documentation was a bit dated.

### ISO Master
Installed ISO Mater on to a Linux VM. 
1. Installing ISOMaster - _sudo apt-get install isomaster_
2. Launched ISO Master via GUI
3. Opened up the ISO file of Linux Mint

Notes: 
* Was able to move around the ISO like it was a file system.
* Hard to install other pakcages. 
* Likely best to be used as a last resort. 