_This page will explain the process that needs to be done to set up a VPN to the Champlain network._ <br>
## VPN Client Choice
The VPN client that we had decided to use was Nowire. This VPN client is a branch of wiregaurd is created by our very own Professor Duane Dunston! It gives the ability to allow students to connect to the Champlain cyber.local network to access its resources. <br> 
Link to Nowire Github: https://github.com/thedunston/nowire
### Our Thought Process
It was decided that a VPN that could be directly connected to cyber.local was mandatory for this image. The thought was that it would be an automatic connection on boot, but this wasn't feasible due to the need of having prior configurations for NoWire. Instead, we decided that it was best for the students to have the NoWire client script with would allow the students to install and manually connect/disconnect the VPN. 
### How We Incorporated It In The ISO
1. Downloaded the client NoWire script from the Github page
2. Uploaded the file to the ISO Image using Cubic
3. Moved ISO file to the /etc/skel/Desktop folder. (/etc/skel Directory signifies files that will be copied to new users)
4. Created README File for students to follow. 

### How It Should Work
1. Students install/live boot Linux Mint
2. Run the Nowire client script to install the VPN configurations
3. After installation, it should automatically request student credentials
4. After authentication, it will pull the user's configurations to the computer and connect them to the VPN Server. 

### Instructions added in README
#### VPN #### <br>
The VPN selcted for this project was NoWire. Created by our very own Professor Duane Dunston!

Setup the VPN configurations: <br>
> 1. Open Up terminal
> 2. Navigate to the Desktop
> 3. Run "sudo ./client-nowire.bash -i"
> 4. Input cyber.local credentials without a domain prefix (Example: harry.potter)  
> 5. Let the installer run and it should return back with "VPN is up".
> 6. To find more capabilities for this script, run "sudo ./client-nowire.bash"


