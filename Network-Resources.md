_This page will explain the reason for including network resources and how it was accomplished in ChampOS._ 
### Cyber.Local Resources
Cyber.Local has 3 network shares that students can get access to as long as they are on the network. <br>
The 3 shares are: 
1. VMS - Pre created VM's for students 
2. ISOS - ISOS of various OS's to allow students to create virtual machines
3. SOFTWARE - Installation files of various applications that students can use for classes <br>

A few classes have their students grab resources from these shares, so it was decided that it would be best to see if we could make them available to the students using ChampOS. 
### Connecting to Network Shares in ChampOS.
_With a working VPN, theoretically, students should be able to connect to the network shares._ <br>
**Students will need to connect to each share individually. These steps will also be in a README file on the desktop.** <br>
<br>
Below is a list of steps to connect to ONE network share:
#### NETWORK SHARES ####
The cyber.local network has various network shares that students can utilize.
1. Navigate to the file explorer
2. Click on "File"
3. Select "Connect to Server..."
4. Input the following: <br>
>     Server: 192.168.4.13 <br>
>     Type: Windows Share <br>
>     Share: (blank) <br>
>     Folder: (Choose one of the following: ISOS or Software or VMS) <br>
>     Domain Name: cyber.local <br>
>     User name: (cyber.local username) (Example: harry.potter) <br>
>     Password: (cyber.local password <br>

### Notes
* Had to connect via IP. Wasn't able to connect to the shares with just the hostname. Attempted to point DNS servers didn't work. 
* Found two different possible methods to mount the share. (Mount Commmad with CIFS tools or File Explorer)
* Ran into permission issues with the mount command. 
* File explorer worked and is easier for students. 

