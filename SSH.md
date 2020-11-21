### Implementing SSH Server and Client
(Note: SSH, like RDP, is a way to connect and control a remote computer. This option was provided so that students can still connect to any Linux servers or servers that require an SSH connection) <br>
<br>
(Note 2: All commands are in _italics_.)

#### Installing SSH Server 
1. Install Remmina on Linux Mint - _sudo apt install ssh_
2. Checking to see if ssh is working  - _sudo systemctl status ssh_ <br>
3. Service is started and seems to be functional. <br>
(6)

#### Testing the SSH Service.
1. I had created another Mint VM on my computer to be the test machine to connect to. Set to bridge networking so it will have its own IP Address. 
2. The IP Address of the new mint machine is 192.168.0.171. At the first connection, the host machine asked about the fingerprint of the new machine. 
3. It was able to successfully connect and no further configurations was found to be needed. <br>
(8)
#### References:
https://www.itzgeek.com/how-tos/linux/ubuntu-how-tos/how-to-enable-ssh-on-ubuntu-18-04-linux-mint-19-debian-9.html