## Research of Security Tools: (Lily)
### Demo Walkthrough of the Research
[Link to Video](https://drive.google.com/file/d/16Eep6EzCR_AvNU3WQ5Y0Qm7iZMS3GY8Q/view)

*Below are the Cyber classes I took that are in the cyber.local labs on campus and the tools used in them on the workstation computers.*
#### CIT-140-01: Systems Software - Fall 2017
* VMWare
* Wireshark
* Python
* RamMap
* Nmap
#### NET-130-52: Networking & Security, Intro - Fall 2017
* VMWare
* InSSIDer?
* Packet Tracer
* Wireshark
* Nmap/zenmap
#### NET-215-01: Network Protocols - Fall 2018
* Wireshark
* VMWare
* macchanger?
* Packet Tracer
#### NET-330-01/02: Network Design - Fall 2019
* Packet Tracer
* VMWare
#### SEC-250-51: Computer & Network Security - Spring 2018
* VMWare
* Nmap/Zenmap
* Wireshark
* Notepad
#### SEC-260-02: Web and Applications Security - Spring 2019
* VMWare
#### SEC-335-02: Ethical Hacking & Penetration Testing - Fall 2019
* VMWare
* NMap
* Wireshark
#### SEC-350-01/02: Enterprise and Network Security Controls - Spring 2020
* All on Vsphere
#### SYS-255-01: Sysadmin & Net Services I - Fall 2018
* All on Vsphere
#### SYS-265-01/03: Sysadmin & Net Services II - Spring 2019
* All on Vsphere
#### SYS-320-01: Automation and Scripting - Fall 2019
* Powershell
* VMWare
* Notepad

### I reached out to professors on 11/16/20 to ask what tools they want (2 have responded with tools list and 1 with a slew of questions as of 11/20/20)
#### Devin
* docker variant of your build to include a docker-compose file (registered on docker hub as well)
* port forwarding.
* VPN kungfu with wireguard
* docker host networking where we put the docker server in say a /20 and everyone gets their own IP, we'd need to address routing with IS.

#### Jason
* Wireshark
* Cisco Packet Tracer
* VMWare
* RDP
* An MS Office clone for lab submissions

### Based on the above, tools that are needed (as of 11/20/20):
* Wireshark
* SSH
* Remmina
* Nmap/Zenmap
* VMware
* Notepad
* Some kind of MS Office variant (LibreOffice?)
* Python
* Packet Tracer



## Implementation of Security Tools: (Young)
### Implementing Remmina
(Note: Remmina is an RDP client that can be installed on most Linux distros, It is open source and has widely used in the industry. Seeing as the premises of ChampOs was to allow students to connect to the cyber.local network, Remmina was installed to allow students to RDP into lab computers.)

#### Installing Remmina 
1. Install Remmina on Linux Mint - _sudo apt install remmina_
2. Launch Remmina - _sudo remmina_
3. Remmina Application Launches
(3)

#### Testing Remmina
1. Connected to the cyber.local network via wireguard - _sudo wg-quick up (profile name)_ <br>
(1)
2. Check to make sure the VPN connection was up - _ip a_ <br>
(2)
3. Computer was assigned the IP Address: 10.8.0.17/24  
4. Launch Remmina application, click on the "+ button with a square"
5. Opens up a new window asking for connection information.
6. Input the server/computer you want to connect to - **I used "JOYCE310-05.cyber.local."** - as my test machine. **(Note: didn't input credentials for security)** <br>
(4)
7. Certificate showed up asking to make sure you want to connect. Accept this certificate. <br>
(5)
8. It will prompt for credentials and the domain to login. **(Note: Domain was selected as CYBER. Used my student account as the test user)**
9. A new window will show up with the windows desktop. Although, there was an issue with the resolution. It was extremely small.
10. After some research, it was found that the way to fix this was to check the "Use the client's resolution" in the settings before initiating the connection. <br>
(9)
11. After reconnecting, the resolution was fixed! Remmina is ready to go on the OS.
(9)


### Implementing SSH Server and Client
(Note: SSH, like RDP, is a way to connect and control a remote computer. This option was provided so that students can still connect to any Linux servers or servers that require an SSH connection)

#### Installing SSH Server 
1. Install Remmina on Linux Mint - _sudo apt install ssh_
2. Checking to see if ssh is working  - _sudo systemctl status ssh_ <br>
3. Service is started and seems to be functional. 
(6)

#### Testing the SSH Service.
1. I had created another Mint VM on my computer to be the test machine to connect to. Set to bridge networking so it will have its own IP Address. 
2. The IP Address of the new mint machine is 192.168.0.171. At the first connection, the host machine asked about the fingerprint of the new machine. 
3. It was able to successfully connect and no further configs were found to be needed. <br>
(8)

### Implementing Wireshark
(Note: Wireshark is a networking tool used to monitor network connections)

#### Installing Wireshark
1. Install Wireshark on Linux Mint - _sudo apt install Wireshark -y_
2. It will prompt to install dumpcap. It was decided to allow this to install.
3. Launching Wireshark - _sudo wireshark_
(10)

#### Testing Wireshark
1. To test Wireshark, I had downloaded a pcap file from the Wireshark website. 
2. I attempted to view this pcap file and ran various display filters. 
3. The pcap was able to be seen and all of the filters worked.
(11)

### Implementing Python
(Note: Seeing as some of the classes require some python, we wanted to include a python environment for the students)
#### Installing Python Environment
1. Install python3 - _sudo apt install python3 _
2. T
2. 

### Installing and Testing Packet Tracer 
### Installing and Testing Notepad++
### Installing and Testing Nmap

## Demo
[Link to Video]()