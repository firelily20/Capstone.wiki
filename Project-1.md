## Deliverable Statement
The first part of this project involves researching operating systems and deciding on the one we will move forward with. We will also work on getting the OS set up and connected to the cyber.local network.

## Objectives
* Research different Operating Systems 
* Setup of chosen OS 
* Connect OS to cyber.local 
* Demo it and complete Documentation 

## Demo
[Link to Presentation](https://drive.google.com/file/d/1y9hTnRukp5oD6TRwd58cZqV4E8DXotRG/view?usp=sharing)

## Links
[References](https://github.com/firelily20/Capstone/wiki/Reference-Page) \
[Project Board - Kanban](https://github.com/firelily20/Capstone/projects/1) \
[ISOs Used](https://github.com/firelily20/Capstone/wiki/ISO-Distribution-Pages)

## Documentation
#### Research different Operating Systems
We decided on Linux Mint as the operating system. If for some reason it doesn't work out, we chose MX Linux as a backup. 


#### Setup of chosen OS
##### Linux Mint
1. Grabbed the iso from http://mirrors.evowise.com/linuxmint/stable/20/linuxmint-20-cinnamon-64bit.iso
2. Created VM via VMWare Workstation. 
3. Allocated 2 GB RAM and 20 GB of HDD Space as resources.
4. Booted up created VM
5. Installed the OS onto the VM using the OEM install (mentions an oem-config.pl on )
6. Used the following creds: (User-demouser)(Password-toor) 
7. Rebooted VM 
8. On reboot, the Linux Mint OS was finished setting up. 

#### Connect OS to cyber.local
(Note: Wireguard VPN was the preferred application. Mo)
1. Installed Wireguard - sudo apt install wireguard (included in the install was wireguard-tools)
2. Moved/created personal config file to VM (Need to ask Duane for test users)
3. Moved file to the path /etc/wireguard
4. Following command will bring up the wireguard interface to execute on the specific config file - sudo wg-quick up <filename>
5. Errored out. Needed to also install the package resolvconf
6. Installed resolvconf - sudo apt install resolvconf
7. Rexecuted command - sudo wg-quick up <filename> (Success)
8. Following command will show the status of the wireguard connection. sudo wg
9. Did an (ip a) to find IP address off interface. Assigned IP Address was 10.0.0.17/24
10. Test connection to vcenter01.cyber.local (Success)
11. Killed connection - sudo wg-quick down <filename>

Link used: https://engineerworkshop.com/blog/how-to-set-up-a-wireguard-client-on-linux-with-conf-file/

