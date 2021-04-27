### Implementing XRDP
(Note: XRDP is a tool that allows users to RDP to the Linux machine it is installed on. ) <br>
<br>
(Note 2: All commands are in _italics_.)

#### Installing XRDP
1. Install XRDP on Linux Mint - _sudo apt install xrdp xorgxrdp -y_
2. Adding XRDP to envrioement - _echo env -u SESSION_MANAGER -u DBUS_SESSION_BUS_ADDRESS cinnamon-session>~/.xsession_
3. Adding RDP to the firewall - _sudo ufw allow 3390/tcp_

#### Testing XRDP
1. To test GIMP, I had created a new virtual machine with the ChampOS ISO. 
2. After creating the machine and installing Linux Mint, I ran _ifconfig_ to grab the IP address.
3. Then went on a Windows host on the same network and attempted to rdp to the IP Address. 
4. It then navigated me to a login screen. I choose "Xorg" for the session and then input my credentials. 
5. Linux Mint desktop showed up. 

### Notes: 
* XRDP will not if the machine is logged into. 

#### References: 
https://www.rootisgod.com/2020/Using-RDP-With-Linux-Mint-20-Cinnamon/