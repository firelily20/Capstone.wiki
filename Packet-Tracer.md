### Implementing Packet Tracer
(Note: Packet Tracer is a network simulation tool. It very powerful for teaching students real-life networking without the need to purchase expensive equipment. This is a very common tool used in our classes and must need for installation.) <br>
<br>
(Note 2: All commands are in _italics_.)

#### Getting Packet Tracer Installer
1. Go to www.packettracernetwork.com. 
2. Go to "Download".
3. Click on the .deb file of the most recent version. At the time it was (Cisco Packet Tracer 8.0.0.0212)
4. Login into netcad.com account
5. Will start downloading the installer
#### Installing Packet Tracer
1. Opened up a terminal and navigated to the downloads folder. 
2. Installed packettarcer - _sudo dpkg -i PacketTracer_800_amd64_build212_final.deb_
3. Accept EULA
4. Ran with errors. Looks like a dependency problem.
5. Looked on google for a solution and used link in the references.
6. Downloaded more .deb files of dependencies that packettracer needs - <br>
_wget http://ftp.br.debian.org/debian/pool/main/d/double-conversion/libdouble-conversion1_3.1.0-3_amd64.deb_ <br>
_wget http://archive.ubuntu.com/ubuntu/pool/main/libj/libjpeg-turbo/libjpeg-turbo8_2.0.3-0ubuntu1_amd64.deb_ <br>
_wget  http://archive.ubuntu.com/ubuntu/pool/main/libj/libjpeg8-empty/libjpeg8_8c-2ubuntu8_amd64.deb_
7. Added execute permissions to .deb files - _sudo chmod +x libdouble-conversion1_3.1.0-3_amd64.deb libjpeg-turbo8_2.0.3-0ubuntu1_amd64.deb libjpeg8_8c-2ubuntu8_amd64.deb PacketTracer_800_amd64_build212_final.deb_
8. Installed all new depenacies and packettracer - _sudo dpkg -i libdouble-conversion1_3.1.0-3_amd64.deb libjpeg-turbo8_2.0.3-0ubuntu1_amd64.deb libjpeg8_8c-2ubuntu8_amd64.deb PacketTracer_730_amd64.deb_
9. Fix the packettracer install - _sudo apt-get --fix-broken install_
10. Seems to have installed with no errors now! 

#### Testing Packet Tracer
1. Lauch packettracer - _packettracer_
2. It Launched! Attempted to use guest login.
3. It will open a browser window, just close it.
4. Wait 15 seconds until it allows guest login.

#### References
https://community.cisco.com/t5/network-management/unable-to-install-packettracer-on-ubuntu-20-04/td-p/4074024
https://linuxhint.com/install_google_chrome_linux_mint-2/
